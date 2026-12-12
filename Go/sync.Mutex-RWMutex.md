**`sync.Mutex`** (khóa loại trừ tương hỗ) và **`sync.RWMutex`** (khóa đọc-ghi) là hai công cụ đồng bộ hóa mức thấp trong gói `sync` của Go, dùng để bảo vệ vùng nhớ dùng chung (như `map`, `slice`, hoặc `struct`) khỏi lỗi tranh chấp dữ liệu (data race) khi nhiều goroutine cùng truy cập. Dù Go khuyến khích giao tiếp qua channel, việc dùng mutex để bảo vệ trạng thái nội bộ thường đơn giản và đạt hiệu năng cao hơn nhiều.

## `sync.Mutex` — Khóa độc quyền

`sync.Mutex` đảm bảo tại một thời điểm **chỉ duy nhất một goroutine** được phép đi vào vùng mã quan trọng (critical section). Giá trị mặc định (zero value) của `sync.Mutex` là một khóa đang mở, nên bạn có thể khai báo và dùng ngay mà không cần hàm khởi tạo.

Các phương thức chính của `sync.Mutex`:

* **`Lock()`:** Chiếm quyền sở hữu khóa. Nếu khóa đang bị goroutine khác giữ, goroutine hiện tại sẽ bị chặn (block) cho đến khi khóa được giải phóng.
* **`Unlock()`:** Giải phóng khóa. Gọi `Unlock()` trên một mutex chưa bị khóa sẽ gây lỗi nghiêm trọng (fatal error) làm sập chương trình.
* **`TryLock() bool`:** Cố gắng chiếm khóa mà không bị chặn; trả về `true` nếu chiếm được ngay và `false` nếu khóa đang bận. Phương thức này chỉ nên dùng trong các tình huống đặc thù (như kiểm tra điều kiện thử hoặc tránh nghẽn tác vụ không bắt buộc), không dùng để viết vòng lặp chờ (busy-wait).

Cả `sync.Mutex` và `sync.RWMutex` đều thỏa mãn interface `sync.Locker` (gồm hai phương thức `Lock()` và `Unlock()`).

## `sync.RWMutex` — Khóa đọc-ghi

Khi một cấu trúc dữ liệu có tần suất **đọc rất nhiều nhưng ghi rất ít** (như bộ nhớ đệm cache hay bảng cấu hình), `sync.Mutex` tạo ra nút thắt cổ chai vì buộc các tác vụ chỉ đọc phải xếp hàng chờ nhau. **`sync.RWMutex`** giải quyết vấn đề này bằng cách tách làm hai loại khóa:

* **Khóa đọc (`RLock()` / `RUnlock()` / `TryRLock()`):** Nhiều goroutine có thể giữ khóa đọc và đọc dữ liệu **đồng thời** mà không chặn lẫn nhau.
* **Khóa ghi (`Lock()` / `Unlock()` / `TryLock()`):** Độc quyền hoàn toàn — chặn mọi tác vụ đọc và ghi khác.
* **`RLocker() sync.Locker`:** Trả về một đối tượng `sync.Locker` mà lời gọi `Lock()`/`Unlock()` của nó thực chất gọi `RLock()`/`RUnlock()`.

Bảng dưới đây tổng hợp hành vi tương tác của `sync.RWMutex` theo trạng thái hiện tại:

| Trạng thái hiện tại của `RWMutex` | Goroutine mới gọi `RLock()` (Đọc) | Goroutine mới gọi `Lock()` (Ghi) |
| --- | --- | --- |
| **Đang mở (chưa ai giữ)** | Vào ngay | Vào ngay |
| **Có 1 hoặc nhiều Reader đang giữ** | Vào ngay (đọc song song) | Bị chặn (đợi toàn bộ Reader hiện tại gọi `RUnlock`) |
| **Có Writer đang chờ tới lượt** | **Bị chặn** (nhường quyền cho Writer tránh bị bỏ đói) | Bị chặn |
| **Có 1 Writer đang giữ** | Bị chặn | Bị chặn |

Chi tiết ở dòng thứ ba rất đáng chú ý: ngay khi có một goroutine gọi `Lock()` để chờ ghi, `sync.RWMutex` sẽ chặn tất cả lời gọi `RLock()` đến sau. Cơ chế này ngăn tình trạng dòng yêu cầu đọc liên tục khiến tác vụ ghi phải chờ vô thời hạn (writer starvation).

## So sánh `sync.Mutex` và `sync.RWMutex`

| Tiêu chí | `sync.Mutex` | `sync.RWMutex` |
| --- | --- | --- |
| **Quyền truy cập** | Độc quyền 100% (1 goroutine tại một thời điểm) | Chia sẻ khi đọc (N reader) hoặc độc quyền khi ghi (1 writer) |
| **Chi phí nội bộ (Overhead)** | Thấp (1 trường trạng thái `state` và 1 semaphore) | Cao hơn (bọc 1 `sync.Mutex` bên trong kèm 2 semaphore và bộ đếm atomic) |
| **Khi tỷ lệ đọc/ghi cân bằng** | Nhanh hơn | Thường chậm hơn do chi phí quản lý bộ đếm reader |
| **Khi đọc áp đảo (ví dụ 90%+ là đọc)** | Nghẽn cổ chai nếu vùng đọc tốn thời gian | Tận dụng tốt đa nhân CPU cho các tác vụ đọc đồng thời |
| **Rủi ro Deadlock** | Thấp hơn (chỉ cần tránh khóa lặp hoặc sai thứ tự khóa) | Cao hơn (dễ dính lỗi gọi `RLock` lồng nhau hoặc nâng cấp `RLock` lên `Lock`) |

Đừng mặc định dùng `sync.RWMutex` cho mọi bài toán có đọc và ghi. Nếu thao tác đọc cực ngắn (như đọc một số nguyên) hoặc số nhân CPU thấp, chi phí đồng bộ bộ đếm nguyên tử của `RWMutex` có thể khiến nó chậm hơn `sync.Mutex` thông thường. Hãy luôn đo thực tế bằng `go test -bench` trước khi chuyển đổi.

## Cơ chế hoạt động bên trong Go Runtime

`sync.Mutex` được thiết kế để đạt hiệu năng tối đa bằng cách phân tách hai đường thực thi:

* **Fast Path (không có tranh chấp):** Chỉ thực hiện một lệnh CAS để bật cờ khóa. Quá trình này diễn ra hoàn toàn ở tầng người dùng (user-space) trong vài nano-giây mà không tốn system call.
* **Spinning và Parking (có tranh chấp nhẹ đến nặng):** Nếu khóa đang bận trên máy đa nhân, goroutine mới đến sẽ quay vòng chờ ngắn (active spinning) với kỳ vọng khóa sắp mở. Nếu vẫn chưa lấy được, Go Runtime đưa goroutine vào trạng thái ngủ (`gopark`) thông qua hàng đợi semaphore để nhường CPU cho goroutine khác.
* **Chế độ Thường (Normal Mode) vs. Chế độ Đói tài nguyên (Starvation Mode):**
* Ở **Normal Mode**, các goroutine đang chờ thức dậy theo thứ tự FIFO nhưng vẫn phải cạnh tranh khóa với goroutine mới vừa đến (nhằm tối ưu thông lượng vì goroutine mới đang sẵn trên CPU).
* Nếu một goroutine phải chờ quá **1 mili-giây**, mutex tự động chuyển sang **Starvation Mode**: quyền sở hữu khóa được trao trực tiếp từ goroutine gọi `Unlock()` sang goroutine đứng đầu hàng đợi. Nhờ đó, độ trễ đuôi (tail latency) được kiểm soát và không có goroutine nào bị bỏ đói mãi mãi.



## Ví dụ thực tế: Bộ nhớ đệm an toàn đồng thời với `sync.RWMutex`

Kiểu `map` tích hợp sẵn của Go không an toàn khi vừa đọc vừa ghi đồng thời (sẽ gây lỗi fatal crash). Ví dụ dưới đây bọc `map` trong một `struct` sử dụng `sync.RWMutex`:

```go
package main

import (
	"fmt"
	"sync"
)

type SafeCache struct {
	mu   sync.RWMutex // Dùng trường có tên, không embed ẩn danh
	data map[string]string
}

func NewSafeCache() *SafeCache {
	return &SafeCache{
		data: make(map[string]string),
	}
}

// Dùng pointer receiver (*SafeCache) để tránh sao chép mutex
func (c *SafeCache) Get(key string) (string, bool) {
	c.mu.RLock()
	defer c.mu.RUnlock()

	val, ok := c.data[key]
	return val, ok
}

func (c *SafeCache) Set(key, value string) {
	c.mu.Lock()
	defer c.mu.Unlock()

	c.data[key] = value
}

func main() {
	cache := NewSafeCache()
	var wg sync.WaitGroup

	// 1 goroutine ghi dữ liệu
	cache.Set("lang", "Go")

	// 5 goroutine đọc đồng thời mà không chặn lẫn nhau
	for i := 1; i <= 5; i++ {
		wg.Add(1)
		go func(id int) {
			defer wg.Done()
			if v, ok := cache.Get("lang"); ok {
				fmt.Printf("Reader %d đọc được: %s\n", id, v)
			}
		}(i)
	}

	// 1 goroutine cập nhật dữ liệu (khóa độc quyền)
	wg.Add(1)
	go func() {
		defer wg.Done()
		cache.Set("lang", "Golang")
		fmt.Println("Writer đã cập nhật giá trị")
	}()

	wg.Wait()
}

```

## Quy tắc sử dụng và các lỗi phổ biến cần tránh

* **Tuyệt đối không sao chép Mutex sau lần dùng đầu tiên:** Khi truyền một `struct` chứa `sync.Mutex` theo giá trị (by value) hoặc dùng value receiver, Go sẽ tạo một bản sao độc lập của khóa khiến việc bảo vệ dữ liệu mất hoàn toàn tác dụng. Luôn dùng con trỏ (`*Struct`) và kiểm tra tự động bằng lệnh `go vet` (công cụ có sẵn bộ kiểm tra `copylocks`).
* **Mutex trong Go không hỗ trợ tái nhập (Non-reentrant):** Nếu một goroutine đang giữ `mu.Lock()` rồi gọi một hàm khác cũng gọi lại `mu.Lock()` trên cùng mutex đó, chương trình sẽ lập tức rơi vào **deadlock**. Tương tự, với `RWMutex`, không bao giờ được nâng cấp khóa (đang giữ `RLock()` rồi gọi `Lock()`) hoặc gọi `RLock()` đệ quy — vì nếu có một writer xen vào giữa, toàn bộ chuỗi sẽ treo cứng.
* **Không nhúng ẩn danh (embed) `sync.Mutex` vào struct công khai:** Nếu viết `type Cache struct { sync.Mutex }`, các phương thức `Lock()` và `Unlock()` sẽ bị lộ ra API bên ngoài, cho phép mã gọi tùy ý khóa trực tiếp từ bên ngoài và dễ gây deadlock. Hãy luôn đặt tên tường minh dạng `mu sync.Mutex` (không viết hoa chữ đầu để giữ phạm vi nội bộ).
* **Giữ vùng khóa càng ngắn càng tốt:** Chỉ khóa đúng thao tác đọc/ghi bộ nhớ. Tránh thực hiện lời gọi mạng, truy vấn cơ sở dữ liệu hay chờ channel bên trong `Lock()`...`Unlock()` vì sẽ làm tắc nghẽn toàn bộ các goroutine khác.
* **Luôn ưu tiên `defer mu.Unlock()`:** Đảm bảo khóa chắc chắn được mở kể cả khi hàm `return` sớm hoặc phát sinh `panic`. Chỉ gọi `mu.Unlock()` thủ công khi cần giải phóng khóa sớm giữa thân hàm (ví dụ trước khi thực hiện tác vụ I/O nặng) hoặc trên các đường chạy cực nóng đã được chứng minh bằng benchmark.

Nếu bạn muốn xem thêm hướng dẫn thực hành trực quan bằng tiếng Việt về cách đặt khóa đúng phạm vi và tránh các lỗi thường gặp, bạn có thể tham khảo video [Cách dùng Mutex và RWMutex đúng đoạn code trong Go](https://www.youtube.com/watch?v=xJMAYjEDrno).
