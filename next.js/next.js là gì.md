**Next.js** là một **framework mã nguồn mở dựa trên React** (do **Vercel** phát triển), được thiết kế để xây dựng các ứng dụng web **full-stack** với hiệu năng cao và tối ưu sẵn cho SEO.

Nếu ví **React** là một thư viện chuyên dùng để xây dựng các thành phần giao diện (UI), thì **Next.js** là bộ khung hoàn chỉnh bao bọc lấy React, cung cấp sẵn những mảnh ghép cần thiết cho một ứng dụng thực tế: hệ thống điều hướng (routing), xử lý dữ liệu phía máy chủ (server-side), tối ưu hóa tài nguyên và công cụ đóng gói mã nguồn.

---

### Điểm khác biệt cốt lõi: Render phía máy chủ

Với React thuần truyền thống, trình duyệt thường tải một trang HTML trống cùng toàn bộ mã JavaScript rồi mới vẽ giao diện (**Client-Side Rendering**). Next.js giải quyết bài toán tốc độ và SEO bằng cách hỗ trợ render HTML trực tiếp từ máy chủ theo nhiều cơ chế linh hoạt.

Như sơ đồ trên minh họa:

* **SSR (Server-Side Rendering):** Mỗi khi người dùng gửi yêu cầu (Request), Server sẽ truy vấn dữ liệu từ cơ sở dữ liệu (DB) và tạo ra trang HTML động ngay lúc đó để trả về. Cách này phù hợp cho dữ liệu thay đổi liên tục hoặc cá nhân hóa theo người dùng.
* **SSG (Static Site Generation):** Trang web được dựng sẵn thành các tệp HTML, CSS, JS tĩnh ngay từ bước build. Khi có yêu cầu, máy chủ trả về ngay lập tức với tốc độ rất cao, phù hợp cho blog, trang giới thiệu hoặc tài liệu ít thay đổi.

---

### Các tính năng nổi bật của Next.js

* **App Router & Định tuyến theo thư mục:** Bạn không cần cài thêm thư viện ngoài để tạo đường dẫn; cấu trúc thư mục trong dự án sẽ tự động ánh xạ thành các URL, đồng thời hỗ trợ **Nested Layouts** (bố cục lồng nhau) rất gọn gàng.
* **React Server Components (RSC):** Các component mặc định có thể chạy hoàn toàn trên server, giúp giảm đáng kể lượng JavaScript phải gửi xuống trình duyệt người dùng.
* **Khả năng Full-stack tích hợp:** Cho phép viết API ngay trong cùng dự án thông qua **Route Handlers**, hoặc gọi trực tiếp các hàm xử lý dữ liệu phía server bằng **Server Actions** mà không cần tạo nhiều API trung gian.
* **Cơ chế kết hợp linh hoạt:** Hỗ trợ **ISR (Incremental Static Regeneration)** để cập nhật ngầm trang tĩnh mà không cần build lại toàn bộ web, cùng các kỹ thuật streaming HTML và bộ nhớ đệm (caching) chi tiết ở mức component.
* **Công cụ build tốc độ cao:** Tích hợp **Turbopack** (bộ đóng gói viết bằng Rust) giúp rút ngắn đáng kể thời gian khởi động môi trường phát triển và build sản phẩm.

---

### So sánh nhanh React thuần và Next.js

| Tiêu chí | React thuần (SPA) | Next.js |
| --- | --- | --- |
| **Bản chất** | Thư viện xây dựng giao diện (UI) | Framework web full-stack xây trên nền React |
| **Cách render** | Chủ yếu ở phía trình duyệt (CSR) | Linh hoạt cả Server (RSC, SSR, SSG, ISR) và Client |
| **Hỗ trợ SEO** | Hạn chế nếu không cấu hình thêm | Tối ưu sẵn nhờ trả về HTML hoàn chỉnh cho công cụ tìm kiếm |
| **Routing & API** | Cần cài thêm thư viện ngoài và tách backend riêng | Tích hợp sẵn App Router, Route Handlers và Server Actions |

---

### Khi nào nên chọn Next.js?

Next.js đặc biệt phù hợp với các **website thương mại điện tử, trang tin tức, blog, landing page** cần thứ hạng tìm kiếm (SEO) cao và tốc độ tải trang nhanh, hoặc các **ứng dụng web full-stack** muốn đồng bộ cả frontend và backend trong cùng một hệ sinh thái JavaScript/TypeScript.
