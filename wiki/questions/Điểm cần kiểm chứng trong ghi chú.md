---
address: c-000006
type: question
title: "Điểm cần kiểm chứng trong ghi chú"
created: 2026-12-02
updated: 2026-12-02
status: developing
tags:
  - question
  - review
question: "Những phát biểu nào trong các ghi chú Backend cần đối chiếu lại với tài liệu gốc, và các ghi chú lệch nhau ở đâu?"
assessment: provisional
risk: low
related:
  - "[[wiki/concepts/Bản đồ xác thực Web|Bản đồ xác thực Web]]"
  - "[[wiki/concepts/Idempotency xuyên tầng|Idempotency xuyên tầng]]"
  - "[[wiki/concepts/Chuỗi tin cậy danh tính và tenant|Chuỗi tin cậy danh tính và tenant]]"
  - "[[wiki/concepts/Fail-open và Fail-closed|Fail-open và Fail-closed]]"
  - "[[wiki/concepts/Microservices - đường đọc và đường ghi|Microservices - đường đọc và đường ghi]]"
---

# Điểm cần kiểm chứng trong ghi chú

Danh sách này được lập khi ingest các ghi chú ngày 2026-12-02. Mỗi mục trích nguyên văn ghi chú (đã đối chiếu từng ký tự với file gốc), sau đó là nhận định **chưa có nguồn đối chiếu**. Hãy kiểm tra lại với tài liệu gốc trước khi sửa ghi chú. Chưa có ghi chú nào bị thay đổi.

## Các ghi chú lệch nhau

1. **`X-Tenant-Host` có được tin không?**
   - [[HTTP, HTTP Methods, HTTP Status Codes]]: "Mỗi Microservice dựa vào header này để định tuyến đúng Database/Schema hoặc tự động chèn điều kiện lọc `tenant_id` vào mọi câu truy vấn."
   - [[Kiến trúc Multi-Tenant, Phân quyền RBAC Fail-Closed & S2S Delegation]]: tenant lấy "từ tên miền phụ đã được API Gateway chuẩn hóa qua `X-Tenant-Host` và đối chiếu khớp với quyền thành viên của người dùng".
   - Đề xuất: ghi rõ trong ghi chú HTTP rằng service chỉ tin header này khi Gateway đã ghi đè nó và đã đối chiếu membership.
2. **401 hay 403 khi chưa xác thực?**
   - Code mẫu trong ghi chú Multi-Tenant: `throw new ForbiddenError('TENANT_MISMATCH_OR_UNAUTHENTICATED');`
   - Ghi chú HTTP dành `401` cho trường hợp chưa xác thực.
   - Gộp trường hợp chưa xác thực vào `403` thì client không biết để refresh token. Đề xuất tách thành hai nhánh.
3. **CSRF: bảng so sánh và middleware mẫu.**
   - Bảng trong [[CSRF (Cross-Site Request Forgery)]] ghi cơ chế `Sec-Fetch-Site` + `Origin` có "Hỗ trợ `SameSite=None`": "Có (theo Allowlist)".
   - Nhưng quy tắc Lớp 3 và middleware mẫu chỉ cho `same-origin` và `none` đi qua.
   - Với kiến trúc khác root domain, request hợp lệ mang `Sec-Fetch-Site: cross-site` sẽ bị chặn. Cần thêm nhánh ngoại lệ: `cross-site` kèm `Origin` nằm trong allowlist.
4. **Optional-Auth: lời khuyên và code mẫu.**
   - [[Optional-Auth & Cookie Security]] khuyên "Strict Optional-Auth (Khuyên dùng cho REST API có Refresh Flow)", tức trả `401`.
   - Code mẫu lại chạy nhánh Graceful Fallback; nhánh `401` chỉ nằm trong comment.
   - Không sai, nhưng dễ bị copy nhầm cho REST API.
5. **Broker nào cho Saga?**
   - [[Data Composition, Graceful Degradation & Luồng Async Saga - Idempotency]] nói Saga nối các bước "qua Message Broker (như Kafka hoặc RabbitMQ)".
   - [[Message Broker: Kafka, RabbitMQ]] xếp "Event-Driven Microservices & Async Saga" vào nhóm nên chọn Kafka.
   - Không mâu thuẫn hẳn, nhưng chưa có tiêu chí chọn.

## Con số hoặc phát biểu có thể phóng đại

| Ghi chú | Trích nguyên văn | Nhận định (chưa đối chiếu nguồn) |
|---|---|---|
| Distributed N+1 Problem | "nếu số ID tăng lên 10.000 sẽ gây lỗi tràn Payload (gRPC 4MB)" | 10.000 UUID trong request chỉ khoảng 0,4 MB. Giới hạn 4 MB dễ chạm ở response (10.000 bản ghi user) hoặc ở giới hạn số tham số của DB. Nên nói rõ là chiều nào. |
| Message Broker | "tiệm cận tốc độ RAM" | Ghi tuần tự nhanh hơn ghi ngẫu nhiên rất nhiều nhưng không tiệm cận RAM. Kafka nhanh phần lớn nhờ OS page cache. |
| Message Broker | "mặc định hoàn toàn từ Kafka 4.0" | Kafka 4.0 bỏ hẳn chế độ ZooKeeper; KRaft là lựa chọn duy nhất chứ không chỉ là mặc định. |
| Message Broker | "Có sẵn Priority Queue, Delayed Message, Per-message TTL, DLX" | Delayed message trong RabbitMQ thường cần plugin delayed-message-exchange hoặc ghép TTL với DLX, không có sẵn như Priority Queue. |
| Data Composition & Saga | "gửi phản hồi `ACK` (xác nhận đã xử lý) về cho Kafka/Order Service" | Kafka không ACK từng message mà commit offset; mô hình ACK đúng với RabbitMQ. Kết luận (consumer phải idempotent) không đổi. |
| JWT | "có tốc độ ký/xác minh nhanh hơn `RS256`" | ES256 ký nhanh hơn RS256, nhưng xác minh RSA thường nhanh hơn ECDSA. Ưu điểm chắc chắn của ES256 là chữ ký và khóa ngắn hơn. |
| HMAC, SSRF & PII | "nhanh hơn RSA hàng trăm lần" | Đúng với thao tác ký RSA. Với thao tác xác minh RSA (vốn nhanh), khoảng cách nhỏ hơn nhiều. |
| HMAC, SSRF & PII | "Triệt tiêu 100% SSRF cho các luồng tích hợp cố định." | Allowlist hostname vẫn bị vượt qua nếu DNS của đích trỏ về IP nội bộ hoặc đích trả redirect. Vẫn cần pin IP và tắt redirect như chính ghi chú khuyên. |
| Multi-Tenant | "nếu quên cả lệnh `SET LOCAL`, truy vấn trả về **0 dòng**" | Tùy cách viết policy: `current_setting()` không có `missing_ok` sẽ báo lỗi thay vì trả 0 dòng, và trên connection pool biến có thể về chuỗi rỗng khiến ép kiểu `uuid` báo lỗi. Cả hai vẫn là fail-closed. Đáng ghi thêm: chủ bảng bỏ qua RLS trừ khi bật `FORCE ROW LEVEL SECURITY`, và role superuser hoặc có `BYPASSRLS` luôn bỏ qua RLS. |
| HTTP | "dùng lại `Idempotency-Key` cũ với payload khác" (xếp vào `409`) | Bản draft IETF về header `Idempotency-Key` dùng `422` cho trường hợp này, và `409` cho request trùng khóa đang được xử lý song song. |
| Giao tiếp Microservices | "nhanh hơn 5–10 lần ở tải cao" | Con số phụ thuộc workload và không có nguồn. |
| Optional-Auth & Cookie Security | Tiêu đề "Cache Poisoning" | Kịch bản mô tả là CDN cache lẫn dữ liệu cá nhân của người khác (cache leak, gần với web cache deception), không phải cache poisoning theo nghĩa thường dùng. |
| OAuth - OpenID Connect | "hoặc qua mã PKCE" (mô tả Back-channel) | PKCE là cơ chế ràng buộc Authorization Code với client, không phải một kênh truyền. |

## Lỗi gõ

- [[khái niệm Microservices]], bảng so sánh chi phí vận hành: "1 server приложение + 1 DB" có một từ tiếng Nga, có lẽ định viết "ứng dụng".

## Chủ đề chưa có ghi chú

- **Transactional Outbox:** cách ghi DB và publish event mà không mất event khi crash giữa hai bước. Không ghi chú nào nhắc tới.
- **Chống replay trong cửa sổ timestamp của webhook:** dùng event ID hoặc nonce.
- **Chính sách retry phía client:** backoff, và những method nào được tự retry.

## Liên quan

- [[index|Wiki index]]
