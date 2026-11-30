**OAuth 2.0** là giao thức **Ủy quyền (Authorization)** — cho phép một ứng dụng truy cập tài nguyên của người dùng trên hệ thống khác mà không cần biết mật khẩu — còn **OpenID Connect (OIDC)** là lớp **Xác thực (Authentication)** mỏng xây dựng trực tiếp lên trên OAuth 2.0 để xác minh danh tính người dùng đang đăng nhập.

Một ví dụ đời thực giúp phân biệt ngay hai khái niệm này:

* **OAuth 2.0 giống thẻ từ phòng khách sạn:** Thẻ từ cho phép bạn mở cửa phòng 502 và phòng gym (quyền hạn / **Scope**), nhưng quẹt thẻ vào cửa không chứng minh bạn là ai — ai nhặt được thẻ đều mở được cửa.
* **OpenID Connect giống Căn cước công dân / Hộ chiếu:** Nó ghi rõ họ tên, ảnh, mã định danh duy nhất và có dấu mộc chống giả của cơ quan phát hành để khẳng định chính xác danh tính của bạn.

---

## 1. Tại sao OAuth 2.0 không phải là Authentication và OIDC giải quyết gì?

Khi OAuth 2.0 ra đời (RFC 6749), mục tiêu duy nhất của nó là **ủy quyền truy cập API** (ví dụ: cho phép ứng dụng lịch của bên thứ ba đọc danh bạ Google của bạn). Tuy nhiên, nhiều lập trình viên cố dùng OAuth 2.0 để làm tính năng *"Đăng nhập bằng Google/GitHub"* bằng cách lấy `Access Token` rồi gọi một API hồ sơ riêng của từng nhà cung cấp. Cách làm chắp vá này gây ra 3 lỗ hổng lớn:

1. **Không chuẩn hóa:** Mỗi nhà cung cấp có một endpoint và cấu trúc JSON trả về thông tin người dùng hoàn toàn khác nhau.
2. **Lạm dụng Access Token:** `Access Token` được thiết kế cho máy chủ tài nguyên (**Resource Server**), không chứa thông tin về *thời điểm* hay *phương thức* người dùng vừa đăng nhập.
3. **Lỗ hổng Confused Deputy:** Nếu ứng dụng không kiểm tra `aud` (đối tượng đích), kẻ tấn công có thể lấy `Access Token` mà người dùng cấp cho một ứng dụng độc hại rồi đem đi đăng nhập trái phép vào ứng dụng của bạn.

**OpenID Connect (OIDC)** ra đời để chuẩn hóa hoàn toàn tầng đăng nhập bằng cách bổ sung 3 thành phần vào OAuth 2.0:

* **`scope=openid`:** Tín hiệu báo cho máy chủ biết ứng dụng muốn xác thực danh tính (có thể kèm thêm `profile`, `email`).
* **`ID Token` (luôn là JWT):** Một JSON Web Token có chữ ký số chứa thông tin định danh (`sub`, `iss`, `aud`, `exp`, `auth_time`, `nonce`) dành riêng cho Client kiểm tra.
* **Các Endpoint chuẩn hóa:** `/userinfo` để lấy thêm thông tin hồ sơ chi tiết và `/.well-known/openid-configuration` (Discovery Document) giúp Client tự động cấu hình đường dẫn và khóa công khai JWKS.

| Tiêu chí | OAuth 2.0 | OpenID Connect (OIDC) |
| --- | --- | --- |
| **Câu hỏi giải quyết** | *"Ứng dụng này được phép làm gì?"* (Authorization) | *"Người đang ngồi trước màn hình là ai?"* (Authentication) |
| **Token trung tâm** | `Access Token` (và `Refresh Token`) | `ID Token` (kèm `Access Token` của OAuth 2.0) |
| **Định dạng Token** | Tùy ý (JWT hoặc chuỗi Opaque ngẫu nhiên) | `ID Token` **bắt buộc là JWT** |
| **Đối tượng đọc Token** | **Resource Server** (API / Microservice) | **Client** (Web BFF / Mobile App) |
| **Scope nhận diện** | Tùy nghiệp vụ (VD: `orders:read`, `calendar.write`) | Bắt buộc có `openid` (tùy chọn `profile`, `email`) |

---

## 2. Bốn vai trò cốt lõi (Roles) trong hệ sinh thái

Mọi sơ đồ OAuth 2.0 / OIDC đều xoay quanh 4 thực thể sau (trong tài liệu OIDC, hai vai trò giữa được gọi bằng tên riêng):

1. **Resource Owner (End-User):** Người dùng cuối sở hữu tài khoản và dữ liệu, người trực tiếp bấm nút *"Cho phép"* (Consent).
2. **Client (OIDC gọi là Relying Party):** Ứng dụng của bạn đang cần đăng nhập người dùng hoặc gọi API thay mặt họ. OAuth chia Client thành 2 loại cực kỳ quan trọng:
* **Confidential Client:** Có backend chạy trên server bảo mật (như Web BFF, ứng dụng server-side), có khả năng giữ kín `client_secret`.
* **Public Client:** Mã nguồn chạy trực tiếp trên thiết bị người dùng (Mobile App iOS/Android, SPA React/Vue), **không thể giữ bí mật** vì bất kỳ ai cũng có thể dịch ngược app hoặc xem DevTools.


3. **Authorization Server (OIDC gọi là Identity Provider — IdP):** Máy chủ chịu trách nhiệm xác thực người dùng, hiển thị màn hình xin quyền và phát hành Token (ví dụ: Keycloak, Auth0, Google Identity, AWS Cognito, hoặc `Auth Service` nội bộ).
4. **Resource Server:** Các API hoặc Core Microservices chứa dữ liệu được bảo vệ (ví dụ: `Order Service`, Google Drive API). Resource Server không quan tâm người dùng đăng nhập bằng cách nào — nó chỉ kiểm tra `Access Token` hợp lệ và đủ `scope` hay không.

---

## 3. Luồng chuẩn công nghiệp: Authorization Code Flow + PKCE (với OIDC)

Nếu trước đây OAuth 2.0 có nhiều nhánh rẽ phức tạp, thì chuẩn hiện đại (**OAuth 2.1**) hợp nhất lại: **Authorization Code Flow kèm PKCE là luồng bắt buộc cho cả Mobile App, Web SPA lẫn Web BFF.**

### Nguyên lý bảo mật cốt lõi: Front-channel vs. Back-channel

Tại sao phải đi vòng qua một bước trung gian là `Authorization Code` thay vì trả thẳng `Access Token` về trình duyệt?

* **Front-channel (Kênh trước — qua trình duyệt / URL Redirect):** Kém an toàn vì URL có thể bị lưu lại trong lịch sử trình duyệt, log của Proxy, hoặc bị ứng dụng độc hại khác trên điện thoại chặn bắt (Custom URI Scheme Hijacking). Do đó, tuyệt đối **không gửi Token trực tiếp qua kênh này** — chỉ gửi một mã `Authorization Code` dùng đúng 1 lần và hết hạn sau 30–60 giây.
* **Back-channel (Kênh sau — gọi trực tiếp HTTPS từ Server tới Server hoặc qua mã PKCE):** An toàn, khép kín, dùng để đổi `Authorization Code` lấy bộ Token thật.

### Ba tham số chống tấn công bắt buộc

* **PKCE (Proof Key for Code Exchange):** Trước khi chuyển hướng người dùng đi đăng nhập, Client tự sinh một chuỗi bí mật ngẫu nhiên `code_verifier` giữ trong bộ nhớ, băm SHA-256 nó thành `code_challenge` rồi gửi `code_challenge` đi trước. Lúc đổi `Authorization Code` lấy Token, Client phải nộp `code_verifier` gốc. Nếu kẻ xấu chặn bắt được `Authorization Code` trên đường redirect, chúng cũng **vô dụng** vì không có `code_verifier` khớp với bản băm ban đầu.
* **`state`:** Chuỗi ngẫu nhiên Client tự sinh và kiểm tra lại khi IdP redirect về, giúp chống tấn công **CSRF** (ngăn kẻ gian ép trình duyệt nạn nhân hoàn tất đăng nhập vào tài khoản của kẻ gian).
* **`nonce` (riêng của OIDC):** Chuỗi ngẫu nhiên Client gửi lên lúc đầu và IdP sẽ nhúng nguyên xi vào trong Payload của `ID Token` trả về. Client đối chiếu `nonce` này để chống tấn công phát lại (**Replay Attack**).

### Diễn biến 7 bước hoàn chỉnh

1. **Khởi tạo:** Người dùng bấm *"Đăng nhập"*. Client tạo `code_verifier`, tính `code_challenge = BASE64URL(SHA256(code_verifier))`, sinh `state` và `nonce`.
2. **Chuyển hướng (Front-channel):** Client điều hướng trình duyệt tới `/authorize` của IdP kèm các tham số: `response_type=code`, `client_id`, `redirect_uri`, `scope=openid profile orders:read`, `state`, `nonce`, `code_challenge`, `code_challenge_method=S256`.
3. **Xác thực & Cấp quyền:** Người dùng nhập mật khẩu / Passkey / MFA trực tiếp trên trang của IdP (Client **không bao giờ chạm vào mật khẩu**) và bấm đồng ý cấp các `scope` yêu cầu.
4. **Trả mã tạm (Front-channel):** IdP chuyển hướng trình duyệt về `redirect_uri` kèm `?code=AUTH_CODE_XYZ&state=...`.
5. **Đổi Token (Back-channel):** Client kiểm tra khớp `state`, sau đó bắn lệnh `POST /token` trực tiếp tới IdP gửi kèm `code=AUTH_CODE_XYZ`, `code_verifier` (và `client_secret` nếu là Confidential Client).
6. **Xác minh & Phát hành:** IdP kiểm tra `SHA256(code_verifier) == code_challenge` và hủy ngay `AUTH_CODE_XYZ` (chỉ dùng 1 lần). IdP trả về JSON chứa **`id_token`**, **`access_token`** và **`refresh_token`**.
7. **Hoàn tất phiên & Gọi API:**
* Client xác minh chữ ký số của `id_token` qua JWKS, kiểm tra `iss`, `aud == client_id`, `exp`, và `nonce` → Thiết lập phiên đăng nhập (đọc danh tính người dùng từ `sub`).
* Khi cần lấy dữ liệu nghiệp vụ, Client gửi `Authorization: Bearer {access_token}` tới **Resource Server**.



---

## 4. Các luồng (Grant Types) khác trong hệ thống Backend

Ngoài Authorization Code + PKCE cho người dùng tương tác, hệ thống Microservices thực tế còn dùng 3 luồng chuyên biệt sau:

* **Client Credentials Flow (Machine-to-Machine — M2M):**
Dùng khi **không có người dùng cuối** — ví dụ một Cron Job chạy lúc 2 giờ sáng gọi sang `Billing Service`, hoặc `Order Service` đồng bộ dữ liệu sang hệ thống kế toán. Client gửi thẳng `client_id` và `client_secret` (hoặc chứng chỉ mTLS) tới `POST /token` với `grant_type=client_credentials` để nhận về `Access Token`. Luồng này **không có `ID Token**` và **không có `Refresh Token**`.
* **Refresh Token Flow:**
Dùng `grant_type=refresh_token` ở kênh Back-channel để xin cấp cặp `Access Token` mới khi token cũ hết hạn mà không làm phiền người dùng đăng nhập lại.
* **Device Authorization Flow (RFC 8628):**
Dùng cho thiết bị không có bàn phím hoặc trình duyệt đầy đủ (Smart TV, CLI tools trên terminal, thiết bị IoT). Thiết bị hiển thị một mã ngắn (VD: `WDJB-MJHT`) và mã QR; người dùng mở điện thoại đăng nhập xác nhận, trong khi thiết bị định kỳ gọi thăm dò (polling) IdP cho đến khi nhận được Token.

> **Hai luồng đã bị loại bỏ trong OAuth 2.1 — Tuyệt đối không dùng cho dự án mới:**
> 1. **Implicit Flow (`response_type=token`):** Trả thẳng `Access Token` trên thanh URL của trình duyệt, dễ bị rò rỉ qua lịch sử duyệt web và Referer Header.
> 2. **Resource Owner Password Credentials (ROPC — `grant_type=password`):** Client trực tiếp nhận username/password của người dùng rồi đẩy lên Auth Server — phá vỡ hoàn toàn triết lý tách biệt mật khẩu của OAuth và không hỗ trợ MFA hay Passkey.
> 
> 

---

## 5. ID Token vs. Access Token: Sai lầm phổ biến nhất khi code Backend

Rất nhiều hệ thống mới làm Backend mắc phải hai lỗi ngược chiều nhau sau đây:

* **Sai lầm 1 — Gửi `ID Token` lên Resource Server để gọi API:** `ID Token` có `aud` là `client_id` và **không chứa `scope` quyền hạn** cho API. Nếu bạn mang `ID Token` gửi vào `Authorization: Bearer` của `Order Service`, hệ thống sẽ mất hoàn toàn cơ chế phân quyền chi tiết theo từng phạm vi API.
* **Sai lầm 2 — Để Client tự giải mã `Access Token` để biết ai đang đăng nhập:** Chuẩn OAuth 2.0 quy định đối với Client, `Access Token` phải được coi là một **chuỗi hộp đen (opaque)**. IdP có quyền đổi định dạng `Access Token` từ JWT sang chuỗi ngẫu nhiên bất cứ lúc nào mà không cần báo trước — nếu Client dựa vào nội dung `Access Token` để hiển thị tên người dùng, giao diện sẽ lập tức bị lỗi.

| Thuộc tính | `ID Token` (Chuẩn OIDC) | `Access Token` (Chuẩn OAuth 2.0) |
| --- | --- | --- |
| **Mục đích sử dụng** | Chứng minh người dùng đã đăng nhập với Client | Xin phép gọi API tại Resource Server |
| **Ai phải kiểm tra chữ ký?** | **Client** (Web BFF / Mobile App) | **API Gateway / Resource Server** |
| **Giá trị trường `aud**` | `client_id` của ứng dụng | Định danh của API / Resource Server đích |
| **Có chứa `scope` API không?** | Không | Có (ví dụ `orders:read payments:write`) |

---

## 6. Sơ đồ tương tác: Mô phỏng luồng OAuth 2.0 & OpenID Connect

Bạn có thể chọn chế độ **OAuth 2.0 + OIDC (Authorization Code + PKCE)** để đi từng bước qua kênh Front-channel, kênh Back-channel và xem cách PKCE chống đánh cắp mã tạm; hoặc chuyển sang **Client Credentials Flow (M2M)** để xem cách hai dịch vụ Backend tự xác thực không cần người dùng:
