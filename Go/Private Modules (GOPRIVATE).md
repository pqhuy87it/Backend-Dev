Trong Go, **`GOPRIVATE`** là biến môi trường đánh dấu các tiền tố đường dẫn module nội bộ (private modules) để công cụ `go` tải trực tiếp mã nguồn từ kho lưu trữ (VCS) và không gửi yêu cầu ra hạ tầng công khai của Go.

Mặc định, khi chạy `go get` hoặc `go mod tidy`, Go thực hiện hai thao tác ra bên ngoài: tải mã nguồn qua máy chủ trung gian công khai `proxy.golang.org` và đối chiếu mã băm toàn vẹn với cơ sở dữ liệu `sum.golang.org`. Nếu không cấu hình `GOPRIVATE`, việc sử dụng kho mã nguồn riêng tư sẽ gặp hai vấn đề nghiêm trọng:

* **Thất bại khi tải:** Proxy công khai không có quyền truy cập kho riêng tư của bạn nên trả về lỗi `404 Not Found` hoặc `410 Gone`.
* **Rò rỉ siêu dữ liệu (Metadata Leak):** Tên miền, tên tổ chức và tên dự án nội bộ trong đường dẫn import bị gửi thẳng tới máy chủ công khai của Google (`proxy.golang.org` và `sum.golang.org`).

## Hệ sinh thái các biến môi trường quản lý Module

`GOPRIVATE` thực chất là biến cấu hình nhanh đóng vai trò **giá trị mặc định** cho hai biến chi tiết hơn là `GONOPROXY` và `GONOSUMDB`. Toàn bộ cơ chế tải và xác thực module được kiểm soát qua nhóm biến sau:

| Biến môi trường | Giá trị mặc định | Vai trò và cơ chế hoạt động |
| --- | --- | --- |
| **`GOPROXY`** | `[https://proxy.golang.org](https://proxy.golang.org),direct` | Danh sách nguồn tải module thử lần lượt. `direct` nghĩa là tải trực tiếp từ VCS (Git/SVN); `off` cấm tải qua mạng. Dấu phẩy (`,`) chỉ chuyển nguồn khi gặp lỗi 404/410; dấu gạch đứng (`|`) chuyển nguồn với mọi lỗi (kể cả timeout). |
| **`GOSUMDB`** | `sum.golang.org` | Máy chủ xác thực mã băm (checksum database) chống tấn công thay đổi nội dung tag/commit sau khi phát hành. |
| **`GOPRIVATE`** | *(rỗng)* | Danh sách mẫu đường dẫn module riêng tư; tự động áp dụng làm giá trị mặc định cho cả `GONOPROXY` và `GONOSUMDB` nếu hai biến này không được đặt tường minh. |
| **`GONOPROXY`** | Theo `GOPRIVATE` | Danh sách đường dẫn **bỏ qua `GOPROXY**`, ép buộc tải trực tiếp từ VCS. |
| **`GONOSUMDB`** | Theo `GOPRIVATE` | Danh sách đường dẫn **không tra cứu trên `GOSUMDB**` công khai. |
| **`GOINSECURE`** | *(rỗng)* | Danh sách tiền tố cho phép tải qua HTTP thường hoặc bỏ qua xác thực chứng chỉ TLS (chỉ dùng cho môi trường nội bộ đặc thù, tránh lạm dụng). |
| **`GOAUTH`** *(từ Go 1.24)* | `netrc` | Cơ chế xác thực gốc linh hoạt cho các yêu cầu HTTP khi tải private module: hỗ trợ `.netrc`, gọi `git credential fill`, hoặc chạy lệnh tùy chỉnh. |

### Khi nào tách riêng `GONOPROXY` và `GONOSUMDB` thay vì dùng `GOPRIVATE`?

Nếu doanh nghiệp vận hành **Private Module Proxy nội bộ** (như Athens, JFrog Artifactory, Nexus hoặc CloudRepo) để lưu đệm (cache) cả module nội bộ lẫn mã nguồn mở, bạn **không** muốn bỏ qua proxy cho module nội bộ. Khi đó, thay vì đặt `GOPRIVATE`, hãy cấu hình tường minh:

```bash
# Ưu tiên tải từ proxy nội bộ, sau đó mới ra proxy công khai và cuối cùng là direct
go env -w GOPROXY="https://proxy.corp.example.com,https://proxy.golang.org,direct"

# Chỉ bỏ qua việc tra cứu checksum trên sum.golang.org cho module nội bộ
go env -w GONOSUMDB="corp.example.com,github.com/my-org"

# Giữ GONOPROXY rỗng (hoặc "none") để private module vẫn đi qua proxy nội bộ
go env -w GONOPROXY=""

```

Với cấu hình này, mọi private module đều đi qua proxy nội bộ để tăng tốc độ build và kiểm soát tập trung, nhưng tuyệt đối không bị gửi lên `sum.golang.org`.

## Cú pháp khớp mẫu (Glob Matching) của `GOPRIVATE`

Giá trị của `GOPRIVATE`, `GONOPROXY` và `GONOSUMDB` là danh sách các mẫu cách nhau bởi dấu phẩy (`,`), tuân theo cú pháp `path.Match` của Go và khớp theo **tiền tố phân đoạn đường dẫn (path prefix)**:

```bash
# Lưu cấu hình vĩnh viễn vào tệp Go environment (xem vị trí bằng `go env GOENV`)
go env -w GOPRIVATE="github.com/my-org,*.corp.example.com,gitlab.internal.vn/backend/*"

```

* **Khớp theo tiền tố đầy đủ:** `[github.com/my-org](https://github.com/my-org)` tự động khớp với `[github.com/my-org/auth](https://github.com/my-org/auth)` và `[github.com/my-org/auth/v2/jwt](https://github.com/my-org/auth/v2/jwt)`, nhưng **không** khớp nhầm với `[github.com/my-org-public/tool](https://github.com/my-org-public/tool)`.
* **Ký tự đại diện `*`:** Phù hợp khi khớp tên miền con như `*.corp.example.com` (khớp `[git.corp.example.com/lib](https://git.corp.example.com/lib)` và `[code.corp.example.com/app](https://code.corp.example.com/app)`).
* **Kiểm tra cấu hình hiện hành:** Chạy lệnh `go env GOPRIVATE GONOPROXY GONOSUMDB GOPROXY` để chắc chắn không bị ghi đè bởi biến môi trường trong shell (`.zshrc`, `.bashrc`).

## Cấu hình xác thực (Authentication) khi tải Private Modules

Đặt `GOPRIVATE` mới chỉ báo cho Go bỏ qua proxy và tải trực tiếp; Go vẫn cần thông tin xác thực để truy cập kho Git riêng tư. Do Go gọi lệnh `git` bên dưới với chế độ tắt hoàn toàn khung nhập mật khẩu (`GIT_TERMINAL_PROMPT=0`), bạn phải thiết lập sẵn một trong ba phương pháp sau:

### 1. Chuyển hướng HTTPS sang SSH (Phổ biến nhất trên máy lập trình viên)

Go mặc định truy vấn các module bằng giao thức HTTPS. Để tận dụng sẵn SSH key trên máy cá nhân, hãy cấu hình Git tự động viết lại URL theo phạm vi tổ chức:

```bash
# Chỉ ép dùng SSH cho tổ chức nội bộ, giữ nguyên HTTPS cho thư viện công khai
git config --global url."ssh://git@github.com/my-org/".insteadOf "https://github.com/my-org/"

```

Nếu mọi kho trên máy chủ Git nội bộ đều dùng SSH, bạn có thể viết gọn theo tên miền: `url."ssh://git@git.corp.example.com/".insteadOf "[https://git.corp.example.com/](https://git.corp.example.com/)"`.

### 2. Dùng Personal Access Token (PAT) qua `.netrc` hoặc Git Config (Phù hợp cho CI/CD)

Trong môi trường tự động hóa (GitHub Actions, GitLab CI), dùng token có quyền đọc tối thiểu (`read_repository` hoặc `contents:read`) thường dễ quản lý vòng đời hơn SSH key.

* **Cách dùng tệp `~/.netrc**` (cả Go HTTP client và Git đều tự động đọc tệp này):

```text
machine github.com
  login x-access-token
  password ghp_your_personal_access_token_here

```

Nhớ giới hạn quyền đọc tệp bằng `chmod 600 ~/.netrc`.

* **Cách dùng `git config` với token tạm trong CI:**

```bash
git config --global url."https://x-access-token:${GITHUB_TOKEN}@github.com/my-org/".insteadOf "https://github.com/my-org/"

```

### 3. Dùng `GOAUTH` (Từ Go 1.24 trở lên)

Từ Go 1.24, biến `GOAUTH` chuẩn hóa cách lệnh `go` lấy thông tin xác thực cho các kết nối HTTP tới private module proxy hoặc máy chủ VCS (như GitHub, GitLab) mà không cần cấu hình rườm rà qua `.netrc`:

* **`GOAUTH=netrc` (mặc định):** Đọc thông tin đăng nhập từ `~/.netrc`.
* **`GOAUTH="git /đường/dẫn/tuyệt/đối"`:** Gọi `git credential fill` trong thư mục chỉ định để tái sử dụng trực tiếp Git Credential Helper của hệ thống (ví dụ `gh auth`, macOS Keychain, GCM).
* **`GOAUTH="/path/to/custom-auth-cmd"`:** Gọi một chương trình tùy chỉnh trả về HTTP header xác thực (như Bearer Token hoặc token động ngắn hạn từ Vault/OIDC).

## Tích hợp Private Modules an toàn trong Docker

Sai lầm phổ biến nhất khi đóng gói ứng dụng Go dùng private module là truyền token qua `ARG` hoặc `ENV` trong `Dockerfile`, khiến bí mật lưu vĩnh viễn trong lịch sử layer của image. Hãy dùng **Docker BuildKit Secret Mount** (hoặc SSH Mount) trong mô hình multi-stage build để thông tin xác thực chỉ tồn tại tạm thời đúng lúc chạy `go mod download`:

```dockerfile
# syntax=docker/dockerfile:1
FROM golang:1.25-alpine AS builder

RUN apk add --no-cache git
WORKDIR /src

# Đánh dấu tiền tố private module
ENV GOPRIVATE=github.com/my-org/*

COPY go.mod go.sum ./

# Gắn tệp .netrc tạm thời từ secret của BuildKit, không lưu vào layer image
RUN --mount=type=secret,id=netrc,target=/root/.netrc \
    go mod download

COPY . .
RUN CGO_ENABLED=0 go build -o /out/app ./cmd/server

# Stage chạy thực tế không chứa git, mã nguồn hay thông tin xác thực
FROM gcr.io/distroless/static-debian12
COPY --from=builder /out/app /app
ENTRYPOINT ["/app"]

```

Khi build image, truyền tệp secret trực tiếp từ máy host hoặc pipeline CI:

```bash
DOCKER_BUILDKIT=1 docker build --secret id=netrc,src="$HOME/.netrc" -t my-app:latest .

```

Nếu muốn tận dụng trực tiếp SSH agent từ máy host mà không cần tạo tệp token, thay dòng `RUN --mount=type=secret...` bằng `--mount=type=ssh` kèm cấu hình `git config` chuyển hướng sang SSH và chạy `docker build --ssh default .`.

## Các lỗi thường gặp và nguyên tắc bảo mật

* **Tuyệt đối không đặt `GOSUMDB=off` toàn cục:** Nhiều lập trình viên tắt hoàn toàn `GOSUMDB` để sửa nhanh lỗi tải module. Hành động này vô hiệu hóa cơ chế kiểm tra toàn vẹn cho toàn bộ thư viện công khai. Hãy luôn giữ `GOSUMDB=sum.golang.org` và chỉ loại trừ đích danh module nội bộ bằng `GOPRIVATE` hoặc `GONOSUMDB`.
* **Vấn đề Subgroup lồng nhiều cấp trên GitLab (`[gitlab.com/group/subgroup/repo](https://gitlab.com/group/subgroup/repo)`):** Khi tải qua SSH không có thông tin HTTP, Go không phân biệt được ranh giới giữa nhóm và tên repository nếu đường dẫn sâu hơn 2 cấp. Có hai cách xử lý chuẩn:
1. Cấu hình xác thực HTTP (`.netrc` hoặc `GOAUTH`) để Go đọc được thẻ meta `go-import` từ trang HTML của GitLab, qua đó nhận diện chính xác gốc repository.
2. Nếu bắt buộc chỉ dùng SSH thuần, thêm hậu tố `.git` vào đường dẫn module (ví dụ `[gitlab.com/group/subgroup/repo.git](https://gitlab.com/group/subgroup/repo.git)`).


* **Lỗi `unknown revision` hoặc `terminal prompts disabled`:** Thường xuất phát từ việc thiếu quyền truy cập Git (chưa thiết lập `insteadOf` sang SSH / chưa có `.netrc`) hoặc phiên bản tag của private module chưa được tạo đúng chuẩn Semantic Versioning (`v1.0.0`). Chạy `go get -x <module>` để xem chính xác lệnh `git` và yêu cầu HTTP mà Go đang thực thi nhằm khoanh vùng nguyên nhân ngay lập tức.
* **Luôn commit tệp `go.sum` cho cả Private Modules:** Dù `GOPRIVATE` bỏ qua `sum.golang.org`, Go vẫn tự tính và ghi mã băm SHA-256 của private module vào tệp `go.sum` cục bộ. Giữ tệp `go.sum` trong Git đảm bảo mọi máy lập trình viên và hệ thống CI đều build từ cùng một bản mã nguồn nội bộ bất biến.
* **Thống nhất cấu hình giữa máy Dev và CI:** Ghi rõ biến `GOPRIVATE` trong tài liệu thiết lập dự án hoặc Makefile/CI pipeline thay vì chỉ cấu hình thủ công trên máy cá nhân, tránh tình trạng build chạy được ở máy dev nhưng lỗi trên CI.
