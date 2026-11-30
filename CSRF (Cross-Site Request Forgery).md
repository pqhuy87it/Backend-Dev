**CSRF (Cross-Site Request Forgery — Giả mạo yêu cầu liên trang)** là lỗ hổng bảo mật trong đó kẻ tấn công lừa trình duyệt của người dùng đang đăng nhập tự động gửi một yêu cầu làm thay đổi trạng thái (chuyển tiền, đổi email, xóa dữ liệu) đến máy chủ mục tiêu mà người dùng hoàn toàn không hay biết.

Gốc rễ của CSRF không nằm ở việc kẻ tấn công đánh cắp được mật khẩu hay Cookie, mà nằm ở cơ chế Ambient Authority của trình duyệt: chỉ cần trình duyệt gửi request đến `app.acme.vn`, nó sẽ **tự động kẹp theo Cookie phiên đăng nhập**, bất kể yêu cầu đó xuất phát từ trang `app.acme.vn` hay từ một trang độc hại `evil.example`.

---

## 1. Luồng tấn công CSRF diễn ra như thế nào?

Sơ đồ dưới đây minh họa kịch bản tấn công CSRF kinh điển với 4 bước xoay quanh 3 thực thể: **Perpetrator** (kẻ tấn công), **Website Visitor** (người dùng đang đăng nhập) và **Website** (máy chủ đích):

---

---

1. **Giả mạo yêu cầu (Bước 1):** Kẻ tấn công nghiên cứu cấu trúc API của `Website` (ví dụ lệnh chuyển tiền `POST /api/transfer` nhận hai trường `to_account` và `amount`) rồi tạo sẵn một yêu cầu độc hại.
2. **Phát tán bẫy (Bước 2):** Kẻ tấn công nhúng yêu cầu đó vào đường link lừa đảo, thẻ `img`, hoặc một biểu mẫu ẩn trên trang `evil.example` và gửi cho nạn nhân.
3. **Kích hoạt ngầm (Bước 3):** Nạn nhân (**Website Visitor**) bấm vào link khi vẫn còn phiên đăng nhập hợp lệ ở tab khác. Trình duyệt lập tức bắn yêu cầu tới `Website` kèm đầy đủ Cookie phiên hợp lệ.
4. **Thực thi trái phép (Bước 4):** `Website` kiểm tra Cookie thấy hoàn toàn hợp lệ, không phân biệt được đây là lệnh do nạn nhân chủ động bấm hay do `evil.example` ép gửi, nên thực hiện chuyển tiền ngay lập tức.

### Ví dụ đoạn mã khai thác trên `evil.example`

```html
<!-- Trang evil.example âm thầm tự submit ngay khi nạn nhân vừa mở trang -->
<form id="csrf-form" action="https://app.acme.vn/api/account/email" method="POST">
  <input type="hidden" name="new_email" value="attacker@evil.example" />
</form>
<script>
  document.getElementById('csrf-form').submit();
</script>

```

### Phân biệt nhanh CSRF và XSS (và khi nào hệ thống miễn nhiễm CSRF)

| Tiêu chí | CSRF | XSS (Cross-Site Scripting) |
| --- | --- | --- |
| **Niềm tin bị lợi dụng** | **Server tin tưởng trình duyệt** của nạn nhân | **Trình duyệt tin tưởng nội dung** từ Server |
| **Nơi mã độc chạy** | Trên trang web khác (`evil.example`) | Chạy trực tiếp bên trong tên miền nạn nhân (`app.acme.vn`) |
| **Kẻ tấn công đọc được Response?** | **Không** (bị chặn bởi Same-Origin Policy — "bắn mù") | **Có** (đọc toàn bộ DOM, gọi API, đọc `localStorage`) |
| **Mối quan hệ bảo vệ** | Chống CSRF không ngăn được XSS | Nếu web dính XSS, mọi cơ chế chống CSRF đều bị vô hiệu hóa |

> **Khi nào Backend KHÔNG bị tấn công CSRF?** Nếu API chỉ chấp nhận xác thực qua header `Authorization: Bearer {JWT}` do ứng dụng tự đọc từ bộ nhớ RAM hoặc Keychain/Keystore (như Mobile App native iOS/Android) và **hoàn toàn không dùng Cookie** hay HTTP Basic Auth để xác thực, hệ thống miễn nhiễm với CSRF — vì trình duyệt không bao giờ tự động đính kèm header `Authorization` khi gửi request từ trang web khác.

---

## 2. Chiến lược phòng thủ CSRF nhiều lớp (Defense in Depth)

Trong kiến trúc Backend hiện đại dùng Cookie-Based Auth (hoặc Web BFF + `HttpOnly` Cookie), bạn không nên phụ thuộc vào duy nhất một rào chắn mà cần xếp chồng các lớp phòng thủ sau:

### Lớp 1: Tuân thủ tuyệt đối HTTP Safe Methods

Các phương thức `GET`, `HEAD`, `OPTIONS` chỉ được phép **đọc dữ liệu**, tuyệt đối không làm thay đổi trạng thái hệ thống. Nếu bạn thiết kế đường dẫn kiểu `GET /api/orders/101/cancel`, kẻ tấn công chỉ cần chèn một thẻ `img` ẩn trỏ tới URL đó là đủ kích hoạt lệnh hủy đơn trên mọi trình duyệt.

### Lớp 2: Cấu hình Cookie `SameSite=Lax` (hoặc `Strict`)

Đặt cờ `SameSite=Lax` (hoặc `Strict` cho trang quản trị/ngân hàng) trên Session Cookie chặn trình duyệt tự động gửi cookie trong các lệnh `POST`, `PUT`, `DELETE`, AJAX và iframe xuất phát từ trang web khác.

**Tại sao chỉ dùng `SameSite` là CHƯA đủ?**

* **Same-Site không đồng nghĩa với Same-Origin:** Trình duyệt coi `blog.acme.vn` và `app.acme.vn` là **cùng một site** (`same-site`). Nếu một subdomain phụ như `blog.acme.vn` bị chèn mã độc XSS, nó vẫn có thể bắn request sang `app.acme.vn` và trình duyệt **vẫn gửi kèm Cookie kể cả khi đã đặt `SameSite=Strict**`.
* **Trường hợp bắt buộc dùng `SameSite=None`:** Khi Frontend (`[https://shop.vn](https://shop.vn)`) và API Backend (`[https://api-core.com](https://api-core.com)`) nằm ở hai tên miền gốc khác nhau, bạn buộc phải bật `SameSite=None; Secure` để trình duyệt gửi cookie — lúc này `SameSite` hoàn toàn mất tác dụng chống CSRF.

### Lớp 3: Kiểm tra Fetch Metadata (`Sec-Fetch-Site`) và Header `Origin` (Chuẩn hiện đại, Stateless)

Đây là lớp phòng thủ cực kỳ hiệu quả tại **API Gateway / BFF** vì không cần lưu trạng thái trên server và không cần sửa code Frontend.

Các trình duyệt hiện đại tự động đính kèm hai header mà JavaScript phía trang lạ **không thể tự sửa hoặc giả mạo** (Forbidden Headers):

* **`Sec-Fetch-Site`:** Cho biết quan hệ giữa nguồn gọi và đích đến với 4 giá trị: `same-origin`, `same-site`, `cross-site`, `none`.
* **`Origin`:** Ghi rõ `scheme://host:port` của trang phát sinh request (ví dụ `[https://app.acme.vn](https://app.acme.vn)`).

**Quy tắc chặn cho mọi lệnh ghi (`POST`, `PUT`, `PATCH`, `DELETE`):**

1. Nếu có header `Sec-Fetch-Site`: chỉ chấp nhận `same-origin` (hoặc `same-site` nếu chủ đích cho phép các subdomain tin cậy). Gặp `cross-site` → trả về **`403 Forbidden`** ngay lập tức.
2. Kiểm tra chéo thêm header `Origin` (hoặc `Referer` làm dự phòng cho trình duyệt quá cũ): phải khớp chính xác 100% với danh sách trắng (**Allowlist**) các Origin hợp lệ của hệ thống.

### Lớp 4: Anti-CSRF Token (Hai mẫu kinh điển)

Khi cần bảo vệ chiều sâu (chống tấn công cả khi dùng `SameSite=None` hoặc muốn chặn chéo giữa các subdomain), Backend dùng thêm một mã bí mật **Anti-CSRF Token** mà trang `evil.example` không thể đoán hoặc đọc được nhờ chính sách Same-Origin Policy.

#### A. Synchronizer Token Pattern (Stateful — Bảo mật cao nhất)

Phù hợp nhất khi Backend đã có sẵn **Redis Session Store**:

1. Khi tạo phiên đăng nhập (hoặc tải trang), Server sinh một chuỗi ngẫu nhiên mật mã 256-bit gọi là `csrf_token` và lưu gắn liền với `Session ID` trong Redis.
2. Server gửi `csrf_token` cho Frontend (nhúng trong trường ẩn của HTML form hoặc trả về qua endpoint `GET /api/auth/csrf`).
3. Mọi request thay đổi dữ liệu phải gửi kèm token đó trong một **Custom Header** (ví dụ `X-CSRF-Token`) hoặc trường body.
4. Server lấy `csrf_token` lưu trong Redis của phiên hiện tại và so sánh với giá trị nhận được bằng hàm **so sánh thời gian hằng số** (`timingSafeEqual`) để chống tấn công đo thời gian (Timing Attack). Nếu lệch hoặc thiếu → trả `403 Forbidden`.

#### B. Signed Double Submit Cookie Pattern (Stateless)

Dùng khi bạn không muốn tra Redis để xác minh CSRF token ở mỗi request:

1. Server cấp song song hai cookie:
* Session Cookie: `__Host-sid=...; HttpOnly; Secure; SameSite=Lax; Path=/` (JS không đọc được).
* CSRF Cookie: `__Host-csrf={random}.{hmac_signature}; Secure; SameSite=Lax; Path=/` (**KHÔNG đặt `HttpOnly**` để JavaScript trên đúng tên miền đọc được).


2. Khi gửi `POST`/`PUT`/`DELETE`, JavaScript của Frontend đọc giá trị từ `__Host-csrf` và sao chép vào header `X-CSRF-Token`.
3. Server kiểm tra đồng thời 2 điều kiện: `Header X-CSRF-Token === Cookie __Host-csrf` **VÀ** chữ ký `hmac_signature` khớp với công thức `HMAC_SHA256(secret, session_id + ":" + random)`.

> **Tại sao bắt buộc phải KÝ (Signed) gắn với `Session ID`?** Ở dạng Double Submit ngây thơ (không ký), nếu kẻ tấn công chiếm được một subdomain (`promo.acme.vn`), chúng có thể dùng kỹ thuật **Cookie Tossing** để nhét một cookie `csrf=abc123` giả vào trình duyệt nạn nhân rồi tự gửi kèm header/body `abc123` khớp y hệt. Việc dùng tiền tố `__Host-` kết hợp ký HMAC buộc chặt với `Session ID` chặn đứng hoàn toàn kỹ thuật này.

### Lớp 5: Ép dùng `Content-Type: application/json` + Custom Header + CORS chặt

Form HTML truyền thống chỉ gửi được 3 định dạng (`application/x-www-form-urlencoded`, `multipart/form-data`, `text/plain`) và không thể tự gắn Custom Header. Khi một trang lạ dùng `fetch()` gửi `Content-Type: application/json` hoặc header tùy biến (`X-CSRF-Token`, `X-Requested-With`), trình duyệt bắt buộc bắn một yêu cầu thăm dò **CORS Preflight (`OPTIONS`)** trước. Chỉ cần cấu hình CORS chặt (không đặt `Access-Control-Allow-Origin: *` và không phản chiếu bừa `Origin` khi bật `Access-Control-Allow-Credentials: true`), trình duyệt sẽ tự hủy request chính.

* **Cạm bẫy chết người cần tránh:** Backend bắt buộc phải **kiểm tra nghiêm ngặt header `Content-Type**` bắt đầu bằng `application/json` và từ chối (`415 Unsupported Media Type`) mọi định dạng khác. Nếu server chỉ parse JSON từ body mà bỏ qua header `Content-Type`, kẻ tấn công có thể dùng form với `enctype="text/plain"` để lách qua CORS Preflight và vẫn gửi được chuỗi JSON hợp lệ lên server.

---

## 3. Bảng so sánh các cơ chế chống CSRF

| Cơ chế phòng thủ | Cần lưu State ở Server? | Chống tấn công từ Subdomain? | Hỗ trợ `SameSite=None`? | Khuyến nghị áp dụng |
| --- | --- | --- | --- | --- |
| **`SameSite=Lax` / `Strict**` | Không | Không (`same-site`) | Không | Bật mặc định làm lớp nền cho mọi Cookie |
| **`Sec-Fetch-Site` + `Origin**` | Không | Có (nếu chặn `same-site`, chỉ cho `same-origin`) | Có (theo Allowlist) | Bắt buộc tại API Gateway / BFF cho mọi lệnh ghi |
| **Synchronizer Token** | Có (Redis/DB) | Có | Có | Chuẩn vàng cho Web BFF có Session Store và trang SSR |
| **Signed Double Submit Cookie** | Không | Có (nhờ HMAC + `__Host-`) | Có | Phù hợp cho hệ thống cần xác minh CSRF không trạng thái |
| **JSON + Custom Header + CORS** | Không | Có (với Origin chặt) | Có | Lớp bổ trợ cực tốt cho SPA gọi REST/GraphQL API |

---

## 4. Ví dụ Middleware chống CSRF chuẩn Production (TypeScript)

Đoạn middleware dưới đây kết hợp 3 lớp phòng thủ cùng lúc (**Safe Method bypass** + **Fetch Metadata / Origin verification** + **Synchronizer Token so sánh thời gian hằng số**):

```typescript
import crypto from 'crypto';
import type { Request, Response, NextFunction } from 'express';

const SAFE_METHODS = new Set(['GET', 'HEAD', 'OPTIONS']);
const ALLOWED_ORIGINS = new Set(['https://app.acme.vn']);

function constantTimeEqual(a: string, b: string): boolean {
  const bufA = Buffer.from(a, 'utf8');
  const bufB = Buffer.from(b, 'utf8');
  if (bufA.length !== bufB.length) return false;
  return crypto.timingSafeEqual(bufA, bufB);
}

export async function csrfProtectionMiddleware(
  req: Request,
  res: Response,
  next: NextFunction
) {
  // Lớp 1: Cho qua các phương thức an toàn (chỉ đọc)
  if (SAFE_METHODS.has(req.method)) {
    return next();
  }

  // Lớp 2: Kiểm tra Fetch Metadata (Sec-Fetch-Site) của trình duyệt hiện đại
  const secFetchSite = req.headers['sec-fetch-site'] as string | undefined;
  if (secFetchSite && secFetchSite !== 'same-origin' && secFetchSite !== 'none') {
    return res.status(403).json({ error: 'CSRF_BLOCKED_FETCH_METADATA' });
  }

  // Lớp 3: Xác minh Origin khớp tuyệt đối với Allowlist
  const origin = req.headers['origin'];
  if (origin && !ALLOWED_ORIGINS.has(origin)) {
    return res.status(403).json({ error: 'CSRF_BLOCKED_INVALID_ORIGIN' });
  }

  // Lớp 4: Chặn lách qua form enctype="text/plain" cho JSON API
  const contentType = req.headers['content-type'] ?? '';
  if (!contentType.startsWith('application/json')) {
    return res.status(415).json({ error: 'UNSUPPORTED_MEDIA_TYPE' });
  }

  // Lớp 5: Xác minh Synchronizer CSRF Token gắn với Session hiện tại
  const headerToken = req.headers['x-csrf-token'] as string | undefined;
  const sessionToken = req.session?.csrfToken;

  if (!headerToken || !sessionToken || !constantTimeEqual(headerToken, sessionToken)) {
    return res.status(403).json({ error: 'CSRF_INVALID_TOKEN' });
  }

  return next();
}

```

Với các dự án Backend hiện đại dùng Cookie-Based Auth, bộ cấu hình tối thiểu vừa gọn vừa vững chắc là đặt Session Cookie với `__Host-` + `HttpOnly; Secure; SameSite=Lax`, ép mọi API thay đổi trạng thái dùng `POST`/`PUT`/`PATCH`/`DELETE` với `application/json`, chặn `Sec-Fetch-Site: cross-site` kết hợp `Origin` Allowlist ngay tại API Gateway/BFF, và bổ sung **Synchronizer Token** (hoặc **Signed Double Submit**) cho các thao tác nhạy cảm như thanh toán, đổi mật khẩu hoặc khi hệ thống cần chạy đa tên miền.
