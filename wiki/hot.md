---
type: meta
title: Hot Cache
status: developing
created: 2026-12-02
updated: 2026-12-02
tags:
  - meta
  - hot-cache
---

# Recent Context

Navigation: [[index|Wiki index]] · [[overview|Vault overview]] · [[log|Operation history]]

## Last Updated

2026-12-02: ingest 12 ghi chú Backend (`ingest-20261202-backend-notes`).

## Key Recent Facts

- Vault có ba mảng: xác thực web, bảo mật hệ thống, microservices.
- Ghi chú gốc nằm ngoài `wiki/` và được tham chiếu tại chỗ. Sửa một ghi chú sẽ làm SHA-256 trong source ledger lệch; cần ingest lại ghi chú đó.
- Wiki viết bằng tiếng Việt, thuật ngữ kỹ thuật giữ tiếng Anh.
- Mọi claim là `provisional`; chưa có nguồn độc lập thứ hai.
- Idempotency và fail-open/fail-closed là hai chủ đề nối nhiều ghi chú nhất.

## Recent Changes

- Tạo 5 trang concept và 1 trang question.
- Ghi 12 nguồn và 59 claim vào ledger.

## Active Threads

- [[wiki/questions/Điểm cần kiểm chứng trong ghi chú|Điểm cần kiểm chứng trong ghi chú]]: 5 chỗ lệch nhau, 13 phát biểu cần đối chiếu, 1 lỗi gõ.
- Chủ đề còn thiếu: Transactional Outbox, chính sách retry phía client.
- Các file `*(visual).html` chưa được ingest.
