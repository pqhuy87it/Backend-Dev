Trong các hệ thống **B2B SaaS** chạy trên nền Microservices, nhiều doanh nghiệp khách hàng cùng sử dụng chung một nền tảng phần mềm. Để hệ thống vừa tối ưu chi phí hạ tầng vừa tuyệt đối không xảy ra rò rỉ dữ liệu hay leo thang đặc quyền, kiến trúc bảo mật phải đứng vững trên 3 trụ cột liên kết chặt chẽ với nhau: **Kiến trúc Multi-Tenant** (cô lập ranh giới khách thuê), **RBAC Fail-Closed** (phân quyền mặc định từ chối) và **S2S Delegation** (ủy quyền an toàn khi các Microservices gọi chéo nhau).

---

## 1. Kiến trúc Multi-Tenant (Đa khách thuê)

**Multi-Tenant** là kiến trúc cho phép **một nền tảng ứng dụng phục vụ đồng thời nhiều tổ chức khách hàng độc lập (Tenant)** — ví dụ Công ty A và Công ty B cùng dùng một hệ thống quản lý bán hàng — nhưng mỗi Tenant phải có cảm giác như đang dùng một hệ thống riêng biệt với dữ liệu, cấu hình và hạn mức tài nguyên tách bạch hoàn toàn.

### Ba mô hình cô lập hạ tầng và dữ liệu: Silo, Bridge và Pool

Sơ đồ dưới đây thể hiện 3 mức độ tách biệt tài nguyên phổ biến từ cô lập tuyệt đối đến chia sẻ tối đa giữa các Tenant:

---

---

* **Silo (Cô lập hoàn toàn):** Mỗi Tenant (`Tenant 1`, `Tenant 2`) sở hữu riêng từ `Web app`, toàn bộ cụm `Microservice` cho đến từng Database riêng biệt. Mức an toàn cao nhất nhưng chi phí hạ tầng và công sức triển khai bản cập nhật tăng tuyến tính theo số lượng khách hàng.
* **Bridge (Cầu nối / Lai):** Dùng chung tầng ứng dụng phía trước (`Web app` / API Gateway) nhưng tách riêng cụm `Microservice` hoặc tách riêng Database/Schema cho từng Tenant. Cân bằng tốt giữa bảo mật dữ liệu và tốc độ vận hành.
* **Pool (Chia sẻ hoàn toàn):** Toàn bộ `Web app`, cụm `Microservice` và Database dùng chung cho tất cả `Tenants 1–N`. Dữ liệu các công ty nằm chung trong cùng các bảng và phân biệt bằng cột khóa phân tách `tenant_id`.

| Tiêu chí | Silo | Bridge | Pool |
| --- | --- | --- | --- |
| **Cô lập dữ liệu** | Tuyệt đối (vật lý) | Rất cao (Database/Schema riêng) | Logic (cột `tenant_id` + RLS) |
| **Ảnh hưởng Noisy Neighbor** | Không (tài nguyên tách rời) | Thấp đến trung bình | Cao (cần Rate Limit theo từng Tenant) |
| **Chi phí hạ tầng & vận hành** | Rất cao | Trung bình | Thấp nhất, tối ưu biên lợi nhuận SaaS |
| **Độ khó khi migrate Schema DB** | Rất khó (phải chạy trên N DB) | Trung bình | Đơn giản (chạy 1 lần duy nhất) |
| **Phù hợp với** | Ngân hàng, Y tế, Chính phủ (Enterprise) | Khách hàng doanh nghiệp vừa & lớn | SaaS số lượng lớn (hàng nghìn Tenant) |

*(Trong thực tế, nhiều hệ thống kết hợp theo gói cước: khách hàng tiêu chuẩn chạy mô hình **Pool**, còn khách hàng doanh nghiệp trả phí cao được cấp cụm **Silo** riêng).*

### Hai nguyên tắc sống còn khi triển khai Multi-Tenant (đặc biệt ở Pool Model)

**1. Xác định Tenant từ nguồn tin cậy (Tenant Context Resolution)**

* **Cấm tuyệt đối** việc lấy `tenant_id` từ JSON Body hoặc Query Parameter do Client tự gửi lên (kẻ xấu có thể sửa `"tenant_id": "company_b"` để đánh cắp dữ liệu).
* `tenant_id` phải được trích xuất từ **nguồn đã được xác thực mật mã**: trường `tid` bên trong **JWT** sau khi kiểm tra chữ ký, hoặc từ tên miền phụ đã được API Gateway chuẩn hóa qua `X-Tenant-Host` và đối chiếu khớp với quyền thành viên của người dùng.
* Sau khi xác định, gắn chặt `tenant_id` vào ngữ cảnh luồng xử lý (như `context.Context` trong Go hoặc `AsyncLocalStorage` trong Node.js) và truyền nhất quán qua **gRPC Metadata** xuống tầng dưới.

**2. Chống rò rỉ dữ liệu liên Tenant bằng PostgreSQL RLS (Row-Level Security)**
Ở mô hình **Pool**, nỗi ám ảnh lớn nhất của Backend Engineer là chỉ cần một lập trình viên **quên viết `WHERE tenant_id = $1**` trong 1 câu SQL giữa hàng nghìn truy vấn, toàn bộ hóa đơn của Công ty A sẽ lộ sang Công ty B. Giải pháp chuẩn Production là đẩy rào chắn xuống thẳng tầng Database bằng **Row-Level Security (RLS)**:

```sql
-- 1. Bật RLS và ép áp dụng cho cả chủ sở hữu bảng (FORCE)
ALTER TABLE invoices ENABLE ROW LEVEL SECURITY;
ALTER TABLE invoices FORCE ROW LEVEL SECURITY;

-- 2. Chính sách cô lập: chỉ nhìn thấy dòng khớp đúng tenant hiện tại
-- Tham số 'true' giúp trả về NULL nếu quên thiết lập biến phiên -> so sánh ra FALSE (Fail-Closed)
CREATE POLICY tenant_isolation_policy ON invoices
  USING (tenant_id = current_setting('app.current_tenant_id', true)::uuid);

```

Ở mỗi Transaction trong ứng dụng, tầng Repository chỉ cần chạy `SET LOCAL app.current_tenant_id = '...';` trước khi thực thi truy vấn. Kể cả khi câu lệnh `SELECT * FROM invoices` quên viết điều kiện `WHERE`, PostgreSQL vẫn tự động lọc đúng dữ liệu của Tenant đó — và nếu quên cả lệnh `SET LOCAL`, truy vấn trả về **0 dòng** thay vì trả toàn bộ bảng.

---

## 2. Phân quyền RBAC Fail-Closed

**RBAC (Role-Based Access Control)** là mô hình phân quyền gán tập quyền hạn (**Permissions** như `invoice:read`, `invoice:approve`) cho các vai trò (**Roles** như `VIEWER`, `ACCOUNTANT`, `ADMIN`), sau đó gán vai trò cho người dùng.

### RBAC trong Multi-Tenant: Quyền phải gắn chặt với phạm vi Tenant

Trong hệ thống đa khách thuê, vai trò **không tồn tại toàn cục** mà luôn mang tính cục bộ theo từng Tenant (**Tenant-Scoped RBAC**):

* Một tài khoản duy nhất (ví dụ `user_42`) có thể giữ vai trò `ADMIN` tại **Công ty A**, nhưng đồng thời chỉ là `VIEWER` tại **Công ty B**.
* Do đó, câu hỏi phân quyền đúng không phải là *"user_42 có phải ADMIN không?"*, mà là: ***"user_42 có quyền `invoice:approve` TRONG PHẠM VI `tenant_a` và tài nguyên mục tiêu có thực sự thuộc `tenant_a` không?"***

### Nguyên tắc Fail-Closed (Default Deny — Mặc định từ chối)

**Fail-Closed** trong phân quyền thiết lập hai quy tắc bất di bất dịch:

1. **Mặc định từ chối (Explicit Allow, Implicit Deny):** Mọi hành động đều bị chặn với mã `403 Forbidden` trừ khi tìm thấy một luật cho phép khớp rõ ràng với `(user, tenant, permission, resource)`.
2. **Đóng cổng khi gặp lỗi kỹ thuật:** Nếu dịch vụ kiểm tra quyền (như **OPA — Open Policy Agent**, Redis cache quyền hạn, hoặc Database phân quyền) bị **Timeout, mất kết nối, trả về `null/undefined` hoặc lỗi phân tích cú pháp**, Middleware bắt buộc **ngắt luồng ngay lập tức** (trả `403` hoặc `503`), tuyệt đối không bao giờ nuốt lỗi rồi cho request đi tiếp.

### Ba lỗi lập trình âm thầm phá vỡ nguyên tắc Fail-Closed

* **Quên gắn Middleware bảo vệ cho API mới:** Nếu bạn bảo vệ API bằng cách gắn thủ công `@RequirePermission(...)` lên từng controller, chỉ cần một dev tạo endpoint mới và quên gắn decorator đó, API sẽ lập tức mở công khai. *Cách đúng:* Bật **Global Authorization Guard mặc định chặn mọi route**; những endpoint thực sự công khai (như `/health`, `/login`) phải tự khai báo tường minh bằng `@Public()`.
* **Kiểm tra bằng danh sách chặn (Denylist):** Viết `if (user.role !== 'GUEST') allow()` sẽ tự động cấp quyền cho mọi vai trò mới sinh ra trong tương lai (như `AUDITOR` hoặc `READ_ONLY_BOT`). Luôn kiểm tra bằng danh sách cho phép (**Allowlist**) theo từng quyền nguyên tử (`permissions.has('invoice:approve')`).
* **Giá trị dự phòng sai khi bắt lỗi:** Viết `try { return await opa.evaluate(input); } catch { return true; }` để "tránh ảnh hưởng người dùng khi OPA lỗi" là lỗ hổng bảo mật nghiêm trọng. Trong khối `catch`, hàm phân quyền luôn phải trả về `false` hoặc ném ngoại lệ chặn request.

```typescript
// Middleware phân quyền Tenant-Scoped RBAC theo nguyên tắc Fail-Closed
async function enforceRbacFailClosed(
  ctx: RequestContext,
  requiredPermission: string,
  targetTenantId: string
): Promise<void> {
  // 1. Chặn ngay nếu thiếu ngữ cảnh xác thực hoặc lệch Tenant (Cross-Tenant check)
  if (!ctx.userId || !ctx.tenantId || ctx.tenantId !== targetTenantId) {
    throw new ForbiddenError('TENANT_MISMATCH_OR_UNAUTHENTICATED');
  }

  try {
    // 2. Truy vấn Policy Engine (VD: OPA / Redis RBAC) với Timeout ngắn
    const decision = await policyClient.evaluate({
      userId: ctx.userId,
      tenantId: ctx.tenantId,
      permission: requiredPermission,
    });

    // 3. Explicit Allow: chỉ cho qua khi kết quả là boolean true tuyệt đối
    if (decision?.allow !== true) {
      throw new ForbiddenError(`MISSING_PERMISSION:${requiredPermission}`);
    }
  } catch (err) {
    if (err instanceof ForbiddenError) throw err;
    // 4. FAIL-CLOSED: Lỗi mạng / Timeout tại Policy Engine -> Chặn đứng, không bao giờ cho qua
    logger.error('Policy evaluation failed - enforcing fail-closed', { err });
    throw new ServiceUnavailableError('AUTHORIZATION_UNAVAILABLE');
  }
}

```

---

## 3. S2S Delegation (Ủy quyền dịch vụ-tới-dịch vụ)

Giả sử `user_42` (thuộc `tenant_a`, có quyền `orders:create` và `billing:charge`) gọi `Order Service` để đặt hàng. Để hoàn tất quy trình, `Order Service` phải gọi tiếp sang `Billing Service` qua gRPC để trừ tiền. Câu hỏi đặt ra: **`Order Service` sẽ mang "giấy tờ" gì khi gọi sang `Billing Service`?**

### Tại sao hai cách làm phổ biến ở dự án nhỏ lại nguy hiểm?

1. **Dùng tài khoản Service Account toàn quyền (Client Credentials / God Token):**
`Order Service` tự đăng nhập bằng `client_id/client_secret` riêng của nó với quyền sửa dữ liệu của mọi Tenant để gọi `Billing Service`.
* *Hậu quả 1 — Lỗ hổng Confused Deputy (Phó tướng bị lừa):* `Billing Service` chỉ thấy `Order Service` có quyền tối cao đang gọi tới. Nếu `Order Service` dính một lỗi nhỏ ở bước kiểm tra đầu vào, người dùng ở `tenant_b` có thể lừa `Order Service` dùng quyền tối cao đó để trừ tiền hoặc đọc hóa đơn của `tenant_a`.
* *Hậu quả 2 — Mù kiểm toán (Broken Audit Trail):* Nhật ký hệ thống của `Billing Service` chỉ ghi *"order-service đã thực hiện giao dịch"*, không biết người dùng thật nào đã bấm nút.


2. **Chuyển tiếp nguyên xi Token gốc của User (Token Passthrough):**
`Order Service` lấy nguyên chuỗi JWT mà Client gửi tới rồi kẹp vào gRPC gửi thẳng sang `Billing Service`.
* *Hậu quả:* Vi phạm nguyên tắc giới hạn đối tượng (**Audience `aud**`) và nguyên tắc **Đặc quyền tối thiểu (Least Privilege)**. Nếu `Order Service` (hoặc một dịch vụ phụ bị tấn công) cầm trong tay JWT quyền lực của một `ADMIN`, kẻ tấn công có thể tái sử dụng token đó để gọi sang bất kỳ dịch vụ nhạy cảm nào khác (`HR Service`, `Delete Account API`) ngoài phạm vi công việc của `Order Service`.



### Giải pháp chuẩn công nghiệp: S2S Delegation với OAuth 2.0 Token Exchange (RFC 8693)

**S2S Delegation** (hay còn gọi là mô hình **On-Behalf-Of — OBO**) cho phép `Order Service` hành động **nhân danh người dùng cuối** nhưng với **danh tính minh bạch của cả hai bên** và **quyền hạn được thu hẹp đúng mức tối thiểu**.

Quy trình chuẩn theo **RFC 8693 (OAuth 2.0 Token Exchange)** diễn ra qua 4 bước:

1. `Order Service` gửi yêu cầu `POST /token` tới `Auth Service` (kèm xác thực riêng của dịch vụ qua **mTLS** hoặc Client Assertion) với `grant_type=urn:ietf:params:oauth:grant-type:token-exchange`:
* `subject_token`: JWT hiện tại của `user_42`.
* `audience`: `billing-service` (chỉ định đích danh dịch vụ sắp gọi).
* `scope`: `billing:charge` (thu hẹp quyền — **Scope Downscoping** — lược bỏ các quyền không liên quan như `orders:delete` hay `billing:refund`).


2. `Auth Service` kiểm tra hai điều kiện: `user_42` thực sự có quyền `billing:charge` trong `tenant_a`, **VÀ** `Order Service` được phép ủy quyền gọi sang `Billing Service` với scope đó.
3. `Auth Service` cấp một **Delegated JWT** sống rất ngắn (30–60 giây) chứa đồng thời danh tính người dùng (`sub`), khách thuê (`tid`) và danh tính dịch vụ đang gọi thay (`act` — Actor Claim):

```json
{
  "iss": "https://auth.acme.vn",
  "sub": "user_42",
  "tid": "tenant_a",
  "aud": "billing-service",
  "scope": "billing:charge",
  "act": {
    "sub": "spiffe://prod/ns/core/sa/order-service"
  },
  "exp": 1796024160
}

```

*(Nếu `Billing Service` cần gọi tiếp sang `Ledger Service`, nó thực hiện thêm một lượt Token Exchange; trường `act` có thể lồng nhau thành chuỗi để giữ trọn vẹn vết ủy quyền `user_42 → order-service → billing-service`).*

4. Khi nhận yêu cầu gRPC kèm **Delegated JWT** (trên kênh mã hóa **mTLS**), `Billing Service` thực hiện kiểm tra kép theo tinh thần **Fail-Closed**:
* Xác nhận `aud == "billing-service"` và `act.sub` khớp với chứng chỉ mTLS của `order-service`.
* Kiểm tra quyền hiệu lực là **phần giao (Intersection)**: cả `user_42` lẫn `order-service` đều phải được phép thực thi `billing:charge` trong `tenant_a`.
* Ghi Audit Log đầy đủ: *"order-service đã thực hiện `billing:charge` thay mặt `user_42` thuộc `tenant_a`"* và đặt `app.current_tenant_id = 'tenant_a'` xuống PostgreSQL RLS.



### Bảng so sánh 3 mô hình giao tiếp bảo mật giữa các Microservices

| Tiêu chí | Client Credentials (Service Account) | Token Passthrough (Chuyển tiếp nguyên JWT) | S2S Delegation (RFC 8693 Token Exchange) |
| --- | --- | --- | --- |
| **Nhận diện người dùng cuối (`sub`)** | Không (chỉ thấy tên Service) | Có | Có (`sub` + `tid`) |
| **Nhận diện dịch vụ trung gian (`act`)** | Có (chính là `sub`) | Không | Có (trường `act` minh bạch) |
| **Thu hẹp quyền (Downscoping) & `aud**` | Cố định theo Service (dễ quá quyền) | Không (mang nguyên quyền rộng của User) | **Có** (chỉ cấp đúng `scope` và `aud` đích) |
| **Chống lỗi Confused Deputy** | Kém | Trung bình | **Rất cao** (kiểm tra giao quyền User & Service) |
| **Chất lượng Audit Log** | Mất dấu người dùng cuối | Không biết đi qua Service trung gian nào | Đầy đủ cả chuỗi tác nhân (`sub` + `act`) |
| **Phù hợp với** | Cron Job, hệ thống nền không có User | Không khuyến nghị ở Production | Chuỗi gọi Microservices có ngữ cảnh User/Tenant |

*(Lưu ý phân biệt: **Delegation** luôn giữ rõ trường `act` để dịch vụ đích biết Service A đang thay mặt User; ngược lại, **Impersonation** để Service A đóng giả hoàn toàn thành User mà không có `act` — chỉ nên hạn chế trong công cụ hỗ trợ kỹ thuật có ghi log giám sát đặc biệt).*

---

## 4. Mô phỏng tương tác: Chuỗi bảo vệ Multi-Tenant + RBAC Fail-Closed + S2S Delegation

Bạn có thể chuyển đổi qua 4 kịch bản thực chiến trong sơ đồ dưới đây (**Luồng chuẩn**, **Tấn công Cross-Tenant**, **Kiểm thử RBAC Fail-Closed khi lỗi hệ thống**, và **Chặn lạm quyền S2S Confused Deputy**) rồi đi từng bước để quan sát biến đổi của JWT (`sub`, `tid`, `aud`, `act`, `scope`), quyết định của Policy Engine và rào chắn PostgreSQL RLS:

---

---

Khi ghép ba mảnh ghép này lại với nhau, mỗi request trong hệ thống Microservices đa khách thuê luôn được bảo vệ theo chiều sâu: `API Gateway` khóa chặt danh tính `tid` từ nguồn tin cậy, `RBAC Fail-Closed` đảm bảo không có hành động nào lọt qua khi thiếu quyền hoặc khi Policy Engine lỗi, `S2S Delegation` thu hẹp phạm vi và giữ rõ dấu vết `sub` + `act` qua từng bước gọi gRPC, và `PostgreSQL RLS` đóng vai trò chốt chặn cuối cùng không cho dữ liệu của Tenant này chạm sang Tenant khác.
