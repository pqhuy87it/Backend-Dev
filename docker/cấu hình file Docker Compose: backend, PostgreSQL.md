Một cấu hình Docker Compose hoàn chỉnh theo chuẩn **Compose V2** (không cần khai báo trường `version` đã lỗi thời) gồm 3 dịch vụ giao tiếp qua mạng nội bộ, có kiểm tra trạng thái sẵn sàng (`healthcheck`) và lưu trữ dữ liệu bền vững bằng named volume.

Cấu trúc thư mục dự án mẫu:

```text
my-backend/
├── compose.yaml
├── .env
├── .env.example
├── Dockerfile
└── ... (mã nguồn backend)

```

---

## 1. File cấu hình `compose.yaml`

```yaml
services:
  api:
    build:
      context: .
      dockerfile: Dockerfile
    restart: unless-stopped
    ports:
      - "${APP_PORT:-8080}:8080"
    env_file:
      - .env
    environment:
      # Dùng tên service (postgres, redis) làm hostname thay vì localhost
      DATABASE_URL: postgres://${POSTGRES_USER}:${POSTGRES_PASSWORD}@postgres:5432/${POSTGRES_DB}?sslmode=disable
      REDIS_ADDR: redis:6379
      REDIS_PASSWORD: ${REDIS_PASSWORD}
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    networks:
      - app_net

  postgres:
    image: postgres:17-alpine
    restart: unless-stopped
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
    ports:
      # Chỉ bind về 127.0.0.1 để kết nối từ máy local (DBeaver, TablePlus, psql)
      - "127.0.0.1:${POSTGRES_PORT:-5432}:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
      # Tùy chọn: bỏ comment nếu muốn tự chạy script khởi tạo DB lần đầu
      # - ./migrations/init.sql:/docker-entrypoint-initdb.d/init.sql:ro
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}"]
      interval: 5s
      timeout: 5s
      retries: 5
    networks:
      - app_net

  redis:
    image: redis:7-alpine
    restart: unless-stopped
    # Bật AOF để giữ dữ liệu khi restart và đặt mật khẩu truy cập
    command: ["redis-server", "--appendonly", "yes", "--requirepass", "${REDIS_PASSWORD}"]
    environment:
      # Giúp redis-cli trong healthcheck tự xác thực mà không cần truyền -a lên dòng lệnh
      REDISCLI_AUTH: ${REDIS_PASSWORD}
    ports:
      - "127.0.0.1:${REDIS_PORT:-6379}:6379"
    volumes:
      - redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 5
    networks:
      - app_net

volumes:
  postgres_data:
  redis_data:

networks:
  app_net:
    driver: bridge

```

---

## 2. File biến môi trường `.env` và `Dockerfile` mẫu

Docker Compose tự động đọc file `.env` nằm cùng thư mục với `compose.yaml`. Bạn nên thêm `.env` vào `.gitignore` và chỉ commit file `.env.example` không chứa mật khẩu thật.

**File `.env`:**

```dotenv
APP_PORT=8080

POSTGRES_USER=app_user
POSTGRES_PASSWORD=strong_local_password
POSTGRES_DB=app_db
POSTGRES_PORT=5432

REDIS_PASSWORD=strong_redis_password
REDIS_PORT=6379

```

**File `Dockerfile` mẫu (ví dụ với Go backend dùng multi-stage build):**

```dockerfile
# Stage 1: Build binary
FROM golang:1.23-alpine AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o /app/server ./cmd/api

# Stage 2: Runtime gọn nhẹ
FROM alpine:3.20
WORKDIR /app
COPY --from=builder /app/server .
EXPOSE 8080
CMD ["./server"]

```

*(Nếu dùng Node.js, Python hay Java, bạn chỉ cần thay nội dung `Dockerfile` tương ứng mà giữ nguyên phần `compose.yaml`.)*

---

## 3. Giải thích các điểm cấu hình quan trọng

* **Kết hợp `depends_on` với `healthcheck`:** Nếu chỉ viết `depends_on: [postgres]`, Docker sẽ bật `api` ngay khi container `postgres` vừa khởi động tiến trình, lúc database chưa sẵn sàng nhận kết nối, khiến backend dễ bị crash vòng lặp. Điều kiện `condition: service_healthy` buộc `api` chờ cho đến khi `pg_isready` và `redis-cli ping` trả về thành công.
* **Giao tiếp bằng DNS nội bộ thay vì `localhost`:** Trong container `api`, `localhost` trỏ về chính container đó, không phải máy thật. Vì cả 3 service nằm chung mạng `app_net`, backend kết nối trực tiếp qua tên service là `postgres:5432` và `redis:6379`.
* **Named Volume (`postgres_data`, `redis_data`):** Docker quản lý trực tiếp vùng lưu trữ này thay vì mount thẳng một thư mục từ máy host. Cách này vừa giữ nguyên dữ liệu khi bạn dừng hoặc build lại container, vừa tránh lỗi phân quyền file và giảm sụt giảm hiệu năng I/O trên macOS/Windows.
* **Cố định phiên bản image và đường dẫn data:** Với PostgreSQL, việc ghim cụ thể `postgres:17-alpine` giúp tránh xung đột định dạng dữ liệu khi image `latest` nâng cấp major version (đồng thời khớp chính xác với đường dẫn `/var/lib/postgresql/data` của bản 17 trở xuống).
* **Bảo mật cổng kết nối (`127.0.0.1:5432:5432`):** Mặc định nếu chỉ ghi `5432:5432`, Docker mở cổng trên mọi giao diện mạng (`0.0.0.0`). Thêm `127.0.0.1:` giới hạn chỉ máy tính của bạn mới kết nối được vào database và Redis từ bên ngoài container.

---

## 4. Các lệnh vận hành thường dùng

| Mục đích | Lệnh |
| --- | --- |
| Build lại image và chạy ngầm toàn bộ stack | `docker compose up -d --build` |
| Xem trạng thái chạy và kết quả `healthcheck` | `docker compose ps` |
| Theo dõi log thời gian thực của backend | `docker compose logs -f api` |
| Truy cập nhanh vào `psql` trong container | `docker compose exec postgres psql -U app_user -d app_db` |
| Dừng và xóa container, **giữ nguyên dữ liệu DB** | `docker compose down` |
| Dừng và xóa sạch container **kèm xóa luôn volume** | `docker compose down -v` |

Trong quá trình phát triển local, bạn thường chỉ cần chạy `docker compose up -d postgres redis` để dựng nhanh hạ tầng nền, còn ứng dụng backend vẫn chạy trực tiếp trên máy thật để debug và hot-reload nhanh hơn; chỉ khi kiểm thử tích hợp hoặc đóng gói mới bật trọn bộ cả 3 service.
