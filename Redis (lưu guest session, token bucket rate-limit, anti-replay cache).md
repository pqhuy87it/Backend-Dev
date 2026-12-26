**Redis** là kho dữ liệu in-memory (lưu trên RAM) vận hành theo mô hình xử lý lệnh **đơn luồng (single-threaded event loop)** kết hợp cơ chế hết hạn tự động (**Native TTL**) và thực thi kịch bản nguyên tử (**Lua Script**). Chính ba đặc tính này biến Redis thành lớp hạ tầng chuẩn cho các bài toán đòi hỏi tốc độ dưới 1 mili-giây và tính nhất quán cao trên nhiều Pod Backend: **lưu Guest Session**, **Token Bucket Rate-Limit**, và **Anti-Replay Cache**.

---

## 1. Lưu Guest Session (Phiên người dùng ẩn danh)

Trong mô hình **Optional-Auth** (như sàn thương mại điện tử), người dùng chưa đăng nhập vẫn cần thêm sản phẩm vào giỏ hàng, lưu bộ lọc tìm kiếm hoặc áp mã ưu đãi tạm. Nếu ghi toàn bộ phiên ẩn danh này vào cơ sở dữ liệu chính (PostgreSQL), hàng triệu lượt truy cập từ khách vãng lai và bot quét dữ liệu sẽ nhanh chóng làm phình bảng, tốn chi phí dọn dẹp và giảm hiệu năng truy vấn giao dịch thật.

### Thiết kế lưu trữ chuẩn trên Redis

* **Cấu trúc khóa & dữ liệu:** Dùng kiểu **Hash** (để cập nhật từng trường như số lượng sản phẩm mà không cần đọc/ghi lại toàn bộ cục JSON) hoặc **String JSON** gọn nhẹ:
```text
Key: guest:sess:{tenant_id}:{guest_id}
Type: HASH
Fields: cart_json, currency, created_at, updated_at

```


* **Khởi tạo lười (Lazy Creation) chống tràn RAM:** Tuyệt đối **không tạo Guest Session ngay khi khách chỉ mới vào trang chủ (`GET /`)** — nếu không, một đợt quét của crawler hoặc DDoS nhẹ sẽ tạo ra hàng triệu khóa rác làm cạn RAM Redis. Chỉ sinh `guest_id` (chuỗi ngẫu nhiên mật mã 128–256 bit từ CSPRNG), ghi Redis và gửi `Set-Cookie: __Host-gsid=...; HttpOnly; Secure; SameSite=Lax` tại **hành động ghi đầu tiên** (ví dụ khi khách bấm *"Thêm vào giỏ hàng"*).
* **Chiến lược TTL kép:** Đặt **Idle TTL** (ví dụ 7 ngày, tự gia hạn mỗi lần khách thao tác) kèm mốc **`created_at`** để kiểm soát **Absolute TTL** (ví dụ tối đa 30 ngày).
* **Quy trình chuyển đổi Guest → User (Merge & Session Regeneration):** Ngay khi khách bấm đăng nhập thành công:
1. Đọc giỏ hàng/dữ liệu từ khóa `guest:sess:{tenant_id}:{guest_id}`.
2. Hợp nhất (Merge) vào giỏ hàng của `user_id` trong cơ sở dữ liệu chính.
3. **Xóa ngay khóa Guest cũ (`DEL`)** trên Redis và cấp một `__Host-sid` hoàn toàn mới cho phiên đã đăng nhập để triệt tiêu rủi ro **Session Fixation**.



---

## 2. Token Bucket Rate-Limit (Giới hạn tần suất dạng Xô thẻ)

**Rate Limiting** bảo vệ API Gateway, Stateless BFF và Core Microservices khỏi bão request, tấn công vét cạn (Brute Force) hoặc tình trạng một Tenant chiếm dụng hết tài nguyên (**Noisy Neighbor**). Trong các thuật toán phổ biến, **Token Bucket** là chuẩn mực công nghiệp nhờ vừa kiểm soát chính xác lưu lượng trung bình, vừa cho phép những đợt tăng đột biến hợp lệ trong ngắn hạn (**Burst** — ví dụ trang web tải song song 10 API lúc mới mở).

### Nguyên lý toán học (Lazy Refill — Không cần Cron Job nạp thẻ)

Mỗi đối tượng cần giới hạn (theo `IP`, `user_id`, hoặc `tenant_id`) được cấp một "chiếc xô" với 2 tham số cố định:

* **`capacity` (Dung lượng tối đa / Burst):** Số lượng thẻ (token) tối đa chiếc xô chứa được (ví dụ `10` tokens).
* **`refill_rate` (Tốc độ nạp):** Số thẻ được nạp thêm mỗi giây (ví dụ `2` tokens/giây).

Thay vì chạy tiến trình nền nạp token mỗi giây cho hàng triệu người dùng, Redis chỉ lưu đúng 2 giá trị cho mỗi khóa là **`tokens`** (số thẻ còn lại lần trước) và **`last_refill`** (dấu thời gian lần tính gần nhất). Mỗi khi có request mới đến tại thời điểm $t_{\text{now}}$, hệ thống tính bù số thẻ đã hồi phục kể từ lần trước:

$$\text{tokens}_{\text{now}} = \min\Big(\text{capacity},\ \text{tokens}_{\text{last}} + (t_{\text{now}} - t_{\text{last}}) \times \text{refill\_rate}\Big)$$

* Nếu $\text{tokens}_{\text{now}} \ge \text{cost}$ (thường $\text{cost} = 1$, hoặc lớn hơn cho API nặng như xuất báo cáo): **Cho qua**, cập nhật số dư mới bằng $\text{tokens}_{\text{now}} - \text{cost}$ và lưu lại $t_{\text{now}}$.
* Nếu $\text{tokens}_{\text{now}}$ nhỏ hơn $\text{cost}$: **Chặn ngay** với HTTP **`429 Too Many Requests`** và tính chính xác thời gian chờ trả về qua header `Retry-After`:

$$\text{retry\_after} = \frac{\text{cost} - \text{tokens}_{\text{now}}}{\text{refill\_rate}}$$

### Tại sao bắt buộc dùng Lua Script nguyên tử trên Redis?

Nếu viết logic Rate Limit ở tầng ứng dụng bằng chuỗi lệnh rời (`HGETALL` → tính toán ở Go/Node.js → `HSET`), khi 2 request từ cùng một người dùng đập vào 2 Pod BFF ở cùng một mili-giây lúc xô chỉ còn 1 token, cả 2 Pod đều đọc được `tokens = 1` và **cả 2 đều cho đi qua** (Race Condition).

Gói toàn bộ phép tính vào một **Lua Script** trên Redis giải quyết dứt điểm hai bài toán:

1. **Tính nguyên tử (Atomicity):** Redis thực thi trọn vẹn cả đoạn script mà không cho bất kỳ lệnh nào khác chen vào giữa.
2. **Chống lệch đồng hồ (Clock Skew):** Gọi thẳng `redis.call('TIME')` để lấy đồng hồ tập trung của chính máy chủ Redis thay vì truyền thời gian từ từng Pod BFF (vốn có thể lệch nhau vài trăm mili-giây).
3. **Tự dọn rác bộ nhớ:** Đặt `EXPIRE` cho khóa bằng thời gian đủ để xô nạp đầy lại từ mức 0 (`ceil(capacity / refill_rate) * 2`) để khóa của người dùng không còn hoạt động tự động biến mất.

> **Mở rộng:** Trả kèm các header chuẩn (`RateLimit-Limit`, `RateLimit-Remaining`, `Retry-After`) để Client tự điều tiết tốc độ hợp lý. Với Rate Limiter công khai, chính sách mặc định khi Redis mất kết nối thường là **Fail-open** (cho request đi qua và bắn cảnh báo vận hành) để không chặn oan toàn bộ người dùng thật — ngoại trừ các endpoint cực nhạy cảm như `/login` hay `/otp/verify` cần **Fail-closed**.

---

## 3. Anti-Replay Cache (Bộ đệm chống tấn công phát lại)

**Replay Attack (Tấn công phát lại)** xảy ra khi kẻ tấn công chặn bắt được một gói tin hoàn toàn hợp lệ (có chữ ký HMAC-SHA256 đúng, SAML Assertion đúng, hoặc OIDC `nonce` đúng) rồi gửi lặp lại chính gói tin đó để ép hệ thống thực thi giao dịch lần thứ hai hoặc chiếm phiên.

### Công thức chuẩn Production: Cửa sổ thời gian + Redis `SET NX EX`

Một mình Redis không thể chống Replay vĩnh viễn vì không thể lưu mãi mãi hàng tỷ mã định danh trong RAM. Do đó, Anti-Replay luôn phải là **bộ đôi bắt buộc**:

1. **Lớp 1 — Kiểm tra Cửa sổ thời gian (Timestamp Window):**
Mọi gói tin (Webhook, S2S request, SAML Assertion) đều phải gắn dấu thời gian (`timestamp` hoặc `NotOnOrAfter`) nằm **bên trong phạm vi được ký số** để kẻ tấn công không thể tự sửa thời gian. Backend lập tức loại bỏ mọi yêu cầu lệch quá ngưỡng cho phép (thường **$\pm 5$ phút** — gọi là $W$).
2. **Lớp 2 — Ghi nhận mã duy nhất vào Redis Anti-Replay Cache:**
Trích xuất mã định danh duy nhất của gói tin (**`nonce`**, **`event_id`**, **`Assertion ID`**, hoặc **`jti`**) và thực thi lệnh nguyên tử:
```text
SET replay:{scope}:{unique_id} "1" NX EX {TTL}

```


* **`NX` (Set if Not Exists):** Chỉ ghi nếu khóa **chưa từng tồn tại**. Lệnh này nguyên tử tuyệt đối — kể cả khi kẻ tấn công bắn đồng thời 20 bản sao của cùng một Webhook vào 20 Pod BFF trong cùng một mili-giây, chỉ **duy nhất 1 Pod** nhận được `OK` để xử lý; 19 Pod còn lại nhận `nil` và lập tức từ chối (`401`/`409`).
* **`EX {TTL}` (Quy tắc đặt thời hạn sống):** Bắt buộc đặt $\text{TTL} \ge 2 \times W$ (hoặc tối thiểu bằng $W$ cộng thêm biên độ lệch đồng hồ, ví dụ cửa sổ 5 phút thì đặt `TTL = 600` giây = 10 phút). Nhờ vậy, khi khóa trong Redis tự hết hạn và bị xóa sau 10 phút, bản thân gói tin đó cũng đã cũ hơn 5 phút và sẽ bị **Lớp 1 (Timestamp)** chặn đứng vĩnh viễn.



### Hai điểm khác biệt sống còn của Anti-Replay Cache

* **Không nhầm lẫn với Idempotency:** Anti-Replay từ chối thẳng tay bản sao trùng lặp (coi là tín hiệu bất thường hoặc gian lận và trả lỗi), dùng cho xác thực chữ ký Webhook, SAML Assertion, OIDC `nonce`. Trong khi đó, `Idempotency-Key` cho phép Client hợp lệ thử lại khi rớt mạng và trả về nguyên vẹn kết quả thành công của lần gọi đầu tiên.
* **Bắt buộc Fail-Closed khi Redis gián đoạn:** Nếu Redis chứa Anti-Replay Cache bị Timeout khi nhận SAML Assertion hay Webhook chuyển tiền, hệ thống **không bao giờ được phép bỏ qua bước kiểm tra**. Phải trả về **`503 Service Unavailable`** để cổng thanh toán hợp lệ tự động thử lại theo lịch Retry sau khi Redis hồi phục.

---

## 4. Bảng tổng hợp & Lưu ý hạ tầng cực kỳ quan trọng

| Tiêu chí | Guest Session | Token Bucket Rate-Limit | Anti-Replay Cache |
| --- | --- | --- | --- |
| **Cấu trúc Redis** | `HASH` hoặc `STRING` (JSON) | `HASH` (`tokens`, `last_refill`) | `STRING` (giá trị `"1"`) |
| **Lệnh cốt lõi** | `HSET`, `HGETALL`, `EXPIRE`, `DEL` | **Lua Script** + `redis.call('TIME')` | `SET key 1 NX EX ttl` |
| **Chiến lược TTL** | Idle TTL (7 ngày) + Absolute (30 ngày) | Tự xóa sau khi xô hồi đầy (`2 * cap/rate`) | Lớn hơn cửa sổ Timestamp (VD: 10 phút cho cửa sổ 5 phút) |
| **Hành vi khi Redis lỗi** | Trả trạng thái tạm / `503` cho thao tác ghi | **Fail-open** (API thường) / **Fail-closed** (Auth/OTP) | **Bắt buộc Fail-closed** (`503` / từ chối) |
| **Chính sách Eviction** | `noeviction` (hoặc `volatile-ttl` có kiểm soát) | `volatile-lru` chấp nhận được | **Bắt buộc `noeviction`** (tuyệt đối không để bị đuổi sớm) |

> **Cạm bẫy hạ tầng `maxmemory-policy` hay bị bỏ sót nhất ở Production:**
> Nhiều hệ thống chạy chung Cache dữ liệu sản phẩm (cấu hình `allkeys-lru` — đầy RAM thì Redis tự xóa bớt khóa cũ) với **Anti-Replay Cache** và **Session Store** trên cùng một cụm Redis. Khi lượng cache sản phẩm tăng đột biến chạm trần RAM, Redis có thể **tự động đuổi (evict) một khóa `replay:*` mới sống được 30 giây** — tạo ra lỗ hổng cho phép kẻ tấn công phát lại gói tin hợp lệ ngay trong cửa sổ 5 phút.
> **Giải pháp chuẩn:** Tách riêng cụm Redis cho **Cache thuần túy** (`allkeys-lru`) và cụm Redis cho **Security & State** (`noeviction` kèm bật **AOF Persistence** và cảnh báo giám sát RAM ở ngưỡng 70%).

---

## 5. Ví dụ Code thực chiến bằng Go (`go-redis/v9`) & Lua Script

Đoạn mã Go dưới đây minh họa cách triển khai cả 3 cơ chế ở chuẩn Production: dùng `SetNX` cho Anti-Replay, nhúng Lua Script nguyên tử dùng đồng hồ Redis cho Token Bucket, và quản lý vòng đời Guest Session kèm Merge/Cleanup:

```go
package redissecurity

import (
	"context"
	"crypto/rand"
	"encoding/base64"
	"errors"
	"fmt"
	"math"
	"time"

	"github.com/redis/go-redis/v9"
)

// Lua Script nguyên tử cho Token Bucket Rate-Limit (dùng đồng hồ của Redis Server)
var tokenBucketScript = redis.NewScript(`
local key = KEYS[1]
local capacity = tonumber(ARGV[1])
local refill_rate = tonumber(ARGV[2])
local cost = tonumber(ARGV[3])

-- Lấy thời gian tập trung từ chính Redis (giây + micro-giây) tránh Clock Skew giữa các Pod
local now_parts = redis.call('TIME')
local now_sec = tonumber(now_parts[1]) + (tonumber(now_parts[2]) / 1000000.0)

local bucket = redis.call('HMGET', key, 'tokens', 'last_refill')
local tokens = tonumber(bucket[1])
local last_refill = tonumber(bucket[2])

if tokens == nil then
	tokens = capacity
	last_refill = now_sec
else
	local elapsed = math.max(0, now_sec - last_refill)
	tokens = math.min(capacity, tokens + (elapsed * refill_rate))
	last_refill = now_sec
end

local allowed = 0
local retry_after_ms = 0

if tokens >= cost then
	allowed = 1
	tokens = tokens - cost
else
	retry_after_ms = math.ceil(((cost - tokens) / refill_rate) * 1000)
end

-- Đặt TTL đủ để xô nạp đầy lại hoàn toàn nhằm tự dọn khóa nhàn rỗi
local ttl_sec = math.max(1, math.ceil((capacity / refill_rate) * 2))
redis.call('HSET', key, 'tokens', tostring(tokens), 'last_refill', tostring(last_refill))
redis.call('EXPIRE', key, ttl_sec)

return {allowed, math.floor(tokens), retry_after_ms}
`)

type RateLimitResult struct {
	Allowed      bool
	Remaining    int64
	RetryAfterMs int64
}

type Guard struct {
	rdb *redis.Client
}

func NewGuard(rdb *redis.Client) *Guard {
	return &Guard{rdb: rdb}
}

// 1. TOKEN BUCKET RATE-LIMIT
func (g *Guard) AllowRequest(
	ctx context.Context,
	tenantID, subject string,
	capacity, refillRate, cost float64,
) (RateLimitResult, error) {
	key := fmt.Sprintf("rl:tb:%s:%s", tenantID, subject)

	res, err := tokenBucketScript.Run(ctx, g.rdb, []string{key}, capacity, refillRate, cost).Int64Slice()
	if err != nil {
		return RateLimitResult{}, err
	}

	return RateLimitResult{
		Allowed:      res[0] == 1,
		Remaining:    res[1],
		RetryAfterMs: res[2],
	}, nil
}

// 2. ANTI-REPLAY CACHE (Timestamp Window + SET NX EX)
var (
	ErrExpiredTimestamp = errors.New("request timestamp outside allowed window")
	ErrReplayDetected   = errors.New("replay attack detected: nonce already used")
)

func (g *Guard) VerifyAntiReplay(
	ctx context.Context,
	scope, nonce string,
	reqTimestamp time.Time,
	window time.Duration,
) error {
	// Lớp 1: Kiểm tra cửa sổ thời gian (VD: +/- 5 phút)
	drift := time.Since(reqTimestamp)
	if math.Abs(drift.Seconds()) > window.Seconds() {
		return ErrExpiredTimestamp
	}

	// Lớp 2: Khóa nguyên tử trong Redis với TTL gấp đôi cửa sổ thời gian
	key := fmt.Sprintf("replay:%s:%s", scope, nonce)
	ttl := window * 2

	isFirstSeen, err := g.rdb.SetNX(ctx, key, "1", ttl).Result()
	if err != nil {
		// BẮT BUỘC FAIL-CLOSED: Trả lỗi để tầng trên trả 503 thay vì bỏ qua kiểm tra
		return fmt.Errorf("anti-replay store unavailable: %w", err)
	}
	if !isFirstSeen {
		return ErrReplayDetected
	}
	return nil
}

// 3. GUEST SESSION (Lazy Creation + Merge & Cleanup chống Session Fixation)
func (g *Guard) CreateGuestSession(ctx context.Context, tenantID, cartJSON string) (string, error) {
	raw := make([]byte, 32) // 256-bit ngẫu nhiên mật mã
	if _, err := rand.Read(raw); err != nil {
		return "", err
	}
	guestID := base64.RawURLEncoding.EncodeToString(raw)
	key := fmt.Sprintf("guest:sess:%s:%s", tenantID, guestID)

	pipe := g.rdb.TxPipeline()
	pipe.HSet(ctx, key, map[string]any{
		"cart":       cartJSON,
		"created_at": time.Now().UTC().Unix(),
	})
	pipe.Expire(ctx, key, 7*24*time.Hour) // Idle TTL 7 ngày
	if _, err := pipe.Exec(ctx); err != nil {
		return "", err
	}
	return guestID, nil
}

// ConsumeGuestForMerge lấy dữ liệu Guest và xóa ngay khóa cũ khi khách đăng nhập (tránh tái sử dụng)
func (g *Guard) ConsumeGuestForMerge(ctx context.Context, tenantID, guestID string) (map[string]string, error) {
	key := fmt.Sprintf("guest:sess:%s:%s", tenantID, guestID)

	pipe := g.rdb.TxPipeline()
	getCmd := pipe.HGetAll(ctx, key)
	pipe.Del(ctx, key) // Hủy phiên Guest ngay lập tức khi nâng cấp lên User
	if _, err := pipe.Exec(ctx); err != nil {
		return nil, err
	}
	return getCmd.Val(), nil
}

```

---

## 6. Mô phỏng trực quan: 3 cơ chế thực chiến của Redis trong Backend

Bạn có thể chuyển đổi qua 3 chế độ tương tác dưới đây (**1. Token Bucket Rate-Limit**, **2. Anti-Replay Cache**, và **3. Vòng đời Guest Session & Merge**) rồi trực tiếp bấm gửi Request/Burst, tua thời gian hoặc gửi lại gói tin trùng để quan sát cách Redis thực thi lệnh nguyên tử (`Lua Script`, `SET NX EX`, `HSET/DEL`) và quản lý TTL theo thời gian thực:

---
