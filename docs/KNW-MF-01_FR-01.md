# ĐẶC TẢ FUNCTIONAL REQUIREMENTS — `KNW-MF-01` (`KNW-FR-01`)
## Soạn bài tri thức có cấu trúc (`erp_knowledge_student` — Odoo 19.0 Community)

* **Mã truy vết:** `KNW-FR-01` → `KNW-MF-01` → `KNW-RQ-CORE-01` → `KNW-AC-01`
* **Căn cứ:** `README.md` (Baseline nhóm đã chốt), `Knowledge/REQUIREMENTS.md`, `Knowledge/CUSTOMIZATION.md`, `CUSTOMIZATION_GUIDE.md` và quy chuẩn Buổi 2 CNPM 122005 (*Input – Constraints `C01..CN` – Output / Happy & Unhappy Cases*).
* **Thư mục triển khai:** `custom_addons/erp_knowledge_student/` (`depends: ['base', 'mail']`, đặt tài liệu yêu cầu tại `docs/01_requirements/`).
* **Ghi chú Gate G0 / ADR-001 (Logical Design):** Ưu tiên kiểm tra Knowledge native tại G0 (`docs/02_design/native-model-inventory.md`); chỉ tạo model bài riêng `erp.knowledge.article` sau khi có quyết định `ADR-001` (vì Odoo 19.0 Community không có sẵn app Knowledge native).
* **Model dự kiến liên quan:** `erp.knowledge.article`, `erp.knowledge.topic`, `erp.knowledge.tag`, `ir.attachment`.
* **4 Vai trò chuẩn MVP:** `Author` (Tác giả), `Reviewer` (Người duyệt & công bố), `Reader` (Người đọc), `Knowledge Admin` (Quản trị taxonomy/cấu hình/archive).
* **Phạm vi phân quyền MVP:** **`Owner + Group`** (không đưa `Company` vào phạm vi MVP theo `README.md` Mục 2.2 & 9.1).

---

## 1. Chuỗi phân rã yêu cầu (Requirement Breakdown)
* **Business Requirement:** Doanh nghiệp cần kho tri thức nội bộ có cấu trúc, phân loại rõ ràng theo `Topic + Tag`, gắn nguồn tham khảo và kiểm soát bản nháp theo mô hình `Owner + Group` trước khi công bố.
* **User Requirement (`KNW-MF-01`):** Với vai trò **Author**, tôi muốn tạo và chỉnh sửa bài tri thức có cấu trúc, gán **1 Primary Topic** (tối đa 3 cấp) và nhiều **Tag**, đính kèm nguồn tham khảo ở trạng thái **Draft** mà không làm lộ nội dung chưa duyệt cho **Reader**.
* **Scope đã chốt (MVP):** Tạo/sửa bài ở trạng thái `Draft` thuộc quyền quản lý của `Owner`, gắn `Topic + Tag` (không tạo `Category` riêng), chọn `Audience Group`, sanitize rich text, gắn nguồn & file đính kèm. *(Quy trình gửi duyệt One-step Approval thuộc `KNW-MF-02`)*.

---

## 2. Danh sách Functional Requirements chi tiết

### `KNW-FR-01.1` — Khởi tạo bài tri thức nháp, gán `Topic + Tag` & cấu trúc cây
* **Actor:** `Author`, `Knowledge Admin`.
* **Precondition:** Đã đăng nhập, có vai trò `Author` trở lên; hệ thống đã có ít nhất 1 `Topic` (`erp.knowledge.topic`, trạng thái `active = True`) do `Knowledge Admin` tạo.

#### 1. Input (Tham số đầu vào)
| Trường (`field` dự kiến) | Kiểu dữ liệu | Bắt buộc | Mô tả |
| :--- | :--- | :---: | :--- |
| `title` | `fields.Char` | Có | Tiêu đề bài tri thức (tối đa 255 ký tự) |
| `code` | `fields.Char` | Có *(tự sinh/nhập)* | Mã bài viết duy nhất toàn hệ thống (vd `KNW-0001`) |
| `primary_topic_id` | `fields.Many2one('erp.knowledge.topic')` | Có | Chủ đề chính của bài (cây Topic phân cấp tối đa 3 cấp) |
| `tag_ids` | `fields.Many2many('erp.knowledge.tag')` | Không | Danh sách từ khóa phẳng phân loại bổ sung |
| `parent_id` | `fields.Many2one('erp.knowledge.article')` | Không | Bài cha (nếu tổ chức cây bài viết; cần chốt tại G0) |
| `audience_group_ids` | `fields.Many2many('res.groups')` | Có | Nhóm đối tượng được đọc sau khi công bố (vd HR, Accounting, Technical) |
| `owner_id` | `fields.Many2one('res.users')` | Tự gán | Người tạo / chịu trách nhiệm bản nháp (`env.user`) |

#### 2. Constraints / Conditions (Ràng buộc)
* **`C01` (Quyền tạo):** Chỉ user có vai trò `Author` (hoặc `Knowledge Admin`) mới được tạo bài; `Reader` và `base.group_portal` bị chặn ở server (`AccessError`).
* **`C02` (Tiêu đề hợp lệ):** `title` không rỗng hoặc chỉ chứa khoảng trắng; độ dài `5 <= len(title.strip()) <= 255`.
* **`C03` (Mã duy nhất):** `UNIQUE(code)` bằng `models.Constraint` trong PostgreSQL.
* **`C04` (Taxonomy `Topic + Tag` hợp lệ — `README.md` Mục 8):** `primary_topic_id` phải đang `active = True` và độ sâu cây Topic không vượt quá **3 cấp**; không sử dụng `Category` riêng trong MVP.
* **`C05` (Cấm vòng lặp cây — `KNW-RQ-CORE-01`):** Nếu bài có `parent_id`, không được trỏ về chính nó hoặc bài con/cháu của nó (kiểm tra bằng `_check_recursion()` trong `@api.constrains('parent_id')`).
* **`C06` (Trạng thái khởi tạo bắt buộc):** Mọi bài tạo mới (kể cả bài sinh từ đề xuất AI `KNW-AI-02`) bắt buộc có `state = 'draft'`; Author **không** thể tự truyền `state = 'published'` qua RPC `create()`.

#### 3. Output / System Response
* **Happy Case:** Tạo bản ghi bài viết ở trạng thái `draft`, gán `owner_id = env.user`, `version_lock = 1`; ghi nhận audit log (`actor`, `timestamp`, `record`, `action='create'`, `state='draft'`); mở form soạn thảo.
* **Unhappy Cases:**
  * *Vi phạm `C01`:* Server ném `AccessError("Bạn không có quyền tạo bài tri thức.")`.
  * *Vi phạm `C02` / `C04`:* Server ném `ValidationError` nêu rõ trường lỗi.
  * *Vi phạm `C03`:* DB/ORM báo lỗi trùng mã bài viết.
  * *Vi phạm `C05` (cycle A → B → A):* Server ném `ValidationError("Không thể chọn bài cha gây vòng lặp phân cấp.")`, rollback giao dịch.
  * *Vi phạm `C06`:* Server chặn hoặc ép về `draft`, không cho nhảy tắt sang `published`.

---

### `KNW-FR-01.2` — Soạn nội dung có cấu trúc & làm sạch HTML (Sanitize Rich Text)
* **Actor:** `Author` (chính `owner_id` của bản nháp).
* **Precondition:** Bài viết đang ở trạng thái `state = 'draft'`.

#### 1. Input
| Trường (`field` dự kiến) | Kiểu dữ liệu | Bắt buộc | Mô tả |
| :--- | :--- | :---: | :--- |
| `body_html` | `fields.Html` | Có *(khi hoàn thiện)* | Nội dung bài viết gồm heading, danh sách, bảng, code, ví dụ |
| `summary` | `fields.Text` | Không | Tóm tắt ngắn nội dung bài |
| `ai_source_spans` | `fields.Json` / `Text` | Không | Lưu vị trí nguồn trích dẫn nếu bài tạo từ `KNW-AI-02` |

#### 2. Constraints / Conditions
* **`C07` (Chống XSS — `KNW-RQ-CORE-01`):** `body_html` bắt buộc bật `sanitize=True, sanitize_tags=True, sanitize_attributes=True, sanitize_style=True` tại server; mọi thẻ `<script>`, `<iframe>`, thuộc tính `onerror/onclick` bị loại bỏ trước khi lưu.
* **`C08` (Quyền sửa bản nháp theo `Owner` — `README.md` Mục 7.3 & 9.1):** Chỉ `owner_id` (Author sở hữu bản nháp) mới được sửa bài `draft` của mình. **Reviewer KHÔNG được âm thầm sửa nội dung Draft thay Author trong quy trình MVP** (nếu chưa đạt phải Return về Draft kèm lý do để Author tự sửa).
* **`C09` (Khóa sửa trực tiếp bài đã công bố/lưu trữ):** Bài ở trạng thái `published` hoặc `archived` không cho sửa đè trực tiếp `body_html` tại luồng này; muốn cập nhật phải tạo revision mới theo `KNW-FR-04` và đi qua review lại.

#### 3. Output / System Response
* **Happy Case:** Lưu `body_html` đã sanitize vào bản `draft`, tăng `version_lock`, hiển thị Preview đúng cấu trúc heading/bảng.
* **Unhappy Cases:**
  * *Nội dung chứa payload XSS (`<script>alert(1)</script>`):* Server tự loại bỏ mã độc trước khi lưu và không thực thi khi render.
  * *Author B hoặc Reviewer cố gọi RPC `write()` sửa Draft của Author A (`C08`):* Server ném `AccessError`.
  * *Cố sửa trực tiếp bài `published` (`C09`):* Server ném `UserError("Bài đã công bố không thể sửa trực tiếp; vui lòng tạo bản cập nhật mới.")`.

---

### `KNW-FR-01.3` — Gắn nguồn tham khảo, tệp đính kèm & bảo vệ quyền `Owner + Group`
* **Actor:** `Author` (Owner), Hệ thống (kiểm tra quyền server).
* **Precondition:** Bài viết đang ở trạng thái `draft`.

#### 1. Input
| Trường (`field` dự kiến) | Kiểu dữ liệu | Bắt buộc | Mô tả |
| :--- | :--- | :---: | :--- |
| `source_ref_ids` | `fields.One2many` / `Char` | Có *(để gửi duyệt)* | Danh sách nguồn tham khảo kèm phiên bản (vd `POLICY-A`, `version=2`) |
| `attachment_ids` | `fields.Many2many('ir.attachment')` | Không | Tệp đính kèm minh họa/tài liệu gốc |
| `related_article_ids` | `fields.Many2many('erp.knowledge.article')` | Không | Liên kết sang các bài tri thức liên quan |

#### 2. Constraints / Conditions
* **`C10` (Cảnh báo thiếu nguồn):** Cho phép lưu nháp khi chưa có nguồn, nhưng hệ thống gắn cờ `missing_source = True` (*"Thiếu nguồn bắt buộc — cần bổ sung trước khi gửi duyệt"*).
* **`C11` (Link & Attachment không tự cấp quyền — `README.md` Mục 9.2 & 11.2):** Quyền đọc Article không mặc nhiên cấp quyền đọc mọi `ir.attachment` hay bài đích; nếu liên kết tới bài `archived` hoặc bài ngoài `audience_group_ids`, hệ thống hiển thị trạng thái `unavailable` và không lộ metadata/snippet.
* **`C12` (Cách ly bản nháp tuyệt đối — `KNW-AC-01`):** Record Rule trên bài viết bắt buộc `Reader` chỉ nhìn thấy bài có `state == 'published'` VÀ user thuộc `audience_group_ids`. Bài `draft` bị chặn ở server trên mọi kênh: menu, tìm kiếm, snippet, URL trực tiếp, RPC `search_read`, Export CSV và tải attachment.

#### 3. Output / System Response
* **Happy Case:** Lưu nguồn tham khảo, tệp đính kèm hợp lệ; ghi audit log khi thay đổi `source_ref_ids` (`actor`, `timestamp`, `record`, `action`, `before/after`).
* **Unhappy Cases:**
  * *Author gắn link tới bài/file mà bản thân không có quyền:* Server ném `AccessError` và chặn lưu.
  * *Reader gõ trực tiếp URL hoặc gọi RPC `read()` vào ID bài `draft` hoặc bài ngoài Audience Group (`C12`):* Server trả `AccessError`, không lộ tiêu đề hay nội dung.

---

## 3. Kịch bản kiểm thử (`KNW-MF-01`)

| Mã Test | Liên kết FR / Constraint | Actor kiểm thử | Thao tác thực hiện | Kết quả kỳ vọng (Assertion) |
| :--- | :--- | :--- | :--- | :--- |
| `TC-MF01-01` | `KNW-FR-01.1` (`C05`) | Author | Tạo bài A là cha của B, sau đó sửa `A.parent_id = B` | Server ném `ValidationError` (cấm cycle), DB giữ nguyên |
| `TC-MF01-02` | `KNW-FR-01.2` (`C07`, `C08`) | Author A + Reviewer | Author A nhập `<script>alert(1)</script><p>Noi dung</p>`; Reviewer thử gọi `write()` sửa ngầm Draft của A | Thẻ `<script>` bị loại sạch; thao tác sửa ngầm của Reviewer bị chặn (`AccessError`) |
| `TC-MF01-03` | `KNW-FR-01.3` (`C11`, `C12`) | Reader (trong & ngoài Group) | Reader mở trực tiếp URL/RPC bài `draft`; Reader ngoài `audience_group_ids` mở bài `published` hoặc bài có link tới bài private | Đều nhận `AccessError` / `unavailable`, không lộ tiêu đề, snippet hay attachment |
