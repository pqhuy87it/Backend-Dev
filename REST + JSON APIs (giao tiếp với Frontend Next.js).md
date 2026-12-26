Khi xây dựng **REST + JSON APIs** để giao tiếp với **Next.js (App Router)**, tư duy thiết kế Backend cần khác hẳn so với việc chỉ phục vụ một ứng dụng SPA thuần (như React/Vite). Nguyên nhân cốt lõi là **Next.js không chỉ chạy trên trình duyệt mà vận hành song song ở hai môi trường**: tầng **Server** (React Server Components, Route Handlers, Server Actions) và tầng **Client** (Client Components trên trình duyệt).

Hiểu rõ ranh giới giữa hai môi trường này quyết định trực tiếp đến cách bạn thiết kế cấu trúc JSON, truyền Cookie/Token, cấu hình Caching và xử lý lỗi giữa Backend và Frontend.

---

## 1. Kiến trúc giao tiếp: 3 luồng chuẩn giữa Next.js và Backend REST API

Thay vì để trình duyệt gọi thẳng mọi API sang tên miền Backend (vướng CORS, lộ địa chỉ nội bộ và khó bảo vệ Token), kiến trúc Production kết hợp Next.js và Backend Microservices/API Gateway theo 3 luồng riêng biệt:

```text
   [ Browser / Client Component ]
          │                   │
          │ (1) Điều hướng    │ (2) Tương tác động (Filter, Submit Form)
          │     mở trang      │     Same-Origin HTTPS + HttpOnly Cookie
          ▼                   ▼
┌─────────────────────────────────────────────┐
│             NEXT.JS SERVER (BFF)            │
│  ┌───────────────────┐ ┌─────────────────┐  │
│  │ Server Components │ │ Route Handlers  │  │
│  │  (SSR + Suspense) │ │ & Server Actions│  │
│  └─────────┬─────────┘ └────────┬────────┘  │
└────────────┼────────────────────┼───────────┘
             │                    │ (3) Mạng nội bộ VPC / Private Network
             └─────────┬──────────┘     REST + JSON (kèm Auth & Trace ID)
                       ▼
           [ API Gateway / Backend REST API ]

```

1. **Luồng 1 — Đọc dữ liệu tải trang (Server Component → Backend REST API):**
* Khi người dùng mở `/orders/101`, **React Server Component (RSC)** gọi thẳng `GET /api/v1/orders/101` tới Backend trong mạng nội bộ.
* **Ưu điểm:** Không bị CORS, độ trễ mạng cực thấp, giữ kín API Key/Internal Header, giảm kích thước JavaScript gửi xuống trình duyệt và tối ưu SEO/TTFB.


2. **Luồng 2 — Tương tác động phía Client (Client Component → Next.js Route Handler / Rewrites → Backend REST API):**
* Khi người dùng gõ ô tìm kiếm, chuyển trang bảng dữ liệu hoặc bấm nút hủy đơn, Client Component gọi về chính Next.js (`/api/orders/101/cancel` — **Same-Origin**).
* Route Handler (hoặc cấu hình `rewrites` trong `next.config.ts`) đóng vai trò **Web BFF Proxy**: kiểm tra CSRF, đính kèm Access Token từ phiên, chuyển tiếp sang Backend rồi trả JSON gọn nhẹ về trình duyệt.


3. **Luồng 3 — Ghi dữ liệu & làm mới Cache (Server Action → Backend REST API → Revalidate):**
* Dùng cho các thao tác Mutation (`POST`, `PATCH`, `DELETE`) gắn chặt với giao diện. Sau khi Backend xác nhận ghi thành công, Server Action gọi ngay `revalidateTag()` hoặc `revalidatePath()` để Next.js cập nhật lại giao diện mới nhất trong cùng một vòng lặp.



| Tiêu chí | Gọi trực tiếp từ Client Component → Backend | Gọi qua Next.js Server (RSC / Route Handler BFF) |
| --- | --- | --- |
| **Vấn đề CORS & Preflight `OPTIONS`** | Phải cấu hình CORS chặt và chịu thêm độ trễ Preflight | **Không phát sinh CORS** (Same-Origin với trình duyệt) |
| **Bảo mật bí mật & Cookie** | Không thể giữ Secret; phụ thuộc `SameSite` cross-site | Giữ kín Secret/Token ở Server; dùng được `__Host-` Cookie |
| **Gom dữ liệu (Data Composition)** | Trình duyệt bắn nhiều request qua mạng công cộng | Server gọi song song qua mạng nội bộ VPC, trả 1 cục JSON |
| **Chi phí hạ tầng** | Thấp hơn cho tầng Next.js | Tăng tải CPU/RAM cho cụm Next.js khi proxy lưu lượng lớn |

*(Lưu ý: Với tác vụ upload file dung lượng lớn như ảnh/video, tuyệt đối không đẩy qua Next.js Server để tránh nghẽn RAM. Hãy dùng REST API xin **Presigned URL** rồi để trình duyệt upload thẳng lên S3/Cloud Storage).*

---

## 2. Quy chuẩn thiết kế REST + JSON thân thiện với Next.js & TypeScript

Để đội Frontend Next.js tích hợp nhanh và tránh các lỗi runtime khó gỡ, Backend REST + JSON API cần tuân thủ 5 quy chuẩn thực chiến sau:

### ① Thiết kế tài nguyên (Resource) và bộ lọc rõ ràng

* Dùng **danh từ số nhiều**, chữ thường nối bằng gạch ngang: `/api/v1/orders`, `/api/v1/order-items`.
* Tách biệt rõ tham số lọc, sắp xếp và chọn trường qua Query String chuẩn hóa:
`GET /api/v1/orders?status=paid,shipped&sort=-created_at&limit=20&cursor=eyJpZCI6MTAxfQ`

### ② 4 quy tắc vàng cho kiểu dữ liệu JSON khi giao tiếp với JavaScript/TypeScript

1. **ID 64-bit (`int64` / Snowflake ID) phải trả về dạng `string`:** Kiểu `number` trong JavaScript tuân theo chuẩn IEEE-754 chỉ biểu diễn chính xác số nguyên tới `2^53 - 1` (`9007199254740991`). Nếu Backend (Go/Java/PostgreSQL `BIGINT`) trả số `728491029384719283` dạng JSON number, `JSON.parse()` trên Next.js sẽ âm thầm làm tròn thành `728491029384719200` gây sai ID nghiêm trọng.
2. **Tiền tệ không bao giờ dùng số thực (`float`):** Trả về bằng **đơn vị nhỏ nhất dạng số nguyên** (`amount_minor: 1250000`, `currency: "VND"` hoặc USD theo cents) hoặc **chuỗi thập phân** (`"amount": "125.50"`) để tránh lỗi sai số dấu phẩy động (`0.1 + 0.2 === 0.30000000000000004`).
3. **Thời gian luôn chuẩn ISO-8601 có múi giờ UTC:** Luôn trả `"created_at": "2026-12-01T17:30:00Z"`. Để Next.js Client format sang múi giờ địa phương của người dùng (tránh lỗi *Hydration Mismatch* khi Server render giờ UTC còn Browser render giờ `Asia/Ho_Chi_Minh`).
4. **Phân biệt rõ `null` và vắng mặt (omitted) & Nhất quán quy ước đặt tên:** Thống nhất một kiểu (`snake_case` hoặc `camelCase`) trên toàn hệ thống, và luôn trả mảng rỗng `[]` thay vì `null` cho các trường danh sách để Frontend không bị crash khi gọi `.map()`.

### ③ Phân trang: Offset-based vs. Cursor-based

| Kiêu phân trang | Ví dụ Query & Response | Ưu điểm | Nhược điểm & Khi nào dùng |
| --- | --- | --- | --- |
| **Offset-based** | `?page=3&limit=20` → trả kèm `total_items`, `total_pages` | Nhảy trực tiếp tới trang bất kỳ (trang 1, 2, 10) | Chậm khi `OFFSET` lớn; bị lặp/bỏ sót dòng nếu có bản ghi mới chèn vào. **Dùng cho trang Admin/Dashboard.** |
| **Cursor-based** | `?limit=20&cursor=opaque_b64` → trả `next_cursor`, `has_more` | Tốc độ ổn định $O(1)$ nhờ Index, không bao giờ trùng/mất dòng | Không nhảy cóc tới trang bất kỳ. **Chuẩn cho Feed, Lịch sử đơn hàng, Infinite Scroll.** |

### ④ Chuẩn hóa phản hồi lỗi theo RFC 9457 (Problem Details)

Thay vì mỗi API trả một kiểu lỗi khác nhau (`{"msg": "..."}` hay `{"error": "..."}`), Backend nên áp dụng chuẩn **RFC 9457** (`Content-Type: application/problem+json`) kèm mã lỗi nghiệp vụ máy đọc được (`code`) và chi tiết lỗi theo từng trường (`errors`):

```json
{
  "type": "https://api.acme.vn/errors/validation-failed",
  "title": "Validation Failed",
  "status": 422,
  "detail": "Một số trường đầu vào không hợp lệ.",
  "code": "ORDER_VALIDATION_ERROR",
  "trace_id": "tr_9f8e7d6c5b4a",
  "errors": [
    { "field": "quantity", "code": "MIN_VALUE", "message": "Số lượng phải từ 1 trở lên" },
    { "field": "coupon_code", "code": "EXPIRED", "message": "Mã giảm giá đã hết hạn" }
  ]
}

```

Với cấu trúc này, Next.js có thể tự động gắn đúng lỗi vào từng ô input của `React Hook Form`, dịch thông báo đa ngôn ngữ theo `code`, và hiển thị `trace_id` để đội Backend tra cứu log tức thì.

### ⑤ End-to-End Type Safety với OpenAPI 3.1 + Zod

Vì REST + JSON không có cơ chế kiểm tra kiểu lúc biên dịch như gRPC/Protobuf, quy trình chuẩn Production để tránh lệch hợp đồng (Contract Drift) gồm 2 lớp:

* **Compile-time:** Backend sinh tệp đặc tả `openapi.yaml` (từ code hoặc viết Contract-First) → CI/CD chạy `openapi-typescript` sinh sẵn bộ định nghĩa TypeScript (`paths`, `components["schemas"]`) và client `openapi-fetch` cho dự án Next.js. Backend đổi tên trường là lệnh build Next.js báo lỗi ngay lập tức.
* **Runtime:** Tại các điểm nhận dữ liệu quan trọng, Next.js dùng **Zod** để kiểm tra dữ liệu đầu vào form trước khi gửi và kiểm tra payload trả về để tránh vỡ UI khi có biến động ngoài dự kiến.

---

## 3. Bốn bài toán thực chiến đặc thù khi Next.js gọi Backend REST API

### ① Chuyển tiếp Cookie/Auth trong Server Components (Lỗi hay gặp nhất)

Trong trình duyệt, `fetch()` tự động gửi kèm Cookie. Nhưng trong **React Server Component**, lệnh `fetch()` chạy trên máy chủ Next.js nên **hoàn toàn trống rỗng về ngữ cảnh người dùng** nếu bạn không chuyển tiếp thủ công:

* Bạn phải gọi `await cookies()` (từ `next/headers`) để trích xuất `__Host-sid` hoặc lấy `Authorization: Bearer ...` rồi gắn rõ vào `headers` của lệnh `fetch()` sang Backend.
* **Cạm bẫy Refresh Token trong RSC:** Theo cơ chế của React/Next.js, **Server Component không được phép ghi header `Set-Cookie`** xuống trình duyệt trong lúc render. Vì vậy, nếu Access Token sắp hết hạn, luồng xoay vòng Refresh Token bắt buộc phải thực hiện ở **Next.js Middleware** hoặc **Route Handler (`/api/*`)**, không đặt bên trong trang RSC.
* **Không forward toàn bộ header thô:** Chỉ chọn lọc các header cần thiết (`cookie`, `authorization`, `accept-language`, `x-request-id`, `x-tenant-host`). Forwarding mù quáng header `host` hoặc `content-length` sẽ làm lỗi TLS/SNI hoặc treo kết nối ở Backend.

### ② Chiến lược Caching & On-Demand Revalidation

Một sai lầm phổ biến là bật cache Next.js bừa bãi dẫn đến lộ dữ liệu người dùng hoặc hiển thị giá cũ:

* **Dữ liệu công khai (Catalog, Chi tiết sản phẩm chung):** Gắn gắn nhãn Cache theo thẻ `next: { revalidate: 300, tags: ['product:SKU-902'] }`. Ngay khi Admin đổi giá ở Backend, Backend gọi một webhook nội bộ (có ký HMAC-SHA256) vào endpoint `/api/internal/revalidate` trên Next.js để kích hoạt `revalidateTag('product:SKU-902')` — trang web cập nhật giá mới gần như tức thời mà vẫn giữ tỷ lệ Cache Hit cao.
* **Dữ liệu riêng tư / Optional-Auth có Cookie:** Bắt buộc đặt `cache: 'no-store'` trên Next.js và trả `Cache-Control: private, no-store` từ Backend để tuyệt đối không lưu đệm dữ liệu cá nhân giữa các người dùng.

### ③ Loại bỏ Request Waterfall bằng Song song hóa & Streaming SSR

Nếu trang Chi tiết đơn hàng trong RSC viết tuần tự: `await getOrder()` (40ms) → `await getShipping()` (60ms) → `await getRecommendations()` (120ms), người dùng phải đợi trắng màn hình **220ms** mới nhận được HTML đầu tiên.

* **Cách tối ưu 1 (Dữ liệu cốt lõi cần cùng lúc):** Dùng `Promise.allSettled([getOrder(), getShipping()])` — áp dụng **Fail-closed** cho `getOrder` và **Fail-open** cho phần phụ.
* **Cách tối ưu 2 (Tách nhánh chậm bằng Streaming):** Bọc khối `Recommendations` (chậm 120ms) trong thẻ `<Suspense fallback={<Skeleton/>}>`. Next.js sẽ trả ngay phần thông tin đơn hàng sau **60ms**, còn phần gợi ý sẽ được đẩy bổ sung ngay khi Backend REST API phản hồi xong.

### ④ Xử lý Timeout, Retry và Hủy yêu cầu (`AbortController`)

* **Luôn đặt Timeout cứng cho mọi lệnh `fetch` từ Next.js Server:** Dùng `AbortSignal.timeout(3000)` để tránh một Backend Service bị treo làm kẹt toàn bộ worker của Next.js.
* **Hủy request thừa phía Client:** Khi người dùng gõ nhanh vào ô tìm kiếm (`"i"`, `"ip"`, `"iph"`, `"iphone"`), dùng `AbortController` hủy các request `GET` trước đó để tránh **Race Condition** (kết quả của từ khóa `"ip"` về sau và ghi đè lên kết quả của `"iphone"`).
* **Chỉ tự động Retry với `GET` hoặc `POST` có `Idempotency-Key`:** Phía Client/BFF chỉ thử lại khi gặp lỗi mạng hoặc mã `502`/`503`/`429`, tuyệt đối không retry mù quáng mã `400`/`422`/`403`.

---

## 4. Ví dụ Code thực tế: Lớp API Client & Tích hợp trong Next.js App Router

### 1) Typed Server Fetch Helper (Chuyển tiếp Auth, Timeout & Parse lỗi RFC 9457)

```typescript
// src/lib/backend-client.ts (Chỉ chạy phía Server)
import 'server-only';
import { cookies, headers } from 'next/headers';

export interface ProblemDetail {
  type?: string;
  title: string;
  status: number;
  detail?: string;
  code: string;
  trace_id?: string;
  errors?: Array<{ field: string; code: string; message: string }>;
}

export class ApiError extends Error {
  constructor(public readonly problem: ProblemDetail) {
    super(problem.detail ?? problem.title);
  }
}

interface FetchOptions extends RequestInit {
  forwardAuth?: boolean;
  timeoutMs?: number;
  next?: { revalidate?: number | false; tags?: string[] };
}

export async function backendFetch<T>(path: string, options: FetchOptions = {}): Promise<T> {
  const { forwardAuth = true, timeoutMs = 4000, headers: customHeaders, ...rest } = options;

  const reqHeaders = new Headers(customHeaders);
  reqHeaders.set('Accept', 'application/json');

  // Chuyển tiếp chọn lọc ngữ cảnh từ trình duyệt sang Backend nội bộ
  const incomingHeaders = await headers();
  const traceId = incomingHeaders.get('x-request-id') ?? crypto.randomUUID();
  reqHeaders.set('X-Request-ID', traceId);

  const tenantHost = incomingHeaders.get('host');
  if (tenantHost) reqHeaders.set('X-Tenant-Host', tenantHost);

  if (forwardAuth) {
    const cookieStore = await cookies();
    const sid = cookieStore.get('__Host-sid')?.value;
    if (sid) reqHeaders.set('Cookie', `__Host-sid=${sid}`);
  }

  const res = await fetch(`${process.env.BACKEND_INTERNAL_URL}${path}`, {
    ...rest,
    headers: reqHeaders,
    // Nếu có gửi Auth cá nhân hóa -> luôn ép no-store chống rò rỉ cache
    cache: forwardAuth ? 'no-store' : rest.cache,
    signal: AbortSignal.timeout(timeoutMs),
  });

  if (!res.ok) {
    const problem: ProblemDetail = await res.json().catch(() => ({
      title: res.statusText,
      status: res.status,
      code: 'UPSTREAM_ERROR',
      trace_id: traceId,
    }));
    throw new ApiError(problem);
  }

  if (res.status === 204) return undefined as T;
  return res.json() as Promise<T>;
}

```

### 2) Server Component gọi song song (Fail-closed / Fail-open) & Route Handler Proxy

```typescript
// src/app/orders/[id]/page.tsx (React Server Component)
import { notFound } from 'next/navigation';
import { backendFetch, ApiError } from '@/lib/backend-client';

export default async function OrderDetailPage({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;

  // Chạy song song tránh Waterfall: Order (Fail-closed) & Recommendations (Fail-open)
  const [orderRes, promoRes] = await Promise.allSettled([
    backendFetch<OrderDto>(`/api/v1/orders/${id}`, { forwardAuth: true }),
    backendFetch<PromoDto[]>(`/api/v1/promotions/public`, {
      forwardAuth: false,
      next: { revalidate: 300, tags: ['promotions'] },
    }),
  ]);

  if (orderRes.status === 'rejected') {
    if (orderRes.reason instanceof ApiError && orderRes.reason.problem.status === 404) {
      notFound();
    }
    throw orderRes.reason; // Kích hoạt error.tsx (Fail-closed)
  }

  // Nếu service phụ lỗi -> trả mảng rỗng, trang đơn hàng vẫn hiển thị bình thường
  const promotions = promoRes.status === 'fulfilled' ? promoRes.value : [];

  return <OrderView order={orderRes.value} promotions={promotions} />;
}

```

```typescript
// src/app/api/orders/route.ts (Route Handler đóng vai trò Same-Origin BFF Proxy cho Client Mutation)
import { NextRequest, NextResponse } from 'next/server';
import { backendFetch, ApiError } from '@/lib/backend-client';

export async function POST(req: NextRequest) {
  const body = await req.json();
  // Chuyển tiếp Idempotency-Key từ Client (hoặc tự sinh nếu cần) để chống tạo trùng đơn hàng
  const idempotencyKey = req.headers.get('idempotency-key') ?? crypto.randomUUID();

  try {
    const createdOrder = await backendFetch('/api/v1/orders', {
      method: 'POST',
      forwardAuth: true,
      headers: {
        'Content-Type': 'application/json',
        'Idempotency-Key': idempotencyKey,
      },
      body: JSON.stringify(body),
    });
    return NextResponse.json(createdOrder, { status: 201 });
  } catch (err) {
    if (err instanceof ApiError) {
      // Giữ nguyên HTTP Status Code và cấu trúc lỗi RFC 9457 cho Client Form xử lý
      return NextResponse.json(err.problem, { status: err.problem.status });
    }
    return NextResponse.json({ title: 'Internal Error', status: 500, code: 'INTERNAL_ERROR' }, { status: 500 });
  }
}

```

---

## 5. Mô phỏng trực quan: Luồng giao tiếp Next.js ↔ Backend REST + JSON APIs

Bạn có thể chuyển đổi qua 4 kịch bản thực tế dưới đây (**1. Server Component SSR & Forward Cookie**, **2. Client Component qua Route Handler BFF**, **3. Mutation kèm `Idempotency-Key` & On-Demand Revalidate**, và **4. Phản hồi lỗi RFC 9457 về Form**) rồi bấm đi từng bước để quan sát HTTP Headers, trạng thái Cache và JSON Payload tại mỗi tầng:

---
