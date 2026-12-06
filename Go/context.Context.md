**`context.Context`** là interface tiêu chuẩn trong Go dùng để truyền **tín hiệu hủy bỏ (cancellation)**, **giới hạn thời gian (deadline/timeout)** và **dữ liệu theo phạm vi yêu cầu (request-scoped values)** xuyên suốt qua ranh giới API và các chuỗi goroutine. Trong các hệ thống backend, đây là công cụ cốt lõi giúp dừng ngay các truy vấn cơ sở dữ liệu hay lời gọi mạng không còn cần thiết khi người dùng ngắt kết nối hoặc tác vụ vượt quá thời gian cho phép.

## Cây phân cấp Context và cơ chế lan truyền

Mọi context trong Go đều **bất biến (immutable)** và được tổ chức thành cấu trúc **cây phân cấp** bắt đầu từ một context gốc (thường là `Background Context`). Khi cần bổ sung khả năng hủy, thời hạn hoặc dữ liệu, bạn không sửa trực tiếp context cũ mà tạo ra một context con bọc lấy context cha thông qua các hàm `With*`:

---

---

Sơ đồ trên minh họa nguyên tắc hoạt động quan trọng nhất của `context.Context` — **lan truyền một chiều từ trên xuống dưới**:

* **Hủy cha sẽ hủy toàn bộ nhánh con:** Nếu nút `WithCancel` bị hủy, tín hiệu hủy lập tức lan xuống tất cả nút con trực thuộc nó (`WithValue`, `WithTimeout`, `WithValue`).
* **Hủy con không ảnh hưởng đến cha và anh em:** Nếu nút `WithTimeout` hết hạn hoặc bị hủy, nút cha `WithCancel` và nhánh bên cạnh (`WithValue` dẫn tới `WithDeadline`) vẫn tiếp tục hoạt động bình thường.
* **Tra cứu dữ liệu đi ngược từ dưới lên trên:** Khi gọi lấy giá trị ở một nút lá, Go tìm tại nút hiện tại trước; nếu không có, nó lần ngược lên từng nút cha cho đến `Background Context`.

## Cấu trúc Interface `context.Context`

Gói `context` định nghĩa interface gồm đúng 4 phương thức tối giản:

```go
type Context interface {
    // Trả về thời điểm context tự động hủy (ok == false nếu không đặt deadline)
    Deadline() (deadline time.Time, ok bool)

    // Trả về channel chỉ đọc; channel này sẽ ĐÓNG khi context bị hủy hoặc hết hạn
    Done() <-chan struct{}

    // Trả về nil nếu Done() chưa đóng; ngược lại trả về nguyên nhân:
    // context.Canceled hoặc context.DeadlineExceeded
    Err() error

    // Trả về giá trị gắn với key, hoặc nil nếu không tìm thấy
    Value(key any) any
}

```

Điểm thiết kế tinh tế nằm ở phương thức `Done()`: thay vì gửi một giá trị vào channel (chỉ một goroutine nhận được), Go **đóng channel** `Done()`. Theo đặc tính của channel đã đóng, thao tác đọc từ `<-ctx.Done()` lập tức bỏ chặn trên **mọi goroutine** đang lắng nghe cùng lúc, tạo thành cơ chế phát sóng (broadcast) tín hiệu dừng hoàn hảo.

## Các hàm khởi tạo và dẫn xuất phổ biến

| Hàm | Loại | Mục đích & Hành vi chính |
| --- | --- | --- |
| **`context.Background()`** | Gốc (Root) | Context rỗng, không bao giờ bị hủy, không có deadline hay value. Dùng ở điểm khởi đầu (`main`, init, top-level request). |
| **`context.TODO()`** | Gốc (Root) | Giống `Background()` về bản chất, dùng để đánh dấu tạm thời khi chưa xác định sẽ nhận context từ đâu hoặc đang tái cấu trúc mã nguồn. |
| **`context.WithCancel(parent)`** | Dẫn xuất | Trả về `(ctx, cancel)`. Gọi `cancel()` để chủ động hủy `ctx` và toàn bộ nhánh con. |
| **`context.WithTimeout(parent, d)`** | Dẫn xuất | Tự động hủy sau một khoảng thời gian `d` (thực chất là hàm tiện ích gọi `WithDeadline(parent, time.Now().Add(d))`). |
| **`context.WithDeadline(parent, t)`** | Dẫn xuất | Tự động hủy tại một mốc thời gian tuyệt đối `t`. Nếu `parent` có deadline sớm hơn `t`, deadline của cha được giữ nguyên. |
| **`context.WithValue(parent, k, v)`** | Dẫn xuất | Đính kèm cặp khóa-giá trị `(k, v)` vào context mới mà không làm thay đổi trạng thái hủy của cha. |

Bên cạnh các hàm kinh điển trên, các phiên bản Go hiện đại bổ sung thêm nhiều tiện ích thực tiễn:

* **Hàm kèm nguyên nhân (`WithCancelCause`, `WithTimeoutCause`, `WithDeadlineCause`):** Cho phép đính kèm lỗi tùy chỉnh khi hủy và đọc lại qua `context.Cause(ctx)` thay vì chỉ nhận lỗi chung `context.Canceled`.
* **`context.WithoutCancel(parent)`:** Tạo context kế thừa toàn bộ `Value` từ cha nhưng tách rời khỏi tín hiệu hủy và deadline — rất hữu ích khi cần chạy tác vụ nền (như ghi audit log) sau khi HTTP request đã trả phản hồi.
* **`context.AfterFunc(ctx, f)`:** Đăng ký hàm dọn dẹp `f` tự động chạy trên một goroutine riêng ngay sau khi `ctx` kết thúc.
* **`t.Context()` trong gói `testing`:** Từ Go 1.24, các hàm kiểm thử có sẵn `t.Context()` trả về context tự động bị hủy ngay khi test kết thúc và trước khi chạy các hàm cleanup.

## Ví dụ thực tế: Hủy Goroutine với Timeout và Value

Đoạn mã dưới đây minh họa cách kết hợp `WithValue`, `WithTimeout`, `defer cancel()` và câu lệnh `select` để kiểm soát một tác vụ truy vấn chậm:

```go
package main

import (
	"context"
	"fmt"
	"time"
)

// Định nghĩa kiểu khóa riêng (unexported) để tránh xung đột giữa các package
type ctxKey string

const traceIDKey ctxKey = "trace_id"

func fetchDatabase(ctx context.Context, resultCh chan<- string) {
	traceID, _ := ctx.Value(traceIDKey).(string)
	fmt.Printf("[%s] Bắt đầu truy vấn DB...\n", traceID)

	// Giả lập truy vấn mất 3 giây, đồng thời lắng nghe tín hiệu hủy từ ctx
	select {
	case <-time.After(3 * time.Second):
		resultCh <- "Dữ liệu người dùng"
	case <-ctx.Done():
		fmt.Printf("[%s] Hủy truy vấn DB vì: %v\n", traceID, ctx.Err())
	}
}

func main() {
	// 1. Tạo context gốc gắn kèm Trace ID
	baseCtx := context.WithValue(context.Background(), traceIDKey, "REQ-9821")

	// 2. Tạo context con có giới hạn thời gian 1 giây
	ctx, cancel := context.WithTimeout(baseCtx, 1*time.Second)
	defer cancel() // Luôn defer cancel() để giải phóng timer và tài nguyên

	resultCh := make(chan string, 1)
	go fetchDatabase(ctx, resultCh)

	// 3. Chờ kết quả hoặc chờ context hết hạn
	select {
	case res := <-resultCh:
		fmt.Println("Nhận kết quả:", res)
	case <-ctx.Done():
		fmt.Println("Main dừng chờ:", ctx.Err())
	}

	// Cho goroutine con kịp in log trước khi main kết thúc
	time.Sleep(100 * time.Millisecond)
}

```

Khi chạy chương trình, vì truy vấn mất 3 giây còn timeout chỉ đặt 1 giây, `ctx.Done()` sẽ đóng ở giây thứ 1. Cả `main` và `fetchDatabase` đều thoát sạch với lỗi `context deadline exceeded` thay vì treo goroutine.

## Quy tắc vàng và lỗi thường gặp

* **Context không tự động "giết" Goroutine:** Gọi `cancel()` không ép buộc dừng một goroutine đang chạy vòng lặp nặng. Nó chỉ đóng channel `Done()`. Mã nguồn của bạn bắt buộc phải kiểm tra `<-ctx.Done()` trong vòng lặp/`select` hoặc truyền `ctx` xuống các thư viện hỗ trợ sẵn (như `http.NewRequestWithContext`, `sql.DB.QueryContext`).
* **Luôn truyền `ctx` là tham số đầu tiên và không lưu vào `struct`:** Theo quy ước chuẩn của Go, chữ ký hàm luôn có dạng `func DoSomething(ctx context.Context, arg Arg)`. Lưu `context.Context` làm trường dữ liệu trong `struct` làm mờ vòng đời của nó và dễ gây lỗi hủy chéo giữa các request khác nhau.
* **Luôn gọi `defer cancel()` ngay sau khi tạo:** Ngay cả với `WithTimeout` hay `WithDeadline`, nếu tác vụ xong trước thời hạn mà bạn không gọi `cancel()`, bộ đếm thời gian nội bộ và liên kết tham chiếu từ context cha vẫn bị giữ trong bộ nhớ cho đến lúc hết hạn (gây rò rỉ tài nguyên). Công cụ `go vet` sẽ cảnh báo lỗi này.
* **Không truyền `nil` làm Context:** Nếu chưa có context thích hợp, hãy truyền `context.TODO()` thay vì `nil` để tránh gây `panic` khi hàm bên dưới gọi `ctx.Done()`.
* **Dùng `WithValue` đúng mục đích:** Chỉ lưu các siêu dữ liệu xuyên suốt theo request (trace ID, request ID, thông tin xác thực từ middleware). Tuyệt đối không dùng `WithValue` để truyền tham số tùy chọn cho hàm hay truyền các phụ thuộc như database connection, logger chính, vì nó phá vỡ tính tường minh của chữ ký hàm và làm mất khả năng kiểm tra kiểu ở bước biên dịch.

Nếu muốn xem phần trực quan hóa sâu hơn về cách context điều khiển vòng đời goroutine, truyền dữ liệu nhẹ và ngắt cả chuỗi tác vụ theo luồng request trong thực tế, bạn có thể tham khảo video [Làm Chủ Context trong Go](https://www.youtube.com/watch?v=yJcna0i-adE).
