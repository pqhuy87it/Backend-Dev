Thư viện chuẩn (Standard Library) của Go gồm hơn **150 gói (packages)** tích hợp sẵn, được thiết kế theo triết lý *"batteries included"* (đầy đủ công cụ nền tảng) giúp bạn xây dựng web server, xử lý dữ liệu và lập trình hệ thống mà không cần phụ thuộc nhiều vào thư viện bên ngoài.

### Link tài liệu giới thiệu chính thức

* **Danh sách toàn bộ thư viện chuẩn:** [pkg.go.dev/std](https://pkg.go.dev/std) — Đây là trang tài liệu chính thức của Go, liệt kê toàn bộ các gói kèm mô tả, ví dụ code mẫu và mã nguồn.
* **Quy tắc tra cứu nhanh từng gói:** Bạn chỉ cần ghép tên gói vào sau tên miền `https://pkg.go.dev/<tên-gói>`. Ví dụ: [pkg.go.dev/net/http](https://pkg.go.dev/net/http) hoặc [pkg.go.dev/encoding/json](https://pkg.go.dev/encoding/json).

---

### Các nhóm thư viện chuẩn phổ biến nhất

**1. Nhập/Xuất & Xử lý chuỗi (I/O & Strings)**

* **`fmt`:** Định dạng chuỗi, in dữ liệu ra màn hình và đọc dữ liệu đầu vào.
* **`io` & `bufio`:** Đọc/ghi luồng dữ liệu (stream) và tối ưu tốc độ đọc/ghi thông qua bộ đệm (buffer).
* **`strings` & `bytes`:** Các hàm thao tác với chuỗi ký tự và mảng byte (tìm kiếm, cắt, nối, thay thế).
* **`strconv`:** Chuyển đổi qua lại giữa chuỗi (`string`) và các kiểu dữ liệu cơ bản (`int`, `float`, `bool`).
* **`regexp`:** Xử lý biểu thức chính quy (Regular Expressions).

**2. Mạng & Phát triển Web (Networking & Web)**

* **`net/http`:** Xây dựng HTTP server, router cơ bản và gửi HTTP client request.
* **`net`:** Lập trình mạng cấp thấp với giao thức TCP, UDP, phân giải tên miền (DNS) và Unix sockets.
* **`net/url`:** Phân tích cú pháp (parse), mã hóa và xử lý các thành phần của đường dẫn URL.
* **`html/template` & `text/template`:** Tạo giao diện HTML hoặc văn bản động từ dữ liệu có sẵn (tự động chống lỗi XSS với `html/template`).

**3. Định dạng & Mã hóa dữ liệu (Encoding)**

* **`encoding/json`:** Chuyển đổi dữ liệu giữa cấu trúc của Go (`struct`, `map`) và định dạng JSON — dùng liên tục khi làm REST API.
* **`encoding/xml` & `encoding/csv`:** Đọc và xuất dữ liệu định dạng XML hoặc bảng tính CSV.
* **`encoding/base64`:** Mã hóa và giải mã dữ liệu sang chuẩn Base64.

**4. Hệ điều hành & Tệp tin (OS & File System)**

* **`os`:** Làm việc với file, thư mục, biến môi trường và tham số dòng lệnh.
* **`path/filepath`:** Xử lý đường dẫn tệp tin tương thích đa nền tảng (tự động nhận diện dấu `/` trên Linux/macOS và `\` trên Windows).
* **`log` & `log/slog`:** Ghi nhật ký hoạt động (logging); gói `slog` hỗ trợ ghi log có cấu trúc (structured logging) như JSON.
* **`flag`:** Tạo và phân tích các tùy chọn dòng lệnh (CLI flags) cho ứng dụng terminal.

**5. Lập trình đồng thời (Concurrency)**

* **`sync`:** Cung cấp các công cụ đồng bộ hóa cho Goroutine như khóa truy cập (`Mutex`), chờ nhóm tác vụ hoàn thành (`WaitGroup`).
* **`context`:** Kiểm soát thời gian chờ (timeout), hủy bỏ tác vụ (cancellation) và truyền dữ liệu xuyên suốt vòng đời của một request.

**6. Thời gian, Toán học & Cấu trúc dữ liệu**

* **`time`:** Đo lường thời gian, xử lý ngày tháng, múi giờ và tạo bộ đếm định kỳ (`Timer`, `Ticker`).
* **`math` & `math/rand/v2`:** Các hằng số, hàm toán học và bộ sinh số giả ngẫu nhiên.
* **`slices`, `maps` & `sort`:** Các hàm tiện ích để tìm kiếm, sao chép, so sánh và sắp xếp dữ liệu.

**7. Bảo mật & Kiểm thử (Security & Testing)**

* **`crypto/*`:** Tập hợp các thuật toán mã hóa và hàm băm bảo mật như `crypto/sha256`, `crypto/tls`, `crypto/rand`.
* **`errors`:** Khởi tạo, bọc (wrap) và kiểm tra lỗi trong quá trình chạy chương trình.
* **`testing`:** Framework tích hợp sẵn để viết Unit Test và đo hiệu năng (Benchmark) thông qua lệnh `go test`.
