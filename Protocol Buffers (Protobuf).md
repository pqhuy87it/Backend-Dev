**Protocol Buffers (Protobuf)** là một cơ chế mã hóa dữ liệu có cấu trúc (serialization) dạng nhị phân, độc lập với ngôn ngữ lập trình và nền tảng, do Google phát triển và mở mã nguồn. Tương tự JSON hay XML về mục đích lưu trữ và truyền tải dữ liệu, nhưng Protobuf sử dụng lược đồ khai báo trước (schema) để đóng gói dữ liệu nhỏ gọn hơn nhiều lần, tốc độ phân tích cú pháp nhanh hơn và đảm bảo chặt chẽ kiểu dữ liệu.

Dù nổi tiếng nhất với vai trò định dạng mặc định của gRPC, Protobuf là một công nghệ hoàn toàn độc lập—bạn có thể dùng nó để truyền bản tin qua Kafka, lưu cache trong Redis, truyền payload cho ứng dụng di động/IoT hoặc ghi tệp cấu hình xuống đĩa.

---

Sơ đồ trên minh họa vòng đời chuẩn của Protobuf: bắt đầu từ một tệp định nghĩa **`.proto file`** dễ đọc với con người, công cụ biên dịch thực hiện **Automated Generation of Code** để tạo ra các lớp đối tượng (**Create objects**) tương ứng trong **Java**, **Python**, **Go** hoặc các ngôn ngữ khác. Từ các đối tượng này, hệ thống thực hiện **Encode/decode** thành chuỗi byte (**Serialized Data**) thống nhất để mọi dịch vụ ở đầu bên kia đều có thể đọc hiểu.

## Quy trình làm việc với Protobuf

Để trao đổi dữ liệu bằng Protobuf, các dịch vụ tuân theo 3 bước cố định:

1. **Khai báo Schema trong tệp `.proto`:** Định nghĩa cấu trúc dữ liệu (`message`), kiểu trường, danh sách (`repeated`), ánh xạ (`map`), kiểu hợp nhất (`oneof`) và số thứ tự trường (`field number`).
2. **Biên dịch sinh mã nguồn:** Chạy trình biên dịch `protoc` (hoặc công cụ hiện đại như `buf`) kèm plugin của từng ngôn ngữ để sinh ra mã nguồn struct/class có sẵn phương thức mã hóa và giải mã.
3. **Tuần tự hóa và truyền tải:** Mã nghiệp vụ thao tác trực tiếp trên các đối tượng có kiểu dữ liệu tĩnh (strongly-typed), sau đó gọi hàm `Marshal`/`Serialize` thành mảng `byte` để gửi qua mạng hoặc lưu trữ.

Ví dụ một tệp `user_event.proto` theo chuẩn `proto3`:

```protobuf
syntax = "proto3";

package user.v1;

enum AccountTier {
  ACCOUNT_TIER_UNSPECIFIED = 0;
  ACCOUNT_TIER_FREE = 1;
  ACCOUNT_TIER_PRO = 2;
}

message UserProfile {
  // Khóa lại số thứ tự đã từng xóa để tránh tái sử dụng gây lỗi dữ liệu cũ
  reserved 4;
  reserved "legacy_phone";

  int32 id = 1;
  string name = 2;
  AccountTier tier = 3;
  repeated string roles = 5;           // Mảng/Danh sách
  map<string, string> metadata = 6;    // Bản đồ khóa-giá trị
  optional bool is_verified = 7;       // Phân biệt giữa "không gửi" và false

  oneof contact {                      // Chỉ một trường trong nhóm được đặt giá trị
    string email = 8;
    string phone = 9;
  }
}

```

## Cơ chế mã hóa nhị phân: Vì sao Protobuf nhỏ và nhanh?

Khác với JSON phải gửi kèm tên trường (key) dạng chuỗi văn bản trong mọi gói tin, Protobuf loại bỏ hoàn toàn tên trường khỏi dữ liệu truyền đi và chỉ mã hóa thành chuỗi các cặp **Tag–Value** (hoặc **Tag–Length–Value**).

### 1. Đóng gói Tag và Wire Type

Mỗi trường được đánh dấu bằng một con số nguyên `tag` kết hợp giữa số thứ tự trường (`field_number`) và kiểu truyền tải (`wire_type` dài 3 bit):

```text
tag = (field_number << 3) | wire_type

```

| Wire Type | Tên kiểu | Áp dụng cho các kiểu dữ liệu `.proto` |
| --- | --- | --- |
| **0** | Varint | `int32`, `int64`, `uint32`, `uint64`, `sint32`, `sint64`, `bool`, `enum` |
| **1** | 64-bit (I64) | `fixed64`, `sfixed64`, `double` |
| **2** | Length-delimited (LEN) | `string`, `bytes`, `message` lồng nhau, mảng số `packed repeated` |
| **5** | 32-bit (I32) | `fixed32`, `sfixed32`, `float` |

> **Quy tắc tối ưu số trường:** Các trường đánh số từ `1` đến `15` chỉ tốn **1 byte** để biểu diễn Tag (vì còn dư 4 bit cho số trường). Các số từ `16` đến `2047` tốn **2 byte**. Do đó, luôn ưu tiên gán số `1–15` cho các trường xuất hiện thường xuyên nhất trong bản tin.

### 2. Nén số nguyên bằng Base 128 Varint và ZigZag

* **Base 128 Varint:** Thay vì luôn cấp phát cố định 4 byte cho `int32` hay 8 byte cho `int64`, Protobuf dùng 7 bit thấp của mỗi byte để chứa dữ liệu và bit cao nhất (MSB) làm cờ báo hiệu (`1` nghĩa là vẫn còn byte tiếp theo, `0` là byte cuối). Nhờ đó, các số nhỏ từ `0` đến `127` chỉ tốn đúng 1 byte.
* **Số âm và `sint32`/`sint64`:** Kiểu `int32`/`int64` thông thường mã hóa số âm theo chuẩn bù 2 nên luôn tốn đủ **10 byte** bất kể giá trị nhỏ đến đâu. Với dữ liệu thường xuyên chứa số âm (như tọa độ hoặc độ lệch), hãy dùng `sint32`/`sint64` vì chúng áp dụng ZigZag encoding giúp `-1` chỉ tốn 1 byte.

### 3. Bỏ qua giá trị mặc định (Zero-value)

Trong `proto3`, mọi trường mang giá trị mặc định (`0`, `""`, `false`, phần tử `enum = 0`) đều **không được ghi vào chuỗi byte**. Điều này giúp gói tin gọn tối đa, nhưng cũng đồng nghĩa hệ thống không thể tự phân biệt giữa "client gửi `0`" và "client không gửi trường đó" trừ khi khai báo từ khóa `optional` (để kích hoạt cơ chế *explicit presence*).

### Ví dụ đối chiếu dung lượng thực tế: JSON vs Protobuf

Xét cùng một bản ghi với `id = 150` (trường số 1) và `name = "An"` (trường số 2):

```text
1. JSON (22 byte):
   {"id":150,"name":"An"}

2. Protobuf (7 byte):
   08 96 01 12 02 41 6E

   Giải thích từng byte của Protobuf:
   - 08       : Tag của trường 1, wire_type 0  -> (1 << 3) | 0 = 8 (0x08)
   - 96 01    : Giá trị 150 mã hóa theo Varint (2 byte thay vì 4 byte)
   - 12       : Tag của trường 2, wire_type 2  -> (2 << 3) | 2 = 18 (0x12)
   - 02       : Độ dài chuỗi "An" là 2 byte
   - 41 6E    : Mã UTF-8 của ký tự 'A' (0x41) và 'n' (0x6E)

```

Ngoài việc giảm hơn 3 lần kích thước truyền tải, CPU khi giải mã Protobuf chỉ cần dịch bit và đọc thẳng theo độ dài biết trước, bỏ qua toàn bộ chi phí quét ký tự phân cách (`{`, `}`, `"`, `:`, `,`) và chuyển đổi chuỗi số như ở JSON.

## Tiến hóa Schema (Tương thích xuôi và ngược)

Trong hệ thống phân tán hoặc ứng dụng di động, bạn không thể nâng cấp đồng thời tất cả máy chủ và thiết bị người dùng trong cùng một thời điểm. Protobuf hỗ trợ tiến hóa lược đồ an toàn (**Backward & Forward Compatibility**) nếu tuân thủ 4 nguyên tắc sau:

* **Không bao giờ đổi số định danh (`field number`)** của một trường đang hoạt động—đổi số đồng nghĩa với việc xóa trường cũ và tạo trường mới. Bạn hoàn toàn có thể đổi *tên* trường mà không làm hỏng giao tiếp nhị phân.
* **Luôn dùng `reserved` khi xóa trường:** Nếu xóa trường số `4` rồi sau này gán số `4` cho một trường mới có kiểu khác, dữ liệu cũ lưu trong DB hoặc Kafka sẽ bị giải mã sai lệch âm thầm. Từ khóa `reserved 4;` buộc trình biên dịch báo lỗi ngay nếu có ai vô tình tái sử dụng.
* **Thêm trường mới an toàn:** Dịch vụ bản cũ nhận bản tin chứa trường mới sẽ không bị crash mà tự động bỏ qua (hoặc lưu giữ nguyên trạng vào vùng *unknown fields* để chuyển tiếp). Dịch vụ bản mới nhận bản tin cũ sẽ tự gán giá trị mặc định cho trường bị thiếu.
* **Cẩn trọng khi đổi kiểu dữ liệu:** Chỉ an toàn khi chuyển đổi giữa các kiểu có cùng Wire Type và quy tắc giải mã tương thích (ví dụ `int32` ↔ `int64` ↔ `uint32`, lưu ý khả năng tràn số nếu giá trị vượt ngưỡng). Tuyệt đối không đổi giữa các nhóm khác nhau như `string` sang `int32`.

## So sánh Protobuf với các chuẩn tuần tự hóa phổ biến

| Tiêu chí | Protobuf | JSON | Apache Avro | FlatBuffers |
| --- | --- | --- | --- | --- |
| **Định dạng** | Nhị phân | Văn bản thuần (UTF-8) | Nhị phân | Nhị phân |
| **Cần Schema để đọc?** | Có (`.proto`) | Không (tự mô tả) | Có (JSON Schema gắn kèm hoặc qua Registry) | Có (`.fbs`) |
| **Kích thước gói tin** | Rất nhỏ | Lớn (lặp tên trường) | Nhỏ nhất (không cần truyền Tag) | Nhỏ (hơi lớn hơn Protobuf do căn chỉnh bộ nhớ) |
| **Tốc độ giải mã** | Rất nhanh | Chậm, tốn CPU & cấp phát bộ nhớ | Nhanh | Cực nhanh (**Zero-copy**, đọc trực tiếp từ buffer không cần unpack) |
| **Use-case tiêu biểu** | gRPC, Microservices, Mobile/IoT, Kafka | Public REST API, cấu hình Web, trình duyệt | Data Engineering, Hadoop, Kafka lớn với Schema Registry | Game engine, xử lý thời gian thực siêu nhạy độ trễ/bộ nhớ |

## Đánh giá thực tế: Khi nào nên và không nên dùng?

* **Nên dùng Protobuf khi:** Cần tối ưu băng thông mạng và thời lượng pin (ứng dụng di động, thiết bị nhúng/IoT), xây dựng giao tiếp nội bộ giữa các Microservices (gRPC hoặc Event-driven trên Kafka), hoặc cần một hợp đồng dữ liệu chặt chẽ làm nguồn chân lý duy nhất (*Single Source of Truth*) cho nhiều team dùng ngôn ngữ khác nhau.
* **Hạn chế cần cân nhắc:** Dữ liệu nhị phân không thể đọc trực tiếp bằng mắt thường khi xem log hay bắt gói tin nếu thiếu tệp `.proto`; quy trình phát triển bắt buộc thêm bước sinh mã và quản lý phiên bản schema trong CI/CD. Với các Public API cần lập trình viên bên thứ ba tích hợp nhanh bằng trình duyệt hoặc dữ liệu có cấu trúc biến động tự do không theo khung cố định, JSON vẫn là lựa chọn thực dụng hơn.
