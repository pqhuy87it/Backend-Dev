Môi trường **Node.js và pnpm trên macOS** bao gồm 4 lớp phối hợp chặt chẽ: **Shell (Zsh)** quản lý biến môi trường `$PATH`, **trình quản lý phiên bản Node (Version Manager)** điều phối runtime, **pnpm** xử lý kho gói toàn cục trên hệ thống tệp **APFS**, và **công cụ biên dịch hệ thống (Xcode Command Line Tools)** phục vụ các gói mã nguồn gốc (native addons).

Hiểu rõ cách các lớp này tương tác giúp bạn tránh hoàn toàn lỗi xung đột phiên bản, lỗi quyền `sudo` và lãng phí dung lượng SSD trên máy Mac.

---

## 1. Kiến trúc Node.js và quản lý phiên bản trên macOS

Trên macOS, cài trực tiếp Node.js bằng bộ cài `.pkg` từ trang chủ hoặc chỉ dùng `brew install node` thường gây rắc rối khi làm nhiều dự án: toàn hệ thống bị khóa vào một phiên bản Node duy nhất, và thư mục cài đặt toàn cục dễ phát sinh lỗi phân quyền.

Giải pháp tiêu chuẩn là dùng **Version Manager**. Công cụ này lưu nhiều phiên bản Node riêng biệt trong thư mục người dùng (`~/...`), sau đó tự động cập nhật biến `$PATH` trong `~/.zshrc` (hoặc dùng lớp trung gian *shim*) để trỏ lệnh `node` vào đúng phiên bản mà dự án hiện tại yêu cầu.

| Công cụ | Cơ chế & Đặc điểm trên macOS | Phù hợp với |
| --- | --- | --- |
| **fnm** (Fast Node Manager) | Viết bằng Rust, khởi động gần như tức thì, tự động đổi Node theo tệp `.nvmrc` / `.node-version`. | Đa số lập trình viên macOS muốn tốc độ cao và gọn nhẹ. |
| **nvm** | Viết bằng Bash/Zsh, phổ biến lâu đời nhưng làm chậm tốc độ mở cửa sổ Terminal mới nếu không cấu hình lazy-load. | Người dùng quen quy trình truyền thống hoặc tài liệu cũ. |
| **Volta / mise** | Dùng cơ chế shim thông minh, quản lý đồng bộ cả Node lẫn công cụ khác (Python, Go, pnpm...) theo từng thư mục dự án. | Đội nhóm cần đồng bộ chính xác toàn bộ toolchain. |
| **pnpm env** | Tích hợp sẵn trong pnpm (`pnpm env use --global lts`), không cần cài thêm trình quản lý Node rời. | Máy Mac chỉ cài pnpm bản độc lập (standalone). |

**Lưu ý riêng cho chip Apple Silicon (M1/M2/M3/M4):**

* **Kiến trúc `arm64`:** Luôn đảm bảo Terminal chạy ở chế độ gốc (`arm64`), không bật Rosetta 2 (`x86_64`), nếu không các gói nhị phân tải về sẽ sai kiến trúc và chạy chậm. Kiểm tra nhanh bằng lệnh `node -p process.arch`.
* **Biên dịch Native Addons:** Nhiều thư viện Node (như `better-sqlite3`, `sharp`, `bcrypt`) cần biên dịch mã C/C++ qua `node-gyp`. Trên macOS, bạn bắt buộc phải cài sẵn bộ công cụ dòng lệnh của Apple bằng `xcode-select --install`.

---

## 2. Cơ chế hoạt động của pnpm và lợi thế trên macOS (APFS)

Khác với `npm` hay `Yarn Classic` sao chép toàn bộ thư viện vào từng thư mục dự án, pnpm tách biệt quá trình lưu trữ và liên kết thành 3 tầng:

1. **Content-Addressable Store (Kho toàn cục):** Mọi tệp của các gói thư viện chỉ được tải và lưu **một lần duy nhất** trên ổ cứng theo mã băm nội dung. Nếu 10 dự án cùng dùng `react@19`, ổ cứng chỉ lưu đúng 1 bản gốc.
2. **Virtual Store (`node_modules/.pnpm`):** Bên trong mỗi dự án, pnpm tạo cấu trúc phẳng chứa các phiên bản gói và liên kết trực tiếp chúng về kho toàn cục.
3. **Non-flat `node_modules`:** Ở thư mục gốc `node_modules/`, pnpm chỉ tạo các liên kết mềm (symlink) cho đúng những thư viện được khai báo trong `package.json`. Cấu trúc nghiêm ngặt này loại bỏ hoàn toàn lỗi phantom dependencies, giúp mã nguồn không bị vỡ bất ngờ khi triển khai lên server.

**Lợi thế đặc biệt trên macOS (APFS):**
Hệ thống tệp mặc định APFS của macOS hỗ trợ tính năng `clonefile` dựa trên cơ chế Copy-on-Write. Khi cài gói trên máy Mac, pnpm ưu tiên dùng `clonefile` thay vì hard link truyền thống: vừa đạt tốc độ gần như tức thì và không tốn thêm dung lượng SSD, vừa an toàn tuyệt đối vì sửa một tệp trong `node_modules` của dự án này không làm ảnh hưởng đến kho gốc của các dự án khác.

**Các đường dẫn mặc định của pnpm trên macOS:**

| Thành phần | Đường dẫn mặc định trên macOS | Vai trò |
| --- | --- | --- |
| **Store** | `~/Library/pnpm/store` (hoặc `$PNPM_HOME/store`) | Kho lưu trữ toàn bộ mã nguồn gói đã tải. |
| **Global Packages** | `~/Library/pnpm/global` | Nơi chứa các gói cài toàn cục (`pnpm add -g ...`). |
| **Global Bin** | `~/Library/pnpm/bin` (hoặc `$PNPM_HOME`) | Nơi chứa tệp thực thi CLI của các gói toàn cục. |

> Lưu ý quan trọng: Kho lưu trữ (store) và thư mục dự án phải nằm trên **cùng một phân vùng ổ đĩa (volume)** để cơ chế liên kết/nhân bản hoạt động. Nếu bạn để dự án trên ổ cứng gắn ngoài, pnpm sẽ tự tạo một kho riêng tại gốc ổ đĩa đó thay vì dùng chung với ổ hệ thống.

---

## 3. Cài đặt pnpm và cấu hình Shell (Zsh)

macOS sử dụng **Zsh** làm shell mặc định, với tệp cấu hình chính là `~/.zshrc`. Hiện có 3 cách phổ biến để cài và quản lý pnpm trên máy Mac:

* **Standalone Script (Khuyên dùng cho cá nhân):** Chạy `curl -fsSL [https://get.pnpm.io/install.sh](https://get.pnpm.io/install.sh) | sh -`. Bản này đi kèm tệp nhị phân độc lập, không bị mất pnpm khi bạn chuyển đổi phiên bản Node.js bằng `fnm` hoặc `nvm`.
* **Corepack (Khuyên dùng cho dự án nhóm):** Corepack giúp tự động khớp đúng phiên bản pnpm khai báo ở trường `"packageManager"` trong `package.json`. **Lưu ý quan trọng về phiên bản Node:** Corepack vẫn có sẵn trong Node.js 24 LTS trở xuống, nhưng đã bị tách khỏi bộ cài mặc định kể từ Node.js 25+ (bao gồm Node.js 26 LTS). Trên Node 25 trở lên, bạn cần cài thủ công một lần qua lệnh `npm install -g corepack && corepack enable`.
* **Homebrew:** Chạy `brew install pnpm`. Dễ quản lý chung với các phần mềm Mac khác, đặt tệp thực thi tại `/opt/homebrew/bin/pnpm` (trên Apple Silicon).

**Cấu hình tiêu chuẩn trong `~/.zshrc` (ví dụ kết hợp `fnm` + `pnpm`):**

```zsh
# 1. Nạp fnm và tự động chuyển phiên bản Node khi cd vào thư mục dự án
eval "$(fnm env --use-on-cd --shell zsh)"

# 2. Cấu hình thư mục gốc cho pnpm và đưa vào biến môi trường PATH
export PNPM_HOME="$HOME/Library/pnpm"
case ":$PATH:" in
  *":$PNPM_HOME:"*) ;;
  *) export PATH="$PNPM_HOME:$PATH" ;;
esac

```

**Các lệnh kiểm tra sức khỏe môi trường trên Terminal:**

```zsh
which -a node          # Kiểm tra có bao nhiêu bản Node đang tồn tại và bản nào được ưu tiên
which pnpm             # Xác nhận pnpm đang chạy từ đâu (Homebrew, PNPM_HOME hay Corepack)
node -p process.arch   # Phải trả về 'arm64' trên máy Mac chip Apple Silicon
pnpm store path        # Xem vị trí chính xác của kho lưu trữ pnpm đang hoạt động

```

---

## 4. Các lỗi thường gặp trên macOS và cách xử lý

* **Xung đột nhiều bản Node cùng lúc:** Thường xảy ra khi bạn cài một công cụ khác qua Homebrew và Homebrew tự động kéo theo gói `node` vào `/opt/homebrew/bin/node`, đè lên Node của `fnm`/`nvm`. Chạy `which -a node` để phát hiện; nếu thấy đường dẫn Homebrew đứng trước, hãy đảm bảo dòng khởi tạo `fnm`/`nvm` nằm ở cuối tệp `~/.zshrc` để có độ ưu tiên cao hơn trong `$PATH`.
* **Lỗi `command not found: pnpm` hoặc gói cài bằng `pnpm add -g` không chạy được:** Nguyên nhân là `$PNPM_HOME` chưa được khai báo trong `$PATH`. Chạy lệnh `pnpm setup` để pnpm tự ghi cấu hình vào `~/.zshrc`, sau đó nạp lại bằng `source ~/.zshrc`.
* **Kho lưu trữ ngày càng phình to theo thời gian:** Khi bạn xóa dự án cũ hoặc nâng cấp thư viện liên tục, các gói không còn dự án nào tham chiếu vẫn nằm lại trong `~/Library/pnpm/store`. Chạy định kỳ lệnh `pnpm store prune` để dọn sạch các gói thừa này và giải phóng dung lượng SSD.
* **Lỗi `ERR_PNPM_NO_GLOBAL_BIN_DIR`:** Xảy ra khi bạn cài gói toàn cục lần đầu trước khi thiết lập `PNPM_HOME`. Khắc phục nhanh bằng cách chạy `pnpm setup` và khởi động lại cửa sổ Terminal.
