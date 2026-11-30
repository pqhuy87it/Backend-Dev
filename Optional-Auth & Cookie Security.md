**Cookie-Based Auth** là cơ chế xác thực có trạng thái (**Stateful**): khi đăng nhập thành công, Server tạo một phiên làm việc (**Session**) lưu trong Redis/Database và gửi mã định danh phiên (`Session ID`) về trình duyệt qua header `Set-Cookie`. Ở mọi request sau đó, trình duyệt tự động đính kèm cookie này mà Frontend không cần tự quản lý bằng JavaScript.

Khi đưa Cookie-Based Auth vào hệ thống thực tế có cả nội dung công khai lẫn nội dung cá nhân hóa, hai bài toán quan trọng nhất bạn phải giải quyết là **Mô hình Optional-Auth** và **Cookie Security**.

---

## 1. Mô hình Optional-Auth (Xác thực tùy chọn)

**Optional-Auth** là mẫu thiết kế cho phép một API endpoint phục vụ **đồng thời cả người dùng ẩn danh (Guest)** lẫn **người dùng đã đăng nhập (Authenticated User)** trên cùng một đường dẫn, sau đó tự động điều chỉnh dữ liệu trả về hoặc chính sách hệ thống tùy theo trạng thái phiên.

### Các tình huống sử dụng phổ biến trong Backend

* **Làm giàu dữ liệu cá nhân hóa (Data Enrichment):** Trên trang chi tiết sản phẩm (`GET /api/v1/products/101`) hoặc bảng tin (`GET /api/v1/feed`), Guest chỉ thấy thông tin chung và giá niêm yết; người dùng đã đăng nhập thấy thêm giá thành viên VIP, trạng thái `is_bookmarked: true`, `is_liked: true` và gợi ý dựa trên lịch sử mua hàng.
* **Chuyển đổi phiên mượt mà (Guest-to-User Merge):** Người dùng chưa đăng nhập vẫn thêm được hàng vào giỏ thông qua một `guest_id` lưu trong cookie; ngay khi đăng nhập, Backend hợp nhất giỏ hàng ẩn danh vào tài khoản thật.
* **Phân tầng Rate Limiting:** Áp dụng hạn mức thấp hơn cho Guest (ví dụ 30 request/phút theo IP) và hạn mức cao hơn cho người dùng đã xác thực (ví dụ 200 request/phút theo `user_id`).

### Điểm bẫy quan trọng nhất: Xử lý 3 trạng thái thay vì 2

Sai lầm phổ biến nhất khi viết middleware Optional-Auth là chỉ chia 2 nhánh: *có session hợp lệ thì gán user, còn lại bất kể lỗi gì đều cho thành Guest*. Cách viết này tạo ra trải nghiệm lỗi ngầm cực kỳ khó chịu. Thực tế, middleware phải phân biệt rõ **3 trạng thái**:

1. **Không gửi Cookie / Token:** Đây là Guest thực sự → Gán `req.user = null` và cho đi tiếp vào Controller.
2. **Có Cookie / Token hợp lệ:** Tra Redis thấy session còn sống → Gán `req.user = sessionUser` và cho đi tiếp.
3. **Có Cookie / Token nhưng đã hết hạn hoặc bị thu hồi:** Lúc này có 2 chiến lược tùy loại endpoint:
* **Strict Optional-Auth (Khuyên dùng cho REST API có Refresh Flow):** Trả về **`401 Unauthorized`**. Nếu bạn âm thầm hạ người dùng xuống làm Guest, người dùng đang đăng nhập sẽ đột ngột thấy nút "Đã thích" biến mất hoặc giá VIP biến mất mà Client không biết để gọi Refresh Token.
* **Graceful Fallback (Dùng cho trang SSR / Public SEO):** Chủ động gửi `Set-Cookie` với `Max-Age=0` để dọn sạch cookie hỏng trên trình duyệt, gán `req.user = null` và vẫn trả về nội dung công khai để trang không bị gãy.



### Ví dụ triển khai Middleware Optional-Auth (TypeScript)

```typescript
async function optionalAuthMiddleware(req: Request, res: Response, next: NextFunction) {
  const sessionId = req.cookies['__Host-sid'];

  // Trường hợp 1: Không có cookie -> Guest hợp lệ
  if (!sessionId) {
    req.user = null;
    return next();
  }

  // Trường hợp 2 & 3: Có cookie -> Tra cứu Session trong Redis
  const session = await redisSessionStore.get(sessionId);

  if (!session) {
    // Chiến lược Graceful Fallback: xóa cookie hỏng và hạ về Guest
    // (Nếu là API nội bộ cần kích hoạt Refresh Token, thay bằng: return res.status(401).json(...))
    res.clearCookie('__Host-sid', { path: '/', secure: true, httpOnly: true, sameSite: 'lax' });
    req.user = null;
    return next();
  }

  req.user = { id: session.userId, role: session.role };
  return next();
}

```

### Cảnh báo sống còn: CDN Caching & Lộ dữ liệu (Cache Poisoning)

Khi kết hợp **Optional-Auth** với **CDN (Cloudflare, CloudFront)** hoặc Reverse Proxy Cache (NGINX/Varnish), rủi ro nghiêm trọng nhất là **lộ dữ liệu cá nhân giữa các người dùng**. Nếu User A truy cập `GET /products/101`, Backend trả về JSON chứa `"is_vip": true` và `"user_cart_count": 5`, rồi CDN vô tình lưu bản đó làm cache chung cho mọi người, thì Guest hoặc User B truy cập sau đó sẽ thấy dữ liệu của User A.

**Cách phòng tránh chuẩn Production:**

* **Không cache công khai khi có trạng thái đăng nhập:** Nếu `req.user !== null`, bắt buộc trả header `Cache-Control: private, no-store` để cấm tuyệt đối CDN lưu trữ bản phản hồi này.
* **Tránh lạm dụng `Vary: Cookie`:** Dùng `Vary: Cookie` khiến CDN phải tạo một bản cache riêng cho từng chuỗi cookie khác nhau, làm tỷ lệ Cache Hit tụt xuống gần 0%.
* **Tách lớp dữ liệu (Khuyến nghị cho tải cao):** Tách endpoint thành 2 phần — `GET /products/101` (hoàn toàn public, không đọc cookie, cache tối đa trên CDN) và `GET /me/products/101/state` (yêu cầu đăng nhập, trả về `is_liked`, giá cá nhân hóa).

---

## 2. Cookie Security: Phòng thủ nhiều lớp cho Cookie-Based Auth

Vì trình duyệt **tự động gửi Cookie** theo mỗi request, Cookie vừa mang lại sự tiện lợi, vừa mở ra các bề mặt tấn công đặc thù như **XSS**, **CSRF**, **Session Hijacking**, **Session Fixation** và **Cookie Tossing**. Một cấu hình cookie đạt chuẩn Production cần kết hợp đầy đủ các lớp bảo vệ sau:

### ① Các thuộc tính bắt buộc của `Set-Cookie`

```http
Set-Cookie: __Host-sid=9f8e7d6c5b4a...; HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=86400

```

| Thuộc tính | Cơ chế hoạt động | Ngăn chặn tấn công nào? |
| --- | --- | --- |
| **`HttpOnly`** | Cấm tuyệt đối JavaScript (`document.cookie`) đọc hoặc ghi đè cookie. | **XSS Session Theft:** Kể cả khi web dính mã độc JS, kẻ tấn công không thể đánh cắp `Session ID`. |
| **`Secure`** | Chỉ cho phép trình duyệt gửi cookie qua kết nối mã hóa **HTTPS**. | **MITM / Sniffing:** Ngăn chặn đọc trộm cookie trên mạng Wi-Fi công cộng hoặc hạ cấp về HTTP. |
| **`SameSite=Lax`** | Gửi cookie khi điều hướng bình thường (`GET` bấm link), chặn gửi ở các lệnh `POST`/AJAX ngầm từ trang web khác. | **CSRF:** Chặn đại đa số kịch bản trang web lạ tự ý gọi API thay đổi dữ liệu thay mặt nạn nhân. |
| **`SameSite=Strict`** | Chặn hoàn toàn việc gửi cookie ở mọi thao tác xuất phát từ site khác (kể cả bấm link từ email). | **CSRF tối đa:** Dùng cho trang ngân hàng, trang quản trị nội bộ không cần hỗ trợ mở link từ ngoài. |
| **Bỏ trống `Domain**` | Tạo **Host-only Cookie** — chỉ gửi cho đúng tên miền hiện tại (VD: `app.acme.vn`), không lan sang subdomain. | **Subdomain Takeover / Leak:** Ngăn subdomain phụ (VD: `blog.acme.vn`) đọc trộm session của trang chính. |
| **`Max-Age`** | Quy định thời gian sống rõ ràng thay vì để vô hạn. | Giảm cửa sổ rủi ro nếu thiết bị dùng chung bị bỏ quên. |

### ② Cookie Prefixes (`__Host-` và `__Secure-`)

Trình duyệt hiện đại hỗ trợ hai tiền tố đặc biệt đặt ngay trong tên cookie để **chống tấn công Cookie Tossing** (khi một subdomain bị chiếm quyền như `promo.acme.vn` cố tình ghi đè một cookie giả mạo với `Domain=.acme.vn` vào trình duyệt của người dùng để đánh lừa trang chính `app.acme.vn`):

* **`__Host-` (Mức bảo mật cao nhất — Khuyên dùng cho Session ID):** Trình duyệt chỉ chấp nhận lưu cookie bắt đầu bằng `__Host-` nếu nó thỏa mãn đồng thời 3 điều kiện: có cờ `Secure`, có `Path=/`, và **tuyệt đối không có thuộc tính `Domain**` (bắt buộc là Host-only). Nhờ đó không một subdomain nào có thể ghi đè lên cookie này.
* **`__Secure-`:** Bắt buộc cookie phải có cờ `Secure` và được thiết lập từ kết nối HTTPS (vẫn cho phép đặt `Domain` nếu bạn cần chia sẻ phiên giữa các subdomain trong cùng một hệ thống).

### ③ Phòng chống CSRF triệt để (Không chỉ dựa vào `SameSite`)

Dù `SameSite=Lax` đã chặn phần lớn tấn công CSRF, nó **không phải là lá chắn tuyệt đối** (ví dụ: nếu Backend viết sai chuẩn khi cho phép xóa/chỉnh sửa dữ liệu bằng phương thức `GET`, hoặc khi một subdomain cùng site bị dính XSS). Để bảo vệ các thao tác ghi (`POST`, `PUT`, `PATCH`, `DELETE`), Backend cần kết hợp:

1. **Tuân thủ ngữ nghĩa HTTP:** Phương thức `GET` phải hoàn toàn **Safe** (chỉ đọc, tuyệt đối không làm thay đổi dữ liệu).
2. **Kiểm tra header `Origin` / `Sec-Fetch-Site`:** Các trình duyệt hiện đại tự động gửi kèm header `Sec-Fetch-Site` (`same-origin`, `same-site`, `cross-site`) và `Origin`. Backend có thể từ chối ngay các lệnh ghi có `Sec-Fetch-Site: cross-site` hoặc `Origin` không nằm trong danh sách cho phép.
3. **Anti-CSRF Token (Double Submit Cookie hoặc Synchronizer Token):** Bắt buộc với các hệ thống cần bật `SameSite=None; Secure` (như kiến trúc Frontend và API nằm trên 2 root domain khác nhau hoàn toàn).

### ④ Chống Session Fixation & Quản lý vòng đời Session trên Server

* **Sinh Session ID có độ ngẫu nhiên mật mã cao (CSPRNG):** Tối thiểu **128-bit** (khuyến nghị 256-bit, tương đương chuỗi 32 bytes ngẫu nhiên), tuyệt đối không dùng số tự tăng hay UUID v1 dựa theo thời gian.
* **Session Regeneration (Chống Session Fixation):** Ngay tại thời điểm người dùng chuyển trạng thái — đặc biệt trong **Optional-Auth khi từ Guest đăng nhập lên User**, hoặc khi đổi mật khẩu / nâng quyền lên Admin — Backend bắt buộc phải **xóa Session ID cũ trong Redis và cấp một Session ID hoàn toàn mới**.
* **Áp dụng song song Idle Timeout và Absolute Timeout:**
* *Idle Timeout (VD: 30 phút – 2 giờ):* Hết hạn nếu người dùng không tương tác (gia hạn trượt theo mỗi lần truy cập).
* *Absolute Timeout (VD: 7 – 30 ngày):* Bắt buộc đăng nhập lại sau khoảng thời gian tối đa bất kể có đang hoạt động hay không.



### ⑤ Cấu hình CORS an toàn khi dùng Cookie (Cross-Origin)

Khi Frontend (`[https://app.acme.vn](https://app.acme.vn)`) gọi sang Backend (`[https://api.acme.vn](https://api.acme.vn)`) bằng Cookie:

* Phía Frontend bắt buộc bật `credentials: 'include'` (với `fetch`) hoặc `withCredentials: true` (với `axios`).
* Phía Backend bắt buộc trả về:
```http
Access-Control-Allow-Origin: https://app.acme.vn
Access-Control-Allow-Credentials: true

```


* Trình duyệt sẽ **chặn ngay lập tức** nếu Backend để `Access-Control-Allow-Origin: *` đi kèm `Access-Control-Allow-Credentials: true`. Đồng thời, **tuyệt đối không phản chiếu (reflect) mù quáng** mọi header `Origin` gửi lên vào `Access-Control-Allow-Origin`, mà phải đối chiếu với một danh sách trắng (Allowlist) cố định.
