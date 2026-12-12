---
address: c-000004
type: concept
title: "Fail-open và Fail-closed"
created: 2026-12-02
updated: 2026-12-02
status: developing
tags:
  - concept
  - resilience
  - security
domain: "Độ bền hệ thống phân tán"
complexity: intermediate
aliases:
  - Fail-open
  - Fail-closed
  - Default deny
related:
  - "[[wiki/concepts/Microservices - đường đọc và đường ghi|Microservices - đường đọc và đường ghi]]"
  - "[[wiki/concepts/Chuỗi tin cậy danh tính và tenant|Chuỗi tin cậy danh tính và tenant]]"
sources:
  - "[[Data Composition, Graceful Degradation & Luồng Async Saga - Idempotency]]"
  - "[[Kiến trúc Multi-Tenant, Phân quyền RBAC Fail-Closed & S2S Delegation]]"
  - "[[Giao tiếp Microservices (gRPC, HTTP)]]"
  - "[[khái niệm Microservices]]"
claim_ids:
  - clm-fail-closed-security
  - clm-fail-policy-engine-deny
  - clm-fail-open-rate-limiter
  - clm-fail-timeout-breaker
  - clm-fail-graceful-degradation
  - clm-fail-availability-math
---

# Fail-open và Fail-closed

Khi một phụ thuộc bị lỗi, hệ thống chỉ có hai lựa chọn: cho qua (fail-open) hoặc chặn lại (fail-closed). Hai ghi chú gọi tên khái niệm này, hai ghi chú khác cung cấp cơ chế để phát hiện lỗi. Các đoạn có nhãn **Tổng hợp** là kết luận rút ra khi đặt các ghi chú cạnh nhau, chưa có nguồn đối chiếu độc lập.

## Quy tắc chọn

| Loại phụ thuộc | Chọn |
|---|---|
| Bảo mật, tiền bạc, quyền truy cập | Fail-closed: không đoán, không dùng dữ liệu tạm |
| Policy engine của RBAC (OPA, cache quyền) | Fail-closed: không nuốt lỗi rồi cho request đi tiếp |
| Tính năng phụ (bình luận, gợi ý) | Fail-open: ẩn phần đó, giữ luồng chính |
| Rate limiter ở API Gateway khi Redis lỗi | Fail-open: tạm cho request đi qua |

Nguồn: [[Data Composition, Graceful Degradation & Luồng Async Saga - Idempotency]] cho các dòng 1, 3 và 4; [[Kiến trúc Multi-Tenant, Phân quyền RBAC Fail-Closed & S2S Delegation]] cho dòng 2.

**Tổng hợp:** câu hỏi quyết định là "nếu cho qua sai thì ai chịu thiệt?". Hỏng phần phụ chỉ làm trải nghiệm kém đi; cho qua sai ở phần bảo mật thì lộ dữ liệu hoặc mất tiền. Rate limiter là trường hợp đáng chú ý. Ghi chú xếp nó vào fail-open vì nó chống lạm dụng chứ không kiểm soát truy cập. Giả định này chỉ đúng khi rate limiter không phải lớp bảo vệ duy nhất, ví dụ không phải thứ duy nhất chặn brute-force đăng nhập.

## Cơ chế tạo tín hiệu lỗi

- Mọi lệnh gọi mạng đồng bộ cần Timeout (Deadline trong gRPC) kết hợp Circuit Breaker ([[Giao tiếp Microservices (gRPC, HTTP)]]).
- Cô lập lỗi: service bình luận lỗi thì chỉ phần bình luận tạm biến mất, còn luồng đặt hàng và thanh toán vẫn chạy ([[khái niệm Microservices]]).

**Tổng hợp:** timeout và circuit breaker là cơ chế biến một phụ thuộc chậm hoặc chết thành tín hiệu lỗi rõ ràng. Fail-open hay fail-closed là chính sách xử lý tín hiệu đó. Thiếu timeout thì không bao giờ tới được bước ra quyết định, vì request chỉ treo.

## Vì sao phải quyết định từ trước

- Một màn hình gom dữ liệu từ 5 service, mỗi service 99% uptime: nếu lỗi bất kỳ service nào cũng làm hỏng cả màn hình, khoảng 1 trong 20 lượt mở sẽ bị lỗi ([[Data Composition, Graceful Degradation & Luồng Async Saga - Idempotency]]).

**Tổng hợp:** con số này đến từ phép nhân 0,99⁵ ≈ 0,951. Càng gom nhiều service thì càng phải chủ động xếp từng phụ thuộc vào một trong hai cột ở bảng trên. Để mặc định "lỗi một là lỗi hết" sẽ kéo độ sẵn sàng xuống theo cấp số nhân.

## Mã trạng thái cho nhánh fail-closed

Ghi chú Multi-Tenant cho middleware phân quyền trả `403` hoặc `503` khi ngắt luồng vì lỗi kỹ thuật.

**Tổng hợp:** hai mã này mang hai ý nghĩa khác nhau với client. `403` nói "bạn không có quyền", còn `503` nói "hệ thống kiểm tra quyền đang lỗi, thử lại sau". Khi policy engine timeout, trả `503` giúp client retry đúng cách và không hiểu nhầm là bị thu hồi quyền.

## Liên quan

- [[wiki/concepts/Chuỗi tin cậy danh tính và tenant|Chuỗi tin cậy danh tính và tenant]]
- [[wiki/concepts/Microservices - đường đọc và đường ghi|Microservices - đường đọc và đường ghi]]
- [[index|Wiki index]]
