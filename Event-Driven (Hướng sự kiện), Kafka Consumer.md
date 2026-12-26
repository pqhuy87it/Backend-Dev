Trong kiến trúc **Event-Driven (Hướng sự kiện)**, **Kafka Consumer** không chỉ là một vòng lặp đọc dữ liệu từ Broker, mà là động cơ điều khiển toàn bộ luồng nghiệp vụ bất đồng bộ (xử lý đơn hàng, cập nhật Read Model, chạy bước tiếp theo của Async Saga, gửi thông báo).

Trong hệ sinh thái ngôn ngữ Go hiện đại, **`franz-go`** (`[github.com/twmb/franz-go/pkg/kgo](https://github.com/twmb/franz-go/pkg/kgo)`) là thư viện Kafka Client hàng đầu nhờ viết hoàn toàn bằng Pure Go (không cần CGO), bám sát các chuẩn giao thức Kafka mới nhất (KRaft, Cooperative Rebalancing, Transactions) và thiết kế vòng đời tiêu thụ sự kiện cực kỳ an toàn cho môi trường Production.

---

## 1. Tại sao chọn `franz-go` thay vì các thư viện Kafka khác trong Go?

Trước khi viết code Consumer, việc chọn đúng thư viện quyết định trực tiếp đến chi phí vận hành Docker, tốc độ xử lý và khả năng tránh lỗi mất dữ liệu khi Rebalance:

| Tiêu chí | `franz-go` (`kgo`) | `confluent-kafka-go` | `IBM/sarama` | `segmentio/kafka-go` |
| --- | --- | --- | --- | --- |
| **Bản chất** | **Pure Go** (không CGO) | Bọc thư viện C (`librdkafka`) | Pure Go | Pure Go |
| **Build Docker / Cross-compile** | Cực nhanh, chạy được trên ảnh `scratch`/`distroless` | Phức tạp, phụ thuộc thư viện C (`glibc`/`musl`) | Nhanh | Nhanh |
| **Cooperative Sticky Rebalance** | **Hỗ trợ mặc định & hoàn chỉnh** | Có | Hạn chế / cấu hình phức tạp | Không hỗ trợ đầy đủ |
| **Chống xung đột Rebalance** | Có sẵn `BlockRebalanceOnPoll()` | Quản lý qua callback C | Phức tạp ở `ConsumerGroupHandler` | Thiếu hook chi tiết |
| **Exactly-Once (Transactions)** | Hỗ trợ đầy đủ (EOS) | Hỗ trợ đầy đủ | Hạn chế | Không hỗ trợ |
| **Tích hợp Producer + Consumer** | Dùng chung 1 `kgo.Client` gọn nhẹ | Tách riêng hoàn toàn | Tách riêng | Tách riêng |

Điểm mạnh nổi bật của `franz-go` cho kiến trúc Event-Driven là một instance `kgo.Client` có thể **vừa làm Consumer đọc sự kiện, vừa làm Producer đẩy sự kiện kế tiếp hoặc đẩy bản ghi lỗi sang Dead Letter Topic (DLQ)** mà không phải duy trì hai cụm kết nối mạng độc lập.

---

## 2. Vòng đời cốt lõi của Kafka Consumer trong `franz-go`

Để đạt chuẩn **At-Least-Once Delivery** (không bao giờ mất sự kiện khi Pod bị tắt đột ngột), luồng Event-Driven với `franz-go` vận hành theo 4 nguyên tắc kỹ thuật sau:

### ① Tắt Auto-Commit và tự chủ động Commit Offset

Mặc định, nhiều thư viện Kafka bật Auto-Commit theo chu kỳ thời gian (ví dụ mỗi 5 giây). Điều này cực kỳ nguy hiểm trong Event-Driven: nếu Consumer vừa kéo 100 sự kiện vào RAM, Auto-Commit kịp đẩy Offset lên Broker, rồi 1 giây sau Pod bị Kubernetes `OOMKill` trước khi ghi xuống Database, **toàn bộ 100 sự kiện đó bị mất vĩnh viễn**.

Với `franz-go`, chuẩn Production luôn bật **`kgo.DisableAutoCommit()`** và thực hiện theo trình tự nghiêm ngặt:

1. Kéo lô sự kiện bằng `cl.PollFetches(ctx)` (hoặc `cl.PollRecords(ctx, maxRecords)` để giới hạn số bản ghi mỗi lượt tránh quá tải RAM).
2. Thực thi nghiệp vụ kèm kiểm tra **Idempotency Key** trong Database.
3. Đánh dấu bản ghi đã xong bằng `cl.MarkCommitRecords(rec)` (hoặc gom toàn bộ lô) rồi gọi **`cl.CommitMarkedOffsets(ctx)`** / **`cl.CommitUncommittedOffsets(ctx)`**.

### ② Chống xung đột Rebalance với `BlockRebalanceOnPoll()`

Khi một Pod mới khởi động hoặc Pod cũ bị sập, Kafka kích hoạt **Rebalance** (chia lại quyền sở hữu các Partition trong Consumer Group). Nếu Rebalance diễn ra đúng lúc goroutine xử lý nghiệp vụ đang chạy dở bản ghi cũ, tiến trình mới có thể đọc trùng hoặc ghi đè Offset sai.

`franz-go` cung cấp cơ chế khóa thông minh **`kgo.BlockRebalanceOnPoll()`**:

* Ngay khi `PollFetches` trả về dữ liệu, `franz-go` tạm hoãn mọi yêu cầu Rebalance ở nền.
* Bạn yên tâm xử lý xong toàn bộ lô sự kiện hiện tại và Commit Offset sạch sẽ.
* Cuối vòng lặp, bạn gọi **`cl.AllowRebalance()`** để báo cho `franz-go` biết đã an toàn nếu cần thực hiện Rebalance.

### ③ Cooperative Sticky Rebalancing (Không làm "đứng hình" toàn hệ thống)

Các Consumer cũ dùng cơ chế **Eager Rebalance (Stop-the-World)**: mỗi khi thêm 1 Pod mới, **tất cả** các Pod đang chạy buộc phải ngừng xử lý và trả lại toàn bộ Partition rồi mới chia lại từ đầu, gây tăng vọt độ trễ (Consumer Lag).

`franz-go` sử dụng **`kgo.CooperativeStickyBalancer()`**: chỉ thu hồi đúng vài Partition cần chuyển giao sang Pod mới, trong khi các Partition còn lại trên những Pod khác vẫn tiếp tục tiêu thụ sự kiện hoàn toàn bình thường không bị gián đoạn.

---

## 3. Kiến trúc mở rộng thông lượng: Per-Partition Worker Pattern

Đây là bài toán thực chiến phân biệt rõ Consumer viết kiểu thử nghiệm và Consumer chạy tải lớn:

* **Sai lầm 1 — Xử lý tuần tự toàn bộ lô trong 1 goroutine:** Nếu 1 Pod được giao 6 Partitions và mỗi sự kiện cần gọi Database + gRPC mất 50ms, 5 Partition kia phải ngồi chờ vô ích. Tệ hơn, nếu tổng thời gian xử lý 1 lô vượt quá `max.poll.interval.ms` (mặc định 5 phút), Kafka tưởng Pod đã chết và đá nó khỏi Consumer Group, gây ra vòng lặp **Rebalance Storm**.
* **Sai lầm 2 — Tạo goroutine tự do cho từng bản ghi (`go process(rec)`):** Phá vỡ hoàn toàn **thứ tự sự kiện (Ordering)** trong cùng một Partition (ví dụ sự kiện `OrderPaid` có thể chạy trước `OrderCreated`). Nghiêm trọng hơn, nếu bản ghi Offset `10` chạy xong trước Offset `9` và bạn commit Offset `10`, khi Pod sập thì Offset `9` sẽ bị bỏ qua vĩnh viễn.

### Giải pháp chuẩn: Mỗi Partition sở hữu 1 Worker Goroutine riêng

Ta tận dụng 3 hook vòng đời của `franz-go` để gắn chặt vòng đời Goroutine với vòng đời Partition:

1. **`OnPartitionsAssigned`:** Khi Pod được Kafka giao thêm Partition `P`, khởi tạo một struct `partitionConsumer` gồm 1 buffered channel (`chan *kgo.Record`) và 1 worker goroutine đọc tuần tự từ channel đó.
2. **Phân phối trong `PollFetches`:** Vòng lặp chính duyệt `fetches.EachPartition(...)` và đẩy bản ghi vào đúng channel của Partition tương ứng. Nhờ đó:
* **Giữa các Partition khác nhau:** Chạy song song hoàn toàn trên nhiều CPU core.
* **Bên trong cùng 1 Partition:** Giữ nguyên thứ tự 100%, xử lý xong Offset nào thì gọi `cl.MarkCommitRecords(rec)` đúng theo thứ tự đó.


3. **`OnPartitionsRevoked` (Bàn giao êm dịu):** Trước khi nhả Partition `P` sang Pod khác (hoặc khi tắt Pod), đóng channel của `P`, chờ worker xử lý nốt các bản ghi đang nằm trong hàng đợi (Drain), rồi gọi `cl.CommitMarkedOffsets(ctx)` một lần cuối trước khi trả quyền.
4. **`OnPartitionsLost` (Mất quyền đột ngột do rớt mạng):** Hủy `context` của worker Partition `P` ngay lập tức và **không Commit Offset** vì Partition đã thuộc về Pod khác.

---

## 4. Xử lý lỗi (Retry vs. Poison Pill / DLQ) & Graceful Shutdown

Trong kiến trúc Event-Driven, một Consumer tốt phải phân biệt rạch ròi hai loại lỗi để không bị kẹt đứng cả Partition (**Head-of-Line Blocking**):

* **Lỗi tạm thời (Transient Error):** Ví dụ Database bị khóa tạm, mạng chập chờn, hoặc service đích trả `503 Service Unavailable`. Chiến lược: Retry tại chỗ theo **Exponential Backoff + Jitter** (ví dụ 3 lần: 200ms → 500ms → 1s). Nếu vẫn lỗi, chuyển sang **Retry Topic** có độ trễ (1 phút, 5 phút) để không làm chậm các sự kiện hợp lệ đứng sau.
* **Lỗi vĩnh viễn (Poison Pill / Non-Retryable Error):** Ví dụ chuỗi JSON bị vỡ cú pháp, thiếu trường bắt buộc, hoặc lỗi vi phạm nghiệp vụ không thể tự khỏi dù retry 1.000 lần. Chiến lược bắt buộc:
1. Đóng gói lại bản ghi gốc kèm Header chẩn đoán (`x-error-reason`, `x-origin-topic`, `x-origin-partition`, `x-origin-offset`) và đẩy sang **Dead Letter Topic (`order-events.dlq`)** bằng chính `cl.ProduceSync()`.
2. Sau khi DLQ xác nhận đã lưu an toàn, **vẫn đánh dấu Commit Offset** cho bản ghi lỗi đó để Partition đi tiếp sang bản ghi kế tiếp.


* **Graceful Shutdown (Chuẩn Kubernetes):** Khi nhận tín hiệu `SIGTERM`, dừng gọi `PollFetches` mới, đợi các bản ghi đang chạy dở kết thúc trong giới hạn `terminationGracePeriodSeconds`, commit toàn bộ Offset đã xử lý xong, và gọi `cl.Close()` để gửi yêu cầu rời nhóm (`LeaveGroup`) ngay lập tức tới Kafka Broker.

---

## 5. Ví dụ Code `franz-go` chuẩn Production

Đoạn mã Go dưới đây minh họa cấu trúc một Kafka Consumer Event-Driven gọn, an toàn cho Production tích hợp đủ **Manual Commit**, **BlockRebalanceOnPoll**, **Idempotent Handler**, **Dead Letter Queue (DLQ)** và **Graceful Shutdown**:

```go
package main

import (
	"context"
	"encoding/json"
	"errors"
	"log/slog"
	"os/signal"
	"syscall"
	"time"

	"github.com/twmb/franz-go/pkg/kgo"
)

type OrderCreatedEvent struct {
	EventID string `json:"event_id"` // Dùng làm Idempotency Key
	OrderID string `json:"order_id"`
	Amount  int64  `json:"amount"`
}

var ErrPoisonPill = errors.New("invalid event payload")

func main() {
	// Lắng nghe SIGINT / SIGTERM để thực hiện Graceful Shutdown
	ctx, stop := signal.NotifyContext(context.Background(), syscall.SIGINT, syscall.SIGTERM)
	defer stop()

	cl, err := kgo.NewClient(
		kgo.SeedBrokers("localhost:9092"),
		kgo.ConsumerGroup("payment-saga-consumer"),
		kgo.ConsumeTopics("order-events"),
		kgo.DisableAutoCommit(),                      // Bắt buộc để đạt At-Least-Once
		kgo.BlockRebalanceOnPoll(),                   // Ngăn Rebalance chen ngang khi đang xử lý lô
		kgo.Balancers(kgo.CooperativeStickyBalancer()),
		kgo.OnPartitionsRevoked(func(rCtx context.Context, c *kgo.Client, revoked map[string][]int32) {
			slog.Info("Rebalance: đang bàn giao partitions", "revoked", revoked)
			// Commit sạch toàn bộ offset đã xử lý xong trước khi nhả Partition
			if err := c.CommitUncommittedOffsets(rCtx); err != nil {
				slog.Error("Commit trước khi revoke thất bại", "err", err)
			}
		}),
	)
	if err != nil {
		panic(err)
	}
	defer cl.Close() // Rời Consumer Group sạch sẽ khi tắt Pod

	slog.Info("Kafka Consumer (franz-go) đã sẵn sàng...")

	for {
		// Kéo tối đa 100 bản ghi mỗi lượt để kiểm soát RAM và thời gian xử lý
		fetches := cl.PollRecords(ctx, 100)
		if fetches.IsClientClosed() || errors.Is(ctx.Err(), context.Canceled) {
			break
		}

		fetches.EachError(func(topic string, partition int32, err error) {
			slog.Error("Lỗi kéo dữ liệu Kafka", "topic", topic, "partition", partition, "err", err)
		})

		// Duyệt theo từng Partition (có thể chạy song song mỗi Partition 1 goroutine ở tải cao)
		fetches.EachPartition(func(p kgo.FetchTopicPartition) {
			for _, rec := range p.Records {
				if err := processWithRetry(ctx, rec); err != nil {
					// Nếu là Poison Pill hoặc hết lượt retry -> Đẩy vào DLQ để không kẹt Partition
					if dlqErr := publishToDLQ(ctx, cl, rec, err); dlqErr != nil {
						slog.Error("Ghi DLQ thất bại - dừng commit partition này", "err", dlqErr)
						return // Không commit offset để Kafka gửi lại ở lượt sau
					}
				}
				// Chỉ đánh dấu commit SAU KHI xử lý thành công hoặc đã đẩy an toàn vào DLQ
				cl.MarkCommitRecords(rec)
			}
		})

		// Commit các bản ghi đã đánh dấu xong (dùng context tách rời để hoàn tất khi đang shutdown)
		commitCtx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
		if err := cl.CommitMarkedOffsets(commitCtx); err != nil {
			slog.Error("CommitMarkedOffsets thất bại", "err", err)
		}
		cancel()

		// Mở khóa cho phép Rebalance nếu Kafka có yêu cầu đang chờ
		cl.AllowRebalance()
	}

	slog.Info("Consumer đã dừng hoàn toàn.")
}

func processWithRetry(ctx context.Context, rec *kgo.Record) error {
	var evt OrderCreatedEvent
	if err := json.Unmarshal(rec.Value, &evt); err != nil {
		return errors.Join(ErrPoisonPill, err) // Lỗi JSON không bao giờ retry
	}

	const maxAttempts = 3
	for attempt := 1; attempt <= maxAttempts; attempt++ {
		err := handleOrderIdempotently(ctx, evt)
		if err == nil {
			return nil
		}
		if errors.Is(err, ErrPoisonPill) {
			return err
		}
		// Exponential Backoff đơn giản cho lỗi mạng / DB tạm thời
		backoff := time.Duration(attempt*attempt) * 200 * time.Millisecond
		select {
		case <-ctx.Done():
			return ctx.Err()
		case <-time.After(backoff):
		}
	}
	return errors.New("vượt quá số lần retry cho lỗi tạm thời")
}

func handleOrderIdempotently(ctx context.Context, evt OrderCreatedEvent) error {
	// Thực tế: INSERT INTO processed_events(event_id) ... ON CONFLICT DO NOTHING
	// trong cùng Local DB Transaction với nghiệp vụ trừ tiền / cập nhật trạng thái Saga.
	slog.Info("Đã xử lý sự kiện", "event_id", evt.EventID, "order_id", evt.OrderID)
	return nil
}

func publishToDLQ(ctx context.Context, cl *kgo.Client, orig *kgo.Record, cause error) error {
	dlqRec := &kgo.Record{
		Topic: orig.Topic + ".dlq",
		Key:   orig.Key,
		Value: orig.Value,
		Headers: append(orig.Headers,
			kgo.RecordHeader{Key: "x-error-reason", Value: []byte(cause.Error())},
			kgo.RecordHeader{Key: "x-origin-topic", Value: []byte(orig.Topic)},
		),
	}
	return cl.ProduceSync(ctx, dlqRec).FirstErr()
}

```

---

## 6. Mô phỏng trực quan: Kiến trúc & Vòng đời Consumer `franz-go`

Bạn có thể chuyển đổi qua 4 kịch bản thực tế dưới đây (**Luồng At-Least-Once với Manual Commit**, **Xử lý song song theo Partition Worker**, **Cooperative Sticky Rebalance & Drain**, và **Xử lý Poison Pill sang DLQ**) rồi đi từng bước để quan sát trạng thái khóa `BlockRebalanceOnPoll`, Offset đã đánh dấu (`Marked`) so với đã xác nhận (`Committed`) trên Broker và luồng bảo vệ chống mất dữ liệu:

---
