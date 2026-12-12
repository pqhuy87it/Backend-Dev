---
address: c-000003
type: concept
title: "Chuỗi tin cậy danh tính và tenant"
created: 2026-12-02
updated: 2026-12-02
status: developing
tags:
  - concept
  - security
  - multi-tenant
domain: "Bảo mật hệ thống phân tán"
complexity: advanced
aliases:
  - Trust chain
  - Chuỗi tin cậy
related:
  - "[[wiki/concepts/Bản đồ xác thực Web|Bản đồ xác thực Web]]"
  - "[[wiki/concepts/Fail-open và Fail-closed|Fail-open và Fail-closed]]"
  - "[[wiki/questions/Điểm cần kiểm chứng trong ghi chú|Điểm cần kiểm chứng trong ghi chú]]"
sources:
  - "[[Kiến trúc Multi-Tenant, Phân quyền RBAC Fail-Closed & S2S Delegation]]"
  - "[[HTTP, HTTP Methods, HTTP Status Codes]]"
  - "[[Ký số HMAC-SHA256, Chống SSRF & Bảo vệ dữ liệu nhạy cảm (PII Masking)]]"
  - "[[JWT(JSON Web Token)]]"
claim_ids:
  - clm-trust-tenant-id-source
  - clm-trust-forwarded-host
  - clm-trust-rbac-tenant-scoped
  - clm-trust-rls-last-line
  - clm-trust-token-exchange
  - clm-trust-effective-intersection
  - clm-trust-ssrf-pin-ip
  - clm-trust-ssrf-no-redirect
  - clm-trust-jwt-no-pii
  - clm-trust-hs256-shared-secret
  - clm-trust-keyed-hash-phone
---

# Chuỗi tin cậy danh tính và tenant

Một request đi từ Internet vào tới database qua nhiều tầng. Ba ghi chú bảo mật mô tả từng tầng riêng lẻ. Trang này xếp chúng thành một chuỗi và chỉ ra mỗi tầng chặn loại giả mạo nào. Các đoạn có nhãn **Tổng hợp** là kết luận rút ra khi đặt các ghi chú cạnh nhau, chưa có nguồn đối chiếu độc lập.

## Chỉ tin giá trị đã ký hoặc do biên ghi đè

- Không bao giờ lấy `tenant_id` từ JSON body hoặc query parameter do client gửi lên ([[Kiến trúc Multi-Tenant, Phân quyền RBAC Fail-Closed & S2S Delegation]]).
- Proxy ở biên phải xóa và ghi đè `X-Forwarded-Host` đến từ Internet ([[HTTP, HTTP Methods, HTTP Status Codes]]).

**Tổng hợp:** ghi chú HTTP nói về header, ghi chú Multi-Tenant nói về claim trong token, nhưng cả hai là một nguyên tắc. Một giá trị chỉ đáng tin khi nó được ký (như claim `tid` trong JWT đã verify) hoặc do chính biên hệ thống ghi đè. Mọi thứ khác là dữ liệu do client kiểm soát.

## Các lớp phòng thủ theo tenant

| Lớp | Chặn cái gì |
|---|---|
| Gateway ghi đè header | Host header injection, giả mạo tenant qua header |
| Claim `tid` trong JWT đã verify | Client tự khai tenant |
| RBAC theo tenant | Vai trò ở tenant A bị dùng sang tenant B |
| Token Exchange (RFC 8693) | Service gọi tiếp mà làm mất danh tính người dùng |
| PostgreSQL Row-Level Security | Câu truy vấn quên `WHERE tenant_id` |

- Vai trò không tồn tại toàn cục mà luôn gắn với một tenant ([[Kiến trúc Multi-Tenant, Phân quyền RBAC Fail-Closed & S2S Delegation]]).
- Với Pool Model, RLS vẫn lọc đúng dữ liệu kể cả khi truy vấn quên điều kiện `WHERE`. Xem lưu ý về các trường hợp RLS bị bỏ qua ở [[wiki/questions/Điểm cần kiểm chứng trong ghi chú|Điểm cần kiểm chứng]].
- Token Exchange cho phép một service hành động nhân danh người dùng mà vẫn giữ minh bạch danh tính của cả hai bên ([[Kiến trúc Multi-Tenant, Phân quyền RBAC Fail-Closed & S2S Delegation]]).

## Lạm dụng vị trí tin cậy của máy chủ

- Quyền hiệu lực tại dịch vụ đích là phần giao giữa quyền của người dùng và quyền của service gọi ([[Kiến trúc Multi-Tenant, Phân quyền RBAC Fail-Closed & S2S Delegation]]).
- Chống SSRF: tự phân giải DNS, kiểm tra IP, rồi gắn trực tiếp IP đã duyệt vào socket kết nối. HTTP client gọi URL do người dùng cung cấp phải tắt tự động theo redirect ([[Ký số HMAC-SHA256, Chống SSRF & Bảo vệ dữ liệu nhạy cảm (PII Masking)]]).

**Tổng hợp:** SSRF và Confused Deputy là cùng một lớp lỗi: kẻ tấn công mượn vị trí đáng tin của server. SSRF mượn vị trí mạng, vì server gọi được vào mạng nội bộ. Confused Deputy mượn quyền, vì service có quyền rộng hơn người dùng. Pin IP hay egress proxy và thu hẹp quyền của token là hai phiên bản của cùng một biện pháp: giới hạn những gì server được làm thay người khác. Việc kiểm tra `aud` trong [[wiki/concepts/Bản đồ xác thực Web|Bản đồ xác thực Web]] cũng thuộc nhóm này.

## Dữ liệu nhạy cảm đi trong chuỗi

- JWT chỉ được ký, không được mã hóa: không đưa mật khẩu, số thẻ hay PII vào payload ([[JWT(JSON Web Token)]]).
- Dùng HS256 giữa nhiều service nghĩa là chia sẻ một secret. Lộ secret ở một service là đủ để ký token Admin hợp lệ cho cả hệ thống ([[JWT(JSON Web Token)]]).
- Không băm số điện thoại bằng SHA-256 trơn vì không gian giá trị nhỏ và dễ bị giải ngược; dùng keyed hash HMAC với pepper ([[Ký số HMAC-SHA256, Chống SSRF & Bảo vệ dữ liệu nhạy cảm (PII Masking)]]).

**Tổng hợp:** HMAC xuất hiện ở bốn chỗ trong vault với bốn vai trò khác nhau: ký webhook, ký JWT HS256, ký token Double Submit chống CSRF và keyed hash cho PII. Cả bốn dựa trên cùng một giả định: secret không bao giờ rời khỏi những bên được phép giữ nó.

## Chỗ các ghi chú còn lệch nhau

- **`X-Tenant-Host`:** ghi chú HTTP để mỗi microservice dựa vào header này để định tuyến database và lọc `tenant_id`. Ghi chú Multi-Tenant yêu cầu đối chiếu tên miền đó với quyền thành viên của người dùng.
- **Mã lỗi khi chưa xác thực:** code mẫu Multi-Tenant ném `ForbiddenError('TENANT_MISMATCH_OR_UNAUTHENTICATED')` (403), trong khi ghi chú HTTP dành `401` cho trường hợp chưa xác thực.

Chi tiết: [[wiki/questions/Điểm cần kiểm chứng trong ghi chú|Điểm cần kiểm chứng trong ghi chú]].

## Liên quan

- [[wiki/concepts/Fail-open và Fail-closed|Fail-open và Fail-closed]]: phân quyền lỗi thì chặn hay cho qua.
- [[index|Wiki index]]
