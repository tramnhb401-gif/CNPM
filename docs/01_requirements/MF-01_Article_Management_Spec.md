# ĐẶC TẢ PHÂN HỆ — `MF-01`: QUẢN LÝ VÀ SOẠN BÀI TRI THỨC (`PMP-80`)

* **Mã Jira:** `PMP-80` (gồm 7 subtask: `PMP-81`, `PMP-82`, `PMP-83`, `PMP-84`, `PMP-85`, `PMP-86`, `PMP-87`)
* **Đường dẫn nộp trên GitHub (`CNPM`):** `docs/01_requirements/MF-01_Article_Management_Spec.md`
* **Mã truy vết:** `KNW-FR-01` → `KNW-MF-01` → `KNW-RQ-CORE-01` → `KNW-AC-01`
* **Căn cứ:** `ADR-001` (Custom Knowledge `erp_knowledge_student`, `depends: ['base', 'mail']`), `G0_odoo19.md` (`G0-01`..`G0-05`, `G0-10`), `README.md`, `Knowledge/REQUIREMENTS.md`.

---

## 1. Xác định Actor và quyền của Actor (`PMP-81`)

*(Chi tiết ma trận đầy đủ xem tại `docs/02_design/role-permission-matrix.md` — `PMP-130`.)*

Trong Odoo, quan hệ giữa `User` và `Role` là **nhiều–nhiều (`n–n`)**. Với luồng `MF-01` (soạn và quản lý bài tri thức), hệ thống có 4 Actor:

| Actor | Vai trò trong `MF-01` | Quyền được phép | Giới hạn bị chặn ở máy chủ |
| :--- | :--- | :--- | :--- |
| **Tác giả (`Author`)** | Actor chính | Tạo bài nháp, gán `Primary Topic`, `Tag`, `Audience Group`, soạn nội dung `body`, gắn nguồn và tệp đính kèm, xem trước (Preview), lưu nháp của mình. | Không tự chuyển sang `Published`; không sửa nháp của tác giả khác; không sửa trực tiếp bài `Published`/`Archived`. |
| **Quản trị tri thức (`Knowledge Admin`)** | Quản trị danh mục | Tạo, sửa và ẩn (Archive) cây `Topic` (tối đa 3 cấp) và `Tag` phẳng; có thể soạn bài nháp của chính mình. | Không xóa cứng `Topic` đang có bài sử dụng. |
| **Người duyệt (`Reviewer`)** | Rà soát (ở MF-02) | Không can thiệp vào quá trình soạn nháp. | Không được sửa ngầm nội dung `Draft` thay tác giả. |
| **Người đọc (`Reader`)** | Tác nhân bị cách ly | Chỉ đọc bài đã `Published` thuộc `Group` và `Company` của mình. | Bị chặn hoàn toàn với bài `Draft` trên mọi kênh (menu, tìm kiếm, URL, RPC, Export, tải file). |

---

## 2. Yêu cầu chức năng chi tiết — Functional Requirements (`PMP-82`)

### 2.1. `KNW-FR-01.1` — Khởi tạo bài tri thức nháp, gán `Topic + Tag` và cấu trúc cây
* **Actor:** `Author`, `Knowledge Admin`.
* **Tiền điều kiện:** Đã đăng nhập với quyền `Author` trở lên; đã có ít nhất 1 `Topic` đang hoạt động (`active = True`).

#### Đầu vào (Input)
| Tên trường (`field`) | Kiểu Odoo 19 | Bắt buộc | Mô tả |
| :--- | :--- | :---: | :--- |
| `name` | `fields.Char` | Có | Tiêu đề bài tri thức (từ 5 đến 255 ký tự; khớp `ADR-001`) |
| `code` | `fields.Char` | Có | Mã bài viết duy nhất toàn hệ thống (ví dụ `KNW-0001`) |
| `primary_topic_id` | `fields.Many2one('erp.knowledge.topic')` | Có | Chủ đề chính (cây phân cấp tối đa 3 cấp) |
| `tag_ids` | `fields.Many2many('erp.knowledge.tag')` | Không | Danh sách từ khóa phẳng bổ sung |
| `parent_id` | `fields.Many2one('erp.knowledge.article')` | Không | Bài cha (tổ chức cây bài viết, cấm vòng lặp) |
| `audience_group_ids` | `fields.Many2many('res.groups')` | Có | Nhóm đối tượng được phép đọc khi công bố |
| `owner_id` | `fields.Many2one('res.users')` | Tự gán | Người sở hữu bản nháp (`env.user`) |
| `company_id` | `fields.Many2one('res.company')` | Tự gán | Công ty quản lý dữ liệu (`env.company`; khớp `ADR-001`) |

#### Ràng buộc (Constraints)
* **`C01` (Quyền tạo):** Chỉ `Author` hoặc `Knowledge Admin` được tạo; `Reader` và `portal` bị chặn (`AccessError`).
* **`C02` (Tiêu đề hợp lệ):** `name` không rỗng hoặc toàn khoảng trắng; độ dài `5 <= len(name.strip()) <= 255`.
* **`C03` (Mã duy nhất):** `UNIQUE(code)` bằng `models.Constraint` trong PostgreSQL.
* **`C04` (Taxonomy `Topic + Tag` — `G0-04`):** `primary_topic_id` đang `active = True`, độ sâu tối đa 3 cấp; không dùng `Category` riêng.
* **`C05` (Cấm vòng lặp cây):** `parent_id` không trỏ về chính nó hoặc bài con/cháu (kiểm tra bằng `_check_recursion()`).
* **`C06` (Trạng thái khởi tạo):** Mọi bài mới (kể cả từ `KNW-AI-02`) bắt buộc có `state = 'draft'`; chặn hành vi truyền `state = 'published'` qua RPC `create()`.

#### Đầu ra (Output)
* **Trường hợp thành công:** Tạo bản ghi `erp.knowledge.article` ở `draft`, gán `owner_id`, `company_id`, `version_lock = 1`, ghi Audit log và mở giao diện soạn thảo.
* **Trường hợp lỗi:** Vi phạm `C01` trả `AccessError`; vi phạm `C02`/`C04`/`C05` trả `ValidationError` và rollback; vi phạm `C03` báo trùng mã; vi phạm `C06` chặn hoặc ép về `draft`.

### 2.2. `KNW-FR-01.2` — Soạn nội dung có cấu trúc và làm sạch HTML (Sanitize Rich Text)
* **Actor:** `Author` (`owner_id`).
* **Tiền điều kiện:** Bài viết đang ở trạng thái `draft`.
* **Đầu vào:** `body` (`fields.Html`, khớp `ADR-001`), `summary` (`fields.Text`), `ai_source_spans` (`fields.Json`/`Text` nếu tạo từ AI).
* **Ràng buộc:**
  * **`C07` (Chống XSS):** Bật `sanitize=True, sanitize_tags=True, sanitize_attributes=True, sanitize_style=True` tại máy chủ; loại sạch thẻ `<script>`, `<iframe>`, thuộc tính `onerror`/`onclick` trước khi lưu.
  * **`C08` (Quyền sửa bản nháp):** Chỉ `owner_id` được sửa bài `draft` của mình; cấm `Reviewer` hoặc `Author` khác sửa ngầm.
  * **`C09` (Khóa sửa trực tiếp bài đã công bố/lưu trữ):** Bài `published`/`archived` bị chặn sửa trực tiếp `body`; muốn sửa phải tạo bản cập nhật theo `MF-04`.
* **Đầu ra:** Lưu nội dung HTML sạch, tăng `version_lock`, hiển thị Preview đúng cấu trúc; nếu vi phạm `C08` trả `AccessError`, vi phạm `C09` trả `UserError`.

### 2.3. `KNW-FR-01.3` — Gắn nguồn tham khảo, tệp đính kèm và cách ly quyền `Owner + Group + Company`
* **Actor:** `Author` (`owner_id`), Hệ thống (kiểm tra quyền máy chủ).
* **Đầu vào:** `source_ref_ids` (nguồn tham khảo kèm phiên bản), `attachment_ids` (`ir.attachment`), `related_article_ids` (bài liên quan).
* **Ràng buộc:**
  * **`C10` (Cảnh báo thiếu nguồn):** Cho lưu nháp khi chưa có nguồn nhưng bật cờ `missing_source = True` để nhắc bổ sung trước khi gửi duyệt.
  * **`C11` (Link và tệp đính kèm không tự cấp quyền):** Đọc bài A không mặc nhiên đọc được file riêng tư hay bài B; nếu bài B bị `archived` hoặc ngoài quyền thì hiển thị `unavailable`, không lộ tiêu đề/đoạn trích.
  * **`C12` (Cách ly bản nháp và Multi-company):** `Reader` chỉ thấy bài `published` thuộc `audience_group_ids` và `company_id` của mình; chặn `draft` trên mọi kênh (menu, tìm kiếm, URL, RPC, Export, tải file).
* **Đầu ra:** Lưu nguồn và đính kèm hợp lệ, ghi Audit; nếu gắn link/file trái quyền hoặc `Reader` truy cập trái phép thì trả `AccessError`.

---

## 3. Sơ đồ thiết kế — Use Case, Screen Flow & Activity (`PMP-83`)

### 3.1. Use Case Diagram — `MF-01`
* **Mục đích:** Mô tả các chức năng chính của phân hệ quản lý bài viết ở mức tổng quan (cấp 2), để người đọc và Leader dễ ghép vào sơ đồ Use Case tổng của cả nhóm.

```mermaid
flowchart LR
    Author(["Tác giả (Author)"])
    Admin(["Quản trị tri thức (Knowledge Admin)"])

    subgraph Sys["Hệ thống Knowledge — MF-01: Quản lý bài tri thức"]
        UC1(("UC-01: Tạo bài nháp"))
        UC2(("UC-02: Gán Chủ đề, Thẻ và Nhóm đọc"))
        UC3(("UC-03: Soạn nội dung có cấu trúc"))
        UC4(("UC-04: Gắn nguồn và Tệp đính kèm"))
        UC5(("UC-05: Xem trước bài viết"))
        UC6(("UC-06: Quản lý cây Chủ đề và Thẻ"))
    end

    Author --- UC1
    Author --- UC2
    Author --- UC3
    Author --- UC4
    Author --- UC5
    Admin --- UC6
    Admin --- UC1
```

#### Bảng mô tả Use Case (`MF-01`)
| Mã UC | Tên Use Case | Actor | Tiền điều kiện | Mô tả ngắn | Hậu điều kiện |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `UC-01` | Tạo bài nháp | Tác giả, Quản trị | Đã đăng nhập, có ít nhất 1 Chủ đề hoạt động | Nhập tiêu đề, mã bài, chọn bài cha (nếu có) để tạo bản nháp. | Lưu bài ở `Draft`, tự gán `owner_id` và `company_id`. |
| `UC-02` | Gán Chủ đề, Thẻ và Nhóm đọc | Tác giả | Bài đang ở `Draft` | Chọn 1 Chủ đề chính (tối đa 3 cấp), nhiều Thẻ và Nhóm được đọc. | Bài có phân loại rõ ràng theo `Topic + Tag`. |
| `UC-03` | Soạn nội dung có cấu trúc | Tác giả | Bài ở `Draft`, user là `owner_id` | Soạn tiêu đề mục, bảng, danh sách, ví dụ; máy chủ tự lọc mã độc XSS. | Lưu nội dung HTML sạch, tăng `version_lock`. |
| `UC-04` | Gắn nguồn và Tệp đính kèm | Tác giả | Bài ở `Draft`, user có quyền với nguồn/file | Gắn danh sách nguồn tham khảo kèm phiên bản, tệp đính kèm, bài liên quan. | Lưu nguồn hợp lệ; gắn cờ cảnh báo nếu chưa có nguồn. |
| `UC-05` | Xem trước bài viết | Tác giả | Bài đã có nội dung nháp | Kiểm tra bố cục hiển thị và trạng thái các liên kết trước khi gửi duyệt. | Xác nhận bài sẵn sàng gửi duyệt ở `MF-02`. |
| `UC-06` | Quản lý cây Chủ đề và Thẻ | Quản trị tri thức | Có quyền Knowledge Admin | Thêm, sửa, ẩn cây `Topic` (tối đa 3 cấp, không vòng lặp) và `Tag` phẳng. | Danh mục phân loại sẵn sàng cho tác giả chọn. |

### 3.2. Sơ đồ luồng màn hình Web (Web Application Screen Flow — `MF-01`)
* **Mục đích:** Mô tả cấu trúc điều hướng từ màn hình chính Odoo vào các màn hình con của `MF-01` (dùng để Leader tổng hợp vào sơ đồ Screen Flow toàn hệ thống và theo dõi tiến độ từng màn hình).

```mermaid
flowchart LR
    Home["Trang chủ Odoo"] --> Login["Đăng nhập"]
    Login --> Menu["Phân hệ Knowledge"]
    Menu --> List["Danh sách bài viết (List View)"]
    Menu --> TaxMenu["Cấu hình Danh mục (Admin)"]

    List --> Create["Tạo bài nháp mới (Form View)"]
    List --> Detail["Chi tiết bài nháp (Form View)"]

    Detail --> EditBody["Soạn nội dung và Xem trước"]
    Detail --> Attach["Quản lý Nguồn và Tệp đính kèm"]
    Detail --> SubmitBtn["Nút Gửi duyệt (chuyển sang MF-02)"]

    TaxMenu --> TopicList["Danh sách Chủ đề (Topic)"]
    TaxMenu --> TagList["Danh sách Thẻ (Tag)"]
    TopicList --> TopicForm["Tạo hoặc Sửa hoặc Ẩn Chủ đề"]
    TagList --> TagForm["Tạo hoặc Sửa hoặc Ẩn Thẻ"]
```

### 3.3. Sơ đồ hoạt động có phân làn (Activity Diagram with Swimlane — `MF-01`)

```mermaid
flowchart TD
    subgraph L_Author["Làn: Tác giả (Author)"]
        A1(["Bắt đầu"]) --> A2["Bấm Tạo mới, nhập tiêu đề, chọn Chủ đề, Thẻ và Nhóm đọc"]
        A2 --> A3["Soạn nội dung có cấu trúc và gắn nguồn, tệp đính kèm"]
        A3 --> A4["Bấm Xem trước và bấm Lưu"]
        A5["Sửa lại thông tin theo thông báo lỗi"] --> A2
        A6["Nhận cảnh báo thiếu nguồn bắt buộc"]
    end

    subgraph L_Server["Làn: Máy chủ Odoo 19 (Server)"]
        S1{"Kiểm tra quyền, tiêu đề, Chủ đề tối đa 3 cấp, mã duy nhất, không vòng lặp?"}
        S2["Trả lỗi AccessError hoặc ValidationError và Rollback"]
        S3["Lọc mã độc XSS và kiểm tra quyền tệp đính kèm, bài liên kết"]
        S4{"Đã có nguồn tham khảo hợp lệ chưa?"}
        S5["Bật cờ thiếu nguồn (missing_source = True)"]
        S6["Tắt cờ thiếu nguồn (missing_source = False)"]
        S7["Lưu bài ở trạng thái Nháp, tăng version_lock và ghi Audit"]
        S8(["Kết thúc"])
    end

    A4 --> S1
    S1 -- "Không hợp lệ" --> S2
    S2 --> A5
    S1 -- "Hợp lệ" --> S3
    S3 --> S4
    S4 -- "Chưa có" --> S5
    S5 --> S7
    S5 -.-> A6
    S4 -- "Đã có" --> S6
    S6 --> S7
    S7 --> S8
```

---

## 4. Luồng chính — Main Flow (`PMP-84`)

* **Kích hoạt:** Tác giả cần ghi nhận quy trình hoặc kiến thức nội bộ mới.
* **Tiền điều kiện:** Đã đăng nhập bằng tài khoản có quyền `Author`; hệ thống có sẵn ít nhất 1 `Topic` đang hoạt động.
* **Các bước thực hiện:**
  1. Tác giả mở phân hệ Knowledge, bấm **Tạo mới**, nhập tiêu đề (`name`), chọn Chủ đề chính (`primary_topic_id`), Thẻ (`tag_ids`), Bài cha (`parent_id`, nếu có) và Nhóm được đọc (`audience_group_ids`).
  2. Máy chủ kiểm tra quyền `Author`, độ dài tiêu đề, mã bài duy nhất (`code`), độ sâu Chủ đề không quá 3 cấp, không tạo vòng lặp `parent_id`; tự gán `owner_id = env.user`, `company_id = env.company`, `state = 'draft'`.
  3. Tác giả soạn nội dung có cấu trúc (heading, danh sách, bảng, đoạn mã, ví dụ) vào trường `body`.
  4. Tác giả gắn nguồn tham khảo kèm phiên bản (`source_ref_ids`), tệp đính kèm (`attachment_ids`) và bài viết liên quan (`related_article_ids`).
  5. Tác giả bấm **Xem trước (Preview)** để kiểm tra bố cục và liên kết.
  6. Tác giả bấm **Lưu (Save)**; máy chủ lọc mã độc XSS, kiểm tra quyền trên tệp/bài liên kết, lưu bản ghi ở trạng thái `draft`, tăng `version_lock` và ghi nhật ký Audit.
* **Hậu điều kiện:** Bài nháp có cấu trúc, phân loại và nguồn được lưu an toàn; `Reader` không nhìn thấy.

---

## 5. Luồng ngoại lệ — Exception Flow (`PMP-85`)

| Mã | Tình huống ngoại lệ | Phát hiện tại máy chủ | Phản hồi hệ thống và trạng thái dữ liệu |
| :--- | :--- | :--- | :--- |
| `EX-01` | Người dùng không có quyền tạo/sửa (`Reader`, khác `Company`, hoặc `Reviewer`/`Author` khác sửa Draft) | Vi phạm ACL / Record Rule (`C01`, `C08`, `C12`) | Trả `AccessError`; giữ nguyên dữ liệu DB. |
| `EX-02` | Tiêu đề rỗng/`< 5` ký tự, trùng mã `code`, chọn `Topic` đã ẩn hoặc vượt quá 3 cấp | Vi phạm `C02`, `C03`, `C04` | Trả `ValidationError` nêu rõ trường sai; rollback. |
| `EX-03` | Chọn bài cha tạo vòng lặp (`A → B → A` hoặc `A → A`) | `_check_recursion()` phát hiện vòng lặp (`C05`) | Trả `ValidationError`; rollback giao dịch. |
| `EX-04` | Cố truyền `state = 'published'` qua RPC `create()` để bỏ qua duyệt | Vi phạm `C06` | Máy chủ chặn hoặc ép về `draft`. |
| `EX-05` | Nội dung dán vào chứa mã độc XSS (`<script>`, `<iframe>`, `onerror`) | Bộ lọc HTML của máy chủ (`C07`) | Tự loại bỏ mã độc trước khi lưu; không thực thi khi hiển thị. |
| `EX-06` | Lưu nháp khi chưa nhập nguồn tham khảo | `source_ref_ids` rỗng (`C10`) | Cho lưu nháp nhưng bật `missing_source = True` và hiện cảnh báo bổ sung trước khi gửi duyệt. |
| `EX-07` | Gắn link tới bài/file riêng tư không có quyền, hoặc bài đích đã `Archived` | Kiểm tra quyền đối tượng đích (`C11`) | Chặn lưu nếu không có quyền (`AccessError`); khi hiển thị báo `unavailable`, không lộ nội dung. |
| `EX-08` | Cố sửa trực tiếp `body` của bài đang `Published` hoặc `Archived` | `state in ('published', 'archived')` (`C09`) | Trả `UserError`, hướng dẫn tạo bản cập nhật mới theo `MF-04`. |

---

## 6. Thiết kế dữ liệu Article và quan hệ — 3 mức (`PMP-86`)

### 6.1. Mức Concept (Danh từ tiếng Anh số ít)
`Article`, `Topic`, `Tag`, `Version`, `Attachment`, `User`, `Group`, `Company`.

### 6.2. Mức Logic — Sơ đồ thực thể liên kết (ERD)

```mermaid
erDiagram
    COMPANY ||--o{ ARTICLE : "sở hữu (company_id)"
    USER ||--o{ ARTICLE : "tạo bài (owner_id)"
    TOPIC ||--o{ ARTICLE : "phân loại chính (primary_topic_id)"
    TOPIC ||--o{ TOPIC : "chủ đề cha (tối đa 3 cấp)"
    ARTICLE ||--o{ ARTICLE : "bài cha (cấm vòng lặp)"
    ARTICLE ||--o{ VERSION : "có lịch sử (version_ids)"
    ARTICLE }o--o{ TAG : "gắn thẻ (tag_ids)"
    ARTICLE }o--o{ GROUP : "nhóm được đọc (audience_group_ids)"
    USER }o--o{ GROUP : "thuộc nhóm quyền (n-n)"
    ARTICLE }o--o{ ATTACHMENT : "đính kèm (attachment_ids)"
```

### 6.3. Mức Physical — Từ điển dữ liệu bảng `erp.knowledge.article`

| Tên trường | Kiểu Odoo 19 | Bắt buộc | Ràng buộc / Mặc định | Mô tả |
| :--- | :--- | :---: | :--- | :--- |
| `name` | `fields.Char` | Có | Độ dài 5–255 ký tự | Tiêu đề bài tri thức (khớp `ADR-001`) |
| `code` | `fields.Char` | Có | `UNIQUE(code)` (`models.Constraint`) | Mã bài viết duy nhất |
| `body` | `fields.Html` | Không *(bắt buộc khi gửi duyệt)* | Bật đầy đủ các cờ `sanitize` | Nội dung bài viết (khớp `ADR-001`) |
| `summary` | `fields.Text` | Không | — | Tóm tắt ngắn |
| `state` | `fields.Selection` | Có | Mặc định `'draft'` (`draft`, `pending_review`, `published`, `archived`) | Trạng thái quy trình |
| `owner_id` | `fields.Many2one('res.users')` | Có | Mặc định `env.user` | Chủ sở hữu bản nháp |
| `company_id` | `fields.Many2one('res.company')` | Có | Mặc định `env.company` | Công ty quản lý |
| `primary_topic_id` | `fields.Many2one('erp.knowledge.topic')` | Có | `active = True`, tối đa 3 cấp | Chủ đề chính |
| `tag_ids` | `fields.Many2many('erp.knowledge.tag')` | Không | — | Từ khóa phẳng |
| `parent_id` | `fields.Many2one('erp.knowledge.article')` | Không | `_check_recursion()` | Bài cha |
| `audience_group_ids` | `fields.Many2many('res.groups')` | Có | — | Nhóm được phép đọc |
| `source_ref_ids` | `fields.Text` / `One2many` | Không *(bắt buộc khi gửi duyệt)* | — | Nguồn tham khảo kèm phiên bản |
| `missing_source` | `fields.Boolean` | Tự tính | `@api.depends('source_ref_ids')` | Cờ cảnh báo thiếu nguồn |
| `attachment_ids` | `fields.Many2many('ir.attachment')` | Không | Kiểm tra quyền tại máy chủ | Tệp đính kèm |
| `related_article_ids` | `fields.Many2many('erp.knowledge.article')` | Không | Không tự cấp quyền bài đích | Bài viết liên quan |
| `current_version_id` | `fields.Many2one('erp.knowledge.version')` | Không | Cập nhật khi duyệt / khôi phục | Phiên bản hiện hành |
| `version_ids` | `fields.One2many('erp.knowledge.version', 'article_id')` | — | Chỉ thêm mới, không xóa | Toàn bộ lịch sử phiên bản |
| `version_lock` | `fields.Integer` | Có | Mặc định `1` | Khóa lạc quan chống ghi đè |

---

## 7. Tiêu chí nghiệm thu — Acceptance Criteria (`PMP-87`)

| Mã AC | Kịch bản kiểm thử (Given – When – Then) | Liên kết |
| :--- | :--- | :--- |
| `AC-MF01-01` | **Given** tài khoản `Author` ở Company A và có Topic đang hoạt động; **When** tạo bài đủ `name`, `primary_topic_id`, `audience_group_ids`, `body`; **Then** lưu ở `draft`, tự gán `owner_id` và `company_id = Company A`, có Audit log. | `C01`, `C02`, `C04`, `C06` |
| `AC-MF01-02` | **Given** bài A là cha của bài B; **When** sửa `A.parent_id = B`; **Then** máy chủ trả `ValidationError` (cấm vòng lặp) và không đổi DB. | `C05` |
| `AC-MF01-03` | **Given** nội dung nhập vào chứa `<script>alert(1)</script><p>Nội dung</p>`; **When** lưu bài; **Then** thẻ `<script>` bị loại sạch ở máy chủ và không chạy khi mở xem. | `C07` |
| `AC-MF01-04` | **Given** bài đang ở `draft`; **When** `Reader` mở URL trực tiếp, tìm kiếm, gọi RPC `search_read`, Export CSV hoặc tải tệp đính kèm; **Then** tất cả đều trả `AccessError`, không lộ tiêu đề hay nội dung. | `C12`, `KNW-AC-01` |
| `AC-MF01-05` | **Given** bài `draft` thuộc `Author A` (Company A); **When** `Reviewer`, `Author B` hoặc user ở `Company B` gọi RPC `write()` sửa bài; **Then** máy chủ trả `AccessError`. | `C08`, `G0-05` |
| `AC-MF01-06` | **Given** bài A (`published`) gắn link tới bài B (`archived` hoặc ngoài `audience_group_ids`); **When** `Reader` mở bài A; **Then** link tới B chỉ hiện trạng thái `unavailable`, không lộ nội dung B. | `C11` |
