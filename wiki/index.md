---
type: meta
title: Wiki Index
status: evergreen
created: 2026-12-02
updated: 2026-12-02
tags:
  - meta
  - index
---

# Wiki Index

Danh mục này được cập nhật sau mỗi thao tác tri thức hoàn tất.

Bắt đầu từ [[overview|Tổng quan vault]]. Xem [[hot|Ngữ cảnh gần đây]] và
[[log|Lịch sử thao tác]] để biết các thao tác đã hoàn tất.

## Sources

Ghi chú gốc của chủ vault. Chúng nằm ngoài `wiki/` và được tham chiếu tại chỗ, không sao chép.

### Xác thực và bảo mật web

- [[Authentication OAuth - OpenID Connect]]
- [[JWT(JSON Web Token)]]
- [[Optional-Auth & Cookie Security]]
- [[CSRF (Cross-Site Request Forgery)]]
- [[HTTP, HTTP Methods, HTTP Status Codes]]

### Bảo mật hệ thống

- [[Ký số HMAC-SHA256, Chống SSRF & Bảo vệ dữ liệu nhạy cảm (PII Masking)]]
- [[Kiến trúc Multi-Tenant, Phân quyền RBAC Fail-Closed & S2S Delegation]]

### Microservices

- [[khái niệm Microservices]]
- [[Giao tiếp Microservices (gRPC, HTTP)]]
- [[Distributed N+1 Problem]]
- [[Data Composition, Graceful Degradation & Luồng Async Saga - Idempotency]]
- [[Message Broker: Kafka, RabbitMQ]]

## Concepts

- [[wiki/concepts/Bản đồ xác thực Web|Bản đồ xác thực Web]]: JWT, session cookie, OAuth/OIDC và CSRF trong một bản đồ quyết định.
- [[wiki/concepts/Chuỗi tin cậy danh tính và tenant|Chuỗi tin cậy danh tính và tenant]]: từ header tới RLS; SSRF và Confused Deputy là cùng một lớp lỗi.
- [[wiki/concepts/Fail-open và Fail-closed|Fail-open và Fail-closed]]: chặn hay cho qua khi một phụ thuộc bị lỗi.
- [[wiki/concepts/Idempotency xuyên tầng|Idempotency xuyên tầng]]: HTTP, webhook, Saga và message broker.
- [[wiki/concepts/Microservices - đường đọc và đường ghi|Microservices - đường đọc và đường ghi]]: hai họ bài toán sinh ra từ Database-per-Service.

## Entities

- Chưa có entity nào.

## Questions

- [[wiki/questions/Điểm cần kiểm chứng trong ghi chú|Điểm cần kiểm chứng trong ghi chú]]: chỗ các ghi chú lệch nhau, con số cần đối chiếu, chủ đề còn thiếu.
