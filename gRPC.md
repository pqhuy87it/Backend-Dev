**gRPC** (viết tắt của *gRPC Remote Procedure Call*) là một framework gọi thủ tục từ xa mã nguồn mở, hiệu năng cao do Google phát triển và chuyển giao cho CNCF quản lý. Thay vì gửi các yêu cầu thao tác tài nguyên qua URL như REST, gRPC cho phép ứng dụng khách (client) gọi trực tiếp một hàm trên máy chủ (server) ở xa giống như đang gọi một hàm cục bộ ngay trong mã nguồn của chính nó.

---

Sơ đồ trên thể hiện bản chất cốt lõi của gRPC: một **C++ Service** chạy **gRPC Server** có thể giao tiếp liền mạch với **Ruby Client** và **Android-Java Client** nhờ lớp trung gian **gRPC Stub**. Mọi dữ liệu trao đổi đều được đóng gói dưới dạng **Proto Request** và **Proto Response(s)**, cho phép các hệ thống viết bằng nhiều ngôn ngữ lập trình khác nhau tương tác thống nhất và hỗ trợ trả về nhiều phản hồi liên tiếp.

## Ba trụ cột công nghệ của gRPC

Hiệu năng vượt trội của gRPC không đến từ một kỹ thuật đơn lẻ, mà từ sự kết hợp chặt chẽ của ba thành phần nền tảng:

* **Giao thức HTTP/2:** Khác với HTTP/1.1 truyền thống chỉ xử lý tuần tự từng yêu cầu trên một kết nối, HTTP/2 hỗ trợ Multiplexing, nén tiêu đề (HPACK) và truyền tải nhị phân hai chiều. Nhờ đó, độ trễ giảm đáng kể và tài nguyên mạng được tối ưu hóa.
* **Protocol Buffers (Protobuf):** Đây là định dạng Serialization mặc định của gRPC. Thay vì truyền văn bản thuần như JSON hay XML, Protobuf mã hóa dữ liệu thành nhị phân cực gọn, giúp giảm kích thước gói tin và tăng tốc độ đọc/ghi dữ liệu trên CPU.
* **Hợp đồng chặt chẽ qua file `.proto` và sinh mã tự động:** Lập trình viên khai báo trước cấu trúc dữ liệu và các hàm dịch vụ trong một tệp định nghĩa giao diện duy nhất. Công cụ biên dịch `protoc` sẽ tự động sinh mã nguồn (Client Stub và Server Interface) cho hơn 10 ngôn ngữ như Go, Java, C++, Python, Node.js, C#, Ruby...

Ví dụ một tệp `order.proto` định nghĩa dịch vụ kiểm tra đơn hàng:

```protobuf
syntax = "proto3";

package ecommerce;

// Định nghĩa dịch vụ (Service) và các hàm RPC
service OrderService {
  rpc GetOrder (OrderRequest) returns (OrderResponse);
}

// Định nghĩa cấu trúc dữ liệu (Message) với chỉ số trường (field tag)
message OrderRequest {
  string order_id = 1;
}

message OrderResponse {
  string order_id = 1;
  string status = 2;
  double total_amount = 3;
}

```

## 4 mô hình giao tiếp của gRPC

Nhờ nền tảng HTTP/2, gRPC hỗ trợ tự nhiên 4 kiểu truyền dữ liệu linh hoạt thay vì chỉ dừng lại ở mô hình hỏi - đáp truyền thống:

1. **Unary RPC (Đơn lẻ):** Client gửi một yêu cầu duy nhất và nhận về một phản hồi duy nhất, tương tự cách gọi hàm thông thường hoặc REST API.
2. **Server Streaming RPC (Luồng từ máy chủ):** Client gửi một yêu cầu, Server giữ kết nối mở và đẩy liên tục một luồng nhiều phản hồi cho đến khi hết dữ liệu (phù hợp với cập nhật bảng giá chứng khoán, luồng tin tức).
3. **Client Streaming RPC (Luồng từ máy khách):** Client gửi liên tục một chuỗi dữ liệu lên Server, sau đó Server tổng hợp và trả về một phản hồi duy nhất (phù hợp với tải lên tệp dung lượng lớn, gửi dữ liệu cảm biến IoT theo lô).
4. **Bidirectional Streaming RPC (Luồng hai chiều):** Cả Client và Server đều có thể gửi và nhận luồng dữ liệu độc lập, đồng thời trên cùng một kết nối (phù hợp với ứng dụng chat thời gian thực, game trực tuyến, đồng bộ dữ liệu trực tiếp).

## So sánh gRPC và REST API

| Tiêu chí | gRPC | REST API |
| --- | --- | --- |
| **Giao thức mặc định** | HTTP/2 | HTTP/1.1 (có thể dùng HTTP/2) |
| **Định dạng dữ liệu** | Nhị phân (Protobuf), kích thước nhỏ | Văn bản (thường là JSON), dễ đọc trực tiếp |
| **Tốc độ & Hiệu năng** | Rất cao, ít tốn băng thông và CPU | Trung bình đến khá, tốn tài nguyên phân tích cú pháp JSON |
| **Streaming** | Hỗ trợ gốc cả hai chiều | Chủ yếu Unary (cần WebSocket hoặc SSE để stream) |
| **Hợp đồng API (Contract)** | Bắt buộc và chặt chẽ qua tệp `.proto` | Tùy chọn (OpenAPI/Swagger) |
| **Hỗ trợ trình duyệt** | Hạn chế (cần proxy trung gian như gRPC-Web hoặc Envoy) | Hỗ trợ đầy đủ mặc định trên mọi trình duyệt |
| **Trải nghiệm gỡ lỗi (Debug)** | Khó đọc gói tin trực tiếp, cần công cụ như Postman hoặc grpcurl | Rất dễ đọc và kiểm thử trực tiếp |

## Khi nào nên và không nên dùng gRPC?

* **Nên chọn gRPC khi:** Xây dựng giao tiếp nội bộ giữa các **Microservices** (tốc độ cao, đa ngôn ngữ lập trình), phát triển hệ thống thời gian thực cần streaming hai chiều, hoặc kết nối ứng dụng di động và thiết bị IoT nơi băng thông và thời lượng pin bị giới hạn.
* **Nên cân nhắc REST/GraphQL khi:** Cung cấp Public API cho bên thứ ba (cần tài liệu dễ tiếp cận, chuẩn JSON phổ biến), hoặc xây dựng ứng dụng web giao tiếp trực tiếp từ trình duyệt mà không muốn triển khai thêm tầng proxy chuyển đổi như gRPC-Web.
