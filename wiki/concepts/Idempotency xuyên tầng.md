---
address: c-000002
type: concept
title: "Idempotency xuyên tầng"
created: 2026-12-02
updated: 2026-12-02
status: developing
tags:
  - concept
  - idempotency
  - distributed-systems
domain: "Hệ thống phân tán"
complexity: intermediate
aliases:
  - Tính lũy đẳng
  - Idempotency
related:
  - "[[wiki/concepts/Microservices - đường đọc và đường ghi|Microservices - đường đọc và đường ghi]]"
  - "[[wiki/concepts/Bản đồ xác thực Web|Bản đồ xác thực Web]]"
  - "[[wiki/questions/Điểm cần kiểm chứng trong ghi chú|Điểm cần kiểm chứng trong ghi chú]]"
sources:
  - "[[HTTP, HTTP Methods, HTTP Status Codes]]"
  - "[[Data Composition, Graceful Degradation & Luồng Async Saga - Idempotency]]"
  - "[[Message Broker: Kafka, RabbitMQ]]"
  - "[[Ký số HMAC-SHA256, Chống SSRF & Bảo vệ dữ liệu nhạy cảm (PII Masking)]]"
  - "[[Giao tiếp Microservices (gRPC, HTTP)]]"
claim_ids:
  - clm-idem-http-definition
  - clm-idem-patch-relative
  - clm-idem-key-replays-response
  - clm-idem-at-least-once
  - clm-idem-rabbitmq-delete-on-ack
  - clm-idem-kafka-replay
  - clm-idem-unique-same-tx
  - clm-idem-saga-compensation
  - clm-idem-hmac-raw-body
  - clm-idem-hmac-timestamp
  - clm-idem-constant-time
  - clm-idem-kafka-partition-order
---

# Idempotency xuyên tầng

Idempotency xuất hiện trong ít nhất bốn ghi chú, nhưng chỉ ghi chú Saga gọi tên nó trực tiếp. Trang này gom các mảnh lại: HTTP, webhook, Saga và message broker. Các đoạn có nhãn **Tổng hợp** là kết luận rút ra khi đặt các ghi chú cạnh nhau, chưa có nguồn đối chiếu độc lập.

## Hai nghĩa của idempotent

- **Thuộc tính của HTTP method:** gửi một lần hay nhiều lần đều để lại cùng trạng thái tài nguyên trên server. `PATCH` mất tính này khi làm phép toán tương đối (cộng hoặc trừ một lượng) thay vì gán giá trị tuyệt đối ([[HTTP, HTTP Methods, HTTP Status Codes]]).
- **Cơ chế ở tầng ứng dụng:** với header `Idempotency-Key`, server thấy khóa đã xử lý xong thì trả lại nguyên response cũ, không chạy lại giao dịch ([[HTTP, HTTP Methods, HTTP Status Codes]]).

**Tổng hợp:** nghĩa thứ nhất là tính chất có sẵn của một thao tác. Nghĩa thứ hai là cách tạo ra tính chất đó cho thao tác vốn không có, như `POST`, `PATCH` tương đối hay trừ tiền. Saga và consumer của message broker cần nghĩa thứ hai.

## Nguồn sinh trùng lặp

| Nguồn | Cơ chế |
|---|---|
| Broker giao lại | Chuẩn truyền tin là at-least-once, nên một message có thể đến nhiều lần |
| RabbitMQ | Xóa vĩnh viễn message sau ACK; ACK bị mất thì message được giao lại |
| Kafka | Không xóa dữ liệu sau khi đọc; consumer có thể đọc lại (replay) |
| Retry của client hoặc service | Gọi lại sau timeout khi chưa biết lần trước đã thành công hay chưa |

Nguồn: at-least-once trong [[Data Composition, Graceful Degradation & Luồng Async Saga - Idempotency]]; RabbitMQ và Kafka trong [[Message Broker: Kafka, RabbitMQ]]; timeout trong [[Giao tiếp Microservices (gRPC, HTTP)]].

**Tổng hợp:** khóa idempotency nằm ở database của consumer chứ không ở broker, nên cùng một bảng `idempotency_records` xử lý được mọi nguồn trên. Hai broker chỉ khác nhau ở lý do sinh trùng lặp. Với RabbitMQ đó là ACK bị mất. Với Kafka, consumer dừng trước khi commit offset sẽ đọc lại, còn replay là tính năng có chủ đích. Ghi chú Saga mô tả việc consumer gửi ACK về cho Kafka; xem lưu ý ở [[wiki/questions/Điểm cần kiểm chứng trong ghi chú|Điểm cần kiểm chứng]].

## Cài đặt: khóa UNIQUE trong cùng transaction

- Ghi kết quả nghiệp vụ và bản ghi `idempotency_records`, rồi `COMMIT` cả hai trong cùng một local transaction ([[Data Composition, Graceful Degradation & Luồng Async Saga - Idempotency]]).
- Saga thay rollback chung bằng các Compensating Transaction do lập trình viên tự viết ([[Data Composition, Graceful Degradation & Luồng Async Saga - Idempotency]]).

**Tổng hợp:** giao dịch bù trừ cũng đi qua cùng kênh at-least-once, nên chúng cũng phải idempotent. Chính ghi chú Saga nêu ví dụ: message `Release Stock` bị giao hai lần sẽ cộng dư hàng vào kho.

## Webhook: chữ ký, độ tươi và khử trùng lặp

- Tính HMAC trên raw body, không parse JSON rồi stringify lại ([[Ký số HMAC-SHA256, Chống SSRF & Bảo vệ dữ liệu nhạy cảm (PII Masking)]]).
- Đưa thời điểm gửi vào chuỗi được ký, ví dụ `${timestamp}.${rawBody}`, để chống replay.
- So sánh chữ ký bằng hàm thời gian hằng số để tránh timing attack.

**Tổng hợp:** timestamp chỉ chặn replay nằm ngoài cửa sổ cho phép. Trong cửa sổ đó, cùng một webhook vẫn có thể đến hai lần, nên vẫn cần khử trùng lặp bằng event ID hoặc `Idempotency-Key`. Webhook là nơi ba yêu cầu gặp nhau: toàn vẹn (chữ ký), độ tươi (timestamp) và tác động đúng một lần (khóa idempotency).

## Thứ tự không thay thế idempotency

- Kafka chỉ đảm bảo thứ tự nghiêm ngặt bên trong một Partition ([[Message Broker: Kafka, RabbitMQ]]).

**Tổng hợp:** partition key theo thực thể giúp mọi sự kiện của một thực thể đi qua cùng một consumer theo đúng thứ tự, nhưng chúng vẫn có thể bị giao lặp. Consumer đồng bộ bản sao `user_name` trong mẫu phi chuẩn hóa ở [[wiki/concepts/Microservices - đường đọc và đường ghi|Microservices - đường đọc và đường ghi]] cần cả khử trùng lặp lẫn so phiên bản để bỏ qua sự kiện cũ.

## Chưa có ghi chú nào nói tới

- **Transactional Outbox hoặc CDC cho phía gửi:** ghi DB rồi mới publish event là dual-write; crash giữa hai bước sẽ làm mất event.
- **Chính sách retry phía client:** backoff, và những method nào được phép tự retry.

## Liên quan

- [[wiki/concepts/Microservices - đường đọc và đường ghi|Microservices - đường đọc và đường ghi]]
- [[index|Wiki index]]
