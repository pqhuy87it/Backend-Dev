**`kubectl`** (viết tắt của *Kubernetes Control*) là công cụ dòng lệnh (CLI) chính thức dùng để giao tiếp, triển khai, giám sát và gỡ lỗi mọi tài nguyên bên trong một cụm **Kubernetes**.

Về mặt bản chất kỹ thuật, **`kubectl` là một REST HTTP/HTTPS Client chuyên biệt** (viết bằng Go). Nó không bao giờ SSH trực tiếp vào các máy chủ Worker, không kết nối thẳng vào cơ sở dữ liệu `etcd` hay tự khởi chạy container. Mọi thao tác bạn gõ trên terminal đều được `kubectl` dịch thành các yêu cầu HTTP gửi tới duy nhất một điểm đầu mối là **`API Server`**.

---

---

Như minh họa trong sơ đồ trên, **`Lập trình viên`** thông qua **`kubectl`** chỉ nói chuyện trực tiếp với **`API Server`** nằm trong khối **`Master`** (Control Plane). Sau khi trạng thái mới được lưu xuống **`etcd`**, các thành phần nền gồm **`Controller Manager`**, **`Scheduler`** và tác nhân **`kubelet`** trên từng nút **`Worker`** sẽ tự quan sát thay đổi từ `API Server` để chỉ đạo **`Container Run Time`** tạo Pod và **`kube-proxy`** định tuyến mạng.

## 1. Cơ chế hoạt động bên dưới (Under the Hood)

Hiểu rõ 3 bước xử lý bên trong `kubectl` giúp bạn gỡ lỗi cực nhanh khi gặp sự cố phân quyền, chứng chỉ TLS hoặc cấu hình sai môi trường:

### ① Đọc tệp `kubeconfig` (`~/.kube/config`) để định vị cụm đích

Trước khi gửi bất kỳ yêu cầu nào, `kubectl` đọc tệp cấu hình YAML mặc định tại `~/.kube/config` (hoặc biến môi trường `KUBECONFIG`). Tệp này gồm 3 khối dữ liệu độc lập cho phép một máy trạm điều khiển an toàn nhiều môi trường (Local, Staging, Production):

* **`clusters`:** Địa chỉ HTTPS của `API Server` và chứng chỉ gốc CA (`certificate-authority-data`) để xác minh danh tính máy chủ.
* **`users`:** Thông tin xác thực của người dùng (cặp chứng chỉ X.509 mTLS, OIDC JWT Token, hoặc lệnh `exec` gọi AWS/GCP CLI lấy token tạm thời).
* **`contexts`:** Bộ ánh xạ kết hợp **`1 cluster + 1 user + 1 namespace mặc định`**. Trường `current-context` quyết định lệnh `kubectl` sắp gõ sẽ bắn vào cụm nào.

### ② Dịch lệnh CLI thành HTTP Request chuẩn tới `API Server`

Mọi lệnh `kubectl` thực chất đều ánh xạ trực tiếp sang các phương thức HTTP REST chuẩn:

* `kubectl get pods` → `GET /api/v1/namespaces/default/pods`
* `kubectl delete pod order-svc-7b9d` → `DELETE /api/v1/namespaces/default/pods/order-svc-7b9d`
* `kubectl apply -f deploy.yaml` → `PATCH /apis/apps/v1/namespaces/prod/deployments/order-svc`
* `kubectl logs -f` / `kubectl exec -it` / `kubectl port-forward` → Mở kết nối HTTP Streaming hoặc nâng cấp sang WebSocket (hoặc SPDY ở bản cũ) đi xuyên qua `API Server`, sau đó `API Server` làm cầu nối tới `kubelet` đang chạy đúng Pod đó trên nút `Worker`.

> **Mẹo gỡ lỗi cực kỳ hữu ích:** Thêm cờ `-v=6` (xem URL và HTTP Status Code) hoặc `-v=8` (xem toàn bộ HTTP Request/Response Headers và JSON Body thô) vào bất kỳ lệnh `kubectl` nào để nhìn tận mắt giao tiếp REST phía sau.

### ③ Chuỗi kiểm duyệt tại `API Server`

Mọi yêu cầu từ `kubectl` đi vào `API Server` đều bắt buộc vượt qua 4 chốt chặn tuần tự trước khi chạm tới `etcd`:

1. **Authentication:** Xác minh chứng chỉ mTLS hoặc chữ ký OIDC JWT để biết bạn là ai.
2. **Authorization (RBAC Fail-Closed):** Kiểm tra người dùng có đúng quyền thực hiện động từ (`get`, `list`, `create`, `patch`, `delete`) trên loại tài nguyên và `Namespace` đích hay không. Thiếu quyền → chặn ngay với `403 Forbidden`.
3. **Admission Control:** Đi qua chuỗi Admission Controller (như kiểm tra giới hạn CPU/RAM, cấm chạy container quyền `root`, hoặc tự động chèn Sidecar Proxy Istio/Envoy).
4. **Persistence (`etcd`):** Lưu trạng thái mong muốn (**Desired State**) vào `etcd` và trả phản hồi ngay cho `kubectl` — phần hiện thực hóa thành container thực tế diễn ra bất đồng bộ sau đó nhờ vòng lặp đồng bộ của `Scheduler` và `kubelet`.

## 2. Hai tư duy vận hành: Imperative vs. Declarative

Khi làm việc với `kubectl`, có hai cách thay đổi trạng thái cụm:

| Tiêu chí | Imperative (Mệnh lệnh trực tiếp) | Declarative (Khai báo trạng thái) |
| --- | --- | --- |
| **Ví dụ lệnh** | `kubectl create deploy`, `kubectl scale --replicas=5`, `kubectl edit` | `kubectl apply -f deployment.yaml` |
| **Cách tư duy** | Ra lệnh *"hãy làm bước A, rồi bước B"* | Khai báo *"tôi muốn đích đến là 5 bản sao cấu hình như tệp này"* |
| **Lưu vết & Tái lập** | Khó kiểm toán, dễ gây lệch cấu hình giữa Git và cụm thật | Lưu toàn bộ YAML trên Git, dễ Review PR và chạy tự động qua CI/CD |
| **Khi nào nên dùng** | Học tập, kiểm thử nhanh, hoặc xử lý sự cố khẩn cấp | **Chuẩn bắt buộc cho Staging và Production** |

* **Lưu ý nâng cao về `apply`:** Cách truyền thống (Client-Side Apply) lưu toàn bộ bản YAML cũ vào một annotation trên tài nguyên rồi tính phần chênh lệch ngay trên máy chạy `kubectl`, dễ gây xung đột khi có nhiều công cụ (như HPA Auto-scaler và CI/CD) cùng sửa chung một Deployment. Chuẩn hiện đại khuyên dùng **Server-Side Apply (`kubectl apply --server-side -f ...`)** để `API Server` tự theo dõi quyền sở hữu từng trường (`managedFields`) và hợp nhất an toàn.

## 3. Bộ lệnh `kubectl` thực chiến cho Backend Engineer

Cú pháp tổng quát luôn tuân theo mẫu: `kubectl [hành-động] [loại-tài-nguyên] [tên-tài-nguyên] [cờ-tùy-chọn]`.

| Nhóm công việc | Lệnh cốt lõi | Công dụng thực chiến |
| --- | --- | --- |
| **Quan sát trạng thái** | `get`, `describe`, `top`, `events` | Kiểm tra danh sách Pod, IP nội bộ, mức tiêu thụ CPU/RAM và lý do lỗi (`CrashLoopBackOff`, `OOMKilled`, `ImagePullBackOff`). |
| **Gỡ lỗi Microservices** | `logs`, `exec`, `debug`, `port-forward` | Đọc luồng log trực tiếp, mở shell trong container, hoặc tạo đường hầm gọi thử cổng gRPC/HTTP nội bộ từ máy cá nhân. |
| **Triển khai & Phục hồi** | `diff`, `apply`, `rollout` | Xem trước thay đổi trước khi áp dụng, theo dõi tiến trình cập nhật không gián đoạn và hoàn tác ngay khi bản mới lỗi. |
| **Quản trị ngữ cảnh & RBAC** | `config`, `auth can-i` | Chuyển đổi cụm/namespace an toàn và kiểm thử chính xác quyền RBAC của tài khoản hoặc ServiceAccount. |

### Quy trình gỡ lỗi một Microservice Go bị lỗi trên cụm

```bash
# 1. Kiểm tra chắc chắn đang đứng đúng cụm & namespace (luôn làm bước này trước)
kubectl config current-context
kubectl get pods -n commerce -o wide

# 2. Khi thấy Pod báo CrashLoopBackOff hoặc OOMKilled -> xem mục Events ở cuối lệnh describe
kubectl describe pod order-svc-7d8f9b-x9k2p -n commerce

# 3. Đọc log của lần chạy NGAY TRƯỚC KHI container bị sập (cờ --previous cực kỳ quan trọng)
kubectl logs order-svc-7d8f9b-x9k2p -n commerce --previous --tail=100

# 4. Gỡ lỗi ảnh tối giản (distroless/scratch của Go không có sẵn sh hay curl) bằng Ephemeral Container
kubectl debug -it order-svc-7d8f9b-x9k2p -n commerce --image=nicolaka/netshoot --target=order-svc

# 5. Mở đường hầm cục bộ gọi thử cổng gRPC nội bộ 9090 từ máy cá nhân mà không mở ra Internet
kubectl port-forward svc/order-svc 9090:9090 -n commerce

# 6. Xem trước thay đổi và triển khai an toàn, hoặc rollback nếu phát hiện lỗi p99 tăng vọt
kubectl diff -f k8s/order-deployment.yaml
kubectl apply --server-side -f k8s/order-deployment.yaml
kubectl rollout status deploy/order-svc -n commerce
kubectl rollout undo deploy/order-svc -n commerce

```

*(Lưu ý: Lệnh `kubectl debug` gắn một Ephemeral Container vào thẳng Pod lỗi — giải pháp chuẩn thay cho `kubectl exec` đối với các ảnh container bảo mật tối giản không cài shell).*

## 4. Bốn nguyên tắc an toàn & Hệ sinh thái mở rộng ở Production

1. **Chống thảm họa chạy nhầm lệnh trên Production:**
* Luôn kết hợp `kubectl diff` hoặc cờ `--dry-run=server` trước khi thực thi thay đổi quan trọng.
* Tách `kubeconfig` hoặc dùng công cụ quản trị ngữ cảnh (`kubectx`, `kubens`) kết hợp hiển thị tên Context và Namespace ngay trên thanh trạng thái terminal để nhận diện trực quan cụm Production.
* Trên Production, tài khoản hàng ngày của lập trình viên chỉ nên cấp quyền **chỉ đọc (`view`)** — mọi thao tác ghi nên đi qua đường ống CI/CD hoặc GitOps (ArgoCD / Flux).


2. **Quy tắc lệch phiên bản (Version Skew Policy):**
Kubernetes chỉ bảo đảm tương thích hoàn toàn khi phiên bản `kubectl` lệch tối đa **±1 phiên bản minor** so với `kube-apiserver` (ví dụ cụm chạy `1.32` thì dùng `kubectl` `1.31`, `1.32` hoặc `1.33`). Dùng `kubectl` quá cũ hoặc quá mới có thể gây lỗi khi phân tích cấu trúc tài nguyên mới.
3. **Định dạng đầu ra phục vụ tự động hóa (`-o`):**
Ngoài bảng văn bản mặc định, `kubectl` hỗ trợ xuất dữ liệu có cấu trúc bằng `-o yaml`, `-o json`, `-o wide` và lọc trực tiếp bằng `-o jsonpath='{...}'` (rất tiện để trích xuất nhanh danh sách IP Pod, biến môi trường, hoặc giải mã Secret trong script Bash).
4. **Mở rộng năng lực với `krew` và `k9s`:**
`kubectl` có kiến trúc plugin mở: bất kỳ tệp thực thi nào đặt tên theo mẫu `kubectl-tenplugin` nằm trong `PATH` đều gọi được qua `kubectl tenplugin`. Trình quản lý plugin **`krew`** cung cấp hàng trăm tiện ích thiết thực (như `kubectl tree` xem cây quan hệ tài nguyên, `kubectl neat` lọc sạch trường rác khi xuất YAML), còn **`k9s`** cung cấp giao diện điều khiển thời gian thực ngay trong terminal giúp theo dõi log và trạng thái hàng chục Microservices nhanh hơn nhiều so với gõ từng lệnh rời.

## 5. Mô phỏng trực quan: Luồng xử lý lệnh `kubectl` qua cụm Kubernetes

Bạn có thể chuyển đổi qua 4 kịch bản thực chiến dưới đây (**1. `kubectl apply` khai báo Deployment**, **2. `kubectl logs / exec` qua Streaming**, **3. `kubectl port-forward` đường hầm gRPC nội bộ**, và **4. Kiểm soát quyền RBAC Fail-Closed**) rồi đi từng bước để quan sát chính xác yêu cầu HTTP thô mà `kubectl` phát đi, các lớp kiểm duyệt tại `API Server` và vai trò của `etcd` cùng `kubelet`:

---

---
