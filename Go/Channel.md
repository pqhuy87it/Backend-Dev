**Channel** là đường ống truyền dữ liệu có định kiểu (typed conduit), cho phép các goroutine gửi, nhận giá trị và đồng bộ hóa trạng thái thực thi với nhau một cách an toàn mà không cần quản lý khóa thủ công. Cơ chế này hiện thực hóa mô hình CSP trong Go.

---

---

Như sơ đồ trên minh họa, thay vì để các `Goroutine` cùng truy cập vào một biến chung, `Data` được chuyển giao trực tiếp từ `Goroutine` này sang `Goroutine` khác thông qua `Channel`. Tại mỗi thời điểm, quyền sở hữu dữ liệu chỉ thuộc về một goroutine duy nhất, giúp hạn chế tối đa lỗi tranh chấp dữ liệu (race condition).

## Cú pháp và thao tác cơ bản

Channel là kiểu tham chiếu (reference type) với giá trị mặc định (zero value) là `nil`, nên cần khởi tạo bằng hàm `make` trước khi dùng:

* **Khởi tạo:** `ch := make(chan int)` (không đệm) hoặc `ch := make(chan int, 5)` (có đệm sức chứa 5 phần tử).
* **Gửi và nhận (toán tử `<-`):** Mũi tên chỉ hướng di chuyển của dữ liệu — `ch <- 42` đẩy giá trị vào channel, `v := <-ch` lấy giá trị ra.
* **Đóng channel:** `close(ch)` thông báo cho phía nhận rằng sẽ không còn dữ liệu nào được gửi thêm.
* **Kiểm tra trạng thái đóng (comma-ok idiom):** `v, ok := <-ch` trả về `ok == false` khi channel đã đóng và không còn dữ liệu tồn đọng.
* **Duyệt dữ liệu liên tục:** Vòng lặp `for v := range ch` tự động đọc lần lượt từng phần tử và thoát sạch khi channel bị đóng và cạn dữ liệu.

## Phân loại Channel

### Unbuffered vs. Buffered Channel

Sự khác biệt cốt lõi giữa hai loại nằm ở bộ đệm (buffer) và cơ chế chặn (blocking):

| Tiêu chí | Unbuffered Channel (`make(chan T)`) | Buffered Channel (`make(chan T, n)`) |
| --- | --- | --- |
| **Sức chứa (`cap`)** | 0 (không lưu trữ trung gian) | `n` phần tử (hàng đợi FIFO) |
| **Khi gửi (`ch <- v`)** | Chặn ngay cho đến khi có goroutine khác sẵn sàng nhận | Không chặn nếu `len(ch)` nhỏ hơn `cap(ch)`; chỉ chặn khi bộ đệm đầy |
| **Khi nhận (`<-ch`)** | Chặn ngay cho đến khi có goroutine khác gửi vào | Không chặn nếu bộ đệm còn dữ liệu; chỉ chặn khi bộ đệm rỗng |
| **Tính đồng bộ** | Đồng bộ tuyệt đối (bắt tay trực tiếp tại thời điểm trao đổi) | Bất đồng bộ một phần (tách rời tốc độ giữa bên gửi và bên nhận) |
| **Ứng dụng điển hình** | Phát tín hiệu hoàn thành, đảm bảo thứ tự thực thi (handoff) | Hàng đợi tác vụ (worker pool), làm mượt lưu lượng đột biến, giới hạn số lượng truy cập (semaphore) |

### Channel một chiều (Directional Channels)

Khi truyền channel vào tham số hàm, Go cho phép giới hạn quyền truy cập để trình biên dịch bắt lỗi ngay từ bước biên dịch (compile-time):

* **Chỉ gửi (`chan<- T`):** Hàm chỉ được phép ghi dữ liệu vào channel hoặc gọi `close`.
* **Chỉ nhận (`<-chan T`):** Hàm chỉ được phép đọc dữ liệu, không thể gửi thêm hay đóng channel.

Channel hai chiều (`chan T`) tự động chuyển đổi sang một chiều khi truyền vào hàm, nhưng không thể ép ngược lại.

## Cơ chế hoạt động bên trong (`hchan`)

Dưới tầng Go Runtime, mỗi biến channel thực chất là một con trỏ trỏ tới cấu trúc `hchan` cấp phát trên bộ nhớ heap (định nghĩa trong `runtime/chan.go`). Các thành phần cốt lõi gồm:

* **`buf` (Ring Buffer):** Mảng vòng lưu trữ dữ liệu cho buffered channel, đi kèm hai con trỏ chỉ mục `sendx` (vị trí ghi kế tiếp) và `recvx` (vị trí đọc kế tiếp).
* **`sendq` và `recvq`:** Hai danh sách liên kết chứa các sudog đang bị chặn. Khi goroutine bị chặn, Go Scheduler cho nó ngủ (`gopark`) để giải phóng luồng hệ điều hành cho tác vụ khác, sau đó đánh thức (`goready`) khi có đối tác tương ứng.
* **`lock`:** Một mutex nội bộ bảo vệ mọi thao tác đọc, ghi và thay đổi trạng thái bên trong `hchan`.
* **Tối ưu sao chép trực tiếp (Direct Copy):** Nếu bộ đệm đang rỗng và đã có goroutine nằm chờ sẵn trong `recvq`, goroutine gửi sẽ chép thẳng dữ liệu từ stack của mình sang stack của goroutine nhận mà không cần đi qua `buf`. Đây là ngoại lệ hiếm hoi trong Go mà một goroutine ghi trực tiếp vào stack của goroutine khác nhằm cắt giảm chi phí sao chép bộ nhớ.

## Quy tắc hành vi theo trạng thái (Channel Axioms)

Hành vi của channel phụ thuộc chặt chẽ vào trạng thái hiện tại. Nắm vững bảng sau giúp tránh gần như toàn bộ lỗi `panic` và `deadlock` liên quan đến channel:

| Thao tác | Channel `nil` | Channel đang mở (Open) | Channel đã đóng (Closed) |
| --- | --- | --- | --- |
| **Gửi (`ch <- v`)** | Chặn vĩnh viễn | Gửi dữ liệu (hoặc chặn nếu không nhận được ngay / đầy đệm) | **Panic** |
| **Nhận (`<-ch`)** | Chặn vĩnh viễn | Nhận dữ liệu (hoặc chặn nếu rỗng) | Đọc hết đệm còn lại, sau đó trả ngay về zero value (`ok == false`) |
| **Đóng (`close(ch)`)** | **Panic** | Đóng thành công, đánh thức mọi goroutine đang chờ đọc | **Panic** |

Đặc tính chặn vĩnh viễn của channel `nil` không phải là lỗi mà là công cụ hữu ích: trong một vòng lặp `select`, chỉ cần gán `ch = nil` sau khi đọc xong để vô hiệu hóa nhánh `case` đó ở các lần lặp tiếp theo.

## Điều phối nhiều Channel với `select`

Câu lệnh `select` cho phép một goroutine lắng nghe đồng thời nhiều channel và thực thi nhánh nào sẵn sàng trước:

* **Chọn ngẫu nhiên:** Nếu nhiều nhánh `case` cùng sẵn sàng tại một thời điểm, Go Runtime chọn ngẫu nhiên một nhánh để tránh tình trạng bỏ đói (starvation).
* **Thao tác không chặn (Non-blocking):** Thêm nhánh `default` để `select` thực thi ngay lập tức thay vì chờ đợi nếu chưa có channel nào sẵn sàng.
* **Thiết lập Timeout:** Kết hợp với `time.After(...)` hoặc `ctx.Done()` để tránh chờ đợi vô hạn.

Ví dụ dưới đây kết hợp directional channel, buffered channel, `close` và `select` có timeout:

```go
package main

import (
	"fmt"
	"time"
)

// producer chỉ có quyền gửi dữ liệu và đóng channel
func producer(out chan<- int) {
	defer close(out) // Luôn đóng channel từ phía người gửi

	for i := 1; i <= 3; i++ {
		time.Sleep(300 * time.Millisecond)
		out <- i * 10
	}
}

func main() {
	// Buffered channel sức chứa 2
	jobs := make(chan int, 2)
	go producer(jobs)

	timeout := time.After(1 * time.Second)

	for {
		select {
		case val, ok := <-jobs:
			if !ok {
				fmt.Println("Channel đã đóng, hoàn tất xử lý.")
				return
			}
			fmt.Println("Nhận giá trị:", val)
		case <-timeout:
			fmt.Println("Hết thời gian chờ (timeout)!")
			return
		}
	}
}

```

## Nguyên tắc sử dụng và lỗi thường gặp

* **Chỉ bên gửi mới được đóng channel:** Bên nhận không bao giờ biết bên gửi đã hoàn tất hay chưa; đóng từ phía nhận dễ khiến bên gửi gặp `panic` khi cố đẩy thêm dữ liệu. Nếu có nhiều goroutine cùng gửi vào một channel, hãy dùng thêm `sync.WaitGroup` để một goroutine điều phối chờ tất cả gửi xong rồi mới gọi `close`.
* **Không bắt buộc phải đóng mọi channel:** Channel không giống file hay socket kết nối mạng. Nếu không còn goroutine nào tham chiếu đến channel, Garbage Collector sẽ tự thu hồi bộ nhớ dù bạn không gọi `close`. Chỉ cần đóng khi cần báo hiệu cho bên nhận dừng chờ (ví dụ kết thúc vòng `for range`).
* **Lỗi Deadlock:** Xảy ra khi tất cả goroutine đều bị chặn chờ gửi/nhận trên channel mà không còn goroutine nào đang chạy để giải phóng (ví dụ gửi vào unbuffered channel ngay trong hàm `main` trước khi có goroutine nào nhận). Go Runtime sẽ phát hiện và dừng chương trình với thông báo `fatal error: all goroutines are asleep - deadlock!`.
* **Kích thước buffer hợp lý:** Tránh đặt kích thước buffer quá lớn một cách cảm tính. Buffer quá lớn làm che giấu nút thắt cổ chai (backpressure) và gây tốn RAM; thông thường kích thước chỉ nên là `0` (cần đồng bộ), `1` (tránh chặn tín hiệu đơn), hoặc khớp với số lượng worker/batch cụ thể.
