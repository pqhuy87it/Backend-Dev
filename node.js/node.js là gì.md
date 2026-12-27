**Node.js** là một môi trường thực thi (**JavaScript runtime environment**) mã nguồn mở, đa nền tảng, cho phép chạy mã JavaScript bên ngoài trình duyệt (như trên server, dòng lệnh CLI hoặc máy chủ nhúng).

Điểm cần phân biệt rõ: Node.js **không phải là ngôn ngữ lập trình** và cũng **không phải là framework**. Bản chất nó là lớp kết hợp giữa **V8 Engine** (nhân thực thi JavaScript của Google Chrome, biên dịch mã JS trực tiếp sang mã máy) và **libuv** (thư viện C/C++ cung cấp vòng lặp sự kiện và cơ chế xử lý I/O bất đồng bộ).

---

## Cơ chế hoạt động cốt lõi

Đặc trưng lớn nhất của Node.js là mô hình **Single-Threaded Event Loop** kết hợp **Non-Blocking I/O** (I/O không chặn), vận hành theo luồng minh họa ở sơ đồ trên:

1. **Tiếp nhận yêu cầu:** Mọi request từ phía client được đưa vào hàng đợi **Event Queue**.
2. **Event Loop (Single Threaded):** Luồng chính duy nhất liên tục lấy từng yêu cầu ra kiểm tra. Nếu là tác vụ nhẹ (**Non-Blocking**), nó thực thi và trả kết quả ngay lập tức.
3. **Ủy thác tác vụ chờ I/O:** Thay vì đứng yên chờ đọc ổ cứng hay truy vấn dữ liệu, Node.js chuyển phần việc chờ đợi xuống tầng hệ thống rồi quay lại phục vụ request khác:
* Với tác vụ đọc/ghi **File System**, mã hóa (`crypto`), nén (`zlib`) hoặc phân giải DNS (`dns.lookup`): `libuv` giao cho **Internal C++ Thread Pool** (mặc định gồm 4 luồng nền) xử lý song song.
* Với tác vụ I/O mạng (HTTP, TCP socket, kết nối **Database** qua mạng): `libuv` dùng trực tiếp cơ chế bất đồng bộ của nhân hệ điều hành (`epoll` trên Linux, `kqueue` trên macOS, `IOCP` trên Windows) mà không chiếm luồng trong thread pool.


4. **Phản hồi qua Callback:** Khi tác vụ nền hoàn tất, kết quả được đưa lại vào hàng đợi dưới dạng **Callback** (hoặc xử lý gọn hơn bằng `Promise` / `async-await`) để Event Loop trả về cho client.

Nhờ tránh được chi phí cấp phát một OS thread riêng cho từng kết nối như mô hình truyền thống, Node.js có thể duy trì hàng chục nghìn kết nối đồng thời với mức tiêu thụ RAM thấp.

## Điểm mạnh và Hạn chế

| Tiêu chí | Điểm mạnh | Hạn chế |
| --- | --- | --- |
| **Hiệu năng xử lý** | Rất mạnh với tác vụ **I/O-bound** (gọi API, đọc/ghi DB, WebSocket, streaming dữ liệu). | Yếu với tác vụ **CPU-bound** (xử lý ảnh/video, tính toán nặng) vì làm nghẽn luồng chính (**block Event Loop**), khiến mọi request khác phải chờ. |
| **Ngôn ngữ & Hệ sinh thái** | Dùng chung JavaScript/TypeScript cho cả Frontend và Backend; kho thư viện `npm` cực kỳ phong phú. | Công cụ và thư viện thay đổi nhanh; dễ phình to cây phụ thuộc hoặc dính lỗ hổng từ gói bên thứ ba nếu quản lý lỏng lẻo. |
| **Khả năng mở rộng** | Dễ scale ngang theo mô hình microservices/container, chi phí bộ nhớ thấp trên mỗi kết nối. | Một tiến trình Node.js mặc định chỉ chạy trên 1 nhân CPU; để tận dụng đa nhân cần dùng `Cluster`, `Worker Threads` hoặc chạy nhiều instance sau load balancer. |

## Node.js thường được dùng làm gì?

* **Backend API & BFF (Backend For Frontend):** Xây dựng REST API, GraphQL hoặc lớp trung gian tổng hợp dữ liệu cho web/mobile từ nhiều dịch vụ phía sau, thường đi kèm các framework như **Express**, **Fastify** hoặc **NestJS**.
* **Ứng dụng thời gian thực (Real-time):** Hệ thống chat, thông báo đẩy, bảng điều khiển cập nhật trực tiếp hoặc ứng dụng cộng tác thông qua WebSocket (`Socket.io`, `ws`).
* **Công cụ phát triển (Dev Tooling & CLI):** Là nền tảng chạy hầu hết các công cụ build, đóng gói và kiểm tra mã nguồn hiện đại như Vite, Webpack, ESLint, Prettier, cùng các framework full-stack như Next.js hay Nuxt.
