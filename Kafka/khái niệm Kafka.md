**Apache Kafka** là một nền tảng xử lý luồng sự kiện phân tán (*Distributed Event Streaming Platform*) mã nguồn mở, ban đầu do LinkedIn phát triển và sau đó đóng góp cho Apache Software Foundation. Kafka được thiết kế để truyền tải, lưu trữ và xử lý lượng dữ liệu cực lớn theo thời gian thực với thông lượng cao, độ trễ thấp và khả năng chịu lỗi tốt.

Điểm cốt lõi cần nắm về Kafka: khác với các hàng đợi tin nhắn (*Message Queue*) truyền thống vốn xóa tin nhắn ngay sau khi bên nhận đọc xong, Kafka hoạt động như một **cuốn sổ nhật ký chỉ ghi thêm phân tán (distributed append-only commit log)**. Dữ liệu được ghi nối tiếp xuống ổ đĩa theo thứ tự thời gian và lưu giữ theo thời hạn cấu hình (ví dụ 7 ngày hoặc theo dung lượng), cho phép nhiều hệ thống khác nhau cùng đọc lại một dòng sự kiện một cách độc lập mà không làm mất dữ liệu của nhau.

Trong sơ đồ trên, các **Producer** đẩy dữ liệu vào **Kafka Cluster** gồm nhiều máy chủ (**Broker 1, 2, 3**). Dữ liệu trong mỗi **Topic** được chia thành nhiều **Partition** có bản chính (**Leader**) và bản sao dự phòng (**Follower**) nằm rải rác trên các Broker khác nhau, còn bên đọc (**Consumer**) lấy dữ liệu dựa trên chỉ số **offset**. Lưu ý rằng sơ đồ kinh điển này vẽ **ZooKeeper** làm bộ điều phối metadata; ở các phiên bản Kafka hiện đại, ZooKeeper đã được loại bỏ để chuyển sang chế độ **KRaft** tích hợp sẵn bên trong chính cụm Kafka.

---

## Các khái niệm cốt lõi

| Thành phần | Bản chất & vai trò |
| --- | --- |
| **Event / Record** | Một đơn vị dữ liệu (message) gửi qua Kafka, gồm `Key`, `Value`, `Timestamp` và `Headers`. |
| **Topic** | Kênh logic dùng để phân loại sự kiện (tương tự như một bảng trong cơ sở dữ liệu hoặc thư mục), ví dụ `order-created`, `payment-succeeded`. |
| **Partition** | Đơn vị chia nhỏ của một Topic để lưu trữ phân tán và xử lý song song trên nhiều Broker. Thứ tự message chỉ được đảm bảo **bên trong cùng một Partition** (thường dùng `Key` như `user_id` hoặc `order_id` để các sự kiện liên quan rơi vào cùng một Partition). |
| **Offset** | Số thứ tự tăng dần duy nhất (`0, 1, 2...`) của từng message trong một Partition. Thay vì Broker theo dõi ai đã đọc gì, chính Consumer sẽ tự ghi nhớ (commit) mốc offset mình đã xử lý tới đâu. |
| **Broker & Replication** | Mỗi máy chủ chạy Kafka là một Broker. Mỗi Partition có 1 **Leader** (chịu trách nhiệm nhận ghi và trả dữ liệu) và các **Follower** (sao chép dữ liệu liên tục để thay thế nếu Leader gặp sự cố). |
| **Producer & Consumer** | **Producer** phát sự kiện vào Topic; **Consumer** chủ động kéo (*pull*) dữ liệu từ Topic về theo tốc độ xử lý của riêng mình, giúp tránh bị quá tải khi lưu lượng tăng đột biến. |

---

## Cơ chế Consumer Group

Kafka gộp được ưu điểm của cả hai mô hình truyền tin — **Queue** (chia tải công việc) và **Pub/Sub** (phát tán cho nhiều dịch vụ cùng nghe) — thông qua khái niệm **Consumer Group**.

Quan sát cách `Topic T1` (gồm `Partition 0` đến `Partition 3`) phục vụ đồng thời hai nhóm:

* **Chia tải bên trong một nhóm (Queue):** Trong `Consumer Group 1`, 4 Consumer chia nhau đọc mỗi người đúng 1 Partition. Trong `Consumer Group 2`, chỉ có 2 Consumer nên mỗi Consumer đảm nhận 2 Partition. Nguyên tắc bắt buộc là trong cùng một group, **một Partition chỉ được gán cho tối đa 1 Consumer tại một thời điểm** (nếu tạo 5 Consumer cho Topic chỉ có 4 Partition, Consumer thứ 5 sẽ nhàn rỗi).
* **Độc lập giữa các nhóm (Pub/Sub):** `Consumer Group 1` và `Consumer Group 2` quản lý offset riêng biệt và đều nhận đủ 100% dữ liệu của `Topic T1`. Ví dụ, khi có sự kiện đặt hàng mới, Group 1 có thể là dịch vụ trừ tồn kho còn Group 2 là dịch vụ gửi email xác nhận.

---

## Vì sao Kafka có thông lượng rất cao?

Dù lưu toàn bộ dữ liệu xuống ổ đĩa cứng, Kafka thường xử lý được hàng trăm nghìn đến hàng triệu message mỗi giây trên phần cứng phổ thông nhờ bốn tối ưu ở tầng hệ thống:

1. **Ghi tuần tự (Sequential Disk I/O):** Do chỉ ghi nối tiếp vào cuối tệp nhật ký, tốc độ đọc/ghi tuần tự trên đĩa hiện đại kết hợp với **Page Cache** của hệ điều hành nhanh gần ngang truy cập bộ nhớ ngẫu nhiên.
2. **Kỹ thuật Zero-Copy (`sendfile`):** Khi Consumer đọc dữ liệu, Kafka yêu cầu nhân hệ điều hành chuyển dữ liệu thẳng từ Page Cache ra card mạng mà không phải sao chép qua lại vùng nhớ ứng dụng (*User Space*).
3. **Gom lô và nén (Batching & Compression):** Producer gom nhiều message thành từng lô và nén (LZ4, Snappy, Zstd) trước khi đẩy qua mạng, giảm mạnh chi phí I/O và băng thông.
4. **Mở rộng ngang tuyến tính:** Muốn tăng tốc độ xử lý, bạn chỉ cần tăng số lượng Partition, bổ sung Broker và tăng tương ứng số Consumer trong group.

---

## Khi nào nên và không nên dùng Kafka?

* **Nên dùng khi:**
* Xây dựng kiến trúc hướng sự kiện (*Event-Driven Architecture*) để tách rời (*decouple*) các Microservices.
* Cần nhiều dịch vụ khác nhau cùng tiêu thụ chung một luồng sự kiện hoặc cần khả năng tua lại (*replay*) dữ liệu lịch sử khi có lỗi hoặc thêm dịch vụ mới.
* Thu thập log, hành vi người dùng (clickstream), chỉ số giám sát hoặc đồng bộ dữ liệu giữa các cơ sở dữ liệu (CDC).


* **Nên cân nhắc giải pháp khác khi:**
* Chỉ cần hàng đợi chạy tác vụ nền đơn giản (*background job*) hoặc cần định tuyến phức tạp theo từng message (ví dụ ưu tiên tin nhắn, routing key linh hoạt) — **RabbitMQ** thường phù hợp và nhẹ nhàng hơn.
* Hệ thống quy mô nhỏ, lưu lượng thấp và không muốn gánh chi phí vận hành một cụm phân tán — **Redis Streams** hoặc hàng đợi dựa trên cơ sở dữ liệu sẵn có thường đủ dùng.
