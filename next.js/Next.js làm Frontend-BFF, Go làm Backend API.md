Nguyên tắc cốt lõi khi kết hợp **Next.js làm Frontend/BFF** và **Go làm Backend API** là xây dựng một **Thin BFF** (BFF mỏng): Next.js chỉ đảm nhiệm điều phối giao diện, gom dữ liệu theo màn hình và giữ phiên đăng nhập an toàn cho trình duyệt, còn Go sở hữu toàn bộ logic nghiệp vụ, cơ sở dữ liệu và hiệu năng xử lý lõi.

Như sơ đồ trên minh họa, thay vì để trình duyệt gọi rời rạc từng dịch vụ phía sau (gây rò rỉ kiến trúc, rắc rối CORS và thừa dữ liệu), lớp **Next.js BFF** đứng ở giữa để xử lý 5 nhiệm vụ: **Authentication** (xác thực phiên), **Aggregation** (gom nhiều API cho một màn hình), **Transformation** (lọc và định dạng lại JSON vừa khít với UI), **Caching** và **Validation** đầu vào, trong khi toàn bộ nghiệp vụ vẫn nằm gọn ở các dịch vụ Go phía sau.

---

### 1. Phân tách trách nhiệm: Tránh bẫy "Fat BFF"

Sai lầm phổ biến nhất của kiến trúc này là để Next.js phình to thành một backend thứ hai (kết nối thẳng vào cơ sở dữ liệu chính hoặc chứa logic tính toán nghiệp vụ). Điều này phá vỡ nguyên tắc một nguồn sự thật duy nhất (Single Source of Truth), đặc biệt tai hại nếu sau này hệ thống mở rộng thêm ứng dụng di động dùng chung Go API.

| Khía cạnh | Next.js (Frontend + Thin BFF) | Go (Core Backend API) |
| --- | --- | --- |
| **Trách nhiệm chính** | Render UI (RSC/SSR/ISR), gom dữ liệu theo trang, định dạng DTO cho giao diện, quản lý Cookie trình duyệt | Domain logic, giao dịch (transaction), phân quyền sâu (RBAC/ABAC), tác vụ nền (workers), tích hợp bên thứ ba |
| **Cơ sở dữ liệu** | Không kết nối trực tiếp DB nghiệp vụ (chỉ đọc/ghi cache nhẹ hoặc session Redis nếu cần) | Toàn quyền sở hữu và quản lý schema, migration, connection pool của PostgreSQL / Redis / Message Broker |
| **Biên giới mạng** | Public ra Internet qua CDN / Load Balancer | Nằm trong mạng nội bộ (Private Subnet / VPC), hạn chế phơi bày trực tiếp ra công cộng |

---

### 2. Thiết kế xác thực (Authentication) an toàn

Với trình duyệt web, **không nên lưu JWT trong `localStorage` hay `sessionStorage`** vì dễ bị đánh cắp qua tấn công XSS. Kiến trúc chuẩn cho bộ đôi Next.js + Go là mô hình **BFF Token Handler kết hợp HttpOnly Cookie**:

1. **Đăng nhập và cấp phiên:** Trình duyệt gửi thông tin đăng nhập tới Route Handler của Next.js (`/api/auth/login`). Next.js chuyển tiếp sang Go Auth Service; Go kiểm tra thông tin và trả về `access_token` (thời hạn ngắn, thường 5–15 phút) cùng `refresh_token` (thời hạn dài, có cơ chế xoay vòng rotation). Next.js không trả thẳng token ra JSON mà gói chúng vào **Cookie** với đủ cờ bảo mật: `HttpOnly`, `Secure`, `SameSite=Lax` (hoặc `Strict`).
2. **Gọi API từ Server Component / Server Action:** Khi người dùng tải trang, Next.js đọc `access_token` từ Cookie ngay trên server, gắn vào header `Authorization: Bearer ...` rồi gọi nội bộ sang Go API. Trình duyệt không bao giờ nhìn thấy hay chạm vào token.
3. **Gọi API từ Client Component (tương tác động):** Trình duyệt gọi tới một lớp proxy cùng domain trên Next.js (`/api/proxy/*`) hoặc gọi Server Action. Next.js đọc Cookie, gắn Bearer token và chuyển tiếp sang Go. Cách này vừa giấu được token, vừa **triệt tiêu hoàn toàn lỗi CORS** vì trình duyệt chỉ giao tiếp cùng nguồn (Same-Origin).
4. **Làm mới Token (Refresh) mà không dính lỗi SSR:** Trong Next.js App Router, **React Server Components chỉ được phép đọc Cookie chứ không thể ghi đè Cookie** trong lúc đang render. Vì vậy, nên kiểm tra thời hạn token và gọi Go để refresh ngay tại tầng **Middleware / Proxy** của Next.js trước khi vào trang (đối với điều hướng trang), hoặc xử lý tập trung tại Route Handler khi Go trả `401 Unauthorized`. Ở phía Go hoặc BFF, cần áp dụng cơ chế khóa chống gọi trùng (như `singleflight` hoặc Redis lock theo `session_id`) để tránh trường hợp 3 request song song cùng hết hạn làm hủy mất `refresh_token` đang xoay vòng.

*Phương án nâng cao cho hệ thống cần thu hồi phiên tức thì (instant revocation):* Thay vì lưu JWT trong Cookie, Next.js chỉ lưu một **Opaque Session ID** ngẫu nhiên trong Cookie, còn phiên và token tương ứng lưu trên **Redis**. Khi thu hồi quyền hoặc đăng xuất, chỉ cần xóa khóa trên Redis là có hiệu lực ngay lập tức trên toàn hệ thống.

---

### 3. Giao tiếp API và đồng bộ hợp đồng dữ liệu

Vì Next.js chạy TypeScript còn Go là ngôn ngữ biên dịch kiểu tĩnh, điểm dễ phát sinh lỗi nhất là **lệch cấu trúc dữ liệu (schema drift)** giữa hai phía. Hãy chọn một trong hai giao thức có khả năng **sinh code tự động (Codegen)** làm hợp đồng duy nhất:

| Giao thức | Công cụ đồng bộ hợp đồng | Khi nào nên chọn |
| --- | --- | --- |
| **REST (JSON) + OpenAPI 3.x** | Viết spec OpenAPI → sinh server stub Go (`oapi-codegen` / `ogen`) và TypeScript client (`openapi-typescript`) | Hệ thống vừa và nhỏ, cần tận dụng trực tiếp cơ chế `fetch` cache tích hợp sẵn của Next.js, dễ debug bằng trình duyệt/curl |
| **gRPC / ConnectRPC (Protobuf)** | Định nghĩa file `.proto` → dùng **Buf** sinh mã cho cả Go và TypeScript | Hệ thống microservices, cần hiệu năng tuần tự hóa nhị phân cao và HTTP/2 multiplexing. **ConnectRPC** đặc biệt hợp với Next.js vì chạy mượt trên cả HTTP/2 lẫn HTTP/1.1 mà không cần Envoy proxy phức tạp |

Bên cạnh chọn giao thức, cần thiết lập sẵn 3 quy ước giao tiếp ngay từ đầu:

* **Lan truyền ngữ cảnh và Timeout:** Next.js phải luôn truyền `X-Request-ID` (hoặc `traceparent` chuẩn OpenTelemetry) và đặt `AbortSignal.timeout(...)` cho mọi cuộc gọi sang Go. Khi Next.js hủy request do hết thời gian chờ, Go sẽ nhận tín hiệu hủy qua `r.Context()` (hoặc `ctx` của gRPC) để dừng truy vấn DB, tránh lãng phí tài nguyên.
* **Chuẩn hóa mã lỗi (Error Mapping):** Go trả lỗi theo một định dạng nhất quán (ví dụ chuẩn **RFC 9457 Problem Details** cho REST hoặc status code chuẩn cho gRPC kèm mã lỗi nghiệp vụ như `ORDER_OUT_OF_STOCK`). Lớp Next.js BFF có nhiệm vụ ánh xạ mã lỗi đó sang thông điệp thân thiện với người dùng và tuyệt đối không đẩy nguyên stack trace hay lỗi hệ thống ra trình duyệt.
* **Đi vòng qua BFF với dữ liệu lớn:** Tránh đẩy thao tác tải lên/tải xuống file dung lượng lớn (ảnh gốc, video, file xuất Excel) đi xuyên qua Next.js BFF vì sẽ ngốn RAM của Node.js và tăng gấp đôi băng thông. Thay vào đó, để Go cấp **Presigned URL** (S3/R2/GCS) cho trình duyệt tải trực tiếp lên kho lưu trữ, hoặc định tuyến riêng các đường dẫn WebSocket/upload thẳng tới Go ở tầng Reverse Proxy (Nginx, Envoy, Cloudflare).

---

### 4. Tối ưu độ trễ (Latency Optimization)

Đánh đổi lớn nhất của mô hình BFF là **phát sinh thêm một bước nhảy mạng (extra hop)**: Trình duyệt → Next.js → Go → DB. Nếu thiết kế cẩu thả, tổng thời gian phản hồi (TTFB) sẽ chậm đi đáng kể. Để kéo độ trễ xuống mức tối ưu, cần tập trung vào 5 đòn bẩy sau:

1. **Đặt đồng vị trí hạ tầng (Co-location):** Triển khai container Next.js và Go trong **cùng một Region và cùng mạng nội bộ** (cùng VPC hoặc Kubernetes cluster), giao tiếp qua private IP / internal DNS. Độ trễ giữa Next.js và Go lúc này thường chỉ còn khoảng **1–3 ms**, thay vì 50–150 ms nếu đặt Next.js trên hạ tầng serverless ở một vùng địa lý khác rồi gọi qua Internet công cộng về server Go.
2. **Triệt tiêu chuỗi gọi tuần tự (Request Waterfall) bằng Fan-out và Streaming:**
* Với các dữ liệu độc lập trên cùng một trang (ví dụ: thông tin hồ sơ, danh sách đơn hàng, thông báo), luôn gọi song song từ Next.js bằng `Promise.all` (hoặc `Promise.allSettled` để lỗi ở khối phụ không làm sập cả trang).
* Tách các khối dữ liệu chậm thành từng Server Component riêng và bọc trong `<Suspense>` của React. Next.js sẽ trả ngay phần khung trang và các phần nhanh xuống trình duyệt dưới dạng HTTP Streaming trong khi Go tiếp tục truy vấn phần chậm.


3. **Chiến lược Cache đa tầng:**
* **Tầng CDN & Next.js:** Áp dụng SSG/ISR và gắn tag cache (`revalidateTag`) cho dữ liệu công khai, ít thay đổi (trang sản phẩm, bài viết, cấu hình chung). Khi dữ liệu gốc cập nhật, Go gọi ngược một webhook bảo mật tới Next.js để xóa đúng tag cần làm mới (**On-demand Revalidation**).
* **Tầng Go & Redis:** Dữ liệu cá nhân hóa theo người dùng không cache chung ở CDN thì đẩy xuống Redis ngay cạnh Go với TTL hợp lý để giảm tải cho cơ sở dữ liệu chính.


4. **Tái sử dụng kết nối (Connection Pooling & HTTP/2):** Giữa Next.js và Go phát sinh lưu lượng liên tục, nên cần giữ kết nối **HTTP Keep-Alive** (cấu hình `undici` Agent trên Node.js) hoặc dùng chung một kênh gRPC/HTTP/2 dài hạn. Điều này tránh chi phí bắt tay TCP và TLS lặp đi lặp lại trên từng lượt SSR.
5. **Chặn đứng lỗi N+1 phân tán:** Tuyệt đối không viết vòng lặp trong Next.js để gọi Go từng item một (ví dụ lấy danh sách 20 sản phẩm rồi lặp 20 lần gọi API lấy tồn kho). Khi cần dữ liệu cho một danh sách, hãy thiết kế sẵn **batch endpoint** ở Go (như `POST /v1/inventory:batchGet`) hoặc gộp luôn trong một API tổng hợp phía Go.
