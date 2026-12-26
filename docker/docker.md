**Docker** là một nền tảng mã nguồn mở dùng để đóng gói ứng dụng cùng toàn bộ môi trường chạy của nó (mã nguồn, runtime, thư viện hệ thống, cấu hình) vào một đơn vị độc lập gọi là **container**. Nhờ tách biệt khỏi môi trường cài đặt trên máy chủ, ứng dụng sẽ chạy nhất quán từ máy lập trình viên đến staging và production — xử lý triệt để vấn đề *"chạy được trên máy tôi nhưng lỗi khi lên server"*.

Như trong sơ đồ trên, điểm khác biệt cốt lõi của Docker nằm ở cách ảo hóa. Trong khi **máy ảo (VM)** phải cài đặt riêng một `Guest OS` (hệ điều hành khách) đầy đủ cho từng ứng dụng thông qua `Hypervisor`, **Docker** đặt một lớp `Docker Engine` trực tiếp lên `Host OS` để các `CONTAINER` dùng chung nhân (kernel) của hệ điều hành máy chủ và chỉ đóng gói phần `APP` cùng `BINS/LIBS` cần thiết.

---

## Các thành phần cốt lõi

Để làm việc với Docker, bạn chỉ cần nắm 5 khái niệm nền tảng sau:

* **Dockerfile:** Tệp văn bản chứa các chỉ thị tuần tự (chọn môi trường nền, sao chép mã nguồn, cài thư viện, khai báo cổng và lệnh khởi chạy) để tự động hóa việc đóng gói ứng dụng.
* **Docker Image:** Bản mẫu chỉ đọc (read-only) được tạo ra từ `Dockerfile`, cấu thành từ nhiều lớp (layers) xếp chồng lên nhau để tối ưu cache khi build và truyền tải. Trong lập trình hướng đối tượng, Image tương đương với một **Class**.
* **Docker Container:** Thực thể đang chạy (runtime instance) được khởi tạo từ Image, tương đương với một **Object**. Bạn có thể chạy nhiều container độc lập từ cùng một Image.
* **Docker Registry:** Kho lưu trữ và phân phối Image. Kho công khai phổ biến nhất là **Docker Hub**; trong doanh nghiệp thường dùng kho nội bộ như AWS ECR, Google Artifact Registry, GitHub Container Registry hoặc Harbor.
* **Volume và Network:** Vì dữ liệu ghi trong container sẽ mất khi container bị xóa, **Volume** được dùng để gắn vùng lưu trữ bền vững từ máy chủ vào container. **Network** tạo mạng ảo riêng giúp các container gọi nhau bằng tên dịch vụ (ví dụ: ứng dụng gọi trực tiếp tới host `postgres` hoặc `redis`).

Ngoài ra, **Docker Compose** là công cụ đi kèm cho phép khai báo và bật/tắt đồng thời nhiều container (backend, database, cache, message broker) chỉ qua một tệp `compose.yaml`.

---

## Cơ chế hoạt động và so sánh với Máy ảo (VM)

Ở tầng dưới trên Linux, Docker không tạo ra một máy tính ảo mà dùng hai tính năng có sẵn của nhân Linux là Namespaces và cgroups. Trên macOS hoặc Windows, vì không có Linux kernel gốc, các công cụ như Docker Desktop, OrbStack hay Colima thường chạy ngầm một máy ảo Linux siêu nhẹ để vận hành Docker Engine.

| Tiêu chí | Docker Container | Máy ảo (Virtual Machine) |
| --- | --- | --- |
| **Mức độ ảo hóa** | Ảo hóa ở mức hệ điều hành (dùng chung kernel của `Host OS`) | Ảo hóa ở mức phần cứng (mỗi VM có `Guest OS` riêng) |
| **Thời gian khởi động** | Thường chỉ mất dưới 1 giây đến vài giây | Thường mất từ vài chục giây đến vài phút |
| **Dung lượng** | Nhẹ, thường từ vài chục đến vài trăm MB | Nặng, thường từ vài GB đến hàng chục GB |
| **Tài nguyên tiêu thụ** | Thấp, gần sát hiệu năng chạy trực tiếp trên máy thật | Cao hơn do gánh thêm tài nguyên cho từng `Guest OS` |
| **Mức độ cô lập** | Cô lập ở cấp tiến trình (nhẹ hơn, phụ thuộc bảo mật chung kernel) | Cô lập mạnh ở cấp phần cứng và hệ điều hành |

---

## Quy trình sử dụng cơ bản

Một vòng đời làm việc điển hình với Docker diễn ra theo 4 bước:

1. **Viết `Dockerfile`:** Khai báo môi trường và các bước build ứng dụng.
2. **Build Image:** Chạy `docker build` để tạo ra một Image bất biến gắn thẻ phiên bản (ví dụ: `my-service:1.0.0`).
3. **Phân phối qua Registry:** Đẩy Image lên Registry bằng `docker push` (thường do pipeline CI/CD thực hiện), sau đó máy đích tải về bằng `docker pull`.
4. **Chạy Container:** Khởi chạy bằng `docker run` (cho một dịch vụ) hoặc `docker compose up` (cho cả cụm dịch vụ).

Trong thực tế phát triển phần mềm, Docker đặc biệt hữu ích khi bạn cần dựng nhanh hạ tầng local (PostgreSQL, Redis, Kafka) mà không cài rác vào máy cá nhân, giữ môi trường build CI/CD đồng nhất, hoặc đóng gói từng dịch vụ trong kiến trúc Microservices để triển khai lên các trình điều phối quy mô lớn như **Kubernetes**.
