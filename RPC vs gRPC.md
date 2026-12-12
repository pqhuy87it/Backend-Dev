**RPC** (*Remote Procedure Call*) là một **mô hình kiến trúc giao tiếp tổng quát** cho phép một chương trình gọi hàm thực thi trên một máy tính khác qua mạng, còn **gRPC** là một **framework triển khai cụ thể và hiện đại** của mô hình RPC do Google phát triển. Nói gọn lại: mọi hệ thống dùng gRPC đều đang dùng RPC, nhưng RPC là khái niệm rộng hơn rất nhiều (tương tự mối quan hệ giữa khái niệm *cơ sở dữ liệu quan hệ* và hệ quản trị *PostgreSQL*).

---

Sơ đồ trên mô tả cơ chế nền tảng mà cả RPC truyền thống lẫn gRPC đều tuân theo. Khi **Client** trên **Client Machine** gọi một hàm từ xa, **Client stub** sẽ đóng gói tham số (**Pack**) rồi chuyển xuống **RPC Runtime** để gửi **Call Packet** qua mạng (đồng thời giữ trạng thái **Wait** trong mô hình đồng bộ). Tại **Server Machine**, **RPC Runtime** nhận gói tin, **Server stub** giải nén (**Unpack**) và chuyển vào **Server** để thực thi (**Execute**), sau đó đóng gói kết quả thành **Result Packet** trả ngược về cho **Client**.

## Điểm giống nhau

Vì gRPC kế thừa trực tiếp tư tưởng của RPC, cả hai chia sẻ 4 đặc trưng cốt lõi:

* **Tư duy hướng hành động (Action-oriented):** Thay vì thao tác trên tài nguyên qua động từ HTTP như REST (`GET /orders/123`), cả hai đều biểu diễn giao tiếp dưới dạng gọi thủ tục/hàm trực tiếp (ví dụ `GetOrder(123)`).
* **Lớp trung gian Stub và đóng gói dữ liệu:** Đều sử dụng cặp `Client stub` và `Server stub` để tự động chuyển đổi cấu trúc dữ liệu trong bộ nhớ sang luồng byte truyền qua mạng (marshalling/serialization) và ngược lại.
* **Tính trong suốt vị trí (Location Transparency):** Mã nghiệp vụ phía gọi không cần tự xử lý socket, phân tích gói tin hay quan tâm hàm đích đang chạy trên cùng một máy chủ hay ở một vùng địa lý khác.
* **Hợp đồng giao diện (IDL):** Phần lớn các hệ thống RPC và gRPC đều định nghĩa trước tên hàm, tham số và kiểu trả về trong một tệp mô tả giao diện để đảm bảo hai đầu giao tiếp khớp nhau.

## Điểm khác nhau cốt lõi

Sự khác biệt lớn nhất nằm ở **mức độ trừu tượng** và **bộ chuẩn công nghệ hiện đại** mà gRPC đóng gói sẵn để giải quyết những hạn chế của RPC cổ điển (như Sun RPC, XML-RPC, JSON-RPC hay Java RMI):

| Tiêu chí | RPC (Mô hình tổng quát / Truyền thống) | gRPC (Framework cụ thể) |
| --- | --- | --- |
| **Bản chất** | Khái niệm, mô hình kiến trúc (ra đời từ thập niên 1980) | Framework mã nguồn mở hoàn chỉnh (ra mắt năm 2015, thuộc CNCF) |
| **Giao thức truyền tải** | Không cố định: có thể chạy trên TCP thuần, UDP, HTTP/1.1 hoặc IPC | Tiêu chuẩn hóa trên **HTTP/2** (ghép kênh Multiplexing, nén header, kết nối bền vững) |
| **Định dạng dữ liệu** | Tự do theo từng bản cài đặt: XML, JSON, XDR, Gob... | Mặc định là **Protocol Buffers (Protobuf)** dạng nhị phân gọn nhẹ (có thể tùy biến định dạng khác) |
| **Mô hình giao tiếp** | Chủ yếu là Request–Response đồng bộ (Client gửi rồi chờ ở trạng thái `Wait`) | Hỗ trợ gốc 4 kiểu: Unary, Server Streaming, Client Streaming và Bidirectional Streaming |
| **Tính đa ngôn ngữ** | Nhiều triển khai bị khóa vào 1 ngôn ngữ (Java RMI, Go `net/rpc`); các bản đa ngôn ngữ như JSON-RPC lại thiếu strict typing | Đa ngôn ngữ mạnh mẽ: 1 file `.proto` sinh mã nguồn (Stub) chặt chẽ cho hơn 10 ngôn ngữ |
| **Tiến hóa Schema** | Khó đảm bảo tương thích ngược khi thêm/xóa trường ở các chuẩn nhị phân cũ | Protobuf dùng số định danh trường (`field tag`), hỗ trợ tương thích xuôi và ngược tự nhiên |
| **Tính năng phân tán** | Lập trình viên thường phải tự cài đặt riêng ở tầng ứng dụng | Tích hợp sẵn: truyền Deadline/Timeout, Cancellation, Metadata, Interceptors, Load Balancing, TLS |

## Vị trí của gRPC trong "họ" RPC

Đặt gRPC cạnh các triển khai RPC khác giúp thấy rõ lý do nó trở thành chuẩn mặc định cho giao tiếp nội bộ giữa các Microservices:

* **JSON-RPC / XML-RPC:** Truyền văn bản thuần qua HTTP/1.1. Rất dễ đọc và gỡ lỗi, hiện vẫn phổ biến trong node Blockchain (Ethereum JSON-RPC) hoặc giao tiếp IDE (*Language Server Protocol*). Tuy nhiên, tốc độ thấp và không có cơ chế sinh mã chặt chẽ.
* **RPC đặc thù ngôn ngữ (Java RMI, Go `net/rpc`):** Tận dụng tối đa kiểu dữ liệu gốc của ngôn ngữ lập trình, cấu hình nhanh khi toàn bộ hệ thống viết bằng một ngôn ngữ duy nhất, nhưng hoàn toàn không thể giao tiếp chéo hệ sinh thái.
* **Apache Thrift và gRPC:** Cả hai đều là RPC nhị phân hiệu năng cao, dùng IDL để sinh mã đa ngôn ngữ. Điểm vượt trội của gRPC là chạy trên chuẩn công nghiệp **HTTP/2**, giúp nó tương thích trực tiếp với hạ tầng Cloud Native hiện đại (Kubernetes, Envoy Proxy, Service Mesh) thay vì phải dùng giao thức truyền tải riêng như Thrift.
* **ConnectRPC và tRPC:** Thế hệ mở rộng gần đây—ConnectRPC giữ nguyên file `.proto` nhưng cho phép một server phục vụ đồng thời gRPC, gRPC-Web và HTTP/1.1 JSON; còn tRPC tối ưu cho hệ thống full-stack TypeScript để chia sẻ kiểu dữ liệu trực tiếp mà không cần bước biên dịch sinh mã.

## Điểm nâng cao về mặt kiến trúc

Một bẫy kinh điển của RPC cổ điển là cố che giấu mạng quá kỹ khiến lập trình viên lầm tưởng lời gọi từ xa hoạt động tin cậy như gọi hàm cục bộ, dẫn đến bỏ qua độ trễ, rớt gói tin hoặc lỗi cục bộ (partial failure). gRPC khắc phục điểm yếu này bằng cách **lộ rõ bản chất mạng một cách có kiểm soát**: mọi cuộc gọi đều gắn với ngữ cảnh hủy/hết hạn (ví dụ `context.Context` trong Go giúp lan truyền deadline xuyên suốt chuỗi microservice) và trả về bộ mã lỗi chuẩn hóa (`DEADLINE_EXCEEDED`, `UNAVAILABLE`, `ABORTED`) để client quyết định thử lại hay dừng an toàn.
