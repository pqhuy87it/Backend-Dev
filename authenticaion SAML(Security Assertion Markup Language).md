**SAML (Security Assertion Markup Language — phiên bản chuẩn hiện nay là SAML 2.0)** là giao thức mở dựa trên **XML** cho phép trao đổi dữ liệu xác thực và phân quyền giữa các hệ thống độc lập nhằm triển khai **Single Sign-On (SSO)**. Trong kiến trúc Backend hiện đại, dù **OpenID Connect (OIDC)** gọn nhẹ hơn và thống trị mảng ứng dụng người tiêu dùng lẫn Mobile App, SAML 2.0 vẫn là chuẩn bắt buộc trong thế giới **B2B Enterprise SaaS** vì hạ tầng quản trị danh tính doanh nghiệp (Microsoft Entra ID / Azure AD, Okta, Ping Identity, ADFS, Google Workspace) dựa chặt vào chuẩn này.

---

## 1. Ba thực thể cốt lõi & Vòng tin cậy (Circle of Trust)

SAML hoạt động hoàn toàn theo cơ chế **ủy thác tin cậy một chiều qua trình duyệt (Front-channel)**: máy chủ ứng dụng của bạn không cần kết nối mạng trực tiếp với máy chủ xác thực của khách hàng trong lúc đăng nhập. Hệ thống gồm 3 bên:

* **User (Principal / Browser):** Người dùng cuối thao tác qua trình duyệt web — đóng vai trò "người đưa thư" chuyển các gói XML mã hóa qua lại giữa hai hệ thống.
* **Service provider (SP):** Ứng dụng Backend / nền tảng SaaS của bạn (nơi cung cấp dịch vụ và cần biết người dùng là ai).
* **Identity provider (IdP):** Hệ thống lưu trữ danh tính và mật khẩu của doanh nghiệp khách hàng (ví dụ Okta hoặc Microsoft Entra ID của Công ty A).

### Thiết lập niềm tin trước khi chạy: SAML Metadata XML

Để SP tin tưởng một gói XML do trình duyệt gửi tới thực sự đến từ IdP của khách hàng (chứ không phải do kẻ tấn công tự tạo), quản trị viên hai bên trao đổi trước tệp cấu hình **SAML Metadata XML** chứa 4 thông tin cố định:

1. **`EntityID`:** Mã định danh duy nhất của SP và IdP (thường có dạng URI).
2. **`SSO URL` (của IdP):** Đường dẫn SP sẽ chuyển hướng người dùng sang để đăng nhập.
3. **`ACS URL` — Assertion Consumer Service (của SP):** Endpoint `POST` trên Backend của bạn (ví dụ `[https://api.saas.vn/auth/saml/acs](https://api.saas.vn/auth/saml/acs)`) dùng để hứng kết quả xác thực từ IdP.
4. **Chứng chỉ công khai X.509 (`X509Certificate`):** IdP dùng **Private Key** để ký gói dữ liệu XML; Backend của bạn lưu **Public Certificate** của từng Tenant để xác minh chữ ký số.

---

## 2. Luồng hoạt động chuẩn: SP-Initiated SSO

Trong thực tế có hai kiểu khởi tạo phiên đăng nhập SAML là **SP-Initiated** (người dùng vào thẳng trang của bạn trước) và **IdP-Initiated** (người dùng bấm biểu tượng ứng dụng trên bảng điều khiển Okta/Entra ID). Luồng chuẩn và an toàn hơn là **SP-Initiated**, diễn ra qua 6 bước như sơ đồ dưới đây:

---

---

1. **`Access request` (`User` → `Service provider`):** Người dùng truy cập tài nguyên bảo vệ trên hệ thống của bạn (ví dụ `[https://corp-a.saas.vn/invoices/101](https://corp-a.saas.vn/invoices/101)`) khi chưa có phiên đăng nhập. Backend nhận diện Tenant là `corp-a` và tra cấu hình IdP tương ứng.
2. **`AuthnRequest redirect` (`Service provider` → `User`):** SP tạo một gói XML **`AuthnRequest`** (gắn một mã `ID` ngẫu nhiên duy nhất, lưu lại để đối chiếu sau), nén DEFLATE, mã hóa Base64 và trả về mã chuyển hướng `302 Found` trỏ sang `SSO URL` của IdP (gọi là **HTTP-Redirect Binding**). Kèm theo đó là tham số **`RelayState`** lưu đường dẫn đích `/invoices/101`.
3. **`Authentication` (`User` → `Identity provider`):** Trình duyệt tự động đi sang `Identity provider`. Nếu người dùng chưa đăng nhập vào mạng công ty, IdP yêu cầu xác thực (Mật khẩu, Passkey, MFA). Nếu họ đã đăng nhập vào ứng dụng nội bộ khác trước đó, IdP bỏ qua màn hình nhập mật khẩu ngay lập tức (SSO).
4. **`SAML assertion` (`Identity provider` → `User`):** IdP tạo gói XML **`SAMLResponse`** chứa **SAML Assertion** (thông tin danh tính, email, nhóm quyền), ký điện tử bằng Private Key của IdP, mã hóa Base64 và trả về trình duyệt một trang HTML chứa biểu mẫu ẩn tự động gửi (Auto-submit Form).
5. **`Assertion delivery` (`User` → `Service provider`):** Trình duyệt tự động bắn lệnh **`POST`** chứa `SAMLResponse` và `RelayState` vào `ACS URL` trên Backend của bạn (gọi là **HTTP-POST Binding**, vì kích thước XML có thể lên tới vài chục KB, vượt giới hạn độ dài URL).
6. **`Resource access` (`Service provider` → `User`):** SP xác minh chữ ký XML bằng X.509 Certificate của Tenant `corp-a`, kiểm tra các điều kiện hợp lệ, thiết lập phiên đăng nhập cục bộ (ví dụ `HttpOnly Session Cookie` hoặc đổi sang `Internal JWT`), rồi điều hướng người dùng về đúng `/invoices/101` theo `RelayState`.

> **Cảnh báo với IdP-Initiated SSO:** Ở luồng IdP-Initiated, bước 1 và 2 bị bỏ qua — IdP tự sinh và đẩy thẳng `SAMLResponse` vào `ACS URL` mà không có `AuthnRequest` trước đó. Vì thiếu mã đối chiếu `InResponseTo`, luồng này dễ bị tổn thương trước tấn công **Login CSRF** và giả mạo phiên. Nếu khách hàng doanh nghiệp bắt buộc dùng nút bấm từ cổng Okta/Entra ID, giải pháp an toàn hơn là cấu hình nút đó thành **Bookmark URL** trỏ về trang khởi tạo SP-Initiated của bạn thay vì bắn thẳng Assertion vào `ACS URL`.

---

## 3. Giải phẫu một SAML Assertion (XML)

Bên trong `SAMLResponse` có một hoặc nhiều khối `<Assertion>` — đây là "tờ giấy xác nhận danh tính" tương đương `ID Token` bên OIDC. Một Assertion chuẩn có thể chứa 3 loại khẳng định: **Authentication Statement** (xác nhận thời điểm và phương thức đăng nhập như MFA), **Attribute Statement** (họ tên, email, phòng ban, nhóm quyền để ánh xạ vào RBAC), và **Authorization Decision Statement** (ít dùng trong thực tế).

```xml
<saml:Assertion ID="_a75adf55-01d7-40cc-929f" IssueInstant="2026-11-30T16:40:00Z" Version="2.0">
  <!-- 1. Bên phát hành: phải khớp chính xác EntityID của IdP thuộc Tenant này -->
  <saml:Issuer>https://idp.corp-a.com/sso</saml:Issuer>

  <!-- 2. Chữ ký số XMLDSig (ký trên Assertion và/hoặc toàn bộ Response) -->
  <ds:Signature>
    <ds:SignedInfo>
      <ds:Reference URI="#_a75adf55-01d7-40cc-929f">...</ds:Reference>
    </ds:SignedInfo>
    <ds:SignatureValue>MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8A...</ds:SignatureValue>
  </ds:Signature>

  <!-- 3. Chủ thể người dùng và ràng buộc đích nhận -->
  <saml:Subject>
    <saml:NameID Format="urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress">
      huy.pham@corp-a.com
    </saml:NameID>
    <saml:SubjectConfirmation Method="urn:oasis:names:tc:SAML:2.0:cm:bearer">
      <saml:SubjectConfirmationData
        InResponseTo="_req_88921a"
        NotOnOrAfter="2026-11-30T16:45:00Z"
        Recipient="https://api.saas.vn/auth/saml/acs" />
    </saml:SubjectConfirmation>
  </saml:Subject>

  <!-- 4. Điều kiện hiệu lực về thời gian và phạm vi hệ thống -->
  <saml:Conditions NotBefore="2026-11-30T16:39:30Z" NotOnOrAfter="2026-11-30T16:45:00Z">
    <saml:AudienceRestriction>
      <saml:Audience>https://api.saas.vn/saml/metadata</saml:Audience>
    </saml:AudienceRestriction>
  </saml:Conditions>

  <!-- 5. Thuộc tính người dùng dùng để map vào Tenant-Scoped RBAC -->
  <saml:AttributeStatement>
    <saml:Attribute Name="groups">
      <saml:AttributeValue>finance_approvers</saml:AttributeValue>
      <saml:AttributeValue>engineering</saml:AttributeValue>
    </saml:Attribute>
  </saml:AttributeStatement>
</saml:Assertion>

```

**Danh sách kiểm tra bắt buộc phía Backend trước khi tin bất kỳ trường nào trong XML:**

* Xác minh chữ ký `<ds:Signature>` bằng đúng chứng chỉ X.509 của Tenant đó (tránh lấy chứng chỉ đính kèm sẵn bên trong gói XML do người gửi truyền lên).
* `Issuer` khớp tuyệt đối với `EntityID` của IdP đã đăng ký cho Tenant hiện tại.
* `Audience` khớp chính xác với `EntityID` của hệ thống bạn, và `Recipient` khớp chính xác với `ACS URL`.
* Thời gian hiện tại nằm trong khoảng `NotBefore` đến `NotOnOrAfter` (cho phép dung sai lệch đồng hồ `Clock Skew` khoảng 30–60 giây).
* `InResponseTo` khớp với mã `AuthnRequest ID` mà Backend đã tạo và lưu trong Redis trước đó (rồi xóa ngay để chống tái sử dụng).
* Kiểm tra và lưu `Assertion ID` vào Redis với TTL tối thiểu bằng `NotOnOrAfter` để chặn dùng lại Assertion (**Replay Attack**).

---

## 4. SAML 2.0 vs. OpenID Connect & Tích hợp vào kiến trúc Microservices

| Tiêu chí | SAML 2.0 | OpenID Connect (OIDC) |
| --- | --- | --- |
| **Định dạng dữ liệu** | **XML** (nặng, phức tạp, ký bằng XMLDSig) | **JSON / JWT** (gọn nhẹ, ký bằng JWS) |
| **Kênh truyền tải** | Chủ yếu **Front-channel** (Browser Redirect & Form POST) | Kết hợp **Front-channel** (Auth Code) và **Back-channel** (POST `/token`) |
| **Ủy quyền gọi API** | **Không có** (chỉ làm Authentication / SSO) | **Có sẵn** nhờ lớp nền OAuth 2.0 (`Access Token` + `Scope`) |
| **Hỗ trợ Mobile App & SPA** | Kém (phải vòng qua trình duyệt web và dịch phiên) | Xuất sắc (hỗ trợ tự nhiên OAuth 2.0 + PKCE) |
| **Hệ sinh thái phổ biến** | Doanh nghiệp lớn (B2B SaaS, Okta, Microsoft Entra ID, Chính phủ) | Ứng dụng hiện đại, Consumer App, Microservices nội bộ |

### Cách đặt SAML đúng vị trí trong hệ thống Microservices & Mobile App

Một sai lầm kiến trúc rất lớn là cố gắng đẩy `SAML Assertion` (nặng hàng chục KB XML) đi xuyên suốt qua API Gateway xuống từng Microservice nội bộ. SAML **chỉ nên dừng lại ở lớp biên ngoài cùng** theo mô hình **Identity Broker (Protocol Translation)**:

```
[ Okta / Entra ID ] ──(SAML 2.0 XML)──▶ [ Auth Service / Identity Broker ]
                                            (Đóng vai trò SAML SP)
                                                      │
                     ┌────────────────────────────────┴────────────────────────────────┐
                     ▼ (Web: HttpOnly Session Cookie)                                  ▼ (Mobile: OIDC + PKCE)
               [ Web BFF ]                                                      [ Mobile App ]
                     │                                                                 │
                     └───────────────(Internal JWT + mTLS qua gRPC)────────────────────┘
                                                      │
                                                      ▼
                                        [ Core Microservices ]

```

1. **Identity Broker / Auth Service** (có thể tự tích hợp hoặc dùng Keycloak, Auth0, WorkOS, Dex) đóng vai trò **SAML SP** giao tiếp với IdP của các khách hàng doanh nghiệp.
2. Ngay khi xác minh `SAML Assertion` thành công tại `ACS URL`, hệ thống thực hiện **JIT Provisioning (Just-In-Time)** — tự động tạo hoặc cập nhật tài khoản và ánh xạ `groups` từ XML sang các vai trò **RBAC** trong `tenant_id` tương ứng. *(Với khách hàng doanh nghiệp lớn cần khóa tài khoản ngay khi nhân viên nghỉ việc mà không đợi họ đăng nhập lại, kết hợp thêm giao thức đồng bộ **SCIM 2.0**).*
3. Toàn bộ phần hệ thống phía sau (**API Gateway, Web BFF, Mobile App, Core Microservices**) vẫn chỉ làm việc duy nhất với **OIDC / JWT / HttpOnly Cookie** mà hoàn toàn không cần biết phía khách hàng đang dùng SAML 2.0.

---

## 5. Năm lỗ hổng bảo mật kinh điển của SAML ở Production

Do đặc thù xử lý định dạng XML cực kỳ phức tạp, hầu hết sự cố bảo mật nghiêm trọng của SAML đều xuất phát từ tầng phân tích cú pháp XML:

1. **XML Signature Wrapping (XSW):** Lỗ hổng nổi tiếng và nguy hiểm nhất của SAML. Một gói `SAMLResponse` hợp lệ có thể bị kẻ tấn công chỉnh sửa bằng cách di chuyển `<Assertion>` thật (vẫn giữ nguyên chữ ký số hợp lệ) sang một nhánh phụ khác trong cây XML, đồng thời nhét một `<Assertion>` giả mạo (ghi `NameID = admin@corp-a.com`, không có chữ ký) vào vị trí chính. Nếu thư viện kiểm tra chữ ký tìm theo ID tham chiếu thấy chữ ký đúng ở nhánh phụ, nhưng code nghiệp vụ lại dùng XPath kiểu `//Assertion[1]` để đọc email ở nhánh chính, kẻ tấn công chiếm trọn quyền Admin.
2. **XML External Entity (XXE):** Nếu bộ phân tích cú pháp XML trên Backend không tắt tính năng xử lý DTD và External Entities, kẻ tấn công có thể nhúng khai báo độc hại trong `SAMLResponse` để đọc tệp hệ thống (`/etc/passwd`) hoặc kích hoạt tấn công **SSRF** vào Cloud Metadata.
3. **XML Comment Injection:** Kẻ tấn công chèn bình luận XML vào giữa giá trị `NameID`, ví dụ `admin@corp-a.com<!--.evil.com-->`. Trong một số bộ parser cũ, tiến trình kiểm tra chữ ký chạy XML Canonicalization giữ nguyên chuỗi, nhưng bước đọc văn bản đầu tiên lại cắt cụt tại dấu `<!--` và coi người dùng là `admin@corp-a.com`.
4. **Cross-Tenant Assertion Mixing (trong Multi-Tenant SaaS):** Kẻ tấn công đăng ký một Tenant thử nghiệm `evil-tenant` trên hệ thống của bạn, tự cấu hình IdP riêng của hắn để ký Assertion mang email `ceo@corp-a.com`, rồi gửi vào một `ACS URL` dùng chung. **Cách chặn bắt buộc:** Mỗi Tenant phải có ranh giới `ACS URL` hoặc `EntityID` gắn chặt với `tenant_id`, đồng thời xác minh miền email (`Domain Verification`) của `NameID` phải nằm trong danh sách tên miền đã xác thực thuộc sở hữu của đúng Tenant đó.
5. **Open Redirect qua `RelayState`:** Vì `RelayState` đi qua trình duyệt và có thể bị kẻ tấn công thay đổi thành `[https://phishing.evil.example](https://phishing.evil.example)`, Backend tuyệt đối không được chuyển hướng mù quáng theo giá trị `RelayState` mà phải chỉ cho phép đường dẫn tương đối nội bộ (bắt đầu bằng `/`, không bắt đầu bằng `//`) hoặc đối chiếu với danh sách tên miền trắng.

> **Nguyên tắc triển khai thực chiến:** Không bao giờ tự viết tay bộ kiểm tra chữ ký XMLDSig hay Canonicalization. Trong hệ sinh thái Backend, hãy dùng các thư viện SAML đã qua kiểm toán bảo mật kỹ lưỡng (như `crewjam/saml` cho Go, `@node-saml/node-saml` cho Node.js, hoặc Spring Security SAML) — hoặc ủy thác hoàn toàn tầng SAML cho một **Identity Broker** chuyên dụng để giữ tầng Microservices cốt lõi sạch và an toàn.
