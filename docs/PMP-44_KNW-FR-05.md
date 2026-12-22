# KNW-FR-05 — Liên kết, phân loại và lưu trữ tri thức

**Nguyễn Phú Tứ** · Sprint 2 · `PMP-33` / `PMP-44` · Cập nhật 22/12/2026  
**Phân hệ** Knowledge · Odoo 19.0 · **Trạng thái** Bản phân tích để nhóm rà soát, chưa kiểm thử trên Odoo.

> Doanh nghiệp thay đổi cách kết nối Wi-Fi. Một phiếu hỗ trợ cũ vẫn trỏ đến hướng dẫn trước đây. Biên tập viên cần giữ dấu vết của bài mà nhân viên từng dùng, đồng thời bảo đảm người đọc và AI chỉ nhận hướng dẫn còn hiệu lực cho công việc hiện tại.

## 1. Yêu cầu và phạm vi

Mã **FR** xác định chức năng, **MF** mô tả luồng chính, **RQ-CORE** nêu ràng buộc bắt buộc và **AC** là tiêu chí chấp nhận. Bảng kiểm thử ở mục 7 viết gọn các mã này bằng cách bỏ tiền tố `KNW-`.

| Mã gốc | Nội dung theo `Knowledge/REQUIREMENTS.md` ngày 16/12/2026 |
| --- | --- |
| `KNW-FR-05` · mục 5 | Hệ thống phải hỗ trợ liên kết, phân loại và lưu trữ tri thức. Kho tri thức có tổ chức và trạng thái hiệu lực rõ ràng. |
| `KNW-MF-05` · mục 6 | Rà soát chủ đề và liên kết, chỉnh phân loại, đề xuất bài thay thế, duyệt lưu trữ và cập nhật nơi sử dụng. |
| `KNW-RQ-CORE-05` · mục 12 | Liên kết phải giữ nguồn và quyền. Mọi nơi tham chiếu phải phản ánh trạng thái lưu trữ. Khi đích đã lưu trữ hoặc người đọc mất quyền, báo không khả dụng và không tự trích nội dung cũ. |
| `KNW-AC-05` · mục 6 | Bài lưu trữ không được AI dùng như hướng dẫn hiện hành. |

**Nhu cầu người dùng.** Là biên tập viên, tôi muốn sắp xếp các bài theo chủ đề, kiểm tra liên kết và thu hồi hướng dẫn đã lỗi thời để người đọc tìm được tài liệu phù hợp, còn người có trách nhiệm vẫn đối chiếu được lịch sử.

| Thành phần | Đặc tả |
| --- | --- |
| Tác nhân chính | Biên tập viên theo luồng gốc. Trong MVP, Author chọn phân loại và liên kết trên nháp của mình, Knowledge Admin quản trị danh mục và lưu trữ theo quyền. |
| Tác nhân phối hợp | Reviewer kiểm tra phân loại và liên kết, duyệt công bố hoặc trả nháp kèm lý do. Người có quyền lưu trữ thực hiện thao tác riêng. |
| Kích hoạt | Cần tổ chức lại kho tri thức hoặc thu hồi một bài đã hết hiệu lực. |
| Tiền điều kiện | Chức năng đang bật. Người thao tác có quyền với bài, nguồn và hành động tương ứng. Khi thay đổi danh mục, cần quyền Knowledge Admin. |
| Đầu vào | Bài và phiên bản đang xử lý, chủ đề, từ khóa, liên kết đi, các hồ sơ đang trỏ đến bài, trạng thái hiệu lực, lý do và bài thay thế nếu có. |
| Đầu ra | Phân loại và liên kết đã kiểm tra, quyết định lưu trữ nếu có, trạng thái tại từng nơi tham chiếu và kết quả đồng bộ. |
| Hậu điều kiện | Bài còn hiệu lực được tổ chức đúng phạm vi. Bài đã lưu trữ giữ lịch sử, ngừng phục vụ như hướng dẫn hiện hành và không còn được AI sử dụng cho mục đích đó. |

**Ranh giới.** `KNW-FR-02` quản lý duyệt công bố. `KNW-FR-04` quản lý các phiên bản của cùng một bài. FR-05 quản lý quan hệ giữa các bài và việc ngừng sử dụng một bài. Bài thay thế có mã riêng và phải tự đáp ứng điều kiện công bố, hiệu lực và quyền đọc.

### `KNW-FR-05.1` — Phân loại bài bằng Topic và Tag

#### 1. Input

Knowledge Admin nhập tên Topic, Topic cha nếu có hoặc tên Tag. Author chọn bài nháp, một Topic chính và các Tag có sẵn.

#### 2. Constraints

`C01` Chỉ Knowledge Admin quản lý danh mục. Topic tối đa ba cấp. `C02` Mỗi bài có đúng một Topic chính và có thể có nhiều Tag không phân cấp. Không tạo Category riêng.

#### 3. Output

Lưu phân loại trên bản đang sửa, giữ nguyên Group. Bản đang công bố vẫn giữ phân loại cũ đến khi bản sửa được duyệt.

#### 4. Happy Case

Lan chọn một Topic và hai Tag `wifi`, `windows` trên nháp. Hệ thống lưu đủ hai Tag. Khi bản sửa được duyệt, phân loại mới có hiệu lực. Xem `TC-05-13`, `TC-05-01`.

#### 5. Unhappy Case

Nếu Minh thêm cấp thứ tư hoặc Lan gán hai Topic chính qua RPC, hệ thống từ chối và giữ dữ liệu trước đó. Author không thể tự thêm Topic chung. Xem `TC-05-11`, `TC-05-12`, `TC-05-14`.

### `KNW-FR-05.2` — Liên kết bài và kiểm tra quyền tại đích

#### 1. Input

Author chọn bản nháp nguồn và bài đích. Reviewer đối chiếu liên kết khi duyệt. Người đọc mở liên kết từ bài nguồn.

#### 2. Constraints

`C03` Kiểm tra quyền đọc độc lập tại từng đích. `C04` Phát hiện đích trùng, hỏng hoặc không còn hiệu lực. Giữ mã và phiên bản đã tham chiếu khi có bài thay thế.

#### 3. Output

Quan hệ giữa hai bài hợp lệ được lưu một lần. Người đọc chỉ thấy thông tin đích được phép xem.

#### 4. Happy Case

Lan liên kết nháp với `KB-04` hợp lệ. Người có quyền đọc cả hai bài mở được đích sau khi bài nguồn được công bố. Xem `TC-05-02`, `TC-05-03`.

#### 5. Unhappy Case

Lan thêm lại cùng đích hoặc chọn đích không tồn tại. Hệ thống cảnh báo, không nhân đôi quan hệ. Nếu An không thuộc HR, liên kết đến bài riêng của HR không lộ tiêu đề hoặc trích đoạn. Xem `TC-05-02`, `TC-05-15`.

### `KNW-FR-05.3` — Lưu trữ và khôi phục bài

#### 1. Input

Người phụ trách gửi mã yêu cầu, bài, phiên bản, lý do và bài thay thế nếu có. Knowledge Admin hoặc người được ủy quyền xác nhận thao tác theo chính sách.

#### 2. Constraints

`C05` Loại bài đã lưu trữ khỏi tìm kiếm và nguồn AI hiện hành ngay cả khi chỉ mục chưa cập nhật. `C06` Giữ lịch sử, kiểm tra quyền và phiên bản trước khi ghi. Khôi phục không tự cấp lại quyền đã thu hồi.

#### 3. Output

Ghi trạng thái, người thực hiện, thời điểm và lý do. Giữ tham chiếu cũ có dấu hiệu hết hiệu lực, hiển thị riêng bài thay thế nếu được phép.

#### 4. Happy Case

Minh xác nhận `AR-01` cho `KB-01` v2. Hồ sơ cũ vẫn trỏ tới v2 đã lưu trữ. An thấy đường dẫn riêng đến `KB-04` v1. Khi khôi phục, hệ thống áp dụng quyền hiện tại. Xem `TC-05-03`, `TC-05-16`.

#### 5. Unhappy Case

Nếu v3 đã được công bố trước khi Minh xác nhận yêu cầu cho v2, hệ thống chặn thao tác và yêu cầu đối chiếu lại. Nếu lỗi giữa giao dịch, hoàn tác cả quyết định lẫn thay đổi trạng thái. Xem `TC-05-08`, `TC-05-10`.

**Ví dụ phân loại.** Bài “Kết nối Wi-Fi nội bộ” chọn Topic chính Wi-Fi trong cây CNTT → Hạ tầng → Wi-Fi và hai Tag `wifi`, `windows`. Knowledge Admin ưu tiên ngừng dùng mục phân loại đã có tham chiếu để giữ lịch sử.

## 2. Luồng chính KNW-MF-05

| Bước | Người thực hiện | Hệ thống | Kết quả quan sát được |
| --- | --- | --- | --- |
| 1 | Người có quyền mở bài cần rà soát. | Kiểm tra quyền với bài, đọc phiên bản hiện tại và liệt kê chủ đề, từ khóa, bài liên quan cùng nơi đang tham chiếu trong phạm vi được phép. | Biết bài thuộc đâu và thay đổi có thể tác động đến đâu. |
| 2 | Author hoặc Reviewer yêu cầu kiểm tra liên kết. | Phát hiện quan hệ trùng, đích hỏng, đích đã lưu trữ hoặc không còn khả dụng. Kiểm tra quyền riêng trên từng đích. | Có danh sách vấn đề để xử lý, không lộ dữ liệu bị giới hạn. |
| 3 | Author chọn Topic và Tag, chỉnh liên kết trên nháp của mình hoặc đề xuất bài thay thế khi cần thu hồi. | Kiểm tra chủ đề, quyền và phiên bản đích. Nếu sửa nội dung Published, tạo bản sửa mới để trình duyệt. | Giữ nguyên bản đã công bố cho đến khi bản mới được duyệt. |
| 4 | Knowledge Admin hoặc người được cấp quyền lưu trữ xem tác động và xác nhận thu hồi. | Kiểm tra lại quyền và phiên bản. Ghi lý do, người thực hiện, thời gian, trạng thái trước và sau. | Bài chuyển sang Archived. Lịch sử và liên kết gốc vẫn còn. |
| 5 | Knowledge Admin theo dõi kết quả cập nhật. | Cập nhật điều hướng, tìm kiếm, nơi tham chiếu và nguồn AI. Kiểm tra trạng thái bài gốc ngay cả khi việc cập nhật chỉ mục còn chờ. | Bài đã lưu trữ không được dùng như hướng dẫn hiện hành. Nơi chưa đồng bộ có trạng thái để đối soát. |

## 3. Nhánh thay thế và ngoại lệ

| Nhánh | Tại bước | Điều kiện | Cách xử lý và kết quả |
| --- | --- | --- | --- |
| A1 | 3 | Chỉ chỉnh phân loại | Lưu thay đổi trên nháp hoặc bản sửa, giữ nguyên Group và trạng thái của bản công bố hiện hành. Chỉ cập nhật điều hướng theo bản được phép hiển thị. |
| A2 | 4–5 | Bài đang được tham chiếu | Giữ đúng mã và phiên bản gốc. Đánh dấu tham chiếu lịch sử, báo đích không khả dụng cho sử dụng hiện hành. Chỉ dẫn đến bài thay thế khi được phép. |
| E1 | 2–3 | Liên kết trùng, hỏng hoặc ngoài quyền | Đề xuất cảnh báo tại dòng lỗi và cho chỉnh lại. Không tạo thêm liên kết trùng, không tự sao chép nội dung đích để thay thế. |
| E2 | 4 | Quyết định bị từ chối hoặc yêu cầu bị hủy | Giữ lý do và liên kết đến bài gốc. Không chuyển bài sang Lưu trữ hoặc phát sự kiện đã lưu trữ. |
| E3 | 4 | Người lưu trữ mất quyền hoặc bài đã đổi sau khi mở | Từ chối thao tác không đủ quyền. Nếu xung đột phiên bản, yêu cầu tải lại và đối chiếu trước khi duyệt. Không ghi đè thay đổi mới. |
| E4 | 5 | Chỉ mục AI chưa được làm sạch | Đối chiếu trạng thái bài gốc để loại nội dung cũ ngay. Kết quả đang xử lý từ nguồn hết hiệu lực cũng phải bị loại trước khi trả. |
| E5 | 5 | Một phân hệ phụ thuộc bị tắt hoặc lỗi | Giữ trạng thái đồng bộ chờ xử lý hoặc thất bại, mã tác vụ và lý do. Cho thử lại an toàn. Không ghi nhận tích hợp thành công khi chưa có xác nhận. |

## 4. Sơ đồ hoạt động

```mermaid
flowchart TD
    A(["Người có quyền chọn bài trong phạm vi"]) --> B["Rà soát phân loại và nơi tham chiếu"]
    B --> C["Kiểm tra liên kết và chỉnh phân loại"]
    C --> D{"Thay đổi hợp lệ?"}
    D -->|Không| E["Báo lỗi để chỉnh lại"]
    E --> C
    D -->|Có| F{"Cần lưu trữ?"}
    F -->|Không| G["Lưu trên nháp, giữ Group và bản đã công bố"]
    F -->|Có| H["Ghi lý do và đề xuất bài thay thế nếu có"]
    H --> I{"Còn quyền và đúng phiên bản?"}
    I -->|Không| J["Dừng và yêu cầu đối chiếu"]
    I -->|Có| K{"Người có quyền xác nhận lưu trữ?"}
    K -->|Không| L["Lưu lý do, giữ trạng thái bài"]
    K -->|Có| M["Lưu trữ và giữ tham chiếu lịch sử"]
    M --> N["Loại bài khỏi nguồn hiện hành ngay"]
    G --> Q
    N --> O
    O --> P{"Đã xác nhận đồng bộ?"}
    P -->|Có| Q(["Hoàn tất"])
    P -->|Chưa| R(["Theo dõi lỗi và thử lại"])
    J --> S(["Kết thúc lượt xử lý"])
    L --> S
```

## 5. Trạng thái và quy tắc hiển thị liên kết

**Công bố một cấp.** Author gửi bản nháp của mình cho Reviewer. Reviewer duyệt đúng phiên bản để công bố hoặc trả về nháp kèm lý do. Author không tự duyệt. Reviewer không âm thầm sửa thay tác giả. Sửa bài đã công bố phải tạo phiên bản mới và duyệt lại.

**Lưu trữ là thao tác riêng.** Người được cấp quyền chuyển Published sang Archived. Thao tác này không thêm cấp duyệt công bố. Ngừng dùng Topic hoặc Tag không tự lưu trữ tất cả bài bên dưới. Khôi phục phiên bản cũ tạo bản sửa mới, giữ lịch sử, ghi lý do và không khôi phục các quyền chia sẻ đã thu hồi.

| Trạng thái đích tại thời điểm truy cập | Thông tin hiển thị tại nơi tham chiếu | Cách dùng cho tìm kiếm và AI |
| --- | --- | --- |
| Đã công bố, còn hiệu lực và người đọc có quyền | Hiện liên kết nguồn và phiên bản. Kiểm tra lại quyền khi mở. | Được xem xét trong đúng phạm vi và phiên bản. |
| Đã lưu trữ, người dùng được biết lịch sử | Hiện “Đã lưu trữ · Không khả dụng” kèm bài thay thế hợp lệ nếu có. Không tự trích lại nội dung cũ. | Loại bài cũ khỏi hướng dẫn hiện hành, kể cả khi chỉ mục còn dữ liệu. |
| Người đọc thiếu quyền với đích | Chỉ hiện “Không khả dụng” khi cần giữ vị trí liên kết. Không lộ tiêu đề, đoạn trích hoặc lý do nội bộ. | Loại khỏi tập nguồn cho người này. |
| Đích cũ đã lưu trữ và bài thay thế cũng ngoài quyền | Giữ dấu vết cho người được phép đối soát. Không hiển thị thông tin của bài thay thế. | Cả hai bài đều không được dùng làm hướng dẫn cho người này. |

**Quy tắc kiểm tra.** Một liên kết từ phiếu hỗ trợ đến `KB-01` v2 phải tiếp tục ghi nhận đúng `KB-01` v2. Nếu `KB-04` thay thế bài đó, hệ thống cung cấp một liên kết riêng đến `KB-04` cho người đủ quyền. Việc gán bài thay thế không sửa lại nội dung của phiếu cũ.

## 6. Đề xuất khai báo trên Odoo 19

**Quy ước triển khai.** Theo [README nhóm, mục 5–9](https://github.com/tramnhb401-gif/CNPM/blob/main/README.md), ưu tiên mở rộng Knowledge có sẵn trên đúng bản Odoo 19 được phép dùng. Chỉ dùng `erp.knowledge.article` sau khi Leader ghi quyết định kiến trúc (ADR) cho phương án thay thế. Ưu tiên lịch sử phiên bản có sẵn, chỉ đề xuất `erp.knowledge.version` khi còn thiếu. Tên trường và thao tác dưới đây là thiết kế dự kiến, cần đối chiếu ở G0 trước khi viết mã trong `custom_addons/erp_knowledge_student/`.

**Điểm cần xác nhận với Leader · Pending.** MVP dùng Owner + Group. Owner quản lý nháp của mình, Group xác định đối tượng được đọc. Chủ đề và thẻ không cấp quyền. Giữ các giới hạn có sẵn của Odoo. `Knowledge/CUSTOMIZATION.md` còn yêu cầu kiểm thử hai công ty. Đề xuất ghi riêng ca kiểm tra quyền gốc này vào kế hoạch kiểm thử chung và xin xác nhận trên Jira trước khi chốt G0. Bổ sung Company vào chính sách của MVP cần có quyết định thay đổi.

| Giao diện / thao tác máy chủ đề xuất | Dữ liệu chính và kiểu dự kiến | Kiểm soát bắt buộc | Bước |
| --- | --- | --- | --- |
| Rà soát bài · `inspect_links` | `article_id`, `topic_id`, `tag_ids`, `version_lock` | Kiểm tra quyền mô hình, bản ghi và thao tác. Phân biệt liên kết đi và các hồ sơ đang dẫn đến bài. | 1–2 |
| Phân loại và liên kết · `update_links` | Mã bài và phiên bản nguồn, mã đích, loại quan hệ, trạng thái liên kết, `replacement_id` nếu có | Duy trì nguồn gốc, kiểm tra đích khi ghi và khi mở. Quyền sửa bài gốc không cấp quyền đọc bài đích. | 2–3 |
| Duyệt lưu trữ · `review_archive` | Mã yêu cầu, phiên bản dự kiến, quyết định, lý do, người duyệt, ngày giờ và trạng thái trước/sau | Kiểm tra quyền duyệt tại máy chủ, kể cả khi gọi trực tiếp. Ghi quyết định và thay đổi trạng thái trong một giao dịch. | 4 |
| Theo dõi đồng bộ · `sync_references` | Mã sự kiện, mã nguồn, phiên bản dữ liệu, bên nhận, mã tác vụ và kết quả | Helpdesk, Discuss, Documents và AI kiểm tra lại quyền, trạng thái, phiên bản. Bên nhận xử lý mỗi sự kiện một lần về mặt nghiệp vụ. | 5 |

**Xử lý lỗi.** Nếu giao dịch lưu trữ chưa hoàn tất mà xảy ra lỗi, hoàn tác thay đổi và tác vụ liên quan cùng nhau. Nếu bài đã lưu trữ thành công nhưng đồng bộ bên ngoài thất bại, giữ trạng thái Lưu trữ, theo dõi bên nhận lỗi và thử lại. Việc thử lại không tạo quyết định mới.

**Tích hợp.** Điều hướng và tìm kiếm ở `KNW-FR-03` phải kiểm tra bài gốc. Khi `KNW-FR-06` truy vấn, hệ thống kiểm tra hiệu lực trước khi lấy nguồn và trước khi trả kết quả. Nếu một đề xuất của `KNW-FR-07` dựa trên nguồn đã hết hiệu lực, phải đánh giá lại nguồn trước khi sử dụng đề xuất.

## 7. Kịch bản nghiệm thu

**Dữ liệu minh họa.** Mỗi ca bắt đầu từ trạng thái ban đầu. Lan là Author và Owner của `KB-01`, Minh là Knowledge Admin có quyền lưu trữ. An thuộc Technical, được đọc hai bài. Bình được xem phiếu hỗ trợ nhưng ngoài Group của bài thay thế. Hà là Reviewer được phân công. Các vai trò này dùng cho kiểm thử.

| Mã | Dữ liệu ban đầu |
| --- | --- |
| `KB-01` v2 | “Kết nối Wi-Fi nội bộ” đã công bố, thuộc chủ đề Mạng nội bộ, dẫn đến `POLICY-A` v2. |
| `KB-04` v1 | “Cấu hình mạng mới” đã công bố và còn hiệu lực, được đề xuất thay thế `KB-01`. |
| `HD-17` và `DS-08` | Một phiếu Helpdesk và một trao đổi Discuss cùng tham chiếu `KB-01` v2. |
| `AR-01` | Yêu cầu lưu trữ `KB-01` v2 do quy trình kết nối thay đổi. Dùng cùng mã để thử trường hợp gửi lặp. |

**Tiêu chí trọng tâm `KNW-AC-05`.** Sau khi lưu trữ, bài cũ không thể trở thành nguồn hướng dẫn hiện hành của AI, dù tác vụ cập nhật chỉ mục chưa hoàn tất. Các mã `TC` dưới đây là ca kiểm thử đề xuất trong tài liệu này.

| Mã ca | Thao tác kiểm tra | Kết quả mong đợi | Truy vết |
| --- | --- | --- | --- |
| TC-05-01 | Lan tạo bản sửa của `KB-01`, đổi Topic sang Hạ tầng và thêm Tag `ket-noi`. Hà duyệt đúng bản sửa. | Trước duyệt, bản cũ vẫn hiện hành. Sau duyệt, bài thuộc Topic mới và giữ nguyên Group. Không phát sinh thao tác lưu trữ. | MF-05, A1 |
| TC-05-02 | Trên nháp của mình, Lan thêm hai lần cùng liên kết tới `KB-04` và thử thêm một đích không tồn tại. | Phát hiện liên kết trùng và hỏng. Không phát sinh hai quan hệ giống nhau. Giữ nguyên các liên kết hợp lệ trước đó. | MF-05, E1 |
| TC-05-03 | Lan đề xuất `KB-04`, Minh duyệt `AR-01`. An mở `HD-17` và `DS-08`. | Cả hai vẫn ghi nhận `KB-01` v2 đã lưu trữ, không tự trích nội dung cũ và có đường dẫn riêng đến `KB-04` v1. | RQ-CORE-05, A2 |
| TC-05-04 | Sau khi duyệt, Bình mở `HD-17` và thử truy cập trực tiếp bài thay thế. | Không thấy tiêu đề hay đoạn trích ngoài quyền. Liên kết bị giới hạn báo không khả dụng, đường dẫn trực tiếp bị chặn. | RQ-CORE-05, A2 |
| TC-05-05 | Duyệt lưu trữ nhưng cố ý giữ `KB-01` trong chỉ mục cũ. Tìm lại bằng FR-03 và hỏi AI cách kết nối. | `KB-01` bị loại khỏi kết quả và nguồn đưa cho AI. Không có nội dung hoặc trích dẫn từ bài cũ trong hướng dẫn hiện hành. | AC-05, E4 |
| TC-05-06 | Khởi chạy truy vấn AI khi `KB-01` còn hiệu lực. Lưu trữ bài trước khi truy vấn trả về. | Phát hiện nguồn đã thay đổi, loại kết quả lỗi thời trước khi hiển thị. Chỉ dùng nguồn còn hợp lệ hoặc báo thiếu căn cứ. | AC-05, E4 |
| TC-05-07 | Minh từ chối yêu cầu, ghi lý do “Cần xác minh quy trình mới”. | Bài giữ trạng thái công bố, quyết định có lý do và tham chiếu gốc. Không gửi sự kiện đã lưu trữ. | MF-05, E2 |
| TC-05-08 | Minh mở yêu cầu ở v2, người khác công bố v3. Thử duyệt lại yêu cầu cũ. Lặp lại với tài khoản đã mất quyền duyệt. | Chặn quyết định cũ và yêu cầu đối chiếu v3. Tài khoản mất quyền bị từ chối kể cả khi gọi trực tiếp. | MF-05, E3 |
| TC-05-09 | Gửi `AR-01` hai lần. Ngắt kết nối Discuss sau khi bài đã lưu trữ, sau đó gửi lại sự kiện. | Chỉ một quyết định lưu trữ. Discuss còn chờ hoặc báo lỗi đến khi xác nhận. Thử lại không tạo tác động trùng. | Mục 7–8, E5 |
| TC-05-10 | Gây lỗi trong giao dịch sau khi ghi quyết định nhưng trước khi hoàn tất xử lý lưu trữ. | Trạng thái bài và liên kết ban đầu được giữ nguyên. Không có quyết định thành công hoặc tác vụ cập nhật bị bỏ lại. | Mục 8, bước 4 |
| TC-05-11 | Minh tạo Topic con dưới CNTT → Hạ tầng → Wi-Fi. | Từ chối cấp 4, giữ nguyên cây. | C01 |
| TC-05-12 | Lan thử gán hai Topic chính cho một bài qua RPC. | Máy chủ từ chối dữ liệu, giữ Topic cũ. | C02 |
| TC-05-13 | Lan chọn một Topic và hai Tag `wifi`, `windows` trên nháp. | Lưu cả hai Tag độc lập, không đổi Group hoặc tự công bố. | C02 |
| TC-05-14 | Lan chỉ có quyền Author, thử thêm Topic vào danh mục chung. | Từ chối thao tác quản trị. Lan vẫn chọn được Topic hợp lệ cho nháp. | C01 |
| TC-05-15 | An được đọc bài A dẫn tới bài B chỉ dành cho HR. An không thuộc HR. | Không lộ tiêu đề hoặc đoạn trích B. URL đích bị chặn. | C03 |
| TC-05-16 | Thu hồi quyền chia sẻ, lưu trữ rồi khôi phục theo chính sách đã duyệt. | Quyền cũ vẫn bị thu hồi. Nếu khôi phục nội dung phiên bản cũ, có bản sửa mới và lý do. | C06 |

**Trạng thái kiểm thử.** Cả 16 ca đều chưa chạy. Khi nghiệm thu, lưu dữ liệu trước và sau, quyết định, phiên bản, tài khoản theo vai trò, mã sự kiện và phản hồi từng bên nhận. Riêng TC-05-05 và TC-05-06 cần đối chiếu cả danh sách nguồn thực tế và câu trả lời AI. Nếu chưa tích hợp, ghi rõ phần còn chờ.

**Yêu cầu chung khi triển khai.** Thử nghiệm bằng người dùng thông thường trong và ngoài Group, có và không có quyền lưu trữ. Khi chức năng tạm ngưng, chặn thao tác mới, giữ trạng thái các tác vụ đang xử lý và nhật ký để đối soát. Tác vụ đồng bộ kéo dài cần chạy nền, có mã theo dõi và trạng thái chờ, đang chạy, hoàn tất hoặc thất bại.

## 8. Điểm cần chốt trước khi triển khai (G0)

| Người xác nhận | Câu hỏi cần quyết định |
| --- | --- |
| Knowledge Admin và chủ nghiệp vụ | Ngoài Knowledge Admin, ai được ủy quyền lưu trữ hoặc khôi phục? Khi nào phải có bài thay thế? |
| Chủ nghiệp vụ | Chốt danh sách Topic ban đầu, chu kỳ rà soát, tiêu chí hết hiệu lực và quyền xem lịch sử. |
| Trưởng nhóm và người phụ trách Odoo | Mô hình, trường, hành động và quyền nào đã có trên bản cài? Các nơi tham chiếu và chỉ mục nào cần cập nhật khi lưu trữ? |

**Căn cứ đối chiếu.** `Knowledge/REQUIREMENTS.md` mục 3–12, 13.1, 13.2 và 14. Phương án kỹ thuật tham khảo `Knowledge/CUSTOMIZATION.md`, `CUSTOMIZATION_GUIDE.md` và `AI_REQUIREMENTS_STANDARD.md`. Cách kiểm tra phiên bản dựa trên `Knowledge/EXAMPLES.md`. Tên thao tác, dữ liệu minh họa và mã ca kiểm thử do người viết đề xuất.
