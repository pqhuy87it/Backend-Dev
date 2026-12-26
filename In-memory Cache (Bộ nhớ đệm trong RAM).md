**In-memory Cache (Bộ nhớ đệm trong RAM)** là kỹ thuật lưu trữ bản sao của các dữ liệu được truy cập thường xuyên hoặc tốn kém chi phí tính toán trực tiếp trên **bộ nhớ truy cập ngẫu nhiên (RAM)** thay vì đọc lặp đi lặp lại từ ổ đĩa cơ sở dữ liệu (SSD/HDD) hay gọi lại dịch vụ cấp dưới.

Lý do cốt lõi của In-memory Cache nằm ở sự chênh lệch tốc độ vật lý tính theo bậc độ lớn trong hệ thống máy tính:

| Tầng lưu trữ | Độ trễ truy xuất điển hình | Đặc điểm chính |
| --- | --- | --- |
| **In-Process RAM (Local Cache)** | 50 – 300 nano-giây | Nằm ngay trong vùng nhớ tiến trình, không tốn mạng, không tốn serialize |
| **Distributed RAM (Redis / Memcached)** | 0.5 – 2 mili-giây | Truy xuất qua mạng nội bộ VPC, chia sẻ chung giữa mọi máy chủ |
| **Database truy vấn ổ đĩa (PostgreSQL/MySQL)** | 5 – 50+ mili-giây | Tốn mạng, phân tích câu lệnh SQL, khóa bảng và đọc/ghi ổ đĩa |

Đưa dữ liệu nóng lên RAM giúp hệ thống giảm tải 80–95% áp lực cho Database, tăng thông lượng (RPS) lên hàng chục lần và hạ mạnh độ trễ phản hồi p99. Đánh đổi của nó là **dung lượng RAM đắt đỏ, có giới hạn, dễ mất khi mất điện (Volatile)** và phát sinh bài toán **đồng bộ dữ liệu cũ/mới (Cache Invalidation)**.

---

## 1. Hai loại hình In-memory Cache trong kiến trúc Backend

Khi nói đến In-memory Cache, cần phân biệt rõ hai mô hình triển khai dựa trên vị trí vật lý của vùng nhớ RAM:

| Tiêu chí | Local / In-Process Cache | Distributed / Out-of-Process Cache |
| --- | --- | --- |
| **Vị trí lưu trữ** | Bên trong Heap RAM của chính ứng dụng Backend | Cụm máy chủ Cache độc lập nằm trong mạng VPC |
| **Tốc độ & Serialize** | Nhanh nhất (lưu trực tiếp Object, không cần encode) | Chậm hơn 1 bậc (qua TCP + JSON/MsgPack/Protobuf) |
| **Phạm vi chia sẻ** | Cô lập theo từng Pod/Instance | Dùng chung cho toàn bộ cụm Microservices |
| **Tính nhất quán (Consistency)** | Thấp (các Pod có thể chứa phiên bản dữ liệu khác nhau) | Cao (một nguồn dữ liệu đệm thống nhất) |
| **Dung lượng mở rộng** | Giới hạn theo RAM của từng container | Mở rộng ngang lên hàng trăm GB (Sharding/Cluster) |
| **Công cụ tiêu biểu** | `Ristretto`, `Otter`, `BigCache` (Go); `Caffeine` (Java); `lru-cache` (Node.js) | **Redis**, **Valkey**, **Memcached** |

> **Phân biệt nhanh Memcached và Redis:** Cả hai đều là Distributed In-memory Cache. **Memcached** chạy đa luồng (multi-threaded), chỉ lưu cặp `Key-Value` đơn giản, không có Persistence — tối ưu tuyệt đối cho cache thuần túy dung lượng lớn. **Redis / Valkey** xử lý lệnh đơn luồng, hỗ trợ cấu trúc dữ liệu phong phú (`Hash`, `Sorted Set`, `Streams`, `Lua Script`) và có tùy chọn lưu ổ đĩa (RDB/AOF) để kiêm luôn Session Store, Rate Limiter hay Pub/Sub.

---

## 2. Bốn chiến lược Đọc & Ghi (Caching Patterns)

Việc quyết định **lúc nào nạp dữ liệu vào RAM** và **ghi xuống RAM hay Database trước** xác định trực tiếp độ trễ và mức độ toàn vẹn dữ liệu của hệ thống:

### ① Cache-Aside (Lazy Loading — Phổ biến nhất)

Ứng dụng tự điều phối trực tiếp cả Cache và Database:

* **Luồng đọc:** Hỏi Cache → Nếu có (**Cache Hit**) trả về ngay; nếu không (**Cache Miss**) đọc từ Database, nạp kết quả vào Cache kèm TTL rồi trả về Client.
* **Luồng ghi:** Ghi thẳng xuống Database, sau đó **xóa khóa tương ứng trong Cache (Invalidate)** thay vì ghi đè để giảm nguy cơ lệch dữ liệu khi có nhiều luồng ghi song song.
* **Ưu/nhược điểm:** Chỉ tốn RAM cho dữ liệu thực sự được hỏi, chịu được lỗi khi Cache sập (Fail-open về DB). Nhược điểm là lượt đọc đầu tiên luôn chậm (Cold Miss) và có một cửa sổ thời gian nhỏ có thể lệch dữ liệu giữa hai luồng đọc-ghi đồng thời.

### ② Read-Through

Tương tự Cache-Aside nhưng **tầng Cache đứng trực tiếp phía trước Database** và tự động gọi hàm nạp dữ liệu (Loader) khi bị Cache Miss. Ứng dụng chỉ giao tiếp với một giao diện duy nhất là Cache, giúp code nghiệp vụ sạch và gọn hơn.

### ③ Write-Through (Ưu tiên tính nhất quán)

Mọi lệnh ghi đều đi qua Cache trước: Cache **cập nhật dữ liệu trong RAM và đồng bộ ghi xuống Database trong cùng một lượt**, chỉ trả thành công khi cả hai hoàn tất.

* **Ưu/nhược điểm:** Dữ liệu trong RAM luôn khớp mới nhất với Database và không bị mất khi sập nguồn. Đánh đổi là **độ trễ ghi cao hơn** và dễ làm lãng phí RAM cho những dữ liệu vừa ghi xong nhưng không ai đọc lại.

### ④ Write-Behind / Write-Back (Ưu tiên tốc độ ghi cực đại)

Ứng dụng ghi dữ liệu vào In-memory Cache và nhận kết quả thành công **ngay lập tức** (dưới 1ms). Một tiến trình nền sẽ gom nhiều bản ghi trong RAM thành từng lô (Batch) rồi đẩy bất đồng bộ xuống Database sau mỗi vài giây.

* **Ưu/nhược điểm:** Đạt thông lượng ghi cực lớn (lý tưởng cho bộ đếm lượt xem bài viết, bảng xếp hạng game, điểm thưởng tương tác). **Rủi ro lớn nhất:** Nếu máy chủ Cache mất điện hoặc sập trước khi đẩy xuống ổ đĩa, dữ liệu chưa kịp đồng bộ sẽ bị mất vĩnh viễn.

| Chiến lược | Tốc độ Đọc | Tốc độ Ghi | Độ nhất quán | Rủi ro mất dữ liệu | Phù hợp cho |
| --- | --- | --- | --- | --- | --- |
| **Cache-Aside** | Nhanh (sau lần đầu) | Trung bình | Nhất quán cuối cùng | Không | Đa số hệ thống đọc nhiều (Catalog, Profile) |
| **Read-Through** | Nhanh | Trung bình | Nhất quán cuối cùng | Không | Hệ thống muốn tách gọn tầng dữ liệu |
| **Write-Through** | Rất nhanh | Chậm hơn | **Cao** | Không | Dữ liệu nhạy cảm vừa ghi vừa đọc liên tục |
| **Write-Behind** | Rất nhanh | **Cực nhanh** | Thấp (trễ đồng bộ) | **Có** | Lượt xem (View count), Metrics, Telemetry |

---

## 3. Chính sách hết hạn (TTL) & Loại bỏ dữ liệu (Eviction Policies)

Vì RAM luôn hữu hạn, mọi In-memory Cache đều cần hai cơ chế kiểm soát dung lượng: **Expiration** (xóa khi hết hạn) và **Eviction** (đẩy bớt phần tử cũ khi đầy bộ nhớ).

### Cơ chế hết hạn theo thời gian (TTL — Time-To-Live)

* **Passive Expiration (Kiểm tra lười):** Chỉ kiểm tra xem khóa đã quá hạn hay chưa vào đúng thời điểm có người gọi `Get(key)`. Nếu quá hạn thì xóa và trả về Cache Miss. Tiết kiệm CPU nhưng khóa hết hạn không ai hỏi sẽ nằm chiếm RAM.
* **Active Expiration (Quét nền định kỳ):** Định kỳ lấy mẫu ngẫu nhiên một nhóm khóa có TTL và dọn dẹp các khóa đã quá hạn (Redis kết hợp cả Passive lẫn Active để cân bằng CPU và RAM).

### Các thuật toán Eviction khi RAM chạm trần

1. **FIFO (First-In, First-Out):** Đẩy phần tử vào sớm nhất ra trước. Cài đặt cực đơn giản bằng hàng đợi nhưng tỷ lệ trúng cache (Hit Ratio) kém vì có thể đuổi nhầm một khóa cực nóng chỉ vì nó được nạp từ sớm.
2. **LRU (Least Recently Used):** Đuổi phần tử **lâu nhất chưa được truy cập**. Cài đặt chuẩn bằng sự kết hợp giữa **Hash Map** và **Doubly Linked List** (Danh sách liên kết đôi) để đạt độ phức tạp $O(1)$ cho cả thao tác đọc và ghi.
* *Điểm yếu chí mạng (Scan Pollution):* Nếu một tác vụ nền chạy quét một loạt 10.000 bản ghi cũ chỉ đọc đúng 1 lần, LRU sẽ đẩy toàn bộ các khóa nóng đang phục vụ người dùng thật ra khỏi RAM.


3. **LFU (Least Frequently Used):** Đuổi phần tử có **số lần truy cập ít nhất**. Chống tốt lỗi quét một lần của LRU, nhưng lại dễ gặp hiện tượng "ô nhiễm lịch sử": một sản phẩm hot từ tháng trước tích lũy 1 triệu lượt truy cập sẽ bám chặt trong RAM mãi mãi dù hôm nay không còn ai xem.
4. **W-TinyLFU & S3-FIFO (Chuẩn hiện đại):** Được dùng trong các thư viện hiệu năng cao như `Caffeine` (Java), `Ristretto` và `Otter` (Go). W-TinyLFU đặt một **bộ lọc đầu vào (Admission Filter)** dựa trên cấu trúc xác suất Count-Min Sketch kèm cơ chế suy giảm tần suất theo thời gian (aging). Một khóa mới chỉ được phép đẩy khóa cũ ra khỏi bộ nhớ chính khi ước lượng tần suất của nó cao hơn ứng viên bị đuổi, giúp đạt tỷ lệ Hit Ratio vượt trội trước cả LRU và LFU.

---

## 4. Ba sự cố kinh điển của In-memory Cache & Cách phòng thủ

* **Cache Penetration (Xuyên thủng Cache):** Liên tục nhận truy vấn tới các ID **không hề tồn tại** trong Database (như `product_id = -999`). Vì không tìm thấy dữ liệu nên không gì được lưu vào Cache, khiến 100% tải đánh thẳng xuống Database.
* *Khắc phục:* Áp dụng **Negative Caching** (lưu giá trị rỗng đánh dấu với TTL ngắn 30–60 giây) và đặt thêm Bloom Filter ở phía trước để loại bỏ sớm các ID không hợp lệ.


* **Cache Breakdown / Stampede (Bão truy vấn Hot Key):** Một khóa duy nhất cực nóng (ví dụ sự kiện Flash Sale) vừa hết TTL. Hàng nghìn request đến cùng một mili-giây đồng loạt trượt Cache và cùng bắn truy vấn xuống Database.
* *Khắc phục:* Dùng **Singleflight** (gom mọi request trùng khóa đang chạy song song về duy nhất 1 truy vấn DB), hoặc **Soft TTL (Stale-While-Revalidate)** (vẫn trả bản cũ khi sắp hết hạn và chỉ cho 1 luồng nền đi làm mới).


* **Cache Avalanche (Tuyết lở Cache):** Hàng chục nghìn khóa được nạp cùng lúc với cùng một mức `TTL = 3600s` nên hết hạn đồng loạt vào cùng một giây, hoặc toàn bộ nút Cache bị khởi động lại khiến 100% lưu lượng đổ ập xuống Database gây sập dây chuyền.
* *Khắc phục:* Luôn cộng thêm **TTL Jitter** (ngẫu nhiên hóa thời hạn, ví dụ `3600 + rand(0..300)` giây), kết hợp **Cache 2 tầng (L1 + L2)** và **Circuit Breaker / Rate Limiter** bảo vệ Database.



---

## 5. Góc nhìn kỹ thuật sâu khi xây dựng In-memory Cache trong Go

Khi triển khai Local In-memory Cache trong một dịch vụ chịu tải hàng chục nghìn RPS bằng Go, hai nút thắt ẩn thường gây tăng vọt độ trễ p99 là **tranh chấp khóa (Lock Contention)** và **tạm dừng dọn rác (GC Pause)**:

1. **Giải quyết Lock Contention bằng Sharding:** Một cấu trúc `map[string]Item` bọc bởi duy nhất 1 `sync.RWMutex` sẽ trở thành điểm nghẽn nghiêm trọng trên máy chủ nhiều nhân CPU vì mọi thao tác ghi đều chặn toàn bộ luồng đọc. Các thư viện thực chiến chia bộ đệm thành nhiều phân mảnh độc lập (ví dụ **64 hoặc 256 Shards**), băm khóa để định tuyến vào đúng Shard tương ứng nhằm giảm xung đột khóa xuống hàng chục lần.
2. **Giảm áp lực Garbage Collector (GC):** Bộ dọn rác của Go phải quét qua toàn bộ con trỏ (pointer) đang nằm trong Heap ở mỗi chu kỳ. Nếu In-memory Cache giữ 5 triệu struct chứa `string` hoặc con trỏ lồng nhau, thời gian đánh dấu của GC có thể tăng lên hàng trăm mili-giây. Để xử lý, các thư viện như `BigCache` / `FreeCache` tuần tự hóa bản ghi vào một mảng `[]byte` khổng lồ duy nhất (không chứa con trỏ để GC bỏ qua hoàn toàn), còn các bộ đệm hiện đại như `Otter` / `Ristretto` kiểm soát chặt giới hạn số lượng và bộ nhớ theo trọng số (cost-based).

```go
package memcache

import (
	"context"
	"hash/fnv"
	"math/rand/v2"
	"sync"
	"time"

	"golang.org/x/sync/singleflight"
)

type entry[V any] struct {
	value     V
	expiresAt int64 // UnixNano: lưu số nguyên để tránh cấp phát con trỏ time.Location
}

type shard[V any] struct {
	mu    sync.RWMutex
	items map[string]entry[V]
}

// ShardedCache: In-memory Cache chia 64 phân mảnh giảm Lock Contention + Singleflight chống Stampede
type ShardedCache[V any] struct {
	shards [64]shard[V]
	sf     singleflight.Group
}

func NewShardedCache[V any]() *ShardedCache[V] {
	c := &ShardedCache[V]{}
	for i := range c.shards {
		c.shards[i].items = make(map[string]entry[V])
	}
	return c
}

func (c *ShardedCache[V]) shardFor(key string) *shard[V] {
	h := fnv.New32a()
	_, _ = h.Write([]byte(key))
	return &c.shards[h.Sum32()&63] // Tối ưu phép chia lấy dư cho lũy thừa của 2 (64 - 1)
}

func (c *ShardedCache[V]) Get(key string) (V, bool) {
	sh := c.shardFor(key)
	sh.mu.RLock()
	item, ok := sh.items[key]
	sh.mu.RUnlock()

	if !ok {
		var zero V
		return zero, false
	}

	// Passive Expiration: kiểm tra hạn ngay lúc đọc
	if time.Now().UnixNano() > item.expiresAt {
		sh.mu.Lock()
		// Kiểm tra lại dưới Write Lock phòng trường hợp luồng khác vừa nạp bản mới
		if cur, exists := sh.items[key]; exists && time.Now().UnixNano() > cur.expiresAt {
			delete(sh.items, key)
		}
		sh.mu.Unlock()
		var zero V
		return zero, false
	}
	return item.value, true
}

func (c *ShardedCache[V]) Set(key string, val V, baseTTL time.Duration) {
	// Cộng thêm 0–15% TTL Jitter để ngăn Cache Avalanche
	jitter := time.Duration(rand.Int64N(int64(baseTTL)/7 + 1))
	exp := time.Now().Add(baseTTL + jitter).UnixNano()

	sh := c.shardFor(key)
	sh.mu.Lock()
	sh.items[key] = entry[V]{value: val, expiresAt: exp}
	sh.mu.Unlock()
}

// GetOrLoad kết hợp Cache-Aside và Singleflight chống bão truy vấn Hot Key
func (c *ShardedCache[V]) GetOrLoad(
	ctx context.Context,
	key string,
	ttl time.Duration,
	loader func(context.Context) (V, error),
) (V, error) {
	if val, hit := c.Get(key); hit {
		return val, nil
	}

	// Nhiều goroutine gọi cùng 1 key khi Miss sẽ đợi chung 1 lần chạy loader duy nhất
	v, err, _ := c.sf.Do(key, func() (any, error) {
		// Double-check phòng trường hợp luồng trước vừa ghi vào Cache
		if val, hit := c.Get(key); hit {
			return val, nil
		}
		loaded, loadErr := loader(ctx)
		if loadErr != nil {
			return nil, loadErr
		}
		c.Set(key, loaded, ttl)
		return loaded, nil
	})
	if err != nil {
		var zero V
		return zero, err
	}
	return v.(V), nil
}

```

---

## 6. Mô phỏng trực quan: Thuật toán Eviction & Chiến lược Đọc/Ghi In-memory Cache

Bạn có thể trực tiếp kiểm thử hai cơ chế cốt lõi nhất của In-memory Cache trong trình mô phỏng dưới đây:

1. **Phòng thí nghiệm Eviction (LRU vs. LFU vs. FIFO):** Bấm truy cập các khóa (`A`, `B`, `C`, `D`) hoặc chạy chuỗi quét `Scan Pollution` trên bộ nhớ đệm dung lượng cố định `3 ô` để thấy chính xác thuật toán nào giữ lại dữ liệu nóng tốt hơn và tỷ lệ Hit Ratio chênh lệch ra sao.
2. **Chiến lược Đọc/Ghi (Cache-Aside vs. Write-Through vs. Write-Behind):** Quan sát luồng đi giữa Ứng dụng, RAM Cache và Database ổ đĩa kèm độ trễ và rủi ro mất dữ liệu khi mô phỏng sự cố sập nút Cache.

---

---
