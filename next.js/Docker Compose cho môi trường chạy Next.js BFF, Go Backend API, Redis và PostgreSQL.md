Kiến trúc Docker Compose dưới đây đặt toàn bộ hệ thống sau một điểm vào duy nhất là **Nginx Reverse Proxy** (chỉ mở cổng `80` ra host) và tách biệt tầng ứng dụng với tầng dữ liệu bằng hai mạng Docker riêng. Next.js giao tiếp với Go qua DNS nội bộ (`http://api:8080`), trong khi PostgreSQL và Redis nằm trong mạng cô lập hoàn toàn (`internal: true`) và chỉ Go mới có quyền truy cập trực tiếp.

---

### 1. Quy hoạch mạng và luồng điều hướng

Thay vì mở cổng tràn lan cho từng container, mô hình chia làm hai mạng nội bộ để thực thi nguyên tắc **Thin BFF** ngay ở tầng hạ tầng:

| Thành phần | Mạng tham gia | Cổng mở ra Host | Vai trò điều hướng & giao tiếp |
| --- | --- | --- | --- |
| **proxy (Nginx)** | `app_net` | `80:80` | Cổng vào duy nhất; điều hướng theo đường dẫn và tái sử dụng kết nối keep-alive |
| **web (Next.js BFF)** | `app_net` | Không mở | Nhận traffic `/` và `/api/*` từ Nginx; gọi nội bộ sang `http://api:8080` |
| **api (Go Backend)** | `app_net`, `data_net` | Không mở | Nhận request từ Next.js và traffic đi thẳng từ Nginx (`/ws/*`, `/uploads/*`); kết nối DB & Redis |
| **postgres** | `data_net` (internal) | Không mở | Chỉ nhận kết nối từ `api` qua `postgres:5432`, không có đường ra Internet |
| **redis** | `data_net` (internal) | Không mở | Lưu cache/session/rate-limit cho `api` qua `redis:6379` |

*(Trường hợp bạn dùng mô hình Opaque Session lưu trực tiếp từ Next.js vào Redis thay vì qua Go, chỉ cần bổ sung `data_net` cho service `web` hoặc tách riêng một mạng `cache_net` cho `web`, `api` và `redis` để `web` vẫn không chạm được vào PostgreSQL.)*

Cấu trúc thư mục dự án tương ứng:

```text
project-root/
├── compose.yaml
├── .env
├── .env.example
├── nginx/
│   └── nginx.conf
├── web/          # Dự án Next.js (có Dockerfile standalone)
└── api/          # Dự án Go (có Dockerfile multi-stage)

```

---

### 2. File `compose.yaml` (Docker Compose V2)

Cấu hình sử dụng `healthcheck` kết hợp `condition: service_healthy` để đảm bảo thứ tự khởi chạy ổn định, dùng named volumes cho dữ liệu bền vững và hạn chế rò rỉ tài nguyên.

```yaml
name: nextjs-go-stack

services:
  proxy:
    image: nginx:alpine
    container_name: app-proxy
    restart: unless-stopped
    ports:
      - "${APP_PORT:-80}:80"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
    depends_on:
      web:
        condition: service_healthy
      api:
        condition: service_healthy
    networks:
      - app_net
    healthcheck:
      test: ["CMD-SHELL", "wget -qO- http://127.0.0.1/nginx-health || exit 1"]
      interval: 10s
      timeout: 3s
      retries: 3

  web:
    build:
      context: ./web
      dockerfile: Dockerfile
      args:
        NEXT_PUBLIC_APP_URL: ${NEXT_PUBLIC_APP_URL}
    container_name: app-web
    restart: unless-stopped
    init: true
    environment:
      NODE_ENV: production
      HOSTNAME: "0.0.0.0"
      PORT: "3000"
      # Dùng cho Server Components, Route Handlers và Server Actions gọi sang Go
      INTERNAL_API_URL: "http://api:8080"
      # Bí mật nội bộ để ký cookie hoặc xác thực webhook on-demand revalidation từ Go
      BFF_COOKIE_SECRET: ${BFF_COOKIE_SECRET:?BFF_COOKIE_SECRET is required}
      REVALIDATE_SECRET: ${REVALIDATE_SECRET:?REVALIDATE_SECRET is required}
    depends_on:
      api:
        condition: service_healthy
    networks:
      - app_net
    healthcheck:
      test: ["CMD-SHELL", "wget -qO- http://127.0.0.1:3000/api/health || exit 1"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 15s

  api:
    build:
      context: ./api
      dockerfile: Dockerfile
    container_name: app-api
    restart: unless-stopped
    environment:
      APP_ENV: ${APP_ENV:-production}
      HTTP_ADDR: ":8080"
      DATABASE_URL: "postgres://${POSTGRES_USER}:${POSTGRES_PASSWORD}@postgres:5432/${POSTGRES_DB}?sslmode=disable"
      REDIS_ADDR: "redis:6379"
      REDIS_PASSWORD: ${REDIS_PASSWORD:?REDIS_PASSWORD is required}
      JWT_SECRET: ${JWT_SECRET:?JWT_SECRET is required}
      # Cho phép Go gọi ngược lại Next.js để xóa cache theo tag (On-demand ISR)
      NEXTJS_REVALIDATE_URL: "http://web:3000/api/revalidate"
      REVALIDATE_SECRET: ${REVALIDATE_SECRET}
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    networks:
      - app_net
      - data_net
    healthcheck:
      # Nếu image Go dùng scratch/distroless không có wget, thay bằng: ["/app/server", "-healthcheck"]
      test: ["CMD-SHELL", "wget -qO- http://127.0.0.1:8080/healthz || exit 1"]
      interval: 10s
      timeout: 3s
      retries: 5
      start_period: 10s

  postgres:
    image: postgres:16-alpine
    container_name: app-postgres
    restart: unless-stopped
    environment:
      POSTGRES_USER: ${POSTGRES_USER:?POSTGRES_USER is required}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?POSTGRES_PASSWORD is required}
      POSTGRES_DB: ${POSTGRES_DB:?POSTGRES_DB is required}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    networks:
      - data_net
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $$POSTGRES_USER -d $$POSTGRES_DB"]
      interval: 5s
      timeout: 5s
      retries: 10

  redis:
    image: redis:7-alpine
    container_name: app-redis
    restart: unless-stopped
    environment:
      REDIS_PASSWORD: ${REDIS_PASSWORD:?REDIS_PASSWORD is required}
    command:
      - sh
      - -c
      - exec redis-server --appendonly yes --requirepass "$$REDIS_PASSWORD" --maxmemory 256mb --maxmemory-policy allkeys-lru
    volumes:
      - redis_data:/data
    networks:
      - data_net
    healthcheck:
      test: ["CMD-SHELL", "REDISCLI_AUTH=$$REDIS_PASSWORD redis-cli ping | grep -q PONG"]
      interval: 5s
      timeout: 3s
      retries: 10

networks:
  app_net:
    driver: bridge
  data_net:
    driver: bridge
    internal: true

volumes:
  postgres_data:
  redis_data:

```

---

### 3. Cấu hình Reverse Proxy (`nginx/nginx.conf`)

File cấu hình này xử lý 4 yêu cầu quan trọng của kiến trúc Next.js + Go:

* **Tái sử dụng kết nối (`keepalive`)** giữa Nginx với cả Next.js lẫn Go để giảm chi phí bắt tay TCP.
* **Hỗ trợ HTTP Streaming** cho React `Suspense` của Next.js bằng cách tắt `proxy_buffering` trên route mặc định.
* **Đi vòng qua BFF** cho `/ws/` (WebSocket) và `/uploads/` (tải file dung lượng lớn) để chuyển thẳng tới Go, tránh ngốn RAM của Node.js.
* **Lan truyền `X-Request-ID`** ngay từ biên hệ thống để dễ đối chiếu log giữa Nginx, Next.js và Go.

```nginx
worker_processes auto;

events {
    worker_connections 1024;
}

http {
    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;

    sendfile        on;
    tcp_nopush      on;
    keepalive_timeout 65;
    server_tokens   off;

    # Nén response text/JSON để giảm băng thông tới trình duyệt
    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml image/svg+xml;

    # Giữ keep-alive cho HTTP thường, chỉ upgrade khi có WebSocket
    map $http_upgrade $connection_upgrade {
        default upgrade;
        ''      '';
    }

    upstream nextjs_bff {
        server web:3000;
        keepalive 32;
    }

    upstream go_api {
        server api:8080;
        keepalive 32;
    }

    server {
        listen 80;
        server_name _;

        # Giới hạn kích thước mặc định cho request thông thường
        client_max_body_size 10m;

        # Endpoint healthcheck nội bộ cho chính Nginx
        location = /nginx-health {
            access_log off;
            return 200 "ok\n";
            add_header Content-Type text/plain;
        }

        # Chặn truy cập công khai vào webhook xóa cache nội bộ (chỉ Go gọi qua web:3000)
        location = /api/revalidate {
            return 403;
        }

        # Cache mạnh tay cho file tĩnh có hash của Next.js
        location /_next/static/ {
            proxy_pass http://nextjs_bff;
            proxy_http_version 1.1;
            proxy_set_header Connection "";
            add_header Cache-Control "public, max-age=31536000, immutable";
        }

        # 1. WebSocket đi thẳng tới Go backend (bỏ qua Next.js BFF)
        location /ws/ {
            proxy_pass http://go_api;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection $connection_upgrade;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
            proxy_set_header X-Request-ID $request_id;
            proxy_read_timeout 3600s;
            proxy_send_timeout 3600s;
        }

        # 2. Upload file dung lượng lớn đi thẳng tới Go (stream trực tiếp, không buffer)
        location /uploads/ {
            client_max_body_size 100m;
            proxy_pass http://go_api;
            proxy_http_version 1.1;
            proxy_set_header Connection "";
            proxy_request_buffering off;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
            proxy_set_header X-Request-ID $request_id;
            proxy_read_timeout 120s;
        }

        # 3. Toàn bộ UI và lớp BFF (/api/*) đi qua Next.js
        location / {
            proxy_pass http://nextjs_bff;
            proxy_http_version 1.1;
            proxy_set_header Connection "";
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
            proxy_set_header X-Request-ID $request_id;

            # Tắt buffering để React Suspense / RSC Streaming trả HTML từng phần mượt hơn
            proxy_buffering off;
            proxy_read_timeout 60s;
        }
    }
}

```

---

### 4. Biến môi trường mẫu (`.env.example`)

Tạo file `.env` từ mẫu dưới đây trước khi chạy (và luôn đưa `.env` vào `.gitignore`):

```dotenv
APP_ENV=production
APP_PORT=80

# Địa chỉ công khai trình duyệt truy cập (KHÔNG dùng http://api:8080 ở đây)
NEXT_PUBLIC_APP_URL=http://localhost

# PostgreSQL
POSTGRES_USER=appuser
POSTGRES_PASSWORD=change_me_strong_pg_pass
POSTGRES_DB=appdb

# Redis
REDIS_PASSWORD=change_me_strong_redis_pass

# Bí mật ứng dụng (nên sinh bằng: openssl rand -hex 32)
JWT_SECRET=change_me_jwt_secret_64_hex_chars
BFF_COOKIE_SECRET=change_me_cookie_secret_64_hex_chars
REVALIDATE_SECRET=change_me_revalidate_secret

```

---

### 5. Những điểm cần khớp trong mã nguồn Next.js & Go

Để bộ cấu hình trên chạy trơn tru ngay từ lần dựng đầu tiên, hai ứng dụng cần đáp ứng vài thiết lập tối thiểu:

* **Phía Next.js:**
* Bật `output: "standalone"` trong `next.config.ts` để Dockerfile chỉ đóng gói phần runtime gọn nhẹ thay vì toàn bộ `node_modules`.
* Tạo sẵn Route Handler `GET /api/health` trả HTTP `200` cho healthcheck.
* Phân biệt rạch ròi hai loại biến địa chỉ: Server Components và Route Handlers gọi Go bằng `process.env.INTERNAL_API_URL` (`http://api:8080`), còn Client Components luôn gọi đường dẫn tương đối cùng domain (như `/api/proxy/...`, `/ws/...`, `/uploads/...`) để đi qua Nginx và tránh lỗi CORS.


* **Phía Go:**
* Lắng nghe trên `:8080` (mọi giao diện mạng trong container), tránh bind cứng vào `127.0.0.1:8080` vì sẽ khiến Nginx và Next.js không kết nối được.
* Cung cấp endpoint `GET /healthz` kiểm tra nhanh trạng thái server (và kết nối DB/Redis nếu cần readiness check).
* Lưu ý về **xác thực cho đường dẫn đi thẳng `/ws/` và `/uploads/`**: vì hai đường dẫn này bỏ qua Next.js BFF, Go cần tự đọc và xác thực `HttpOnly Cookie` do BFF cấp (hoặc dùng short-lived ticket do Next.js xin trước từ Go).


* **Tách nhu cầu Local Dev và Production:** Khi phát triển ở máy cá nhân cần kết nối công cụ xem DB (như TablePlus, DBeaver) hoặc Redis GUI, không nên sửa trực tiếp `compose.yaml`. Hãy tạo thêm file `compose.override.yaml` (Compose sẽ tự gộp khi chạy local) để mở cổng tạm `127.0.0.1:5432:5432` và `127.0.0.1:6379:6379` chỉ trên loopback máy host.

Khởi chạy và kiểm tra trạng thái toàn bộ stack:

```bash
docker compose up -d --build
docker compose ps
docker compose logs -f proxy web api

```
