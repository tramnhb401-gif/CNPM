# ĐẶC TẢ FUNCTIONAL REQUIREMENTS — `KNW-MF-01` (`KNW-FR-01`)
## Soạn bài tri thức có cấu trúc (`erp_knowledge_student` — Odoo 19.0 Community)

* **Mã truy vết:** `KNW-FR-01` → `KNW-MF-01` → `KNW-RQ-CORE-01` → `KNW-AC-01`
* **Căn cứ:** `Odoo/Knowledge/REQUIREMENTS.md`, `Odoo/Knowledge/CUSTOMIZATION.md`, `Odoo/CUSTOMIZATION_GUIDE.md` và quy chuẩn Buổi 2 CNPM 122005 (*Input – Constraints `C01..CN` – Output / Happy & Unhappy Cases*).
* **Phạm vi Odoo 19 (Gate G0):** Triển khai bằng custom addon `addons/erp_knowledge_student/` (`depends: ['base', 'mail']`), không sửa source core Odoo.
* **Model liên quan:** `erp.knowledge.category`, `erp.knowledge.article`, `ir.attachment`.
* **Nhóm quyền liên quan:** `group_reader` (Người đọc), `group_author` (Tác giả), `group_editor` (Biên tập / Người duyệt).

---

## 1. Chuỗi phân rã yêu cầu (Requirement Breakdown)
* **Business Requirement:** Doanh nghiệp cần kho tri thức nội bộ có cấu trúc, gắn nguồn tham khảo rõ ràng và kiểm soát bản nháp trước khi công bố.
* **User Requirement (`KNW-MF-01`):** Với vai trò **Tác giả (`group_author`)**, tôi muốn tạo và chỉnh sửa bài tri thức có cấu trúc cây, nội dung rich text, đính kèm nguồn tham khảo ở trạng thái **Nháp (`draft`)** mà không làm lộ nội dung chưa duyệt cho **Người đọc (`group_reader`)**.
* **Scope đã chốt (Odoo 19):** Hỗ trợ tạo/sửa bài viết trên `erp.knowledge.article`, cây cha–con (`parent_id`), HTML sanitize, gắn nguồn tham khảo & file đính kèm, lưu trạng thái `draft` kèm `author_id` và `company_id`. *(Quy trình duyệt công bố tách sang `KNW-MF-02` / `KNW-FR-02`)*.

---

## 2. Danh sách Functional Requirements chi tiết

### `KNW-FR-01.1` — Khởi tạo bài tri thức nháp & tổ chức cây cha–con
* **Actor:** Tác giả (`group_author`), Biên tập (`group_editor`).
* **Precondition:** Đã đăng nhập, thuộc `group_author` trở lên, có ít nhất 1 chủ đề (`erp.knowledge.category`) đang `active = True` trong cùng `company_id`.

#### 1. Input (Tham số đầu vào)
| Trường (`field` Odoo 19) | Kiểu dữ liệu | Bắt buộc | Mô tả |
| :--- | :--- | :---: | :--- |
| `title` | `fields.Char` | Có | Tiêu đề bài tri thức (tối đa 255 ký tự) |
| `code` | `fields.Char` | Có *(tự sinh/nhập)* | Mã bài viết duy nhất trong công ty (vd `KNW-0001`) |
| `category_id` | `fields.Many2one('erp.knowledge.category')` | Có | Chủ đề phân loại bài viết |
| `parent_id` | `fields.Many2one('erp.knowledge.article')` | Không | Bài cha trong cây tri thức (nếu là bài con) |
| `company_id` | `fields.Many2one('res.company')` | Có *(mặc định)* | Công ty sở hữu bản ghi |
| `author_id` | `fields.Many2one('res.users')` | Tự gán | Người chịu trách nhiệm soạn thảo (`env.user`) |

#### 2. Constraints / Conditions (Ràng buộc)
* **`C01` (Quyền tạo):** Chỉ user thuộc `group_author` hoặc `group_editor` mới được tạo bài; `group_reader` và `base.group_portal` bị chặn ở server (`AccessError`).
* **`C02` (Tiêu đề hợp lệ):** `title` không được rỗng hoặc chỉ chứa khoảng trắng; độ dài `5 <= len(title.strip()) <= 255`.
* **`C03` (Mã duy nhất):** `UNIQUE(code, company_id)` qua `models.Constraint` trong PostgreSQL.
* **`C04` (Chủ đề hợp lệ):** `category_id` phải đang `active = True` và thuộc cùng `company_id`.
* **`C05` (Cấm vòng lặp cây bài viết — `KNW-RQ-CORE-01`):** `parent_id` không được trỏ về chính bài viết đó hoặc bất kỳ bài con/cháu nào của nó (kiểm tra qua `_check_recursion()` trong `@api.constrains('parent_id')`).
* **`C06` (Trạng thái khởi tạo bắt buộc):** Mọi bài tạo mới (kể cả bài tạo từ đề xuất AI `KNW-AI-02`) bắt buộc có `state = 'draft'`; server từ chối nếu client truyền trực tiếp `state = 'published'` qua RPC `create()`.

#### 3. Output / System Response
* **Happy Case:** Tạo bản ghi `erp.knowledge.article` với `state = 'draft'`, `author_id = env.user`, `version_lock = 1`; ghi nhận audit log vào `mail.thread` (chatter); trả về form bài viết để tiếp tục soạn thảo.
* **Unhappy Cases:**
  * *Vi phạm `C01`:* Server ném `AccessError("Bạn không có quyền tạo bài tri thức.")`, không tạo bản ghi.
  * *Vi phạm `C02` / `C04`:* Server ném `ValidationError` nêu rõ trường lỗi.
  * *Vi phạm `C03`:* DB/ORM báo lỗi trùng mã bài viết.
  * *Vi phạm `C05` (tạo cycle A → B → A):* Server ném `ValidationError("Không thể chọn bài cha gây vòng lặp phân cấp.")`, rollback giao dịch.
  * *Vi phạm `C06`:* Server chặn hoặc ép về `draft`, không cho nhảy tắt sang `published`.

---

### `KNW-FR-01.2` — Soạn nội dung có cấu trúc & làm sạch HTML (Sanitize Rich Text)
* **Actor:** Tác giả (`group_author` là chủ sở hữu bài nháp), Biên tập (`group_editor`).
* **Precondition:** Bài viết đang ở trạng thái `state = 'draft'`.

#### 1. Input
| Trường (`field` Odoo 19) | Kiểu dữ liệu | Bắt buộc | Mô tả |
| :--- | :--- | :---: | :--- |
| `body_html` | `fields.Html` | Có *(khi lưu hoàn chỉnh)* | Nội dung bài viết gồm heading, danh sách, bảng, code, ví dụ |
| `summary` | `fields.Text` | Không | Tóm tắt ngắn nội dung bài |
| `ai_source_spans` | `fields.Json` / `Text` | Không | Lưu vị trí nguồn nếu bài được sinh nháp từ `KNW-AI-02` |

#### 2. Constraints / Conditions
* **`C07` (Chống XSS — `KNW-RQ-CORE-01`):** `body_html` bắt buộc bật `sanitize=True, sanitize_tags=True, sanitize_attributes=True, sanitize_style=True` ở server; mọi thẻ `<script>`, `<iframe>`, thuộc tính `onerror/onclick` phải bị loại bỏ trước khi lưu vào DB.
* **`C08` (Quyền sửa bản nháp):** Tác giả chỉ được sửa bài nháp do chính mình tạo (`author_id == env.user`); không được sửa bài nháp của tác giả khác (trừ `group_editor`).
* **`C09` (Khóa sửa trực tiếp bài đã công bố/lưu trữ):** Bài đang ở trạng thái `published` hoặc `archived` không được sửa đè trực tiếp `body_html` tại luồng này (muốn sửa phải tạo bản cập nhật mới theo `KNW-FR-04`).

#### 3. Output / System Response
* **Happy Case:** Lưu `body_html` đã sanitize vào bản ghi `draft`, tăng `version_lock`, cho phép xem trước (Preview) đúng cấu trúc heading/bảng.
* **Unhappy Cases:**
  * *Nội dung chứa payload XSS (`<script>alert(1)</script>`):* Server tự động loại bỏ mã độc, không thực thi khi render preview/view.
  * *Tác giả B cố sửa bài nháp của Tác giả A (kể cả qua RPC `write()`):* Server ném `AccessError`.
  * *Cố sửa trực tiếp bài `published`:* Server ném `UserError("Bài đã công bố không thể sửa trực tiếp; vui lòng tạo phiên bản cập nhật mới.")`.

---

### `KNW-FR-01.3` — Gắn nguồn tham khảo, tệp đính kèm & bảo vệ quyền riêng tư bản nháp
* **Actor:** Tác giả (`group_author`), Hệ thống (kiểm tra quyền).
* **Precondition:** Bài viết đang ở trạng thái `draft`.

#### 1. Input
| Trường (`field` Odoo 19) | Kiểu dữ liệu | Bắt buộc | Mô tả |
| :--- | :--- | :---: | :--- |
| `source_ref_ids` | `fields.One2many` / `Char` | Có *(để gửi duyệt)* | Danh sách mã nguồn/tài liệu tham khảo (vd `POLICY-A`, kèm `version`) |
| `attachment_ids` | `fields.Many2many('ir.attachment')` | Không | Tệp đính kèm minh họa/tài liệu gốc |
| `related_article_ids` | `fields.Many2many('erp.knowledge.article')` | Không | Liên kết sang các bài tri thức liên quan |

#### 2. Constraints / Conditions
* **`C10` (Kiểm tra nguồn bắt buộc):** Nếu bài nháp chưa có nguồn tham khảo (`source_ref_ids` rỗng), vẫn cho lưu nháp nhưng hệ thống gắn cờ cảnh báo `missing_source = True` ("Thiếu nguồn bắt buộc — cần bổ sung trước khi gửi duyệt").
* **`C11` (Không nâng quyền tệp/liên kết):** Đính kèm file riêng tư hoặc liên kết tới bài viết giới hạn quyền tuyệt đối **không** tự động mở quyền cho người đọc; server kiểm tra quyền đọc thực tế trên `ir.attachment` và bài đích khi truy cập.
* **`C12` (Cách ly bản nháp tuyệt đối — `KNW-AC-01`):** Record Rule trên `erp.knowledge.article` bắt buộc `group_reader` chỉ nhìn thấy `[('state', '=', 'published'), ('company_id', 'in', company_ids)]`. Bài `draft` bị ẩn ở mọi kênh: danh sách, tìm kiếm, URL trực tiếp, RPC `search_read`, Export CSV và file đính kèm.

#### 3. Output / System Response
* **Happy Case:** Lưu liên kết nguồn và file đính kèm hợp lệ; hiển thị trạng thái nguồn (`Đủ nguồn` / `Cần bổ sung nguồn`).
* **Unhappy Cases:**
  * *Tác giả gắn link tới bài/file mà bản thân không có quyền:* Server ném `AccessError` và không cho lưu liên kết.
  * *Người đọc (`group_reader`) gõ trực tiếp URL hoặc gọi RPC `read()` vào ID bài `draft`:* Server trả `AccessError` / không tìm thấy, không lộ tiêu đề hay snippet.

---

## 3. Kịch bản kiểm thử (`KNW-MF-01`)

| Mã Test | Liên kết FR / Constraint | Actor kiểm thử | Thao tác thực hiện | Kết quả kỳ vọng (Assertion) |
| :--- | :--- | :--- | :--- | :--- |
| `TC-MF01-01` | `KNW-FR-01.1` (`C05`) | Author | Tạo bài A là cha của B, sau đó sửa `A.parent_id = B` | Server ném `ValidationError` (cấm cycle), DB giữ nguyên |
| `TC-MF01-02` | `KNW-FR-01.2` (`C07`) | Author | Nhập `<script>alert(1)</script><p>Noi dung</p>` vào `body_html` | Lưu thành công nhưng thẻ `<script>` bị loại sạch |
| `TC-MF01-03` | `KNW-FR-01.3` (`C12`) | Reader | Đăng nhập `group_reader`, tìm kiếm & mở trực tiếp URL/RPC bài `draft` | Không thấy trong kết quả tìm kiếm; mở URL/RPC nhận `AccessError` |
