**Internal HTTP S2S (Internal HTTP Service-to-Service)** là hình thức giao tiếp đồng bộ trực tiếp giữa hai dịch vụ Backend bên trong mạng nội bộ (**East-West Traffic** — trong Private VPC hoặc cụm Kubernetes) bằng giao thức **HTTP/1.1 hoặc HTTP/2** mà không đi qua Internet công khai hay lớp Edge API Gateway bên ngoài.

Nếu **External HTTP (North-South)** được thiết kế để chiều lòng trình duyệt và Mobile App (CORS, Cookie, nén ảnh, tương thích phiên bản cũ), thì **Internal HTTP S2S** tập trung hoàn toàn vào **tái sử dụng kết nối (Connection Pooling), bảo mật Zero Trust nội bộ, lan truyền ngữ cảnh phân tán và khả năng chịu lỗi (Resilience)**.

---

## 1. Khi nào dùng Internal HTTP S2S thay vì gRPC?

Dù **gRPC + Protocol Buffers** là lựa chọn ưu tiên cho cụm Microservices lõi hiệu năng cao, các hệ thống Production thực tế vẫn duy trì **Internal HTTP S2S** trong 4 tình huống phổ biến:

* **Giao tiếp với hệ sinh thái không thuần gRPC:** Gọi sang các dịch vụ AI/ML (Python FastAPI), dịch vụ Legacy, hoặc các thành phần hạ tầng tự triển khai chỉ cung cấp REST/HTTP API như Elasticsearch, Meilisearch, Keycloak, OpenFGA hay MinIO.
* **Tác vụ nội bộ tần suất thấp hoặc không cần dựng quy trình `.proto`:** Ví dụ Backend bắn Internal Webhook sang Next.js (`/api/internal/revalidate`) để làm mới Cache SSR, gọi endpoint quản trị, hoặc kích hoạt tác vụ đồng bộ dữ liệu theo lịch.
* **Tận dụng sẵn HTTP Caching nội bộ:** Một số dữ liệu tham chiếu ít thay đổi có thể tận dụng cơ chế `ETag` / `If-None-Match` (`304 Not Modified`) sẵn có của giao thức HTTP.
* **Độ đơn giản trong giai đoạn chuyển đổi (Modular Monolith → Microservices):** Dễ quan sát gói tin và gỡ lỗi trực tiếp bằng `curl` hoặc OpenAPI khi đội ngũ chưa đầu tư hạ tầng quản trị Schema Protobuf (`buf`).

---

## 2. Năm trụ cột kỹ thuật của Internal HTTP S2S chuẩn Production

Sai lầm phổ biến nhất khi mới làm Backend là gọi dịch vụ nội bộ bằng cách đơn giản như `http.Get("http://billing-svc:8080/charge")` và mặc định rằng *"trong mạng nội bộ là an toàn và ổn định"*. Ở môi trường Production, Internal HTTP S2S đòi hỏi 5 lớp thiết kế bắt buộc sau:

### ① Cô lập mạng & Tách cổng (Network Isolation & Port Separation)

* **Không bao giờ lộ ra Internet:** Các endpoint S2S phải nằm trong Private Subnet / Kubernetes `ClusterIP` và định vị qua **Internal Service Discovery** (ví dụ `[http://billing-service.core.svc.cluster.local:8081](http://billing-service.core.svc.cluster.local:8081)`).
* **Chặn hai lớp cho đường dẫn nội bộ:** Tách hẳn cổng mạng riêng cho nội bộ (ví dụ cổng `8080` cho API công khai, cổng `8081` chỉ mở cho S2S) hoặc gom toàn bộ đường dẫn dưới tiền tố `/internal/v1/*` và cấu hình **Edge API Gateway / NGINX chặn cứng `403`/`404`** mọi yêu cầu từ Internet đi vào `/internal/*`.

### ② Bảo mật Zero Trust cho Internal HTTP S2S

Trong kiến trúc hiện đại, không dịch vụ nào được tin tưởng chỉ vì nó nằm cùng mạng VPC. Internal HTTP S2S cần xác thực **cả tầng truyền tải lẫn tầng ứng dụng**:

1. **Mã hóa và định danh dịch vụ bằng mTLS (Mutual TLS):** Hai bên đều xuất trình chứng chỉ X.509 (thường do Service Mesh như Istio/Linkerd hoặc SPIFFE/SPIRE tự động cấp và xoay vòng). Dịch vụ đích có thể áp luật tường minh: chỉ cho phép `order-service` gọi vào `POST /internal/v1/charges`.
2. **Xác thực tầng ứng dụng theo đúng ngữ cảnh:**
* **Tác vụ máy-tới-máy không có User (Cron Job, Đồng bộ nền):** Dùng **OAuth 2.0 Client Credentials** lấy Service JWT thời hạn ngắn.
* **Gọi thay mặt người dùng (User Context):** Dùng **S2S Delegation Token (RFC 8693 Token Exchange)** mang rõ `sub`, `tid`, `act` và `scope` đã thu hẹp.
* **Internal Webhook / Tích hợp điểm-tới-điểm:** Ký gói tin bằng **HMAC-SHA256** trên chuỗi `METHOD + PATH + TIMESTAMP + RAW_BODY` kèm cửa sổ thời gian 5 phút chống Replay Attack.


3. **Tránh dùng Static Shared API Key:** Tuyệt đối không dùng một chuỗi `X-Internal-Api-Key: secret123` chia sẻ chung cho cả hệ thống. Nếu một dịch vụ phụ bị rò rỉ biến môi trường, kẻ tấn công chiếm quyền gọi toàn bộ API nội bộ mà Audit Log không biết dịch vụ nào đang gọi.

### ③ Tối ưu Connection Pooling, Keep-Alive & Cạm bẫy trong Go

Thiết lập lại kết nối TCP + bắt tay TLS cho từng yêu cầu nội bộ là nguyên nhân hàng đầu gây tăng độ trễ và cạn kiệt ephemeral port ở trạng thái `TIME_WAIT`.

Trong hệ sinh thái Go (`net/http`), có **3 cạm bẫy kinh điển** khi viết Internal HTTP S2S Client:

1. **Dùng `http.DefaultClient`:** Giá trị mặc định có `Timeout = 0` (chờ vô hạn). Một dịch vụ đích bị treo sẽ giữ chặt goroutine của dịch vụ gọi cho đến khi cạn sạch bộ nhớ.
2. **Quên nâng `MaxIdleConnsPerHost`:** Mặc định `http.DefaultTransport` đặt `MaxIdleConnsPerHost = 2`! Khi Service A gọi song song 100 request/giây tới duy nhất 1 host là `billing-service`, Go chỉ giữ lại đúng 2 kết nối rảnh và **liên tục đóng rồi mở mới 98 kết nối TCP còn lại**, làm CPU và độ trễ tăng vọt. Với Internal S2S (gọi nhiều lần tới ít host cố định), cần đặt `MaxIdleConnsPerHost` tương đương mức đồng thời kỳ vọng (ví dụ `50` đến `100`).
3. **Không đọc cạn `resp.Body` trước khi đóng:** Trong Go, nếu gặp lỗi hoặc không cần nội dung phản hồi mà bạn chỉ gọi `resp.Body.Close()` mà quên chạy `io.Copy(io.Discard, resp.Body)`, tầng Transport sẽ **hủy luôn kết nối TCP đó thay vì trả về Pool Keep-Alive**.

*(Lưu ý về phiên bản HTTP: HTTP/1.1 Keep-Alive mở nhiều kết nối song song trong Pool nên chia tải tương đối đều qua Kubernetes `ClusterIP`; ngược lại, nếu bạn bật HTTP/2 hoặc h2c, toàn bộ request sẽ dồn vào 1 kết nối TCP duy nhất và cần L7 Load Balancing giống hệt gRPC).*

### ④ Resilience, Budget Propagation & Header Hygiene

* **Lan truyền ngân sách thời gian (Deadline Budget):** Khác với gRPC có sẵn header `grpc-timeout`, HTTP không tự động truyền thời gian còn lại của `context.Context` qua mạng. Ở S2S chuẩn, Service A nên tính `remainingMs = time.Until(deadline)` và gửi kèm header như `X-Request-Deadline-Ms` để Service B tự cắt ngắn truy vấn Database nếu không còn đủ thời gian.
* **Retry có chọn lọc + Idempotency:** Chỉ tự động Retry với lỗi kết nối hoặc mã `502`/`503`/`504`/`429` theo **Exponential Backoff + Jitter** (tối đa 2–3 lần). Mọi lệnh ghi (`POST`/`PATCH`) muốn Retry đều bắt buộc kèm **`Idempotency-Key`**.
* **Giới hạn đồng thời (Bulkhead) & Circuit Breaker:** Khởi tạo cấu hình `MaxConnsPerHost` riêng cho từng dịch vụ đích để một dịch vụ đang chậm không kéo sập kết nối sang 8 dịch vụ còn lại.
* **Vệ sinh Header (Header Hygiene):** Chỉ chuyển tiếp danh sách trắng các header ngữ cảnh (`traceparent` theo chuẩn W3C Trace Context, `X-Request-ID`, `X-Tenant-ID`, `Idempotency-Key`). Tuyệt đối không chuyển tiếp nguyên vẹn header `Cookie` của người dùng cuối hay header `Host` gốc từ bên ngoài vào mạng nội bộ.

### ⑤ Quản trị Contract & Tương thích ngược

Vì HTTP + JSON không có kiểm tra kiểu lúc biên dịch như `.proto`, hệ thống cần khóa hợp đồng giữa các đội Backend bằng 3 bước:

* Định nghĩa API nội bộ bằng **OpenAPI 3.1** và sinh code Client/Server tự động (ví dụ `oapi-codegen` cho Go) để bắt lỗi lệch kiểu dữ liệu ngay lúc build.
* Trả lỗi thống nhất theo chuẩn **RFC 9457** (`application/problem+json`) kèm mã lỗi nghiệp vụ máy đọc được (`code`), giúp Service A phân biệt rõ đâu là lỗi nghiệp vụ (`422`/`409` — không Retry) và đâu là lỗi hạ tầng tạm thời (`503` — được Retry).
* Áp dụng quy tắc tương thích ngược nghiêm ngặt: chỉ thêm trường mới (Additive-only), không đổi tên hay đổi kiểu trường cũ trên cùng phiên bản `/internal/v1/*`.

---

## 3. So sánh trực diện: Public HTTP vs. Internal HTTP S2S vs. Internal gRPC

| Tiêu chí | Public HTTP (North-South) | Internal HTTP S2S (East-West) | Internal gRPC (East-West) |
| --- | --- | --- | --- |
| **Đối tượng giao tiếp** | Browser / Mobile App → API Gateway / BFF | Microservice A → Microservice B nội bộ | Microservice A → Microservice B nội bộ |
| **Vị trí mạng** | Internet công khai (qua CDN, WAF) | Private VPC / Kubernetes nội bộ | Private VPC / Kubernetes nội bộ |
| **Cơ chế xác thực** | HttpOnly Cookie, OAuth2 PKCE, CORS, CSRF | **mTLS** + Service/Delegated JWT hoặc HMAC | **mTLS** + Delegated JWT (gRPC Metadata) |
| **Định dạng dữ liệu** | JSON (tối ưu ViewModel cho UI) | JSON (hoặc Binary cho tệp lớn) | Protobuf nhị phân (siêu nhẹ, ép kiểu chặt) |
| **Tái sử dụng kết nối** | Trình duyệt / Mobile OS quản lý | `http.Transport` Pool (`MaxIdleConnsPerHost`) | 1 `ClientConn` HTTP/2 Multiplexing |
| **Lan truyền Deadline** | Không | Tự truyền thủ công qua Custom Header | **Tích hợp sẵn** qua `grpc-timeout` |
| **Load Balancing K8s** | Edge Ingress / ALB | HTTP/1.1 hoạt động ổn với L4; HTTP/2 cần L7 | Bắt buộc **L7 Proxy (Envoy)** hoặc Client-side LB |

---

## 4. Ví dụ Code Go: Internal HTTP S2S Client chuẩn Production

Đoạn mã Go dưới đây minh họa cách xây dựng một **Internal HTTP S2S Client** có thể tái sử dụng cho toàn bộ ứng dụng, xử lý trọn vẹn các điểm yếu mặc định của `net/http` (Pool Keep-Alive, Bulkhead, Deadline Propagation, Header Hygiene, Đọc cạn Body và Retry có Idempotency):

```go
package s2shttp

import (
	"bytes"
	"context"
	"crypto/tls"
	"errors"
	"fmt"
	"io"
	"math/rand/v2"
	"net"
	"net/http"
	"strconv"
	"time"
)

type Client struct {
	baseURL    string
	httpClient *http.Client
}

// NewClient khởi tạo 1 instance dùng chung trọn vòng đời ứng dụng cho mỗi dịch vụ đích
func NewClient(baseURL string, mtlsConfig *tls.Config) *Client {
	transport := &http.Transport{
		DialContext: (&net.Dialer{
			Timeout:   2 * time.Second,  // Thời gian tối đa để mở kết nối TCP
			KeepAlive: 30 * time.Second, // Giữ kết nối TCP sống qua NAT/Firewall nội bộ
		}).DialContext,
		TLSClientConfig:       mtlsConfig,       // Bắt buộc mTLS trong mạng nội bộ Zero Trust
		MaxIdleConns:          100,              // Tổng số kết nối rảnh trong Pool
		MaxIdleConnsPerHost:   50,               // QUAN TRỌNG: Nâng từ mặc định 2 lên 50 tránh mở/đóng TCP liên tục
		MaxConnsPerHost:       100,              // Bulkhead: chặn 1 dịch vụ chậm nuốt sạch tài nguyên
		IdleConnTimeout:       90 * time.Second, // Đóng kết nối rảnh trước khi server đích cắt
		TLSHandshakeTimeout:   2 * time.Second,
		ResponseHeaderTimeout: 3 * time.Second,  // Chặn trường hợp kết nối được nhưng server treo không trả Header
	}

	return &Client{
		baseURL: baseURL, // VD: "https://billing-service.core.svc.cluster.local:8081"
		httpClient: &http.Client{
			Transport: transport,
			Timeout:   5 * time.Second, // Chốt chặn Timeout tổng, không bao giờ để 0
			// Tắt tự động đi theo 301/302 Redirect trong nội bộ để tránh lộ Token và SSRF
			CheckRedirect: func(req *http.Request, via []*http.Request) error {
				return http.ErrUseLastResponse
			},
		},
	}
}

type CallOptions struct {
	Method         string
	Path           string
	Body           []byte
	TenantID       string
	RequestID      string
	TraceParent    string
	DelegatedToken string
	IdempotencyKey string // Bắt buộc phải có nếu muốn bật Retry cho POST/PATCH
	MaxRetries     int
}

// Do thực hiện lệnh gọi Internal S2S kèm lan truyền Deadline, Header sạch và Retry an toàn
func (c *Client) Do(ctx context.Context, opts CallOptions) (int, []byte, error) {
	canRetry := opts.Method == http.MethodGet ||
		opts.Method == http.MethodPut ||
		opts.Method == http.MethodDelete ||
		opts.IdempotencyKey != ""

	attempts := 1
	if canRetry && opts.MaxRetries > 0 {
		attempts += opts.MaxRetries
	}

	var lastErr error
	for attempt := 1; attempt <= attempts; attempt++ {
		statusCode, respBody, err := c.doOnce(ctx, opts)
		if err == nil && !isRetryableStatus(statusCode) {
			return statusCode, respBody, nil
		}

		if err != nil {
			lastErr = err
			// Dừng ngay nếu Context tổng của Caller đã hết hạn hoặc bị hủy
			if errors.Is(ctx.Err(), context.Canceled) || errors.Is(ctx.Err(), context.DeadlineExceeded) {
				return 0, nil, ctx.Err()
			}
		} else {
			lastErr = fmt.Errorf("upstream returned retryable status %d", statusCode)
		}

		if attempt < attempts {
			// Exponential Backoff + Jitter tránh Retry Storm
			backoff := time.Duration(100*(1<<(attempt-1)))*time.Millisecond +
				time.Duration(rand.IntN(80))*time.Millisecond
			select {
			case <-ctx.Done():
				return 0, nil, ctx.Err()
			case <-time.After(backoff):
			}
		}
	}

	return 0, nil, lastErr
}

func (c *Client) doOnce(ctx context.Context, opts CallOptions) (int, []byte, error) {
	var bodyReader io.Reader
	if len(opts.Body) > 0 {
		bodyReader = bytes.NewReader(opts.Body)
	}

	req, err := http.NewRequestWithContext(ctx, opts.Method, c.baseURL+opts.Path, bodyReader)
	if err != nil {
		return 0, nil, err
	}

	// Header Hygiene: chỉ gắn đúng danh sách header ngữ cảnh nội bộ tin cậy
	req.Header.Set("Content-Type", "application/json")
	req.Header.Set("Accept", "application/json")
	req.Header.Set("Authorization", "Bearer "+opts.DelegatedToken)
	req.Header.Set("X-Tenant-ID", opts.TenantID)
	req.Header.Set("X-Request-ID", opts.RequestID)
	if opts.TraceParent != "" {
		req.Header.Set("traceparent", opts.TraceParent)
	}
	if opts.IdempotencyKey != "" {
		req.Header.Set("Idempotency-Key", opts.IdempotencyKey)
	}

	// Lan truyền ngân sách thời gian còn lại sang dịch vụ đích
	if deadline, ok := ctx.Deadline(); ok {
		if remainingMs := time.Until(deadline).Milliseconds(); remainingMs > 0 {
			req.Header.Set("X-Request-Deadline-Ms", strconv.FormatInt(remainingMs, 10))
		}
	}

	resp, err := c.httpClient.Do(req)
	if err != nil {
		return 0, nil, err
	}
	defer func() {
		// BẮT BUỘC: Đọc cạn phần còn lại trước khi Close để trả kết nối về Keep-Alive Pool
		_, _ = io.Copy(io.Discard, resp.Body)
		_ = resp.Body.Close()
	}()

	// Giới hạn kích thước đọc phản hồi (VD: 2 MB) tránh OOM nếu dịch vụ đích gặp lỗi trả quá lớn
	const maxRespBytes = 2 << 20
	data, err := io.ReadAll(io.LimitReader(resp.Body, maxRespBytes))
	if err != nil {
		return resp.StatusCode, nil, err
	}

	return resp.StatusCode, data, nil
}

func isRetryableStatus(code int) bool {
	return code == http.StatusTooManyRequests ||
		code == http.StatusBadGateway ||
		code == http.StatusServiceUnavailable ||
		code == http.StatusGatewayTimeout
}

```

---

## 5. Mô phỏng trực quan: Luồng vận hành Internal HTTP S2S

Bạn có thể chuyển đổi qua 4 kịch bản thực chiến dưới đây (**1. Luồng chuẩn Zero Trust S2S**, **2. Cạm bẫy Connection Pool trong Go**, **3. Cô lập mạng & Chặn đường dẫn `/internal/*`**, và **4. Retry có Idempotency-Key & Lan truyền Deadline**) rồi đi từng bước để quan sát trạng thái kết nối TCP, HTTP Headers và cơ chế phòng thủ giữa hai dịch vụ nội bộ:

---

---
