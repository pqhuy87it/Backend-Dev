Một **Stateless BFF (Backend For Frontend)** được thiết kế để chạy nhiều bản sao (Pod/Replica) song song sau Load Balancer mà không lưu giữ trạng thái người dùng cố định vào máy chủ cục bộ. Trong kiến trúc này, **In-Process Cache (L1)** và **Redis (L2)** không hề mâu thuẫn với tính "Stateless" — ngược lại, chúng bổ trợ cho nhau thành mô hình **Multi-Tier Caching** giúp BFF vừa đạt tốc độ phản hồi dưới vài mili-giây, vừa giữ trọn khả năng mở rộng ngang (Horizontal Scaling).

---

## 1. Giải mã nghịch lý: BFF "Stateless" tại sao vẫn dùng In-Process Cache?

Sự nhầm lẫn phổ biến khi học Backend là đánh đồng *Stateless* với *"không được giữ bất kỳ biến nào trong RAM của tiến trình"*. Thực tế, kiến trúc hệ thống phân tách rạch ròi hai loại dữ liệu:

* **Authoritative State (Trạng thái nguồn — không được phép mất):** Bao gồm phiên đăng nhập (`Session ID`), giỏ hàng tạm, bộ đếm Rate Limit toàn cục, hay `Idempotency Key`. Dữ liệu này **tuyệt đối không được lưu trong RAM riêng của từng Pod**, vì khi Load Balancer đẩy request tiếp theo sang Pod khác hoặc khi Kubernetes khởi động lại Pod, người dùng sẽ bị văng đăng nhập ngay lập tức. Toàn bộ trạng thái này phải đẩy ra ngoài vào **Redis (Externalized State)**.
* **Ephemeral Cache (Bộ nhớ đệm tạm — mất có thể dựng lại ngay):** Là bản sao đọc-nhanh của những dữ liệu vốn đã có nguồn gốc an toàn ở Redis hoặc Core Microservices (như khóa công khai JWKS, cấu hình Tenant, danh mục sản phẩm nóng). Nếu một Pod bị sập hoặc vừa được Auto-scale tạo mới, hệ quả duy nhất là một vài lần **Cache Miss** trong tích tắc đầu tiên rồi tự nạp lại — **BFF vẫn giữ nguyên bản chất Stateless ở tầng kiến trúc.**

---

## 2. Ứng dụng của In-Process Cache (L1 Cache) trong BFF

**In-Process Cache** nằm trực tiếp trong vùng nhớ Heap của chính tiến trình BFF (dùng thư viện như `lru-cache` trên Node.js, `Ristretto`/`BigCache` trên Go, hoặc `Caffeine` trên Java). Vì không tốn kết nối mạng TCP hay chi phí đóng gói/giải mã (Serialization) dữ liệu, tốc độ truy xuất chỉ tính bằng **nano-giây đến micro-giây**.

### 4 bài toán tối ưu nhất cho In-Process Cache tại BFF

1. **JWKS Public Keys & OIDC Discovery:** Mọi request đi vào BFF đều cần xác minh chữ ký JWT. Giữ bộ Public Key trong RAM (TTL 15–60 phút, tự tải lại khi gặp `kid` lạ) giúp xác thực mất dưới 1 mili-giây mà không tạo thêm một lượt gọi mạng nào sang `Auth Service` hay Redis.
2. **Tenant Config & Feature Flags:** Trong hệ thống Multi-Tenant, mỗi request đều cần tra `X-Tenant-Host` để lấy `tenant_id`, gói cước và danh sách tính năng bật/tắt. Dữ liệu này rất nhẹ (vài KB cho hàng nghìn Tenant) nhưng tần suất đọc cực cao — đưa lên L1 loại bỏ hoàn toàn áp lực thừa cho Redis.
3. **Dữ liệu tham chiếu ít biến động (Reference Data):** Danh mục hàng gốc, tỷ giá ngoại tệ, cấu hình phiên bản ứng dụng di động (`min_supported_version`, bảng banner chung cho Mobile BFF).
4. **Micro-caching (TTL 1–5 giây) chặn Hot Key cho Redis:** Redis xử lý lệnh theo mô hình đơn luồng (single-threaded event loop). Nếu một sản phẩm Flash Sale bất ngờ nhận 50.000 lượt truy cập mỗi giây vào cùng một khóa, chính Redis có thể bị nghẽn CPU hoặc bão hòa băng thông mạng. Đặt lớp đệm 2 giây trong RAM của 20 Pod BFF giúp gom 50.000 request đó xuống chỉ còn **10 request/giây** gửi tới Redis.

### Ràng buộc sống còn khi dùng In-Process Cache

* **Chống tràn bộ nhớ (OOMKill):** Luôn đặt giới hạn cứng theo số phần tử (`max`) hoặc dung lượng bộ nhớ (`maxSize` theo MB) đi kèm chính sách loại bỏ **LRU** (Least Recently Used) hoặc **TinyLFU**.
* **Cẩn thận Garbage Collection (GC):** Với Node.js hay Java, giữ hàng triệu object phức tạp trong Heap RAM sẽ khiến chu kỳ dọn rác (GC Pause) kéo dài, làm tăng đột biến độ trễ p99. Chỉ lưu dữ liệu nhỏ, có chọn lọc và đã được chuẩn hóa gọn.

---

## 3. Ứng dụng của Redis (L2 Cache & Shared State) trong BFF

**Redis** là kho dữ liệu in-memory tập trung được chia sẻ giữa toàn bộ các Pod BFF trong cùng mạng nội bộ VPC (độ trễ mỗi lượt gọi khoảng **0.5–2 mili-giây**). Trong một Stateless BFF, Redis đảm nhận đồng thời cả vai trò **bộ nhớ đệm chia sẻ (L2 Cache)** lẫn **kho trạng thái phân tán (Shared State)**.

### 5 ứng dụng trụ cột của Redis trong Stateless BFF

1. **Shared Session Store & Token Handler (Web BFF):** Lưu ánh xạ `Opaque Session ID` → `{ accessToken, refreshToken, csrfToken, userId, tenantId }`. Dù request đi vào `Pod 1`, `Pod 2` hay `Pod 10`, mọi Pod đều truy xuất cùng một trạng thái phiên và có thể thu hồi tức thì khi người dùng đăng xuất.
2. **Cache kết quả Data Composition (Aggregated ViewModel):** Nhiệm vụ tốn kém nhất của BFF là gọi song song 4–6 Core Microservices qua gRPC rồi ghép thành một ViewModel cho màn hình Home hoặc Chi tiết sản phẩm. Khi `Pod 1` ghép xong và lưu kết quả vào Redis, `Pod 2` và `Pod 3` tái sử dụng ngay lập tức mà không phải bắn lại chuỗi gọi gRPC.
3. **Distributed Rate Limiting & Tenant Quota:** Dùng lệnh nguyên tử (`INCR`, `EXPIRE`, `ZSET`) kết hợp **Lua Script** (thuật toán Token Bucket hoặc Sliding Window) để giới hạn tần suất chính xác trên toàn cụm BFF, ngăn hiện tượng người dùng chia đều request sang 10 Pod để vượt hạn mức.
4. **Idempotency Keys & Distributed Locks (`SET NX PX`):** Ngăn lỗi gửi trùng đơn hàng hoặc xử lý Race Condition khi nhiều yêu cầu Refresh Token từ cùng một phiên chạm vào các Pod BFF khác nhau ở cùng một mili-giây.
5. **Bộ đệm dự phòng cho Graceful Degradation (Stale Fallback):** Lưu bản sao các dữ liệu phụ trợ (như Đánh giá, Gợi ý sản phẩm) với thời hạn lưu trữ dài hơn thời gian làm mới. Khi `Review Service` bên dưới bị quá tải hoặc Timeout, BFF kích hoạt **Fail-open** và trả về bản sao hơi cũ từ Redis thay vì trả mảng rỗng.

---

## 4. Kiến trúc kết hợp Multi-Tier Caching (L1 + L2) & Bảng so sánh

Trong thực tế Production, BFF không chọn một bỏ một mà xếp **In-Process Cache (L1)** đứng trước **Redis (L2)** theo mẫu đọc **Cache-Aside 2 tầng**:

1. Request vào `BFF Pod` → Kiểm tra **L1 (RAM cục bộ)**. Nếu khớp (**L1 Hit**), trả về ngay trong vài micro-giây.
2. Nếu **L1 Miss** → Truy vấn **L2 (Redis)**. Nếu khớp (**L2 Hit**), nạp ngược vào L1 với TTL ngắn hơn rồi trả về Client.
3. Nếu **L2 Miss** → Gọi **Core Microservices (gRPC)** để tổng hợp dữ liệu → Ghi vào **L2 (Redis)** với TTL dài (ví dụ 5 phút) → Ghi vào **L1** với TTL ngắn (ví dụ 30 giây) → Trả về Client.

| Tiêu chí | In-Process Cache (L1) | Redis (L2 & Shared State) |
| --- | --- | --- |
| **Vị trí lưu trữ** | Heap RAM riêng của từng Pod BFF | Cụm máy chủ Redis độc lập trong VPC |
| **Độ trễ truy xuất** | Nano-giây – Micro-giây (nhanh nhất) | Khoảng 0.5 – 2 mili-giây (qua mạng nội bộ) |
| **Chi phí Serialize** | Không (lưu trực tiếp Object trong RAM) | Có (JSON / MsgPack / Protobuf) |
| **Phạm vi chia sẻ** | Chỉ trong nội bộ 1 Pod | Toàn bộ các Pod BFF dùng chung |
| **Tính nhất quán dữ liệu** | Thấp hơn (các Pod có thể lệch tạm thời) | Cao (một nguồn sự thật thống nhất cho toàn cụm) |
| **Khi Pod khởi động lại** | Mất sạch (Cold Start) | Còn nguyên vẹn không bị ảnh hưởng |
| **Giới hạn dung lượng** | Nhỏ (vài chục đến vài trăm MB/Pod) | Lớn (hàng chục đến hàng trăm GB trên Cluster) |
| **Ứng dụng tiêu biểu** | JWKS, Tenant Config, Feature Flag, Micro-cache Hot Key | Session Store, Data Composition Cache, Rate Limit, Idempotency Lock |

---

## 5. 4 bài toán thực chiến phải xử lý ở Production

### ① Đồng bộ vô hiệu hóa Cache giữa nhiều Pod (Multi-Pod Cache Invalidation)

Giả sử giá sản phẩm vừa thay đổi. `Pod 1` xóa khóa đó trên Redis và trên RAM của chính nó, nhưng `Pod 2` và `Pod 3` vẫn đang giữ giá cũ trong L1 Cache của chúng.

* **Cách 1 — L1 Short TTL (Đơn giản nhất):** Đặt TTL của L1 rất ngắn (10–30 giây) cho các dữ liệu chịu được độ trễ nhất quán cuối cùng (Eventual Consistency) như danh sách sản phẩm hay bài viết.
* **Cách 2 — Redis Pub/Sub Invalidation (Nhất quán gần tức thời):** Khi có thay đổi quan trọng (như Admin tắt Feature Flag hoặc đổi cấu hình Tenant), dịch vụ cập nhật sẽ xóa khóa trên L2 và phát một thông điệp lên kênh Redis Pub/Sub (ví dụ `bff:cache:invalidate`). Toàn bộ các Pod BFF đều đăng ký lắng nghe kênh này và lập tức xóa khóa tương ứng khỏi L1 RAM của mình. *(Trên Redis 6+, có thể dùng cơ chế **Client-Side Caching / Tracking** tích hợp sẵn trong giao thức RESP3 để Redis tự đẩy thông báo khi khóa thay đổi).*

### ② Chống bão truy vấn khi hết hạn (Cache Stampede / Thundering Herd)

Khi một khóa cực nóng (như trang chủ Flash Sale) hết hạn đúng một thời điểm, 500 request đang tới đồng loạt trượt cả L1 lẫn L2 và cùng lúc bắn 500 chuỗi gọi gRPC làm sập Core Microservices.

* **Singleflight (Request Coalescing) trong từng Pod:** Nếu có 50 request đến cùng `Pod 1` đòi đúng một khóa đang trượt cache, Pod chỉ bắn **duy nhất 1 lệnh** xuống Redis/gRPC; 49 request còn lại đứng chờ chung một `Promise` / `Channel` và nhận chung kết quả trả về.
* **TTL Jitter (Ngẫu nhiên hóa thời hạn):** Thay vì đặt cứng `TTL = 300s` cho hàng nghìn khóa, hãy cộng thêm một biên độ ngẫu nhiên (ví dụ `300 + random(0, 45)` giây) để các khóa không bao giờ hết hạn đồng loạt.
* **Soft TTL (Stale-While-Revalidate):** Lưu thêm mốc `refreshAfter` bên trong bản ghi Redis; khi quá mốc này nhưng chưa hết TTL cứng, BFF vẫn trả ngay dữ liệu cũ cho người dùng và chỉ mở 1 tác vụ nền (có khóa Redis `SET NX`) để làm mới dữ liệu âm thầm.

### ③ Chống Cache Penetration (Truy vấn ID không tồn tại liên tục)

Kẻ tấn công hoặc lỗi phía Client liên tục gửi yêu cầu `GET /products/id-khong-ton-tai-99999`. Vì ID không tồn tại nên không có gì được lưu vào L1/L2, khiến 100% lưu lượng xuyên thẳng vào Core Microservices và Database.

* **Giải pháp:** Áp dụng **Negative Caching** — khi Core Service báo không tìm thấy (`404`), BFF vẫn lưu một giá trị đánh dấu đặc biệt (ví dụ `"__NULL__"`) vào Redis với TTL ngắn (30–60 giây). Với hệ thống tải cực lớn, kết hợp thêm **Bloom Filter** ngay trên Redis để loại bỏ sớm các ID chắc chắn không tồn tại.

### ④ Quy chuẩn khóa Multi-Tenant & Chính sách Fail-open / Fail-closed khi Redis lỗi

* **Namespace khóa chống rò rỉ dữ liệu:** Khóa cache của BFF bắt buộc bao gồm đủ mọi chiều phân tách ngữ cảnh (nền tảng, phiên bản app, mã Tenant, ngôn ngữ/tiền tệ):
```text
bff:{platform}:{appVersion}:{tenantId}:{resource}:{id}
Ví dụ: bff:mobile:v2:tenant_a:product:SKU-902

```


Chỉ cần quên `tenantId` trong khóa cache, ViewModel giá riêng của Công ty A sẽ bị lộ ngay sang Công ty B.
* **Ứng xử khi Redis mất kết nối (Timeout/Down):**
* **Nhóm Cache thuần túy (Data Composition, Catalog, Rate Limit tạm):** Áp dụng **Fail-open** — bắt lỗi kết nối Redis, bỏ qua tầng L2, tận dụng dữ liệu còn sống ở L1 hoặc gọi thẳng Core Service có bảo vệ bởi Circuit Breaker.
* **Nhóm Bảo mật (Session Store, Token Revocation Denylist, RBAC Policy):** Bắt buộc **Fail-closed** — từ chối request ngay (`401`/`503`), tuyệt đối không bỏ qua kiểm tra bảo mật khi Redis gián đoạn.



---

## 6. Ví dụ triển khai Multi-Tier Cache chuẩn Production (TypeScript)

Đoạn mã dưới đây kết hợp 4 kỹ thuật cốt lõi trong một lớp dịch vụ dùng cho Stateless BFF: **L1 LRU giới hạn dung lượng**, **L2 Redis có TTL Jitter**, **Singleflight chống Stampede**, và **Redis Pub/Sub xóa L1 đồng bộ giữa các Pod**:

```typescript
import { LRUCache } from 'lru-cache';
import type Redis from 'ioredis';

const NULL_SENTINEL = '__NOT_FOUND__';
const INVALIDATE_CHANNEL = 'bff:cache:invalidate';

export class MultiTierBffCache {
  private readonly l1: LRUCache<string, string>;
  private readonly inFlight = new Map<string, Promise<unknown>>();

  constructor(
    private readonly redis: Redis,
    private readonly redisSub: Redis // Kết nối tách riêng cho Pub/Sub
  ) {
    // 1. L1 In-Process Cache có giới hạn cứng tránh OOMKill
    this.l1 = new LRUCache<string, string>({
      max: 5000,
      maxSize: 50 * 1024 * 1024, // Tối đa 50 MB RAM mỗi Pod
      sizeCalculation: (val, key) => Buffer.byteLength(val) + Buffer.byteLength(key),
      ttl: 30_000, // L1 TTL ngắn: 30 giây
    });

    // 2. Đăng ký lắng nghe sự kiện xóa L1 đồng bộ từ các Pod khác
    this.redisSub.subscribe(INVALIDATE_CHANNEL);
    this.redisSub.on('message', (channel, key) => {
      if (channel === INVALIDATE_CHANNEL) {
        this.l1.delete(key);
      }
    });
  }

  // Tạo khóa cô lập theo đúng nền tảng, phiên bản app và Tenant
  buildKey(platform: string, version: string, tenantId: string, resource: string, id: string) {
    return `bff:${platform}:${version}:${tenantId}:${resource}:${id}`;
  }

  async getOrLoad<T>(
    key: string,
    l2BaseTtlSec: number,
    loader: () => Promise<T | null>
  ): Promise<T | null> {
    // Bước 1: Kiểm tra L1 In-Process Cache (vài micro-giây)
    const l1Hit = this.l1.get(key);
    if (l1Hit !== undefined) {
      return l1Hit === NULL_SENTINEL ? null : (JSON.parse(l1Hit) as T);
    }

    // Bước 2: Singleflight — gom các request trùng key trong cùng Pod
    const existingFlight = this.inFlight.get(key) as Promise<T | null> | undefined;
    if (existingFlight) return existingFlight;

    const flight = (async () => {
      // Bước 3: Kiểm tra L2 Redis (Fail-open nếu Redis tạm gián đoạn với dữ liệu cache)
      try {
        const l2Hit = await this.redis.get(key);
        if (l2Hit !== null) {
          this.l1.set(key, l2Hit);
          return l2Hit === NULL_SENTINEL ? null : (JSON.parse(l2Hit) as T);
        }
      } catch {
        // Bỏ qua lỗi đọc Redis cache thuần túy và đi tiếp xuống Core Service
      }

      // Bước 4: Cache Miss cả 2 tầng -> Gọi Core Microservices (gRPC)
      const freshData = await loader();
      const serialized = freshData === null ? NULL_SENTINEL : JSON.stringify(freshData);

      // Negative Caching (TTL ngắn 45s) hoặc thêm 15% TTL Jitter chống Stampede
      const ttlSec = freshData === null
        ? 45
        : l2BaseTtlSec + Math.floor(Math.random() * l2BaseTtlSec * 0.15);

      this.l1.set(key, serialized);
      this.redis.set(key, serialized, 'EX', ttlSec).catch(() => {});

      return freshData;
    })().finally(() => {
      this.inFlight.delete(key);
    });

    this.inFlight.set(key, flight);
    return flight;
  }

  // Xóa L2 và phát tín hiệu xóa L1 trên toàn bộ các Pod BFF
  async invalidate(key: string): Promise<void> {
    this.l1.delete(key);
    await this.redis.del(key);
    await this.redis.publish(INVALIDATE_CHANNEL, key);
  }
}

```

---

## 7. Mô phỏng trực quan: Multi-Tier Cache (L1 + L2) trên cụm Stateless BFF

Bạn có thể chọn 1 trong 4 kịch bản thực tế dưới đây (**Luồng đọc 2 tầng L1/L2**, **Xóa Cache đồng bộ qua Redis Pub/Sub**, **Chống Cache Stampede bằng Singleflight**, và **Sự cố Redis sập: Fail-open vs. Fail-closed**) rồi đi từng bước để quan sát trạng thái bộ nhớ bên trong `BFF Pod 1`, `BFF Pod 2`, `Redis` và `Core Microservices`:

---
