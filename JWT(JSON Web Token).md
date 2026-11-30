**JWT (JSON Web Token — chuẩn RFC 7519)** là một định dạng chuỗi gọn nhẹ, tự chứa (self-contained), dùng để truyền tải thông tin xác thực giữa các bên dưới dạng đối tượng JSON có kèm **chữ ký mật mã**. Trong kiến trúc Backend hiện đại, JWT là nền tảng cốt lõi của **Stateless Authentication** (xác thực không lưu trạng thái phiên trên server): thay vì mỗi request đều phải truy vấn Database hoặc Redis để kiểm tra phiên đăng nhập, API Gateway hay Microservice chỉ cần xác minh chữ ký của JWT ngay trong bộ nhớ RAM.

Điểm quan trọng nhất cần nắm ngay từ đầu: **JWT chuẩn (JWS) được ký để chống sửa đổi (Signed), KHÔNG phải để giấu bí mật (Encrypted)**. Bất kỳ ai cầm chuỗi JWT đều có thể giải mã ngược để đọc toàn bộ dữ liệu bên trong trong chưa đầy một giây, nhưng họ không thể tự ý sửa một ký tự nào mà không làm hỏng chữ ký.

---

## 1. Cấu trúc 3 phần của một JWT

Một chuỗi JWT hợp lệ luôn gồm 3 đoạn văn bản mã hóa theo chuẩn Base64URL, ngăn cách nhau bởi hai dấu chấm theo mẫu `Header.Payload.Signature`:

```text
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJ1c2VyMTAwMDEiLCJpYXQiOjE1NjkzMDIxMTYsInJvbGUiOiJhZG1pbiJ9.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c

```

Sơ đồ dưới đây minh họa cách dữ liệu JSON ở từng phần được kết hợp để tạo thành chữ ký số của một JWT hoàn chỉnh:

---

---

### ① Header (Tiêu đề)

Chứa siêu dữ liệu mô tả loại token và thuật toán dùng để ký:

* **`typ`:** Loại token, mặc định là `"JWT"`.
* **`alg`:** Thuật toán ký số đang sử dụng (ví dụ `"HS256"`, `"RS256"`, hoặc `"ES256"`).
* **`kid` (Key ID — tùy chọn nhưng bắt buộc ở Production):** Mã định danh của khóa dùng để ký, giúp Server biết chính xác cần lấy khóa công khai nào để kiểm tra khi hệ thống đang xoay vòng khóa (Key Rotation).

### ② Payload (Dữ liệu / Claims)

Chứa các khẳng định (**Claims**) về thực thể người dùng và ngữ cảnh phiên. Claims được chia thành 3 nhóm:

* **Registered Claims (Chuẩn RFC 7519 khuyên dùng):**
* `iss` (Issuer): Dịch vụ đã phát hành token (ví dụ `[https://auth.acme.vn](https://auth.acme.vn)`).
* `sub` (Subject): Định danh duy nhất của người dùng (như `"user10001"` trong sơ đồ trên).
* `aud` (Audience): Hệ thống hoặc API đích được phép chấp nhận token này (ví dụ `"order-api"`).
* `exp` (Expiration Time): Thời điểm hết hạn tính theo Unix Timestamp — claim quan trọng nhất để giới hạn rủi ro.
* `iat` (Issued At): Thời điểm phát hành token.
* `jti` (JWT ID): Mã UUID duy nhất cho từng token, dùng để chống tấn công phát lại hoặc đưa vào danh sách thu hồi (Denylist).


* **Public & Private Claims:** Các trường nghiệp vụ tự định nghĩa phục vụ ứng dụng như `role`, `tenant_id`, hoặc `scope`.

> **Quy tắc vàng cho Payload:** Tuyệt đối không đưa mật khẩu, số thẻ thanh toán, hay thông tin cá nhân nhạy cảm (PII) vào Payload. Nếu một nghiệp vụ đặc thù thực sự cần giấu nội dung token trên đường truyền, bạn phải dùng chuẩn **JWE (JSON Web Encryption)** thay vì JWT ký thông thường.

### ③ Signature (Chữ ký số)

Như công thức ở khối cuối của sơ đồ trên, chữ ký được tính bằng cách đưa chuỗi `Base64URL(Header) + "." + Base64URL(Payload)` cùng khóa bí mật qua hàm băm mật mã (ví dụ `HMAC-SHA256` cho `HS256` hoặc `RSA-SHA256` cho `RS256`).

Chữ ký bảo vệ **Tính toàn vẹn (Integrity)** của toàn bộ token: nếu kẻ tấn công giải mã Payload, sửa `"role": "customer"` thành `"role": "admin"`, rồi mã hóa lại bằng Base64URL, chữ ký mà Server tự tính lại từ Payload mới sẽ **không khớp** với phần Signature gốc. Request bị từ chối ngay lập tức với mã `401 Unauthorized`.

---

## 2. Cơ chế xác thực: Stateless JWT vs. Stateful Session

Quy trình xác thực với JWT diễn ra theo 4 bước khép kín:

1. **Đăng nhập:** Client gửi thông tin xác thực (email/mật khẩu hoặc mã OAuth2) lên `Auth Service`.
2. **Phát hành (Issuance):** `Auth Service` xác minh tài khoản trong Database, đóng gói thông tin cốt lõi vào Payload, ký bằng khóa bí mật và trả JWT về cho Client.
3. **Đính kèm mỗi Request:** Ở các lần gọi API tiếp theo, Client gửi kèm JWT trong header `Authorization: Bearer {token}` (với Mobile App) hoặc qua `HttpOnly` Cookie (qua tầng Web BFF).
4. **Xác minh không trạng thái (Stateless Verification):** API Gateway hoặc Microservice tách 3 phần của JWT, tự tính lại chữ ký bằng khóa đã lưu sẵn trong RAM và kiểm tra `exp`, `iss`, `aud`. Nếu hợp lệ, hệ thống tin tưởng danh tính `sub` và `role` bên trong mà **không cần gọi sang Database hay `Auth Service**`.

| Tiêu chí | Stateful Session (Session ID + Redis/DB) | Stateless JWT |
| --- | --- | --- |
| **Nơi lưu trạng thái phiên** | Trên Server (Redis / Database tập trung) | Tự chứa ngay trong Token ở phía Client |
| **Truy vấn I/O khi xác thực** | Bắt buộc tra Redis/DB ở mọi request | 0 truy vấn mạng/DB (chỉ tính toán CPU dưới 1ms) |
| **Mở rộng trong Microservices** | Mọi service phải kết nối chung kho Session | Mỗi service tự verify độc lập bằng Public Key |
| **Thu hồi phiên tức thì** | Rất dễ (chỉ cần xóa key trong Redis) | **Khó** (token vẫn hợp lệ cho đến khi hết `exp`) |
| **Kích thước mỗi Request** | Rất nhỏ (chỉ một chuỗi Session ID ~32 bytes) | Lớn hơn (thường 400 bytes đến 2 KB) |

---

## 3. Thuật toán ký: Đối xứng (HS256) vs. Bất đối xứng (RS256 / ES256)

Chọn thuật toán ký là quyết định kiến trúc trực tiếp ảnh hưởng đến độ an toàn của hệ thống Microservices:

### HS256 (HMAC-SHA256 — Khóa đối xứng)

Dùng **duy nhất 1 chuỗi `Secret Key**` cho cả hai thao tác: **Ký (Sign)** và **Kiểm tra (Verify)**.

* **Ưu điểm:** Tốc độ tính toán cực nhanh, cấu hình đơn giản. Phù hợp với hệ thống **Monolithic** nơi chỉ có một ứng dụng duy nhất vừa phát hành vừa kiểm tra token.
* **Rủi ro trong Microservices:** Nếu có 15 Microservices cùng cần xác thực JWT, bạn phải chia sẻ cùng 1 `Secret Key` cho cả 15 services. Chỉ cần một service phụ (như `Review Service`) bị rò rỉ biến môi trường, kẻ tấn công lấy được `Secret Key` và có thể **tự ký ra token Admin hợp lệ** cho toàn bộ hệ thống.

### RS256 (RSA) & ES256 (ECDSA) — Khóa bất đối xứng

Dùng cặp khóa tách biệt: **Private Key** (giữ tuyệt mật duy nhất tại `Auth Service` để ký) và **Public Key** (phát công khai cho mọi service chỉ để kiểm tra).

* **Cơ chế phân phối khóa qua JWKS:** `Auth Service` mở một endpoint công khai chuẩn hóa tại `/.well-known/jwks.json`. API Gateway và các Microservices tải danh sách Public Key này về lưu tạm trong RAM. Khi nhận một JWT, Gateway đọc `kid` trong Header để chọn đúng Public Key tương ứng và xác minh.
* **Lợi ích cốt lõi:** Kể cả khi một Microservice nội bộ bị xâm nhập, kẻ tấn công chỉ thấy Public Key — hoàn toàn không thể giả mạo hay tự ký JWT mới. Ngoài ra, nhờ `kid`, bạn có thể tạo cặp khóa mới và xoay vòng khóa định kỳ mà không làm văng phiên đăng nhập của người dùng đang hoạt động.
* **Chọn `ES256` hay `RS256`?** `ES256` (thuật toán đường cong Elliptic) tạo ra chuỗi chữ ký ngắn hơn đáng kể và có tốc độ ký/xác minh nhanh hơn `RS256` ở cùng mức độ bảo mật, nên ngày càng được ưu tiên trong các hệ thống mới.

---

## 4. Điểm yếu cố hữu và 5 lỗi bảo mật cần phòng tránh ở Production

1. **Không thể thu hồi tức thì (Token Revocation):**
Vì JWT là stateless, nếu người dùng bấm *"Đăng xuất"*, đổi mật khẩu, hoặc bị khóa tài khoản, JWT đã phát hành vẫn tiếp tục vượt qua bước kiểm tra chữ ký cho đến khi chạm mốc `exp`.
* *Giải pháp chuẩn:* Giữ thời hạn `Access Token` thật ngắn (**5 đến 15 phút**) kết hợp với `Refresh Token` lưu trạng thái trên server. Với các hệ thống tài chính cần chặn ngay lập tức, bổ sung thêm một **Denylist trên Redis** lưu mã `jti` (với TTL đúng bằng thời gian sống còn lại của token) hoặc kiểm tra trường `token_version` ở các API nhạy cảm.


2. **Lỗ hổng `alg: none` và Algorithm Confusion:**
Một số thư viện cũ tin mù quáng trường `alg` trong Header do Client gửi lên. Kẻ tấn công có thể đổi `"alg": "none"` và xóa chữ ký, hoặc đổi `"alg": "HS256"` rồi lấy chính **Public Key** (vốn công khai) của server làm khóa bí mật HMAC để tự ký token!
* *Cách chặn:* Khi gọi hàm `verify()` ở Backend, **luôn truyền cứng danh sách thuật toán cho phép** (ví dụ `algorithms: ['RS256']`), tuyệt đối không dùng giá trị `alg` đọc từ token để quyết định cách xác minh.


3. **Quên kiểm tra `iss`, `aud` và độ lệch đồng hồ (Clock Skew):**
Chỉ xác minh chữ ký là chưa đủ. Backend bắt buộc phải kiểm tra `exp` (chưa hết hạn), `iss` (đúng Auth Server của mình), và `aud` (đúng dịch vụ đích — tránh việc JWT cấp cho app nội bộ đem sang gọi API thanh toán). Ngoài ra, giữa các máy chủ phân tán đồng hồ có thể lệch nhau vài giây, nên hãy cấu hình tham số dung sai thời gian (`clockTolerance` khoảng 5–30 giây) để tránh lỗi từ chối oan token vừa mới cấp.
4. **Nhồi nhét quá nhiều dữ liệu vào Payload (Token Bloat):**
JWT được gửi lặp đi lặp lại trong Header của **mọi HTTP Request**. Nếu bạn nhét cả danh sách 200 quyền chi tiết vào Payload, mỗi request sẽ gánh thêm nhiều KB dữ liệu thừa và dễ chạm giới hạn kích thước HTTP Header của NGINX/Load Balancer (thường mặc định 8 KB, gây lỗi `431 Request Header Fields Too Large`). Chỉ đưa thông tin định danh và nhóm quyền cốt lõi vào JWT.
5. **Lưu trữ sai chỗ phía Client:**
Trên trình duyệt Web, lưu JWT trong `localStorage` dễ bị mã độc **XSS** đánh cắp toàn bộ phiên; hãy cất JWT ở tầng **Web BFF** và giao tiếp với trình duyệt qua `HttpOnly`, `Secure`, `SameSite` Cookie. Trên ứng dụng Mobile, bắt buộc lưu trong kho mã hóa phần cứng (**iOS Keychain / Android Keystore**).

---

## 5. Mô phỏng tương tác: Vòng đời ký, xác thực & kiểm thử giả mạo JWT

Bạn có thể chuyển đổi giữa thuật toán đối xứng **HS256** và bất đối xứng **RS256 (kèm JWKS)**, đi qua từng bước từ lúc tạo token đến khi xác thực tại API Gateway, và bật công tắc **Mô phỏng sửa đổi Payload** để quan sát trực quan cách chữ ký số phát hiện gian lận:
