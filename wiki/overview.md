---
type: overview
title: Vault Overview
status: developing
created: 2026-12-02
updated: 2026-12-02
tags:
  - overview
---

# Vault Overview

Vault này là sổ tay học Backend: 12 ghi chú tiếng Việt (8 ở thư mục gốc, 4 trong `Backend/`) cùng các trang trực quan HTML đi kèm. Lớp `wiki/` nối các ghi chú với nhau mà không sao chép hay sửa chúng.

## Ba mảng kiến thức

- **Xác thực và bảo mật web:** OAuth/OIDC, JWT, cookie, CSRF, HTTP. Bản đồ: [[wiki/concepts/Bản đồ xác thực Web|Bản đồ xác thực Web]].
- **Bảo mật hệ thống:** HMAC, SSRF, PII, multi-tenant, RBAC, ủy quyền giữa các service. Bản đồ: [[wiki/concepts/Chuỗi tin cậy danh tính và tenant|Chuỗi tin cậy danh tính và tenant]].
- **Microservices:** khái niệm, gRPC/HTTP, N+1 phân tán, Saga, message broker. Bản đồ: [[wiki/concepts/Microservices - đường đọc và đường ghi|Microservices - đường đọc và đường ghi]].

## Chủ đề nối các mảng

- [[wiki/concepts/Idempotency xuyên tầng|Idempotency xuyên tầng]] nối HTTP, webhook, Saga và message broker.
- [[wiki/concepts/Fail-open và Fail-closed|Fail-open và Fail-closed]] nối phân quyền với độ bền hệ thống.

## Trạng thái bằng chứng

Mọi claim trong ledger đang ở mức `provisional`: nguồn duy nhất là ghi chú cá nhân, chưa được đối chiếu với đặc tả gốc. Những chỗ cần kiểm chứng nằm ở [[wiki/questions/Điểm cần kiểm chứng trong ghi chú|Điểm cần kiểm chứng trong ghi chú]].

Dùng [[index|Wiki index]] để tìm kiến thức, [[hot|Ngữ cảnh gần đây]] để tiếp tục công việc và [[log|Lịch sử thao tác]] để xem các thao tác đã hoàn tất.
