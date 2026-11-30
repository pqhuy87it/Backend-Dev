Trong hệ thống Microservices thực tế, bảo mật không dừng lại ở khâu đăng nhập (AuthN/AuthZ) mà phải bao phủ cả ba bề mặt rủi ro còn lại: **xác minh tính toàn vẹn của gói tin đến** (**HMAC-SHA256**), **kiểm soát hướng gọi mạng đi ra từ máy chủ** (**Chống SSRF**), và **ngăn rò rỉ thông tin cá nhân qua log, API hay cơ sở dữ liệu** (**PII Masking**).

---

## 1. Ký số HMAC-SHA256 (Hash-based Message Authentication Code)

**HMAC-SHA256** (chuẩn RFC 2104) là cơ chế tạo mã xác thực thông điệp bằng cách kết hợp hàm băm mật mã **SHA-256** với một **khóa bí mật chia sẻ (Shared Secret Key)**. Một chữ ký HMAC hợp lệ chứng minh đồng thời hai điều:

* **Tính toàn vẹn (Integrity):** Nội dung gói tin không bị chỉnh sửa dù chỉ 1 bit trên đường truyền.
* **Tính xác thực nguồn gốc (Authenticity):** Gói tin chắc chắn được tạo ra bởi bên đang nắm giữ `Secret Key`.

### Tại sao không nối chuỗi `SHA256(secret + message)` mà phải dùng HMAC?

Nếu chỉ băm thô `SHA256(secret + message)`, hàm băm SHA-256 có thể bị khai thác bằng Length Extension Attack. Để triệt tiêu hoàn toàn điểm yếu này, thuật toán HMAC thực hiện **hai vòng băm lồng nhau** kèm hai hằng số đệm là `ipad` (inner pad) và `opad` (outer pad):

$$\text{HMAC}(K, m) = \text{SHA256}\Big((K' \oplus \text{opad}) \parallel \text{SHA256}\big((K' \oplus \text{ipad}) \parallel m\big)\Big)$$

### Ứng dụng phổ biến trong Backend

* **Xác thực Webhook (quan trọng nhất):** Khi cổng thanh toán (Stripe, PayPal, ngân hàng) hoặc GitHub bắn `POST /webhooks/payment` về server của bạn, API này mở công khai trên Internet. Bên gửi dùng `Webhook Secret` ký toàn bộ payload thành header `X-Signature`; Backend của bạn tự tính lại chữ ký và đối chiếu trước khi cập nhật trạng thái đơn hàng thành `PAID`.
* **Ký Signed URL & API Request:** Cấp link tải ảnh/tệp riêng tư trên S3/CloudFront có hạn sử dụng, ký xác thực yêu cầu máy-tới-máy (như AWS Signature v4), hoặc ký `JWT HS256` và `Signed Double Submit CSRF Cookie`.

### 4 quy tắc sống còn khi kiểm tra chữ ký HMAC-SHA256 ở Production

1. **Bắt buộc ký và kiểm tra trên Raw Body (mảng byte gốc):** Tuyệt đối không dùng `JSON.parse()` rồi `JSON.stringify()` lại để tính chữ ký. Chỉ cần một khoảng trắng thừa, ký tự escape Unicode, hay thứ tự key JSON bị thay đổi trong quá trình parse, mã băm sẽ sai lệch hoàn toàn.
2. **Gắn `Timestamp` vào chuỗi ký để chống Replay Attack:** Nếu chỉ ký mỗi nội dung JSON, kẻ tấn công có thể chặn bắt gói tin Webhook hợp lệ rồi gửi lặp lại sau đó nhiều giờ. Chuẩn an toàn là nối thời điểm gửi vào chuỗi ký (ví dụ `${timestamp}.${rawBody}`), và Backend từ chối ngay nếu thời gian chênh lệch vượt quá cửa sổ cho phép (thường **5 phút**).
3. **So sánh chữ ký bằng Constant-Time (`timingSafeEqual`):** Dùng toán tử `===` thông thường sẽ dừng ngay tại ký tự đầu tiên khác nhau. Kẻ tấn công có thể đo độ trễ phản hồi ở mức micro-giây để dò dần từng byte chữ ký (**Timing Attack**). Luôn dùng hàm so sánh thời gian hằng số như `crypto.timingSafeEqual` (Node.js) hoặc `hmac.Equal` (Go).
4. **Hỗ trợ xoay vòng khóa (Dual-Secret Rotation):** Cho phép cấu hình đồng thời `current_secret` và `previous_secret` trong thời gian chuyển giao để đổi khóa định kỳ mà không làm rớt các Webhook đang trên đường truyền.

```typescript
import crypto from 'crypto';

const MAX_TOLERANCE_SECONDS = 300; // Cửa sổ chống Replay Attack: 5 phút

export function verifyWebhookSignature(
  rawBody: Buffer,
  timestampHeader: string,
  signatureHeader: string, // Định dạng hex từ header X-Signature
  secrets: string[]        // Hỗ trợ nhiều secret khi xoay vòng khóa
): boolean {
  const timestamp = Number(timestampHeader);
  const nowSeconds = Math.floor(Date.now() / 1000);

  // 1. Chống Replay Attack: kiểm tra độ lệch thời gian
  if (!Number.isFinite(timestamp) || Math.abs(nowSeconds - timestamp) > MAX_TOLERANCE_SECONDS) {
    return false;
  }

  // 2. Ghép chuỗi ký trên Raw Body gốc (tuyệt đối không dùng object JSON đã parse)
  const signedPayload = Buffer.concat([
    Buffer.from(`${timestamp}.`, 'utf8'),
    rawBody,
  ]);

  const receivedSig = Buffer.from(signatureHeader, 'hex');

  // 3. Thử đối chiếu với từng khóa hợp lệ bằng so sánh thời gian hằng số
  return secrets.some((secret) => {
    const expectedSig = crypto
      .createHmac('sha256', secret)
      .update(signedPayload)
      .digest();

    if (expectedSig.length !== receivedSig.length) return false;
    return crypto.timingSafeEqual(expectedSig, receivedSig);
  });
}

```

> **Phân biệt nhanh với Chữ ký số bất đối xứng (RSA / ECDSA):** Vì cả hai bên đều giữ chung một `Secret Key`, HMAC cực nhanh (nhanh hơn RSA hàng trăm lần) nhưng **không có tính chống chối bỏ (Non-repudiation)** — bên nhận cũng có thể tự tạo ra chữ ký giống hệt bên gửi. Khi cần bằng chứng pháp lý trước bên thứ ba (như hóa đơn điện tử hoặc JWKS trong Microservices), bạn cần chữ ký bất đối xứng với cặp Private/Public Key.

---

## 2. Chống SSRF (Server-Side Request Forgery)

**SSRF (Giả mạo yêu cầu phía máy chủ)** là lỗ hổng bảo mật xảy ra khi ứng dụng Backend nhận một URL (hoặc tên miền/IP) từ người dùng rồi tự mình gửi yêu cầu mạng đi ra ngoài mà không kiểm soát chặt đích đến. Lúc này, kẻ tấn công mượn chính danh nghĩa và **vị trí tin cậy của máy chủ bên trong mạng nội bộ (VPC)** để truy cập các dịch vụ vốn bị tường lửa chặn từ Internet.

Sơ đồ dưới đây mô tả luồng 3 bước của một cuộc tấn công SSRF điển hình:

---

---

1. **Bước 1 (`Kẻ tấn công` → `Ứng dụng web`):** Gửi một `URL độc hại` vào tính năng cho phép máy chủ tải dữ liệu ngoài (ví dụ: nhập URL ảnh đại diện, cấu hình Webhook của khách hàng, tính năng xem trước link OpenGraph, hoặc bộ chuyển đổi HTML sang PDF).
2. **Bước 2 (`Ứng dụng web` → `Server nội bộ`):** Thay vì gọi ra Internet công khai, máy chủ bị điều hướng gửi thẳng `HTTP request` tới tài nguyên nội bộ vốn không mở ra ngoài.
3. **Bước 3 (`Server nội bộ` → `Kẻ tấn công`):** Máy chủ nội bộ tin tưởng yêu cầu xuất phát từ mạng nội bộ nên trả về dữ liệu nhạy cảm, và `Ứng dụng web` vô tình chuyển tiếp kết quả đó (hoặc tiết lộ trạng thái cổng qua thời gian phản hồi trong trường hợp **Blind SSRF**) về cho kẻ tấn công.

### Hai mục tiêu nguy hiểm nhất của SSRF trong hạ tầng Cloud / Microservices

* **Cloud Metadata Service:** Trên AWS, GCP hay Azure, mọi máy ảo/container đều có thể gọi tới địa chỉ nội bộ `[http://169.254.169.254/](http://169.254.169.254/)...` để lấy thông tin cấu hình và **IAM Credentials tạm thời**. Chỉ cần một lỗi SSRF, kẻ tấn công có thể lấy trọn khóa quản trị Cloud của hệ thống.
* **Dịch vụ nội bộ không có xác thực mạnh:** Các dịch vụ nằm sâu trong VPC như Redis (`127.0.0.1:6379`), Elasticsearch (`10.0.x.x:9200`), bảng quản trị nội bộ, hoặc API của các Microservices khác.

### Tại sao chỉ kiểm tra chuỗi URL (Regex / Chặn chữ `localhost`) luôn thất bại?

Kẻ tấn công có 3 kỹ thuật vượt rào kinh điển đối với bộ lọc chuỗi đơn giản:

* **Biến thể biểu diễn IP:** Chặn chuỗi `127.0.0.1` sẽ bị lách bằng dạng thập phân (`[http://2130706433](http://2130706433)`), thập lục phân (`[http://0x7f000001](http://0x7f000001)`), rút gọn (`[http://127.1](http://127.1)`), hoặc IPv4 ánh xạ trong IPv6 (`http://[::ffff:127.0.0.1]`).
* **Chuỗi chuyển hướng HTTP (301/302 Redirect):** Kẻ tấn công nộp một tên miền công khai sạch `[https://safe.evil.example](https://safe.evil.example)`. Sau khi vượt qua bước kiểm tra, máy chủ của kẻ tấn công trả về `302 Found` kèm `Location: [http://169.254.169.254/latest/meta-data/](http://169.254.169.254/latest/meta-data/)`, và thư viện HTTP Client mặc định tự động đi theo.
* **Kỹ thuật DNS Rebinding:** Nếu Backend phân giải DNS một lần để kiểm tra IP rồi mới gọi `fetch(url)` (lúc này thư viện tự phân giải DNS lần thứ hai), kết quả kiểm tra ban đầu hoàn toàn bị vô hiệu hóa.

### Chiến lược phòng chống SSRF nhiều lớp (Defense in Depth)

| Lớp phòng thủ | Cách triển khai chuẩn Production | Ngăn chặn kỹ thuật nào? |
| --- | --- | --- |
| **1. Strict Allowlist** | Nếu danh sách đích cố định (VD: chỉ gọi API thanh toán/đối tác), chỉ cho phép khớp tuyệt đối `scheme` (`https`), `port` (`443`) và `hostname` trong danh sách trắng. | Triệt tiêu 100% SSRF cho các luồng tích hợp cố định. |
| **2. Kiểm tra IP sau phân giải DNS & Pin IP** | Tự phân giải DNS bằng thư viện mạng, chặn mọi IP thuộc dải nội bộ/đặc biệt (`127.0.0.0/8`, `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, Link-Local `169.254.0.0/16`, `0.0.0.0/8`, IPv6 `::1`, `fc00::/7`, `fe80::/10`, `::ffff:0:0/96`), sau đó **gắn trực tiếp IP đã duyệt vào socket kết nối** (kèm giữ nguyên header `Host` và TLS SNI). | Chống biến thể IP và chống **DNS Rebinding**. |
| **3. Tắt Auto-Redirect** | Đặt `redirect: 'manual'` trên HTTP Client; nếu bắt buộc hỗ trợ chuyển hướng, chạy lại toàn bộ bước kiểm tra DNS/IP cho mỗi bước nhảy tối đa 2–3 lần. | Chống lách qua `301/302 Redirect`. |
| **4. Cô lập ở tầng Hạ tầng (Mạnh nhất)** | Đẩy toàn bộ yêu cầu gọi URL do người dùng cung cấp qua một **Egress Proxy cô lập** (như Envoy/Squid hoặc cụm worker riêng không có đường định tuyến vào VPC nội bộ). Bật bắt buộc **IMDSv2** trên AWS (yêu cầu lệnh `PUT` có header đặc thù để lấy token metadata thay vì `GET` thông thường). | Chặn đứng thiệt hại ngay cả khi tầng ứng dụng có bug mới. |

---

## 3. Bảo vệ dữ liệu nhạy cảm & PII Masking

**PII (Personally Identifiable Information — Dữ liệu định danh cá nhân)** là mọi thông tin có thể dùng riêng lẻ hoặc kết hợp để nhận diện một cá nhân cụ thể: họ tên, email, số điện thoại, số CCCD/hộ chiếu, địa chỉ nhà, ngày sinh, địa chỉ IP, thông tin thẻ thanh toán (PCI) cùng các bí mật kỹ thuật (`Authorization`, `Cookie`, mật khẩu, khóa API).

### 4 điểm rò rỉ PII phổ biến nhất trong hệ thống Microservices

1. **Hệ thống Log & Distributed Tracing (ELK, Loki, Datadog, Sentry):** Nguyên nhân số 1 ở thực tế — lập trình viên ghi log nguyên đối tượng `req.body`, `req.headers`, hoặc object lỗi của HTTP Client (vốn kẹp sẵn Bearer Token và thông tin khách hàng).
2. **Phản hồi API trả thừa trường (Excessive Data Exposure):** Truy vấn `SELECT *` rồi trả thẳng ORM Entity ra JSON thay vì ánh xạ qua DTO, vô tình lộ cột `email`, `phone`, hoặc `internal_note`.
3. **Đồng bộ Database về môi trường Dev / Staging:** Sao chép bản sao lưu từ Production xuống Staging để gỡ lỗi mà không ẩn danh hóa dữ liệu, khiến toàn bộ đội ngũ kỹ thuật và công cụ test tiếp cận trực tiếp dữ liệu thật của khách hàng.
4. **Message Broker (Kafka) & Data Lake:** Đẩy thẳng PII nguyên bản vào Kafka Topic có thời gian lưu trữ dài ngày khiến việc xóa dữ liệu theo yêu cầu người dùng (tuân thủ Nghị định 13/2023/NĐ-CP về bảo vệ dữ liệu cá nhân hoặc GDPR) cực kỳ tốn kém.

### 4 kỹ thuật xử lý PII: Chọn đúng công cụ cho đúng mục đích

| Kỹ thuật | Ví dụ đầu vào → đầu ra | Có đảo ngược được? | Dùng ở đâu? |
| --- | --- | --- | --- |
| **Redaction (Xóa bỏ)** | `Bearer eyJhbG...` → `[REDACTED]` | Không | Mật khẩu, JWT, `Cookie`, CVV, API Key trong toàn bộ Log & Tracing. |
| **Partial Masking (Che một phần)** | `0912345678` → `091****678`, `huy.pham@acme.vn` → `h***m@acme.vn` | Không | Giao diện CSKH đối chiếu thông tin, email xác nhận, Audit Log. |
| **Keyed Hashing (HMAC-SHA256)** | `0912345678` → `hmac(pepper, phone)` | Không | Khi cần **tra cứu khớp chính xác (Exact Match)** hoặc đếm User duy nhất ở tầng Analytics mà không lưu giá trị thật. *(Tránh dùng SHA-256 trơn vì SĐT chỉ có vài trăm triệu tổ hợp, dễ bị giải ngược trong vài phút).* |
| **Tokenization & Encryption (AES-256-GCM)** | Số CCCD / Thẻ → `tok_9f8a2b` (lưu gốc trong PII Vault có KMS) | Có (với quyền truy cập KMS) | Dữ liệu bắt buộc phải đọc lại để gửi đối tác giao hàng/ngân hàng, và hỗ trợ Crypto-shredding. |

### Triển khai PII Masking tự động ở tầng Backend (Không dựa vào trí nhớ Dev)

Nếu trông chờ mỗi lập trình viên tự nhớ viết `maskPhone(user.phone)` trước mỗi dòng `logger.info()`, hệ thống chắc chắn sẽ rò rỉ dữ liệu. Chuẩn Production yêu cầu **đóng gói cơ chế tự động ở tầng hạ tầng code**:

1. **Cấu hình Redaction tập trung ngay trong Structured Logger:** Khai báo danh sách các đường dẫn thuộc tính nhạy cảm (`redact paths`) tại điểm khởi tạo Logger (như Pino/Winston trên Node.js hoặc custom Encoder của Zap/Slog trên Go) để tự động che mờ ở mọi cấp lồng nhau trước khi log rời khỏi ứng dụng.
2. **Bổ sung Pattern Scrubber cho chuỗi log tự do:** Ở tầng thu thập log tập trung (Fluent Bit / OpenTelemetry Collector), gắn thêm bộ lọc biểu thức chính quy quét các mẫu rơi rớt trong chuỗi văn bản lỗi (như chuỗi JWT bắt đầu bằng `eyJ...`, chuỗi 16 chữ số thẻ ngân hàng, hoặc số điện thoại).
3. **Tách biệt DTO và cấm xuất thẳng Entity:** Mọi API Response phải đi qua một lớp Serializer/DTO khai báo rõ các trường được phép trả ra (**Allowlist**), đồng thời đánh dấu phân loại dữ liệu ngay trên schema (ví dụ chú thích trường PII trong file `.proto` của gRPC hoặc ORM) để công cụ CI/CD tự động kiểm tra và ẩn danh khi tạo bản dữ liệu cho môi trường Staging.

```typescript
import pino from 'pino';

// Cấu hình Structured Logger tự động xóa sạch bí mật và che mờ PII ở mọi tầng log
export const logger = pino({
  level: process.env.LOG_LEVEL ?? 'info',
  redact: {
    paths: [
      'req.headers.authorization',
      'req.headers.cookie',
      '*.password',
      '*.token',
      '*.refreshToken',
      '*.creditCard',
      '*.nationalId',
      'user.email',
      'user.phone',
    ],
    censor: '[REDACTED]',
  },
});

// Hàm che một phần phục vụ hiển thị UI / màn hình CSKH (không dùng cho Secrets)
export function maskEmail(email: string): string {
  const [local, domain] = email.split('@');
  if (!local || !domain) return '[INVALID_EMAIL]';
  if (local.length <= 2) return `*@${domain}`;
  return `${local[0]}***${local[local.length - 1]}@${domain}`;
}

```

Tổng hợp lại, ba kỹ thuật này khép kín vòng bảo vệ dữ liệu của Backend: **HMAC-SHA256** đảm bảo chỉ những thông điệp nguyên vẹn và đúng nguồn mới đi được vào hệ thống, **chống SSRF** khóa chặt chiều gọi ra để kẻ xấu không thể quay ngược mũi giáo vào mạng nội bộ và Cloud Metadata, còn **PII Masking & Tokenization** đảm bảo kể cả khi log, bản sao lưu hay Kafka bị rà soát, dữ liệu định danh cá nhân của khách hàng vẫn hoàn toàn an toàn.
