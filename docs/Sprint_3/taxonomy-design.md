# KNW-MF-05 — Liên kết, phân loại và lưu trữ tri thức

**Nguyễn Phú Tứ · Sprint 3 · Odoo 19 Community**  
[PMP-131 · Topic và Tag](https://danghuynhnganvy2410.atlassian.net/browse/PMP-131) · [PMP-121 · MF-05 và MF-07](https://danghuynhnganvy2410.atlassian.net/browse/PMP-121)

> **Mục tiêu** — Khi hướng dẫn cũ hết hiệu lực, người đọc tìm được hướng dẫn hiện hành, người có quyền vẫn đối chiếu được lịch sử và AI ngừng sử dụng bản cũ. Đây là đặc tả thiết kế. Dữ liệu minh họa và kết quả mong đợi chưa qua kiểm thử thực tế.

## 1. Phạm vi và điều kiện bắt đầu

| Thành phần | Mô tả |
| --- | --- |
| Truy vết | KNW-FR-05 → KNW-MF-05 → KNW-RQ-CORE-05 → KNW-AC-05 |
| Tác nhân chính | Biên tập viên có quyền quản trị tri thức trong phạm vi được giao |
| Phối hợp | Knowledge Admin quản lý danh mục. Người có quyền lưu trữ kiểm tra và quyết định thu hồi bài. |
| Kích hoạt | Cần tổ chức lại kho hoặc thu hồi hướng dẫn đã lỗi thời |
| Tiền điều kiện | Người dùng đã đăng nhập, có quyền trên bài và thao tác tương ứng. Odoo xác định đúng công ty, nhóm và phiên bản hiện tại. |
| Input | Mã bài, phiên bản, Topic, Tag, liên kết đi và các nơi tham chiếu đến bài, lý do lưu trữ và bài thay thế nếu có |
| Constraints | Liên kết giữ nguồn, phiên bản và quyền. Không cấp thêm quyền khi gắn Tag hoặc liên kết. Không hiển thị nội dung đích khi mất quyền. |

**Tình huống minh họa.** Công ty A chuyển từ mật khẩu dùng chung sang tài khoản cá nhân. Bài KB-01 hướng dẫn kết nối Wi-Fi theo cách cũ vẫn được phiếu hỗ trợ HD-09 tham chiếu. KB-02 là hướng dẫn mới đã công bố. Biên tập viên cần xử lý KB-01 mà vẫn giữ được dấu vết của HD-09.

## 2. Main Flow — Luồng chính thành công (Happy Case)

| Bước | Tác nhân thực hiện | Odoo xử lý và trả kết quả |
| --- | --- | --- |
| 1. Rà soát | Biên tập viên mở KB-01 và xem chủ đề, từ khóa, bài liên quan. | Kiểm tra quyền, ghi nhận phiên bản hiện tại, hiển thị cây CNTT → Hạ tầng → Wi-Fi, Tag và các tham chiếu được phép xem, gồm HD-09. |
| 2. Kiểm tra liên kết | Biên tập viên rà soát các liên kết đi, kiểm tra nơi đang dùng KB-01. | Đối chiếu nguồn, bản đích và quyền. Đánh dấu liên kết trùng, hỏng hoặc không khả dụng để xử lý. |
| 3. Chỉnh phân loại và đề xuất thay thế | Biên tập viên chỉnh Topic, Tag nếu cần, chọn KB-02 làm bài thay thế và ghi lý do. | Kiểm tra phân loại, loại liên kết tự trỏ, xác nhận KB-02 còn hiệu lực và đúng phạm vi. Lưu đề nghị gắn với phiên bản KB-01 đang rà soát. |
| 4. Duyệt lưu trữ | Người có quyền đối chiếu lý do, bài thay thế và ảnh hưởng đến các tham chiếu rồi xác nhận. | Kiểm tra lại quyền và phiên bản. Chuyển KB-01 sang Archived, giữ lịch sử cùng quan hệ thay thế và ghi nhật ký. |
| 5. Cập nhật nơi sử dụng | Biên tập viên kiểm tra lại HD-09, điều hướng, tìm kiếm và nguồn AI. | Giữ nhãn lịch sử ở HD-09, chỉ giới thiệu KB-02 cho người có quyền. Loại KB-01 khỏi hướng dẫn hiện hành ngay cả khi chỉ mục AI chưa cập nhật. |

## 3. Sơ đồ hoạt động

```mermaid
flowchart TD
    A["1. Rà soát bài và nơi tham chiếu"] --> B{"2. Liên kết hợp lệ?"}
    B -->|Không| C["Sửa liên kết hoặc đánh dấu không khả dụng"]
    C --> B
    B -->|Có| D{"Bài còn hiệu lực?"}
    D -->|Có| E["Chỉnh phân loại theo quy trình sửa bài"]
    D -->|Không| F["3. Chọn bài thay thế nếu có và ghi lý do"]
    F --> G{"4. Được duyệt và còn đúng phiên bản?"}
    G -->|Không| H["Giữ nguyên bài và ghi lý do"]
    G -->|Có| I["Lưu trữ bài và giữ lịch sử"]
    I --> J["5. Cập nhật liên kết, tìm kiếm và nguồn AI"]
    E --> K["Cập nhật sau khi bản sửa được duyệt"]
```

## 4. Luồng thay thế và ngoại lệ (Unhappy Case)

| Mã | Tại bước | Tình huống và cách xử lý |
| --- | --- | --- |
| A1 | 3 | Bài còn hiệu lực và chỉ cần đổi phân loại. Tạo bản sửa, giữ bản đang dùng cho đến khi duyệt. Sau duyệt cập nhật nơi tra cứu, bỏ qua lưu trữ. |
| A2 | 3–5 | Chưa có bài thay thế phù hợp. Ghi lý do, không tự chọn bài khác. Nếu được duyệt thu hồi, hiển thị trạng thái không khả dụng ở tham chiếu cũ. |
| E1 | 2 | Liên kết trùng hoặc hỏng. Biên tập viên sửa, gỡ liên kết thừa hoặc ghi nhận không khả dụng rồi kiểm tra lại. Không tiết lộ thông tin đích ngoài quyền. |
| E2 | 4 | Người duyệt từ chối, quyền thay đổi hoặc có phiên bản mới. Dừng thao tác, giữ dữ liệu hiện tại và yêu cầu rà soát lại nếu còn quyền. |
| E3 | 5 | HD-09 vẫn trỏ đến KB-01. Giữ nhãn lịch sử và mã phiên bản cũ, không tự trích nội dung. Chỉ cho mở KB-02 sau khi kiểm tra quyền. |
| E4 | 5 | Chỉ mục AI còn chứa KB-01. Kiểm tra trạng thái bài gốc khi lấy dữ liệu và trước khi trả kết quả. Loại KB-01 dù chỉ mục chưa đồng bộ. |

## 5. Output và nghiệm thu

**Hậu điều kiện** — Bài hết hiệu lực được phân biệt với bài đang dùng. Lịch sử quyết định ghi người thực hiện, thời điểm, lý do, phiên bản, trạng thái trước và sau. Ngừng dùng một Topic hoặc Tag không tự động lưu trữ các bài thuộc mục đó.

| Mã | Cách kiểm tra | Kết quả mong đợi |
| --- | --- | --- |
| KNW-AC-05 | Lưu trữ KB-01, giữ chỉ mục AI cũ rồi hỏi cách kết nối Wi-Fi. | Không dùng KB-01 làm hướng dẫn hiện hành. Nếu không còn nguồn phù hợp thì báo thiếu căn cứ. |
| MF05-T2 | Mở HD-09 bằng hai tài khoản khác quyền với KB-02. | Cùng giữ lịch sử. Chỉ người đủ quyền thấy thông tin và đường dẫn KB-02. |
| MF05-T3 | Đổi phiên bản KB-01 trước lúc duyệt lưu trữ. | Hệ thống chặn quyết định trên bản cũ. |

## 6. Thiết kế Topic và Tag hỗ trợ MF-05

### 6.1. Quy tắc nhóm đã thống nhất

| Thành phần | Quy tắc |
| --- | --- |
| Topic | Chủ đề phân cấp tối đa 3 cấp, gốc là cấp 1. Chủ đề cấp đầu đóng vai trò nhóm, MVP không tạo Category riêng. |
| Primary Topic | Mỗi bài có đúng một chủ đề chính. Nhiều bài được dùng chung một Topic. |
| Tag | Từ khóa phẳng, không có cha con. Mỗi bài có thể có từ 0 đến nhiều Tag và mỗi Tag có thể gắn với nhiều bài. |
| Vai trò | Knowledge Admin quản lý danh mục. Author chọn mục khi soạn bài. Reviewer kiểm tra phân loại khi duyệt. |
| Hiệu lực | Ưu tiên ngừng sử dụng mục đã được tham chiếu và giữ lịch sử. Trạng thái của bài độc lập với trạng thái danh mục. |

### 6.2. Mô hình dữ liệu đề xuất

| Đối tượng | Trường dự kiến | Kiểu Odoo | Ý nghĩa |
| --- | --- | --- | --- |
| Topic | `name` | Char | Tên chủ đề bắt buộc |
| Topic | `parent_id` | Many2one đến Topic | Một cha trực tiếp hoặc để trống nếu ở gốc |
| Topic | `active` | Boolean | Còn cho phép chọn mới hay không |
| Tag | `name` | Char | Tên từ khóa bắt buộc |
| Tag | `active` | Boolean | Hiệu lực của từ khóa |
| Article | `topic_id` | Many2one đến Topic | Một chủ đề chính |
| Article | `tag_ids` | Many2many đến Tag | Tập từ khóa của bài |

Tên model dự kiến theo README là `erp.knowledge.article` và `erp.knowledge.topic`. Nhóm ưu tiên kiểm tra khả năng dùng lại Tag có sẵn trên Odoo. Nếu không phù hợp, phương án dự phòng là `erp.knowledge.tag`. Bảng trên mô tả các trường logic của bản thiết kế.

**Ví dụ quan hệ.** Bài KB-01 về Wi-Fi và KB-02 về máy in cùng dùng Tag `windows`. KB-01 còn dùng Tag `wifi`. Gỡ liên kết `windows` khỏi KB-01 vẫn giữ từ khóa đó trên KB-02.


### 6.3. Kiểm thử phân loại

| Mã | Thao tác kiểm tra | Kết quả đạt |
| --- | --- | --- |
| TAX-01 | Tạo cây 3 cấp rồi thêm cấp thứ 4 | Ba cấp đầu được lưu, cấp 4 bị chặn |
| TAX-02 | Đưa CNTT xuống dưới Wi-Fi trong cùng cây | Không phát sinh vòng lặp |
| TAX-03 | Chuyển nhánh có con xuống vị trí làm con thành cấp 4 | Toàn bộ thao tác bị từ chối |
| TAX-04 | Lần lượt lưu bài với 0, 1 và 2 Topic chính | Chỉ trường hợp 1 Topic hợp lệ được lưu |
| TAX-05 | Lưu bài không có Tag, sau đó thêm hai Tag và gỡ một Tag dùng chung | Các thao tác thành công, bài khác giữ nguyên Tag |
| TAX-06 | Author thử tạo chủ đề rồi chọn chủ đề đã có | Chặn tạo, cho phép chọn nếu có quyền sửa bài |
| TAX-07 | Ngừng dùng Tag đang gắn với một bài đã công bố | Giữ liên kết cũ, không cho chọn mới, bài giữ nguyên trạng thái |
| TAX-08 | Tìm qua Tag bằng tài khoản không được đọc bài | Không lộ tiêu đề hoặc nội dung bài |
| TAX-09 | Lưu trữ bài KB-01 rồi tìm hướng dẫn hiện hành | AI không trích KB-01 làm hướng dẫn hiện hành |

**Tài liệu đối chiếu** — Knowledge/REQUIREMENTS.md mục 5, 6 và 12 của giảng viên · [README nhóm](https://github.com/tramnhb401-gif/CNPM/blob/main/README.md) mục 8, 9, 11 và 19 · [MF-07 tạo đề xuất](draft-generation-specification.md).
