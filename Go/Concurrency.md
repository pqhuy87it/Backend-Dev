Trong Go, **Concurrency** (đồng thời) là khả năng cấu trúc chương trình để xử lý nhiều tác vụ xen kẽ nhau, còn **Parallelism** (song song) là việc thực thi nhiều tác vụ tại cùng một thời điểm trên nhiều nhân CPU. **Goroutine** là đơn vị nền tảng giúp Go triển khai đồng thời với chi phí cực thấp, cho phép một ứng dụng chạy hàng trăm nghìn tác vụ cùng lúc trên phần cứng thông thường.

## Goroutine là gì và khác gì OS Thread?

**Goroutine** là một hàm hoặc phương thức thực thi độc lập, được quản lý hoàn toàn bởi **Go Runtime** thay vì nhân hệ điều hành. Bạn chỉ cần đặt từ khóa `go` trước một lời gọi hàm để khởi chạy nó trên một goroutine riêng.

Khác với luồng truyền thống của hệ điều hành (OS Thread), goroutine nhẹ hơn nhiều nhờ bộ nhớ stack linh hoạt và cơ chế chuyển đổi ngữ cảnh ở tầng người dùng (user-space):

| Tiêu chí | Goroutine | OS Thread |
| --- | --- | --- |
| **Kích thước Stack ban đầu** | ~2 KB (tự động mở rộng đến hàng GB hoặc thu hẹp) | Cố định, thường từ 1 MB đến 8 MB |
| **Chi phí khởi tạo** | Rất thấp (chỉ cấp phát vài KB bộ nhớ trong Go Runtime) | Cao (phải gọi system call xuống nhân hệ điều hành) |
| **Chuyển ngữ cảnh (Context Switch)** | Nhanh (~vài trăm nano-giây, chỉ lưu vài thanh ghi) | Chậm (~vài micro-giây, lưu toàn bộ trạng thái CPU) |
| **Quản lý lập lịch** | Go Scheduler (tầng user-space) | OS Kernel Scheduler (tầng kernel-space) |
| **Số lượng thực tế** | Hàng trăm nghìn đến hàng triệu trên một máy | Thường chỉ vài nghìn luồng |

## Cơ chế lập lịch: Mô hình GMP

Go không ánh xạ 1-1 giữa goroutine và OS Thread mà sử dụng mô hình **M:N** thông qua **Go Scheduler** (thường gọi là mô hình **GMP**). Sơ đồ dưới đây minh họa cách các goroutine (`G`) đi qua hàng đợi toàn cục (**Global Queue**) hoặc hàng đợi cục bộ (**Local Queue**), sau đó được bộ xử lý logic (`P`) cấp phát cho luồng hệ điều hành (`M`) thực thi:

---

---

Mỗi thành phần trong sơ đồ đảm nhận một vai trò riêng biệt:

* **G (Goroutine):** Đại diện cho một tác vụ độc lập, chứa stack riêng, con trỏ lệnh và trạng thái chạy.
* **M (Machine):** Đại diện cho một OS Thread thực thụ do hệ điều hành quản lý và cấp phát CPU.
* **P (Processor):** Ngữ cảnh tài nguyên logic làm cầu nối giữa `G` và `M`. Số lượng `P` mặc định bằng số nhân CPU vật lý của máy (kiểm soát qua biến `GOMAXPROCS`). Mỗi `P` sở hữu một **Local Queue** (tối đa 256 `G`).
* **Global Queue & Work Stealing:** Khi goroutine mới sinh ra, nó được đưa vào **Local Queue** của `P` hiện tại; nếu hàng đợi này đầy, một phần sẽ chuyển lên **Global Queue**. Khi một `P` chạy hết việc trong Local Queue, nó lấy thêm từ Global Queue hoặc áp dụng kỹ thuật **work stealing** — "trộm" một nửa số `G` từ Local Queue của một `P` khác đang bận để tận dụng tối đa CPU.
* **Cơ chế ngắt (Preemption):** Nếu một `G` bị chặn bởi I/O hoặc lời gọi hệ thống (syscall), `P` sẽ tách khỏi `M` đó để gắn sang một `M` rảnh rỗi khác và tiếp tục chạy các `G` còn lại. Ngoài ra, từ Go 1.14, runtime áp dụng asynchronous preemption giúp đảm bảo sự công bằng giữa các tác vụ.

## Giao tiếp và đồng bộ hóa

Triết lý cốt lõi của Go về lập trình đồng thời là:

> "Don't communicate by sharing memory; instead, share memory by communicating." (Đừng giao tiếp bằng cách chia sẻ bộ nhớ; hãy chia sẻ bộ nhớ bằng cách giao tiếp.)

Go cung cấp 4 công cụ chính để điều phối các goroutine:

* **Channel:** Đường ống an toàn luồng (thread-safe) dùng để gửi và nhận dữ liệu giữa các goroutine. **Unbuffered channel** yêu cầu bên gửi và bên nhận gặp nhau cùng lúc (đồng bộ trực tiếp), trong khi **Buffered channel** cho phép gửi dữ liệu vào bộ đệm mà không bị chặn cho đến khi đầy.
* **`sync.WaitGroup`:** Bộ đếm giúp hàm gọi chờ một nhóm goroutine hoàn thành công việc trước khi đi tiếp.
* **`sync.Mutex`:** Cơ chế khóa loại trừ tương hỗ, dùng khi nhiều goroutine bắt buộc phải đọc/ghi trực tiếp vào cùng một cấu trúc dữ liệu chia sẻ.
* **`select`:** Cho phép một goroutine lắng nghe nhiều channel cùng lúc và thực thi nhánh nào có dữ liệu sẵn sàng trước.

Ví dụ dưới đây kết hợp goroutine, `sync.WaitGroup` và buffered channel để xử lý song song 3 tác vụ và gom kết quả an toàn:

```go
package main

import (
	"fmt"
	"sync"
	"time"
)

func worker(id int, wg *sync.WaitGroup, results chan<- string) {
	defer wg.Done() // Giảm bộ đếm khi goroutine kết thúc

	time.Sleep(500 * time.Millisecond) // Giả lập tác vụ tốn thời gian
	results <- fmt.Sprintf("Worker %d hoàn thành", id)
}

func main() {
	var wg sync.WaitGroup
	results := make(chan string, 3) // Buffered channel chứa tối đa 3 kết quả

	for i := 1; i <= 3; i++ {
		wg.Add(1)
		go worker(i, &wg, results) // Khởi chạy 3 goroutine đồng thời
	}

	// Chờ toàn bộ worker xong rồi mới đóng channel
	wg.Wait()
	close(results)

	// Đọc toàn bộ dữ liệu từ channel
	for res := range results {
		fmt.Println(res)
	}
}

```

Thay vì mất 1,5 giây nếu chạy tuần tự, chương trình trên chỉ mất khoảng 0,5 giây vì cả 3 `worker` thực thi đồng thời. Thứ tự in ra có thể khác nhau ở mỗi lần chạy tùy thuộc vào cách Go Scheduler phân bổ.

## Các lỗi phổ biến cần tránh

* **Hàm `main` thoát trước khi goroutine chạy xong:** Trong Go, hàm `main` tự nó chạy trên một main goroutine. Khi `main` kết thúc, toàn bộ chương trình lập tức dừng lại và hủy mọi goroutine con đang chạy dở. Luôn dùng `sync.WaitGroup` hoặc channel để đợi kết thúc.
* **Race Condition (Tranh chấp dữ liệu):** Xảy ra khi nhiều goroutine cùng đọc và ghi một biến mà không có đồng bộ hóa, dẫn đến sai lệch dữ liệu ngẫu nhiên. Luôn kiểm tra mã nguồn bằng công cụ tích hợp sẵn của Go: `go run -race main.go` hoặc `go test -race ./...`.
* **Goroutine Leak (Rò rỉ goroutine):** Nếu một goroutine bị chặn mãi mãi khi chờ gửi hoặc nhận trên một channel không còn ai xử lý, bộ nhớ của nó sẽ không bao giờ được Garbage Collector thu hồi. Hãy luôn truyền `context.Context` (như `context.WithCancel` hoặc `context.WithTimeout`) kết hợp với `select` để hủy goroutine sạch sẽ khi không còn cần thiết.
