**SSE (Server-Sent Events)** là chuẩn giao tiếp thời gian thực cho phép máy chủ chủ động đẩy dòng sự kiện **một chiều (Server → Client)** trên một kết nối HTTP tiêu chuẩn được giữ mở liên tục. Khi đưa SSE vào kiến trúc **Stateless BFF / Microservices**, thách thức lớn nhất không nằm ở cú pháp lập trình mà ở việc **một kết nối HTTP kéo dài nhiều phút lập tức phá vỡ bản chất Stateless**, làm lộ ra hàng loạt giới hạn của **Horizontal Scaling** (mở rộng ngang theo số lượng Pod).

---

## 1. Cơ chế hoạt động của SSE (Server-Sent Events)

Khác với REST thông thường (mở kết nối → trả 1 cục JSON → đóng kết nối), SSE giữ mở kết nối HTTP với header phản hồi bắt buộc là `Content-Type: text/event-stream`. Sơ đồ dưới đây minh họa vòng đời một luồng SSE cơ bản giữa `CLIENT` và `SERVER`:

---

---

1. **`open connection`:** `CLIENT` mở một yêu cầu HTTP `GET` thông thường tới endpoint (ví dụ `/sse/orders`).
2. **Đẩy luồng `event`:** `SERVER` không đóng luồng phản hồi mà giữ mở socket. Bất cứ khi nào có biến động trạng thái (như đơn hàng vừa thanh toán xong hoặc AI sinh ra từng token văn bản), `SERVER` ghi từng khối văn bản UTF-8 vào luồng và ép đẩy xuống mạng ngay lập tức (`flush`).
3. **`close connection`:** Kết nối chỉ kết thúc khi `CLIENT` rời trang, `SERVER` chủ động đóng luồng, hoặc kết nối mạng bị gián đoạn.

### Định dạng gói tin chuẩn (Wire Format)

Mỗi sự kiện trong luồng SSE là văn bản thuần, ngăn cách nhau bằng **hai ký tự xuống dòng liên tiếp (`\n\n`)**:

```http
HTTP/1.1 200 OK
Content-Type: text/event-stream
Cache-Control: no-cache
Connection: keep-alive
X-Accel-Buffering: no

: keep-alive

id: 1732981001-0
event: order_status_changed
retry: 3000
data: {"order_id":"ORD-101","status":"PAID"}


```

* **`id:`** Mã định danh duy nhất cho từng sự kiện. Nếu mạng rớt và trình duyệt tự kết nối lại, trình duyệt **tự động gửi kèm header `Last-Event-ID: 1732981001-0`** để máy chủ biết cần bù lại các sự kiện bị bỏ lỡ từ mốc nào.
* **`event:`** Tên kênh sự kiện (mặc định là `message`) để Client lắng nghe phân tách từng nghiệp vụ.
* **`data:`** Dữ liệu thực tế (thường là chuỗi JSON).
* **`retry:`** Thời gian chờ (mili-giây) trước khi Client tự động kết nối lại khi mất mạng.
* **`: keep-alive`:** Dòng bắt đầu bằng dấu hai chấm là dòng chú thích (comment), trình duyệt tự bỏ qua nhưng đủ để giữ kết nối sống (**Heartbeat**) không bị Load Balancer hoặc Firewall cắt vì nhàn rỗi.

### So sánh nhanh SSE với WebSocket và Long Polling

| Tiêu chí | SSE (Server-Sent Events) | WebSocket | Long Polling |
| --- | --- | --- | --- |
| **Chiều truyền dữ liệu** | Một chiều (Server → Client) | Hai chiều song công (Full-Duplex) | Giả lập đẩy bằng lặp Request – Response |
| **Giao thức nền** | HTTP/1.1 hoặc **HTTP/2** tiêu chuẩn | Nâng cấp từ HTTP sang `ws://` / `wss://` | HTTP thông thường |
| **Tương thích Proxy / Firewall / CDN** | Rất cao (đi qua hạ tầng HTTP tự nhiên) | Trung bình (cần cấu hình Upgrade header riêng) | Cao nhất |
| **Tự động kết nối lại & `Last-Event-ID`** | **Tích hợp sẵn** trong chuẩn trình duyệt | Phải tự viết lại hoàn toàn ở phía Client | Tự thực hiện theo vòng lặp |
| **Định dạng dữ liệu** | Chỉ văn bản UTF-8 (JSON) | Cả văn bản lẫn nhị phân (Binary/Protobuf) | Tùy ý |
| **Ứng dụng tối ưu** | Cập nhật trạng thái đơn hàng / Async Saga, Thông báo, Dashboard, Streaming phản hồi AI | Chat tốc độ cao, Game đa người chơi, Chỉnh sửa tài liệu cộng tác | Hệ thống cũ không hỗ trợ kết nối dài |

### Hai lưu ý bắt buộc phía Client & Trình duyệt

* **Giới hạn 6 kết nối của HTTP/1.1:** Trình duyệt giới hạn tối đa **6 kết nối đồng thời tới cùng một tên miền** khi chạy trên HTTP/1.1. Nếu người dùng mở 6 tab trình duyệt có SSE, tab thứ 7 sẽ bị treo hoàn toàn (kể cả gọi API REST thường). Ở môi trường Production, **bắt buộc bật HTTP/2** để gộp hàng trăm luồng SSE và REST chạy song song trên cùng 1 kết nối TCP (Multiplexing).
* **Xác thực (Auth) với SSE:** API `EventSource` mặc định trên trình duyệt **không cho phép gắn custom header `Authorization: Bearer`**, nhưng tự động gửi `HttpOnly Cookie` (cực kỳ khớp với mô hình Web BFF). Nếu ứng dụng dùng Bearer JWT (như Mobile App hoặc SPA không dùng Cookie), hãy dùng thư viện chạy trên `fetch()` (như `@microsoft/fetch-event-source`) hoặc tạo một endpoint `POST /sse/ticket` để đổi JWT lấy một **mã vé dùng 1 lần** sống 15–30 giây rồi mới mở kết nối SSE.

---

## 2. Tại sao SSE gặp giới hạn khi Horizontal Scaling?

Trong mô hình Stateless BFF phục vụ REST thông thường, một yêu cầu chỉ sống khoảng 10–50ms rồi giải phóng hoàn toàn tài nguyên; bạn chỉ cần tăng từ 2 Pod lên 20 Pod là năng lực chịu tải tăng gần như tuyến tính.

Ngược lại, **SSE biến từng Pod thành thành phần có trạng thái kết nối (Connection-Stateful)** vì mỗi Pod phải giữ cố định bảng ánh xạ `user_id → kết nối TCP đang mở` ngay trong RAM. Khi mở rộng ngang ra nhiều Pod, hệ thống đối mặt ngay với **5 giới hạn cốt lõi**:

### ① Bài toán Split-Brain (Định tuyến sự kiện sai Pod)

Giả sử Load Balancer định tuyến kết nối SSE của `User A` vào **`Pod 1`**. Vài giây sau, một sự kiện `PaymentSucceeded` từ Kafka hoặc một lệnh `POST` từ hệ thống thanh toán lại rơi vào **`Pod 2`**. Vì `Pod 2` chỉ nhìn thấy bộ nhớ RAM của riêng nó và **không hề giữ socket TCP của `User A`**, sự kiện không thể đẩy tới trình duyệt của `User A`.

### ② Lệch tải khi Auto-Scaling (Sticky Imbalance)

Khi lưu lượng tăng đột biến và Kubernetes tự động khởi tạo thêm `Pod 3` và `Pod 4`, các kết nối SSE đã mở trước đó **vẫn bám cứng trên `Pod 1` và `Pod 2`** suốt hàng chục phút. Load Balancer tầng L4/L7 chỉ chia được các kết nối *mới mở* sang `Pod 3` và `Pod 4`, khiến cụm Pod cũ tiếp tục chịu quá tải trong khi cụm Pod mới gần như rảnh rỗi.

### ③ Cơn bão kết nối lại khi Deploy (Reconnection Storm)

Mỗi lần triển khai phiên bản mới (Rolling Update), Kubernetes gửi `SIGTERM` để tắt `Pod 1` đang giữ 10.000 kết nối SSE. Nếu cả 10.000 kết nối bị cắt trong cùng một giây, toàn bộ 10.000 trình duyệt sẽ đồng loạt tự kết nối lại vào đúng một thời điểm (Thundering Herd) — kéo theo 10.000 lượt xác thực phiên và 10.000 truy vấn bù dữ liệu `Last-Event-ID`, dễ dàng làm sập Redis hoặc Database.

### ④ Cạn kiệt tài nguyên trên mỗi Pod & Nguy cơ "Slow Client"

Mỗi kết nối SSE mở liên tục tiêu tốn cố định một File Descriptor, vùng đệm TCP ở nhân hệ điều hành (Kernel Socket Buffers) và bộ nhớ trạng thái ứng dụng.

Nghiêm trọng hơn là bài toán **Slow Client**: một người dùng đi vào thang máy khiến mạng 4G rớt xuống vài KB/giây nhưng kết nối TCP chưa kịp đóng. Nếu máy chủ vẫn tiếp tục ghi sự kiện vào hàng đợi bộ đệm gửi không giới hạn cho Client đó, RAM của Pod sẽ phình to liên tục cho đến khi bị Kubernetes `OOMKill`, kéo theo toàn bộ hàng nghìn người dùng khỏe mạnh khác trên cùng Pod đó mất kết nối.

### ⑤ Cạm bẫy từ Reverse Proxy & Load Balancer

* **Response Buffering:** NGINX và nhiều API Gateway mặc định gom đủ một khối dữ liệu (ví dụ 4 KB) rồi mới đẩy về Client để tối ưu băng thông. Điều này khiến sự kiện SSE nhỏ bị "kẹt cứng" trên Proxy không đến được trình duyệt nếu thiếu header **`X-Accel-Buffering: no`**.
* **Idle Timeout:** Các Load Balancer đám mây (như AWS ALB mặc định 60 giây, Cloudflare 100 giây) sẽ tự động cắt đứt kết nối HTTP nếu không thấy dữ liệu truyền qua trong khoảng thời gian đó — bắt buộc phải gửi dòng Heartbeat `: keep-alive\n\n` định kỳ mỗi 15–30 giây.

---

## 3. Kiến trúc vượt giới hạn Horizontal Scaling ở Production

Để mở rộng SSE lên hàng chục đến hàng trăm nghìn kết nối đồng thời trên nhiều Pod, hệ thống Production áp dụng 4 mảnh ghép kiến trúc kết hợp sau:

```
                         [ Kafka / Core Microservices ]
                                       │
                                       ▼ (Publish theo kênh: sse:tenant_a:user_42)
                     ┌───────────────────────────────────┐
                     │   Backplane Fan-out & Replay      │
                     │ (Redis Pub/Sub + Redis Streams    │
                     │         hoặc NATS JetStream)      │
                     └─────────┬───────────────┬─────────┘
             SUBSCRIBE đúng    │               │  SUBSCRIBE đúng
             user đang nối     ▼               ▼  user đang nối
                     ┌──────────────┐     ┌──────────────┐
                     │ SSE Gateway  │     │ SSE Gateway  │  ◄── Tách riêng khỏi Stateless BFF
                     │    Pod 1     │     │    Pod 2     │      (Viết bằng Go / Centrifugo)
                     └──────┬───────┘     └──────┬───────┘
                            │ (HTTP/2 SSE)       │ (HTTP/2 SSE)
                            ▼                    ▼
                       [ User A ]           [ User B ]

```

### ① Dùng Backplane Fan-out theo nhu cầu (Redis Sharded Pub/Sub hoặc NATS)

Thay vì để `Pod 2` tự tìm socket của `User A`, mọi dịch vụ phát sinh sự kiện (Kafka Consumer, Order Service) đều đẩy sự kiện lên một tầng trung gian (**Backplane**):

* **Đăng ký theo kênh đích danh (Dynamic Subscription):** Khi `User A` mở SSE tới `Pod 1`, `Pod 1` chỉ đăng ký kênh `sse:tenant_a:user_42` (hủy đăng ký ngay khi `User A` đóng kết nối). Tránh để mọi Pod đăng ký chung một kênh tổng (Global Firehose) vì khi mở rộng lên 50 Pod, mỗi Pod sẽ lãng phí 98% CPU và băng thông chỉ để đọc rồi vứt bỏ sự kiện của người dùng nằm ở Pod khác.
* **Redis Sharded Pub/Sub (từ Redis 7.0):** Khác với Pub/Sub truyền thống (phát sóng tin nhắn tới mọi node trong Redis Cluster gây nghẽn mạng nội bộ khi scale lớn), lệnh `SSUBSCRIBE` / `SPUBLISH` định tuyến kênh theo đúng Hash Slot, cho phép mở rộng ngang cả cụm Redis Backplane.
* **Tại sao không nên cho mỗi Pod SSE mở 1 Kafka Consumer Group riêng?** Mô hình Kafka Broadcast (mỗi Pod 1 `group.id` duy nhất để đọc toàn bộ sự kiện) chỉ vận hành ổn ở quy mô vài Pod và lưu lượng thấp. Khi hệ thống có hàng chục nghìn sự kiện/giây và hàng chục Pod, mọi Pod phải kéo và giải mã toàn bộ lưu lượng toàn cầu, đồng thời gây áp lực lớn lên băng thông đọc của Kafka Broker. Tách riêng **1 cụm Kafka Consumer chia tải theo Group** để đẩy sang **Redis Sharded Pub/Sub / NATS** sẽ nhẹ và mở rộng xa hơn rất nhiều.

### ② Kết hợp Redis Streams để hỗ trợ `Last-Event-ID` chuẩn xác

Redis Pub/Sub hoạt động theo cơ chế **Fire-and-Forget** (bắn xong quên): nếu `User A` rớt mạng 3 giây đúng lúc sự kiện `OrderPaid` phát ra, `User A` sẽ mất vĩnh viễn sự kiện đó.

* **Cách giải quyết:** Ghi sự kiện vào một **Redis Stream** nhỏ có giới hạn độ dài (ví dụ giữ 50 sự kiện gần nhất trong 5 phút bằng `XADD ... MAXLEN ~ 50`) song song với việc `SPUBLISH` báo hiệu thời gian thực.
* Khi `User A` kết nối lại kèm header `Last-Event-ID`, Pod SSE chỉ cần chạy một lệnh `XRANGE` từ mã đó đến hiện tại để bù toàn bộ sự kiện bị lỡ trước khi nối lại vào luồng đẩy trực tiếp.

### ③ Tách cụm SSE Gateway riêng khỏi Stateless BFF

Đừng trộn chung logic ghép dữ liệu nặng CPU/JSON của BFF với hàng chục nghìn kết nối SSE nhàn rỗi trên cùng một cụm Pod:

* **Stateless BFF** giữ nguyên độ gọn nhẹ, tối ưu Auto-scaling theo CPU và độ trễ Request ngắn.
* **Dedicated SSE Gateway** (thường viết bằng Go, Rust, Elixir hoặc dùng máy chủ chuyên dụng như **Centrifugo**) được tối ưu riêng thông số nhân Linux (`ulimit -n`, giới hạn bộ đệm socket), chỉ làm duy nhất việc xác thực vé kết nối, giữ kết nối HTTP/2, bắn Heartbeat và chuyển tiếp dữ liệu từ Backplane.

### ④ Ba kỹ thuật vận hành chống sập cụm khi Scale & Deploy

1. **Connection Max-Age + Jitter:** Quy định mỗi kết nối SSE sống tối đa một khoảng thời gian kèm nhiễu ngẫu nhiên (ví dụ **25 phút + ngẫu nhiên 0–10 phút**). Khi hết hạn, máy chủ đóng êm luồng đó để Client tự kết nối lại qua Load Balancer — nhờ đó khi Auto-scale mở thêm Pod mới, tải kết nối sẽ tự động phân bổ lại đều đặn.
2. **Staggered Graceful Draining khi Deploy:** Khi nhận tín hiệu `SIGTERM` từ Kubernetes, không cắt toàn bộ 10.000 kết nối cùng lúc. Đóng rải rác từng nhóm (ví dụ 500 kết nối mỗi giây trong 20 giây) kèm gửi trường `retry:` ngẫu nhiên (từ 1.000ms đến 5.000ms) để san phẳng hoàn toàn cơn bão kết nối lại.
3. **Non-Blocking Send chống Slow Client:** Gán cho mỗi kết nối một hàng đợi nhỏ có giới hạn cứng (ví dụ 32 sự kiện). Khi đẩy sự kiện vào hàng đợi mà thấy đã đầy, **không bao giờ đứng chờ (block)** — chủ động ngắt kết nối của Client chậm đó để giải phóng RAM (khi mạng ổn định lại, Client tự nối lại và lấy dữ liệu bù qua `Last-Event-ID`).

---

## 4. Ví dụ Code Go: SSE Handler chuẩn Production

Đoạn mã Go dưới đây đóng gói các cơ chế bảo vệ cốt lõi cho một Pod SSE Gateway: tắt Proxy Buffering, Heartbeat chống Idle Timeout, Max-Age có Jitter để cân bằng tải ngang, và gửi không chặn (Non-blocking) bảo vệ bộ nhớ khỏi Slow Client:

```go
package main

import (
	"fmt"
	"math/rand/v2"
	"net/http"
	"time"
)

type SSEEvent struct {
	ID   string
	Name string
	Data string
}

type ClientConn struct {
	UserID string
	// Hàng đợi có giới hạn cứng (bounded channel) để chống Slow Client làm tràn RAM
	Events chan SSEEvent
}

// PushNonBlocking trả về false nếu Client quá chậm và hàng đợi đã đầy
func (c *ClientConn) PushNonBlocking(evt SSEEvent) bool {
	select {
	case c.Events <- evt:
		return true
	default:
		// Không bao giờ block goroutine phân phối; đánh dấu ngắt Client chậm này
		return false
	}
}

func sseHandler(w http.ResponseWriter, r *http.Request) {
	// 1. Đảm bảo ResponseWriter hỗ trợ đẩy dữ liệu ngay lập tức xuống mạng
	flusher, ok := w.(http.Flusher)
	if !ok {
		http.Error(w, "Streaming unsupported", http.StatusInternalServerError)
		return
	}

	// 2. Thiết lập bộ Header chuẩn cho SSE và tắt Buffering ở NGINX / Proxy
	w.Header().Set("Content-Type", "text/event-stream; charset=utf-8")
	w.Header().Set("Cache-Control", "no-cache, no-transform")
	w.Header().Set("Connection", "keep-alive")
	w.Header().Set("X-Accel-Buffering", "no")

	// Đọc mốc sự kiện bị lỡ nếu Client vừa kết nối lại (dùng để bù từ Redis Streams)
	lastEventID := r.Header.Get("Last-Event-ID")
	_ = lastEventID // Thực tế: gọi XRANGE Redis Streams để phát bù các sự kiện mới hơn mốc này

	client := &ClientConn{
		UserID: "user_42",
		Events: make(chan SSEEvent, 32),
	}

	// Đăng ký kênh Redis Sharded Pub/Sub (sse:tenant_a:user_42) và dọn sạch khi thoát
	// unsubscribe := hub.Register(client)
	// defer unsubscribe()

	// 3. Heartbeat mỗi 20 giây để ngăn Load Balancer / Firewall cắt kết nối nhàn rỗi
	heartbeat := time.NewTicker(20 * time.Second)
	defer heartbeat.Stop()

	// 4. Connection Max-Age (25 phút + Jitter 0-10 phút) giúp cân bằng tải lại khi Auto-scale
	maxAge := 25*time.Minute + time.Duration(rand.IntN(600))*time.Second
	maxAgeTimer := time.NewTimer(maxAge)
	defer maxAgeTimer.Stop()

	// Gửi tín hiệu mở luồng kèm retry ngẫu nhiên (chống Reconnection Storm)
	retryMs := 2000 + rand.IntN(3000)
	fmt.Fprintf(w, "retry: %d\n: connected\n\n", retryMs)
	flusher.Flush()

	ctx := r.Context()
	for {
		select {
		case <-ctx.Done():
			// Client chủ động đóng tab hoặc mất kết nối mạng
			return

		case <-maxAgeTimer.C:
			// Chủ động kết thúc êm dịu để Client tự nối lại sang Pod mới nhẹ tải hơn
			return

		case <-heartbeat.C:
			if _, err := fmt.Fprint(w, ": keep-alive\n\n"); err != nil {
				return
			}
			flusher.Flush()

		case evt, open := <-client.Events:
			if !open {
				return
			}
			_, err := fmt.Fprintf(w, "id: %s\nevent: %s\ndata: %s\n\n", evt.ID, evt.Name, evt.Data)
			if err != nil {
				return
			}
			flusher.Flush()
		}
	}
}

```
