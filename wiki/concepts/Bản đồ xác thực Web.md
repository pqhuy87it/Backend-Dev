---
address: c-000001
type: concept
title: "Bản đồ xác thực Web: JWT, Session Cookie, OAuth/OIDC và CSRF"
created: 2026-12-02
updated: 2026-12-02
status: developing
tags:
  - concept
  - authentication
  - web-security
domain: "Xác thực và bảo mật web"
complexity: intermediate
aliases:
  - Bản đồ xác thực
  - Web authentication map
related:
  - "[[wiki/concepts/Chuỗi tin cậy danh tính và tenant|Chuỗi tin cậy danh tính và tenant]]"
  - "[[wiki/concepts/Idempotency xuyên tầng|Idempotency xuyên tầng]]"
  - "[[wiki/questions/Điểm cần kiểm chứng trong ghi chú|Điểm cần kiểm chứng trong ghi chú]]"
sources:
  - "[[Authentication OAuth - OpenID Connect]]"
  - "[[JWT(JSON Web Token)]]"
  - "[[Optional-Auth & Cookie Security]]"
  - "[[CSRF (Cross-Site Request Forgery)]]"
  - "[[HTTP, HTTP Methods, HTTP Status Codes]]"
claim_ids:
  - clm-auth-idtoken-not-bearer
  - clm-auth-access-token-opaque
  - clm-auth-localstorage-xss
  - clm-auth-bearer-csrf-immune
  - clm-auth-csrf-ambient-cookie
  - clm-auth-pkce
  - clm-auth-host-prefix
  - clm-auth-samesite-not-absolute
  - clm-auth-fetch-metadata
  - clm-auth-signed-double-submit
  - clm-auth-session-fixation
  - clm-auth-jwt-no-revocation
  - clm-auth-401-vs-403
  - clm-auth-alg-allowlist
  - clm-auth-verify-claims
  - clm-auth-aud-confused-deputy
---

# Bản đồ xác thực Web

Trang này nối bốn ghi chú về xác thực thành một bản đồ quyết định. Mỗi ý lấy từ ghi chú gốc đều có link nguồn. Các đoạn có nhãn **Tổng hợp** là kết luận rút ra khi đặt các ghi chú cạnh nhau: không ghi chú nào nói riêng, và chưa có nguồn đối chiếu độc lập.

## Ba loại danh tính hay bị nhầm

| Thứ | Ai kiểm tra | Phạm vi |
|---|---|---|
| ID Token | Client (ứng dụng đăng nhập) | `aud` là `client_id`, không mang scope cho API |
| Access Token | Resource Server | Scope cho API; với Client là chuỗi opaque |
| Session ID | BFF hoặc server giữ phiên | Cookie giữa trình duyệt và BFF |

- ID Token không được dùng làm Bearer token để gọi API, vì `aud` của nó là `client_id` và nó không chứa scope ([[Authentication OAuth - OpenID Connect]]).
- Client phải coi Access Token là chuỗi opaque, không tự giải mã để lấy danh tính ([[Authentication OAuth - OpenID Connect]]).
- Session ID và vòng đời của nó được mô tả trong [[Optional-Auth & Cookie Security]].

**Tổng hợp:** mỗi loại có người kiểm tra, `aud` và vòng đời riêng. Hai lỗi mà các ghi chú cảnh báo nhiều nhất (dùng nhầm ID Token và không kiểm tra `aud`) đều bắt nguồn từ việc gộp ba thứ này làm một.

## Nơi lưu token quyết định mô hình đe dọa

- Lưu JWT trong `localStorage` thì mã độc XSS có thể lấy cả phiên ([[JWT(JSON Web Token)]]).
- Bearer token trong header `Authorization` không bị CSRF, vì trình duyệt không tự gắn header này cho request đến từ trang khác ([[CSRF (Cross-Site Request Forgery)]]).
- Cookie thì ngược lại: trình duyệt tự gắn cookie bất kể request xuất phát từ trang nào. Đó là gốc rễ của CSRF ([[CSRF (Cross-Site Request Forgery)]]).

**Tổng hợp:** không có chỗ lưu nào miễn nhiễm cả XSS lẫn CSRF. Bearer token trong bộ nhớ hoặc Keychain cần chống XSS. Cookie `HttpOnly` không bị script đọc trộm nhưng phải chống CSRF. Vì mọi lớp chống CSRF đều vô hiệu khi đã có XSS, thứ tự ưu tiên là chống XSS trước.

## Mẫu khuyến nghị: BFF giữ token

Ghép khuyến nghị của bốn ghi chú lại thì ra một mẫu chung:

1. Đăng nhập bằng Authorization Code + PKCE. Code bị chặn bắt trên đường redirect là vô dụng vì kẻ tấn công không có `code_verifier` ([[Authentication OAuth - OpenID Connect]]).
2. BFF giữ token; trình duyệt chỉ nhận session cookie có tiền tố `__Host-`, buộc cookie có `Secure`, `Path=/` và không có `Domain` ([[Optional-Auth & Cookie Security]], [[HTTP, HTTP Methods, HTTP Status Codes]]).
3. `SameSite=Lax` là một lớp nhưng không tuyệt đối: same-site khác same-origin, nên `blog.acme.vn` và `app.acme.vn` được coi là cùng một site ([[Optional-Auth & Cookie Security]], [[CSRF (Cross-Site Request Forgery)]]).
4. Gateway hoặc BFF chặn request ghi có `Sec-Fetch-Site: cross-site` bằng `403` và đối chiếu `Origin` với allowlist ([[CSRF (Cross-Site Request Forgery)]]).
5. Nếu dùng Double Submit Cookie thì token phải được ký HMAC gắn với Session ID. Bản không ký bị vượt qua khi kẻ tấn công chiếm được một subdomain ([[CSRF (Cross-Site Request Forgery)]]).

**Tổng hợp:** subdomain là điểm yếu chung của cả ba ghi chú về cookie và CSRF. Cookie tossing, giới hạn của same-site và XSS trên subdomain chỉ cùng bị chặn khi kết hợp `__Host-` với token chống CSRF có ký.

## Thu hồi phiên: stateless và stateful

- JWT đã phát hành vẫn qua được bước kiểm tra chữ ký cho tới `exp`. Vì vậy Access Token cần sống ngắn, kèm Refresh Token hoặc denylist `jti` ([[JWT(JSON Web Token)]]).
- Session lưu trên server thì thu hồi được ngay. Khi đăng nhập hoặc nâng quyền, phải xóa Session ID cũ và cấp ID mới để chống Session Fixation ([[Optional-Auth & Cookie Security]]).
- `401` nghĩa là chưa xác thực (client có thể refresh token), còn `403` là đã xác thực nhưng thiếu quyền ([[HTTP, HTTP Methods, HTTP Status Codes]]).

**Tổng hợp:** khả năng thu hồi là tiêu chí thực tế để chọn stateless hay stateful. Với Optional-Auth, trạng thái "cookie hết hạn" nên trả `401` để client kích hoạt luồng refresh, thay vì âm thầm hạ người dùng về Guest.

## Kiểm tra tối thiểu khi nhận token

- Truyền cứng danh sách thuật toán cho phép, không tin trường `alg` trong token ([[JWT(JSON Web Token)]]).
- Xác minh chữ ký là chưa đủ; còn phải kiểm tra `exp`, `iss` và `aud` ([[JWT(JSON Web Token)]]).
- Không kiểm tra `aud` thì Access Token mà người dùng cấp cho một ứng dụng khác có thể bị dùng để đăng nhập vào ứng dụng của mình ([[Authentication OAuth - OpenID Connect]]).

## Chỗ các ghi chú còn lệch nhau

- Bảng so sánh trong ghi chú CSRF nói cơ chế `Sec-Fetch-Site` + `Origin` hỗ trợ `SameSite=None` theo allowlist, nhưng middleware mẫu chặn mọi request `cross-site`.
- Ghi chú Optional-Auth khuyên trả `401` cho REST API có refresh flow, nhưng code mẫu chạy nhánh hạ về Guest.

Chi tiết và đề xuất sửa: [[wiki/questions/Điểm cần kiểm chứng trong ghi chú|Điểm cần kiểm chứng trong ghi chú]].

## Liên quan

- [[wiki/concepts/Chuỗi tin cậy danh tính và tenant|Chuỗi tin cậy danh tính và tenant]]: token đi tiếp vào bên trong hệ thống như thế nào.
- [[index|Wiki index]]
