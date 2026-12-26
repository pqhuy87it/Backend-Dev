**Vault** (trong môi trường backend/DevOps thường chỉ **HashiCorp Vault**) là một hệ thống **quản lý bí mật (Secrets Management)** và cấu hình nhạy cảm tập trung — hãy hình dung nó như một **két sắt kỹ thuật số** dùng chung cho toàn bộ các service.

Thay vì viết cứng (hardcode) mật khẩu database, API key, JWT secret, chứng chỉ bảo mật hay địa chỉ kết nối nội bộ vào source code hoặc đẩy file `.env` lên Git (rất dễ rò rỉ), toàn bộ các thông tin này được cất trong Vault ở dạng **đã mã hóa**, phân quyền truy cập chặt chẽ và ghi log mọi thao tác.

---

## Tại sao sửa BFF hoặc gRPC lại phải khai báo ở Vault?

Ở nhiều hệ thống microservices thực tế, Vault không chỉ chứa mật khẩu mà thường đóng vai trò là **kho chứa biến môi trường (environment variables)** tập trung cho từng service trên từng môi trường (Dev, Staging, Production). Khi bạn sửa project **BFF (Backend for Frontend)** hoặc **gRPC**, có 4 lý do phổ biến khiến tech lead yêu cầu bạn phải khai báo thêm ở Vault:

* **Thêm kết nối tới gRPC service mới hoặc đổi cấu hình gọi:** BFF đóng vai trò tổng hợp dữ liệu từ nhiều gRPC service phía sau. Nếu bạn vừa code thêm logic để BFF gọi sang một service mới (ví dụ `order-grpc`), BFF cần biết địa chỉ host/port (`ORDER_GRPC_ADDR`), cấu hình timeout hoặc API key nội bộ. Những giá trị này khác nhau giữa máy local, Staging và Production nên thường được quản lý trên Vault.
* **Thông tin xác thực và bảo mật giao tiếp (Auth / TLS):** Giao tiếp giữa BFF và gRPC thường cần chuỗi bí mật dùng chung (Internal Secret, JWT signing key) hoặc chứng chỉ mã hóa đường truyền (TLS/mTLS). Nếu một bên thêm hoặc đổi khóa mà không cập nhật trên Vault, cuộc gọi gRPC sẽ bị từ chối ngay lập tức (`Unauthenticated`).
* **Thêm tài nguyên hạ tầng mới trong gRPC service:** Khi sửa gRPC service có phát sinh kết nối tới database mới, Redis, Kafka hoặc dịch vụ bên thứ ba (thanh toán, gửi mail), các thông số như `DB_PASSWORD`, `REDIS_URI`, `WEBHOOK_SECRET` tuyệt đối không được commit lên Git mà phải khai báo trên Vault.
* **Tránh lỗi "chạy ngon ở máy local nhưng chết trên server":** Ở máy cá nhân, bạn thường tự thêm biến mới vào file `.env` để chạy thử. Khi đẩy code lên server, file `.env` đó bị bỏ qua (`.gitignore`), còn server sẽ kéo biến môi trường từ Vault về. Nếu code đọc một biến mới (ví dụ `os.Getenv("NEW_FEATURE_KEY")`) mà bạn quên khai báo trên Vault, service thường sẽ crash lúc khởi động hoặc chạy sai logic.

---

## Kiến trúc bên trong của Vault

Sơ đồ dưới đây mô tả các thành phần cốt lõi giúp Vault vừa lưu trữ được dữ liệu vừa đảm bảo an toàn khi hàng chục service truy cập cùng lúc:

Cách các khối trong sơ đồ phối hợp với nhau:

* **HTTP/S API:** Mọi giao tiếp vào Vault (từ giao diện web của lập trình viên, dòng lệnh CLI hay từ các service backend) đều đi qua cổng API này.
* **Barrier (Hàng rào mã hóa):** Toàn bộ dữ liệu trước khi đi ra **Storage Backend** (nơi lưu trữ vật lý) đều bị mã hóa khi đi qua lớp Barrier này. Ngay cả khi kẻ tấn công lấy trộm được dữ liệu trong Storage Backend, họ cũng không đọc được nếu không mở khóa (unseal) được Vault.
* **Auth Method & Token Store:** Xác minh danh tính người hoặc service gọi vào (ví dụ đăng nhập qua tài khoản công ty, hoặc Pod Kubernetes tự xác thực bằng ServiceAccount), sau đó cấp một **Token** tạm thời.
* **Policy Store:** Kiểm tra xem Token đó có quyền đọc/ghi vào đường dẫn nào. Ví dụ: service `bff` chỉ được đọc thư mục cấu hình của `bff`, không thể đọc trộm mật khẩu database của `payment-grpc`.
* **Path Routing & Secret Engine:** Điều hướng yêu cầu đến đúng nơi chứa dữ liệu. Loại phổ biến nhất mà lập trình viên backend hay thao tác là **KV (Key-Value) Secret Engine** — hoạt động giống các cặp `KEY=VALUE` trong file `.env`, được tổ chức theo đường dẫn như `secret/staging/bff` hoặc `secret/prod/order-grpc`.
* **Expiration Mgr. & Audit Device:** Quản lý thời hạn sống (TTL) của các token/mật khẩu tạm thời (Dynamic Secrets) và ghi lại toàn bộ lịch sử truy cập (ai đã xem, sửa, xóa biến nào vào lúc mấy giờ) để phục vụ kiểm tra bảo mật.

---

## Luồng làm việc thực tế khi bạn sửa BFF hoặc gRPC

Trong hầu hết các dự án backend hiện đại (đặc biệt khi chạy trên Docker/Kubernetes), vòng đời từ lúc bạn thêm một biến cấu hình cho đến khi service chạy được trên server thường diễn ra theo trình tự sau:

1. **Thêm biến mới vào code và file cấu hình local:**
Khai báo biến cần dùng trong source code (đọc từ biến môi trường hoặc file config) và điền giá trị test vào file `.env` trên máy cá nhân để chạy thử. Không commit giá trị thật lên Git (chỉ cập nhật tên biến mẫu vào `.env.example` nếu dự án có quy ước này).


2. **Khai báo Key-Value tương ứng trên Vault:** Cần làm đủ cho từng môi trường bạn định deploy (Dev, Staging, Prod).
Mở giao diện Vault (hoặc dùng CLI/script theo quy trình team), tìm đúng **Path** của project BFF hoặc gRPC đó và thêm cặp `Key` – `Value` tương ứng cho môi trường đó.


3. **Service khởi chạy và xác thực với Vault:**
Khi CI/CD deploy bản code mới lên server, hệ thống hạ tầng (thường qua Vault Agent, External Secrets Operator hoặc SDK trong code) sẽ gửi thông tin định danh tới **Auth Method** của Vault để đổi lấy một **Token**.


4. **Vault kiểm tra Policy và cấp cấu hình:**
Vault đối chiếu Token với **Policy Store**. Nếu hợp lệ, Vault giải mã dữ liệu qua **Barrier** và bơm (inject) các cặp `Key-Value` vào làm biến môi trường hoặc file cấu hình cho container BFF/gRPC.


5. **Service khởi động và kết nối bình thường:**
Ứng dụng BFF/gRPC đọc được đầy đủ địa chỉ gRPC, secret và thông số kết nối từ môi trường rồi sẵn sàng nhận request.


---

## Những lỗi người mới hay gặp khi làm việc với Vault

| Tình huống hay gặp | Nguyên nhân | Cách phòng tránh |
| --- | --- | --- |
| **Deploy lên Staging bị crash** | Chỉ mới thêm biến vào `.env` ở local hoặc mới thêm ở path `dev` trên Vault mà quên path `staging`/`prod`. | Luôn rà soát danh sách biến mới thêm trong Pull Request trước khi merge. |
| **Đã sửa trên Vault nhưng app vẫn dùng giá trị cũ** | Phần lớn service chỉ nạp biến môi trường **một lần lúc khởi động**; đổi trên Vault không tự cập nhật ngay vào app đang chạy (trừ khi team có cài cơ chế auto-reload). | Sau khi sửa giá trị trên Vault, cần **restart / rollout lại** service (hoặc Pod) để nạp cấu hình mới. |
| **Code đọc ra chuỗi rỗng (`""`)** | Sai chính tả tên Key (thừa khoảng trắng, sai hoa/thường như `GRPC_USER_ADDR` vs `GRPC_USERS_ADDR`) hoặc đặt nhầm đường dẫn (Path). | Copy trực tiếp tên Key từ code dán sang Vault và kiểm tra kỹ tên môi trường/service trên Path. |
| **Sửa nhầm giá trị của đồng nghiệp** | Ghi đè cấu hình trực tiếp mà không kiểm tra phiên bản cũ. | Tận dụng tính năng **Versioning** (KV v2) của Vault để xem lịch sử thay đổi và khôi phục (rollback) nếu lỡ tay sửa sai. |

Khi mới vào dự án, bạn nên mở thử Vault ở môi trường **Dev** (nếu đã được cấp quyền đọc) để xem team đang đặt tên Path cho BFF và các gRPC service theo quy ước nào — nhìn trực tiếp cấu trúc thư mục và các cặp Key-Value thật của công ty sẽ giúp bạn khớp ngay lý thuyết với thực tế.
