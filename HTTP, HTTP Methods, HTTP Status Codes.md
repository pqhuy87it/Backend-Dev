**HTTP (Hypertext Transfer Protocol)** là giao thức tầng ứng dụng không trạng thái (stateless) vận hành theo mô hình **Request – Response** giữa Client và Server. Mọi gói tin HTTP (dù gửi dưới dạng văn bản thuần ở HTTP/1.1 hay đóng khung nhị phân ở HTTP/2 và HTTP/3) đều có cùng một cấu trúc logic gồm 4 phần cố định.

---

## 1. Cấu trúc một cặp HTTP Request & Response

Một gói tin HTTP luôn được chia thành 4 thành phần theo đúng thứ tự: **Dòng mở đầu (Start Line)**, **Tiêu đề (Headers)**, **Một dòng trống bắt buộc (CRLF)** để phân tách phần đầu với dữ liệu, và **Phần thân (Body — tùy chọn)**.

### Ví dụ gói tin HTTP Request thực tế

```http
POST /api/v1/orders HTTP/1.1
Host: order-service.internal:8080
Origin: https://app.acme.vn
X-Forwarded-Host: api.acme.vn
X-Tenant-Host: acme.vn
Authorization: Bearer eyJhbGciOiJSUzI1NiIs...
Idempotency-Key: 550e8400-e29b-41d4-a716-446655440000
Cookie: sid=opaque_9x8a7b6c
Content-Type: application/json

{
  "product_id": "SKU-902",
  "quantity": 2
}

```

### Ví dụ gói tin HTTP Response tương ứng

```http
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8
ETag: "order-101-v1"
Set-Cookie: sid=opaque_9x8a7b6c; HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=86400

{
  "order_id": "ORD-101",
  "status": "CONFIRMED"
}

```

* **Start Line:** Ở Request gọi là **Request Line** (`Method + Path + HTTP Version`); ở Response gọi là **Status Line** (`HTTP Version + Status Code + Reason Phrase`).
* **Headers:** Các cặp `Key: Value` chứa siêu dữ liệu (metadata) cho định tuyến, xác thực, định dạng dữ liệu, caching và bảo mật. Tên header không phân biệt chữ hoa chữ thường.
* **Blank Line:** Dấu xuống dòng trống (`\r\n`) báo cho bộ phân tích cú pháp biết phần Header đã kết thúc và phần Body bắt đầu.
* **Body (Payload):** Nội dung chính (JSON, Protobuf, Form-data, file nhị phân). Không phải request hay response nào cũng có Body.

---

## 2. Phương thức HTTP (HTTP Methods)

Trong thiết kế Backend, chọn đúng phương thức HTTP không chỉ để đẹp tài liệu API mà quyết định trực tiếp đến **khả năng Cache của CDN/Browser** và **tính an toàn khi hệ thống tự động Retry**. Hai thuộc tính quan trọng nhất cần nắm là:

* **Safe (An toàn):** Không làm thay đổi dữ liệu/trạng thái trên server (chỉ đọc).
* **Idempotent (Lũy đẳng):** Gửi cùng một request 1 lần hay 10 lần đều để lại **trạng thái tài nguyên trên server giống hệt nhau**.

| Phương thức | Mục đích chuẩn | Có Body? | Safe | Idempotent | Cacheable |
| --- | --- | --- | --- | --- | --- |
| **`GET`** | Đọc / truy xuất dữ liệu tài nguyên | Không | Có | Có | Có |
| **`POST`** | Tạo tài nguyên mới hoặc kích hoạt tác vụ xử lý | Có | Không | **Không** | Hiếm khi |
| **`PUT`** | **Thay thế toàn bộ** tài nguyên tại URI xác định (hoặc tạo mới nếu chưa có) | Có | Không | Có | Không |
| **`PATCH`** | **Cập nhật một phần** (chỉ các trường gửi lên) | Có | Không | Tùy cách thiết kế | Không |
| **`DELETE`** | Xóa tài nguyên tại URI xác định | Thường không | Không | Có | Không |
| **`OPTIONS`** | Hỏi server xem URI này hỗ trợ phương thức, header và chính sách nào | Không | Có | Có | Không |

### Những điểm dễ nhầm lẫn trong thực tế Backend

* **`PUT` vs. `PATCH`:** Nếu một bản ghi `User` có 5 trường (`name`, `email`, `phone`, `address`, `bio`) và bạn gửi `PUT /users/42` mà chỉ truyền `{"name": "Huy"}`, chuẩn HTTP yêu cầu server **ghi đè toàn bộ** và đặt 4 trường còn lại về `null` hoặc mặc định. Ngược lại, `PATCH /users/42` chỉ cập nhật đúng trường `name` và giữ nguyên 4 trường kia. Lưu ý: `PATCH` là lũy đẳng nếu bạn gán giá trị cố định (`{"status": "PAID"}`), nhưng **không lũy đẳng** nếu bạn thực hiện phép toán tương đối (`{"balance_delta": +50000}`).
* **`POST` vs. `PUT` khi tạo mới:** Dùng `POST /orders` khi **server tự sinh ID** (gửi 2 lần sẽ tạo ra 2 đơn hàng khác nhau — không lũy đẳng). Dùng `PUT /orders/ORD-101` khi **client xác định sẵn định danh tài nguyên** (gửi 2 lần vẫn chỉ tồn tại đúng đơn `ORD-101`).
* **`DELETE` vì sao vẫn Idempotent?** Gọi `DELETE /orders/101` lần 1 trả về `200`/`204` (đã xóa); gọi lần 2 có thể trả về `404` (không còn để xóa). Dù mã trạng thái khác nhau, **trạng thái của server sau cả hai lần gọi đều giống hệt nhau** (đơn hàng 101 không còn tồn tại).
* **Vai trò cốt lõi của `OPTIONS` (CORS Preflight):** Trước khi trình duyệt cho phép trang Web gửi một request "không đơn giản" sang tên miền khác (ví dụ: dùng `PUT`/`DELETE`, có `Content-Type: application/json`, hoặc đính kèm custom header như `Authorization`, `X-Tenant-Host`, `Idempotency-Key`), trình duyệt sẽ **tự động bắn một request `OPTIONS` đi trước** để hỏi phép. Nếu Backend hoặc API Gateway không cấu hình trả lời `OPTIONS` kèm các header `Access-Control-Allow-*`, trình duyệt sẽ chặn đứng request chính ngay lập tức.

---

## 3. Các HTTP Headers quan trọng trong kiến trúc Backend

* **`Authorization`:** Chứa thông tin chứng thực danh tính người gọi. Phổ biến nhất là chuẩn `Bearer eyJhbGci...` (cho JWT/OAuth2 Access Token) hoặc `Basic base64(user:pass)` (cho xác thực cơ bản hoặc giao tiếp máy-tới-máy). Tại API Gateway, middleware đọc header này để xác thực chữ ký token, đồng thời phải **che giấu (mask)** giá trị của nó trong toàn bộ hệ thống log để tránh lộ phiên đăng nhập.
* **`Origin`:** Cho biết nguồn gốc (`protocol://domain:port`, không chứa đường dẫn path) đã phát sinh request, ví dụ `[https://shop.acme.vn](https://shop.acme.vn)`. Trình duyệt **tự động gắn** header này ở các yêu cầu khác tên miền (Cross-Origin) và các lệnh `POST/PUT/DELETE`; mã JavaScript trên trình duyệt không thể tự sửa đổi nó. Backend dùng `Origin` để kiểm tra danh sách cho phép (**CORS**) và làm một lớp phòng vệ chống tấn công **CSRF**.
* **`X-Forwarded-Host`:** Được thêm vào bởi **Reverse Proxy, CDN hoặc API Gateway** (NGINX, Cloudflare, Envoy, Kong) khi chuyển tiếp request vào mạng nội bộ. Vì Proxy thường thay đổi header `Host` gốc (ví dụ `api.acme.vn`) thành địa chỉ nội bộ của container (như `order-svc:8080`), Backend cần đọc `X-Forwarded-Host` để biết tên miền thật mà người dùng đã truy cập — rất cần thiết khi sinh URL redirect OAuth2, link xác nhận email, hoặc link phân trang.
* *Lưu ý bảo mật:* Phải cấu hình Proxy ở biên **xóa và ghi đè** `X-Forwarded-Host` đến từ Internet. Nếu Backend tin mù quáng header này từ Client chưa qua Proxy tin cậy, kẻ tấn công có thể giả mạo tên miền (lỗ hổng **Host Header Injection**) để đánh cắp link đặt lại mật khẩu.


* **`X-Tenant-Host`:** Một Custom Header thường dùng trong các hệ thống SaaS áp dụng kiến trúc Multi-tenancy. Khi nhiều doanh nghiệp dùng chung một cụm Microservices nhưng truy cập bằng tên miền riêng (như `corp-a.app.vn` và `corp-b.app.vn`), API Gateway hoặc BFF chuẩn hóa tên miền khách hàng vào `X-Tenant-Host` rồi truyền xuyên suốt xuống tầng dưới. Mỗi Microservice dựa vào header này để định tuyến đúng Database/Schema hoặc tự động chèn điều kiện lọc `tenant_id` vào mọi câu truy vấn.
* **`Idempotency-Key`:** Chuỗi định danh duy nhất (thường là UUID v4) do Client tạo ra cho mỗi hành động nghiệp vụ không có tính lũy đẳng tự nhiên (như tạo đơn `POST /orders` hoặc thanh toán `POST /charges`). Nếu kết nối mạng bị ngắt giữa chừng và Client gửi lại đúng request đó kèm cùng `Idempotency-Key`, Backend kiểm tra bảng khóa trong Redis/Database: thấy khóa đã xử lý xong thì **trả lại nguyên vẹn Response cũ mà không thực thi lại giao dịch**, ngăn chặn triệt để lỗi trừ tiền 2 lần.

---

## 4. Cookies và Header `Set-Cookie`

Vì HTTP là giao thức không trạng thái, **Cookie** là cơ chế chuẩn giúp trình duyệt lưu trữ các mẩu dữ liệu nhỏ theo từng tên miền và tự động gửi kèm lên Server ở các lần tương tác sau.

### Luồng hoạt động 2 chiều

1. **Server → Client (Response):** Server gửi header `Set-Cookie` để yêu cầu trình duyệt lưu trữ. Một Response có thể chứa nhiều dòng `Set-Cookie` riêng biệt.
2. **Client → Server (Các Request sau):** Trình duyệt tự động kiểm tra điều kiện tên miền, đường dẫn, HTTPS và gắn toàn bộ cookie hợp lệ vào một header duy nhất tên là `Cookie: sid=opaque_9x8a7b6c; theme=dark`.

### Giải phẫu các thuộc tính bảo mật của `Set-Cookie`

```http
Set-Cookie: __Host-sid=opaque_9x8a7b6c; HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=86400

```

* **`HttpOnly`:** Cấm tuyệt đối JavaScript phía trình duyệt (`document.cookie`) đọc hoặc sửa cookie này. Đây là hàng rào bắt buộc cho Session Cookie để chống đánh cắp phiên khi trang web dính lỗi **XSS**.
* **`Secure`:** Ép trình duyệt chỉ được gửi cookie qua kết nối mã hóa **HTTPS**, không bao giờ gửi qua HTTP thuần.
* **`SameSite`:** Kiểm soát việc gửi cookie khi yêu cầu xuất phát từ một trang web khác (chống tấn công **CSRF**):
* `Strict`: Chỉ gửi cookie khi thao tác diễn ra hoàn toàn trong cùng một site. Rất an toàn nhưng nếu người dùng bấm link từ email vào trang web, họ sẽ bị mất phiên tạm thời ở lần mở đầu tiên.
* `Lax` *(khuyến nghị mặc định cho Web)*: Vẫn gửi cookie khi người dùng bấm link điều hướng bình thường (`GET` top-level navigation), nhưng chặn gửi cookie ở các lệnh `POST`/AJAX ngầm từ trang lạ.
* `None`: Luôn gửi kể cả cross-site (dùng cho nhúng iframe hoặc SSO đa tên miền). Trình duyệt bắt buộc `SameSite=None` phải đi kèm cờ `Secure`.


* **`Domain` và `Path`:** Giới hạn phạm vi gửi cookie. Nếu bỏ trống `Domain`, cookie chỉ gửi cho đúng host hiện tại (không lan sang subdomain) — đây là thiết lập an toàn hơn. Tiền tố `__Host-` ở tên cookie ép trình duyệt xác minh cookie đó bắt buộc có `Secure`, `Path=/` và không có thuộc tính `Domain`.
* **`Max-Age` / `Expires`:** Quy định thời hạn sống của cookie (tính bằng giây với `Max-Age`). Nếu bỏ trống cả hai, nó trở thành **Session Cookie** và sẽ bị xóa khi đóng hẳn trình duyệt. Để xóa một cookie từ phía Server, bạn gửi lại `Set-Cookie` cùng tên với `Max-Age=0`.

---

## 5. Ý nghĩa chuẩn xác của các HTTP Status Codes

Mã trạng thái HTTP gồm 3 chữ số, trong đó chữ số đầu tiên định nghĩa nhóm ngữ nghĩa (`2xx` Thành công, `3xx` Điều hướng, `4xx` Lỗi từ phía Client, `5xx` Lỗi từ phía Server). Trả đúng mã trạng thái giúp API Gateway, Load Balancer, CDN và Client SDK hành xử chính xác mà không cần đọc nội dung JSON bên trong.

| Mã | Tên chuẩn | Ý nghĩa chính xác phía Backend | Ví dụ thực tế | Nên Retry? |
| --- | --- | --- | --- | --- |
| **`200`** | OK | Yêu cầu được xử lý thành công và trả về kết quả trong Body. | Lấy danh sách sản phẩm (`GET`), cập nhật hồ sơ thành công (`PUT`/`PATCH`). | Không |
| **`302`** | Found | Tài nguyên tạm thời chuyển sang địa chỉ khác ghi ở header `Location`. | Chuyển hướng trình duyệt sang trang đăng nhập OAuth2/SSO hoặc cổng thanh toán. | Tự động theo `Location` |
| **`400`** | Bad Request | Yêu cầu sai cú pháp, thiếu trường bắt buộc, hoặc sai kiểu dữ liệu đầu vào. | Gửi JSON vỡ cú pháp, truyền `quantity: -5`, định dạng ngày tháng sai chuẩn ISO-8601. | Không (phải sửa request) |
| **`401`** | Unauthorized | **Chưa xác thực danh tính** (thiếu token, token sai chữ ký hoặc đã hết hạn). | Gọi API bảo mật không có header `Authorization`, hoặc JWT Access Token đã quá 15 phút. | Có, **sau khi** Refresh Token / đăng nhập lại |
| **`403`** | Forbidden | **Đã xác thực danh tính nhưng không có quyền** thực hiện hành động trên tài nguyên này. | User thường gọi vào endpoint `/admin/users`, hoặc user A cố xóa đơn hàng của user B. | Không |
| **`404`** | Not Found | Không tìm thấy đường dẫn API hoặc tài nguyên khớp với ID yêu cầu. | Gọi `GET /orders/99999` không tồn tại trong DB, hoặc gõ sai tên endpoint. | Không |
| **`409`** | Conflict | Yêu cầu hợp lệ về cú pháp nhưng **xung đột với trạng thái hiện tại** của tài nguyên. | Đăng ký trùng email đã tồn tại, hủy một đơn hàng đã giao thành công, hoặc dùng lại `Idempotency-Key` cũ với payload khác. | Không (trừ khi xử lý lại trạng thái) |
| **`412`** | Precondition Failed | Điều kiện tiên quyết mà Client gắn trong header (`If-Match`, `If-Unmodified-Since`) không còn đúng trên Server. | Hai nhân viên cùng mở sửa 1 đơn hàng; người thứ hai gửi `If-Match: "v1"` nhưng DB đã lên `"v2"`. | Có, **sau khi** tải lại dữ liệu mới nhất |
| **`429`** | Too Many Requests | Client gửi vượt quá giới hạn tần suất (Rate Limit) cho phép trong khung thời gian. | Một IP/User bắn 500 request/phút vào API giới hạn 100 request/phút. | **Có**, sau thời gian chờ ở `Retry-After` |
| **`503`** | Service Unavailable | Server tạm thời không thể phục vụ do quá tải, đang bảo trì, hoặc đứt kết nối xuống DB/Upstream. | Pool kết nối Database bị đầy, Circuit Breaker đang mở, hoặc cụm service đang khởi động lại. | **Có**, kèm Exponential Backoff + Jitter |

### 4 cặp mã trạng thái cần phân biệt rạch ròi khi code Backend

1. **`401 Unauthorized` vs. `403 Forbidden`:**
Dù tên lịch sử của `401` là "Unauthorized", chuẩn HTTP quy định `401` thực chất mang nghĩa **Unauthenticated** (Server chưa biết bạn là ai — thường đi kèm header `WWW-Authenticate`). `403` mới mang nghĩa **Unauthorized / Forbidden** (Server biết rõ bạn là ai nhưng từ chối quyền truy cập). Ở tầng Client, gặp `401` thì Interceptor sẽ tự động chạy luồng Refresh Token; gặp `403` thì hiển thị thông báo "Bạn không có quyền" chứ tuyệt đối không refresh token vô ích.
* *Mẹo bảo mật:* Với tài nguyên riêng tư (ví dụ hóa đơn mật), nhiều hệ thống cố tình trả về `404` thay vì `403` khi user khác truy cập, để tránh làm lộ thông tin rằng ID hóa đơn đó thực sự có tồn tại trong hệ thống.


2. **`409 Conflict` vs. `412 Precondition Failed`:**
* Dùng **`409`** khi xung đột xuất phát từ **quy tắc nghiệp vụ hoặc ràng buộc dữ liệu nội tại** (Unique constraint trong DB, chuyển trạng thái sai máy trạng thái như từ `DELIVERED` về `PENDING`).
* Dùng **`412`** khi Client chủ động áp dụng Optimistic Locking bằng cách gửi kèm header `If-Match` chứa mã ETag cũ, và phiên bản trên server đã thay đổi trước đó.


3. **`302 Found` và lưu ý đổi phương thức:**
Khi trình duyệt nhận `302` sau một lệnh `POST`, theo thói quen lịch sử trình duyệt thường tự đổi sang `GET` khi đi tới URL ở header `Location` (rất hữu ích cho mẫu *Post/Redirect/Get* sau khi submit form). Nếu bạn cần giữ nguyên phương thức `POST` và nguyên vẹn Body khi chuyển hướng tạm thời giữa các API, hãy dùng mã **`307 Temporary Redirect`**.
4. **`429 Too Many Requests` vs. `503 Service Unavailable`:**
Cả hai đều yêu cầu Client chậm lại và nên trả kèm header **`Retry-After`** (ví dụ `Retry-After: 30` nghĩa là chờ 30 giây). Điểm khác biệt nằm ở **bên chịu trách nhiệm và cách giám sát (Alerting)**: `429` là lỗi phía Client vượt hạn mức nên không được tính vào chỉ số sập hệ thống (SLA/Error Rate của Server), còn `503` là sự cố hạ tầng phía Server cần kích hoạt cảnh báo cho đội ngũ vận hành xử lý ngay.
