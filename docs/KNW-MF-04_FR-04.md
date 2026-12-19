# ĐẶC TẢ FUNCTIONAL REQUIREMENTS — `KNW-MF-04` (`KNW-FR-04`)
## Cập nhật và đối chiếu phiên bản bài (`erp_knowledge_student` — Odoo 19.0 Community)

* **Mã truy vết:** `KNW-FR-04` → `KNW-MF-04` → `KNW-RQ-CORE-04` → `KNW-AC-04`
* **Căn cứ:** `Odoo/Knowledge/REQUIREMENTS.md`, `Odoo/Knowledge/CUSTOMIZATION.md`, `Odoo/Knowledge/EXAMPLES.md` và quy chuẩn Buổi 2 CNPM 122005 (*Input – Constraints `C01..CN` – Output / Happy & Unhappy Cases*).
* **Phạm vi Odoo 19 (Gate G0):** Triển khai bằng custom addon `addons/erp_knowledge_student/` (`depends: ['base', 'mail']`), không sửa source core Odoo.
* **Model liên quan:** `erp.knowledge.article`, `erp.knowledge.article.version`, `erp.knowledge.ai.proposal`.
* **Nhóm quyền liên quan:** `group_reader` (Người đọc), `group_author` (Tác giả), `group_editor` (Biên tập / Người duyệt).

---

## 1. Chuỗi phân rã yêu cầu (Requirement Breakdown)
* **Business Requirement:** Khi quy trình hoặc chính sách doanh nghiệp thay đổi, kho tri thức phải cho phép cập nhật bài viết mà vẫn bảo toàn lịch sử phiên bản cũ phục vụ đối soát và kiểm toán.
* **User Requirement (`KNW-MF-04`):** Với vai trò **Tác giả (`group_author`)** và **Người duyệt (`group_editor`)**, tôi muốn tạo bản cập nhật mới từ bài đã công bố, so sánh sự khác biệt (diff) giữa bản mới và bản cũ, công bố phiên bản mới mà vẫn giữ nguyên bản lịch sử, và có thể khôi phục (restore) bản cũ một cách an toàn.
* **Scope đã chốt (Odoo 19):** Quản lý lịch sử qua model `erp.knowledge.article.version` bất biến (append-only), hỗ trợ tạo draft revision, ghi lý do sửa, hiển thị diff, chống xung đột đồng thời, duyệt lên phiên bản hiện hành và restore tạo revision mới.

---

## 2. Danh sách Functional Requirements chi tiết

### `KNW-FR-04.1` — Tạo bản cập nhật (New Revision) từ phiên bản hiện hành
* **Actor:** Tác giả (`group_author`), Biên tập (`group_editor`).
* **Precondition:** Bài viết `erp.knowledge.article` đang ở `state = 'published'` và đã có phiên bản hiện hành `current_version_id` (vd `v1`).

#### 1. Input (Tham số đầu vào)
| Trường (`field` Odoo 19) | Kiểu dữ liệu | Bắt buộc | Mô tả |
| :--- | :--- | :---: | :--- |
| `article_id` | `fields.Many2one('erp.knowledge.article')` | Có | Bài tri thức gốc cần cập nhật |
| `base_version_id` | `fields.Many2one('erp.knowledge.article.version')` | Tự gán | Phiên bản gốc làm nền (`current_version_id`, vd `v1`) |
| `body_snapshot` | `fields.Html` | Có | Nội dung chỉnh sửa của bản mới (`sanitize=True`) |
| `source_snapshot_json` | `fields.Text` / `Json` | Có | Ảnh chụp danh sách nguồn + `version` tại thời điểm sửa |
| `change_reason` | `fields.Text` | Có | Lý do thay đổi (tối thiểu 10 ký tự) |
| `expected_version_number` | `fields.Integer` | Tự gán | Số phiên bản hiện hành lúc tác giả mở form sửa |

#### 2. Constraints / Conditions (Ràng buộc)
* **`C01` (Bài gốc phải đang công bố):** Chỉ cho tạo bản cập nhật từ bài có `state == 'published'`; không cho tạo bản cập nhật trực tiếp cho bài đã `archived`.
* **`C02` (Bắt buộc lý do thay đổi):** `change_reason` không được để trống và `len(change_reason.strip()) >= 10`.
* **`C03` (Đánh số phiên bản duy nhất & tăng dần):** `version_number = max(existing) + 1`, ràng buộc DB `UNIQUE(article_id, version_number)` và `CHECK(version_number > 0)` bằng `models.Constraint`.
* **`C04` (Không gián đoạn bản đang phục vụ):** Trong suốt thời gian bản mới (`v2`) đang ở trạng thái `proposed` (chưa được duyệt), `article.current_version_id` vẫn giữ nguyên là `v1` và **Người đọc vẫn chỉ thấy `v1`**.
* **`C05` (Kiểm tra tính hợp lệ phiên bản nguồn — `EXAMPLES.md`):** Nếu bài tham chiếu tới `POLICY-A` có `version = 1` trong khi `current_version = 2` (nguồn đã lỗi thời), hệ thống phải đánh dấu cảnh báo/từ chối công bố cho tới khi cập nhật đúng phiên bản nguồn hiện hành.

#### 3. Output / System Response
* **Happy Case:** Tạo bản ghi mới trong `erp.knowledge.article.version` với `version_number = v1 + 1`, `state = 'proposed'`, `editor_id = env.user`; giữ nguyên `v1` (`state = 'current'`) đang phục vụ người đọc.
* **Unhappy Cases:**
  * *Thiếu `change_reason` (`C02`):* Server ném `ValidationError("Vui lòng nhập lý do thay đổi (tối thiểu 10 ký tự).")`.
  * *Bài đang `archived` (`C01`):* Server ném `UserError("Bài đã lưu trữ, không thể tạo bản cập nhật mới.")`.
  * *Nguồn tham chiếu lỗi thời (`C05`):* Hệ thống ghi nhận issue phiên bản nguồn không khớp và chặn chuyển sang duyệt công bố.

---

### `KNW-FR-04.2` — Đối chiếu thay đổi (Diff) & Chống xung đột đồng thời khi duyệt
* **Actor:** Biên tập / Người duyệt (`group_editor`), Tác giả (`group_author`).
* **Precondition:** Đã có bản đề xuất `v2` (`state = 'proposed'`) được trình duyệt.

#### 1. Input
| Trường / Hành động | Kiểu dữ liệu | Bắt buộc | Mô tả |
| :--- | :--- | :---: | :--- |
| `target_version_id` | `fields.Many2one('erp.knowledge.article.version')` | Có | Bản đề xuất đang xem (`v2`) |
| `compare_with_id` | `fields.Many2one('erp.knowledge.article.version')` | Có *(mặc định `current`)* | Bản dùng để đối chiếu (`v1`) |
| `reviewed_hash` | `fields.Char` | Tự gán | Hash nội dung của `v2` tại thời điểm Người duyệt mở xem |
| `decision` | Action (`approve` / `reject`) | Có | Quyết định duyệt công bố hay trả về kèm góp ý |
| `review_comment` | `fields.Text` | Có *(nếu reject)* | Nhận xét/lý do từ chối |

#### 2. Constraints / Conditions
* **`C06` (Phát hiện xung đột sửa đồng thời — Optimistic Lock):** Khi Người duyệt bấm **Approve**, server đối chiếu `base_version_id == article.current_version_id` VÀ `current_hash(v2) == reviewed_hash`. Nếu có người khác đã công bố bản chen ngang hoặc Tác giả sửa `v2` sau khi Người duyệt mở → **bắt buộc từ chối duyệt** và báo xung đột phiên bản.
* **`C07` (Bất biến lịch sử — `KNW-AC-04`):** Khi `v2` được duyệt thành `current`, hệ thống tự động chuyển `v1` sang `state = 'historical'` và gán `v1.replaced_by_id = v2.id`. Bản `v1` bị **khóa chỉ đọc vĩnh viễn ở server** (chặn mọi `write()` sửa `body_snapshot` và chặn `unlink()`).
* **`C08` (Hết hiệu lực đề nghị cũ — `EXAMPLES.md`):** Khi `v2` trở thành `current`, mọi đề nghị duyệt hoặc AI proposal cũ đang trỏ vào `v1` phải tự động chuyển trạng thái thành `expired`.

#### 3. Output / System Response
* **Happy Case (Xem Diff):** Hiển thị phần thêm/xóa giữa `v1` và `v2` kèm người sửa, thời điểm và `change_reason`.
* **Happy Case (Approve):** Cập nhật `v2.state = 'current'`, `v2.approved_by = env.user`, `v2.approved_at = now()`, `v1.state = 'historical'`, `v1.replaced_by_id = v2`, `article.current_version_id = v2`; ghi audit log chatter.
* **Unhappy Cases:**
  * *Xung đột đồng thời (`C06`):* Server ném `UserError("Phiên bản đã thay đổi kể từ lúc mở duyệt. Vui lòng tải lại và đối chiếu lại diff.")`, rollback toàn bộ giao dịch.
  * *Cố gọi RPC sửa/xóa bản `v1` đã `historical` (`C07`):* Server ném `UserError` / `AccessError("Không được sửa hoặc xóa phiên bản lịch sử.")`.
  * *Từ chối không nhập góp ý:* Server yêu cầu nhập `review_comment` trước khi trả về.

---

### `KNW-FR-04.3` — Xem phiên bản lịch sử & Khôi phục phiên bản cũ (Safe Restore)
* **Actor:** Người đọc (`group_reader` — chỉ xem bản được phép), Biên tập / Người duyệt (`group_editor` — thực hiện Restore).
* **Precondition:** Bài viết có ít nhất 1 phiên bản lịch sử (`state = 'historical'`).

#### 1. Input
| Trường / Hành động | Kiểu dữ liệu | Bắt buộc | Mô tả |
| :--- | :--- | :---: | :--- |
| `restore_from_version_id` | `fields.Many2one('erp.knowledge.article.version')` | Có | Phiên bản lịch sử muốn khôi phục (vd `v1`) |
| `restore_reason` | `fields.Text` | Có | Lý do khôi phục (tối thiểu 10 ký tự) |

#### 2. Constraints / Conditions
* **`C09` (Chỉ quyền quản trị/biên tập mới được Restore):** Chỉ `group_editor` được thực hiện hành động Restore; `group_reader` và `group_author` bị chặn ở server (`AccessError`).
* **`C10` (Restore tạo revision mới — `KNW-RQ-CORE-04`):** Hành động Restore từ `v1` (khi đang ở `v2`) **tuyệt đối không xóa `v2` và không sửa đè `v1`**; hệ thống bắt buộc tạo một bản ghi mới **`v3`** (`version_number = 3`) copy `body_snapshot` từ `v1`, ghi rõ `change_reason = "Khôi phục từ v1: " + restore_reason`.
* **`C11` (Không hồi sinh quyền cũ — `KNW-RQ-CORE-04`):** Khôi phục nội dung `v1` **chỉ khôi phục text/cấu trúc**, tuyệt đối **không** tự động khôi phục lại danh sách chia sẻ/ACL cũ đã bị thu hồi ở thời điểm `v1`.
* **`C12` (Truy vết Citation cố định):** Mọi đường dẫn/citation cũ trỏ vào `v1` vẫn mở đúng nội dung `v1` (không bị âm thầm đổi thành nội dung `v2`/`v3`), đồng thời hiển thị banner thông báo: *"Bạn đang xem phiên bản lịch sử `v1` — Đã được thay thế bởi phiên bản hiện hành `v3`."*

#### 3. Output / System Response
* **Happy Case:** Tạo mới `v3` mang nội dung `v1`, chuyển `v2` sang `historical`, cập nhật `current_version_id = v3`, giữ nguyên chính sách quyền hiện hành; lịch sử giữ đủ chuỗi `v1 → v2 → v3`.
* **Unhappy Cases:**
  * *User không có quyền `group_editor` gọi RPC Restore:* Server ném `AccessError`.
  * *Thiếu `restore_reason`:* Server ném `ValidationError`.
  * *Người dùng mất quyền xem bài bấm vào link lịch sử `v1`:* Server chặn truy cập (`AccessError`), không lộ nội dung cũ.

---

## 3. Kịch bản kiểm thử (`KNW-MF-04`)

| Mã Test | Liên kết FR / Constraint | Actor kiểm thử | Thao tác thực hiện | Kết quả kỳ vọng (Assertion) |
| :--- | :--- | :--- | :--- | :--- |
| `TC-MF04-01` | `KNW-FR-04.1` (`C04`) | Author + Reader | Author tạo bản sửa `v2` (`proposed`) cho bài đang `published` (`v1`); Reader mở xem bài | Reader vẫn thấy nguyên nội dung `v1`, không thấy nội dung chưa duyệt của `v2` |
| `TC-MF04-02` | `KNW-FR-04.2` (`C06`) | Author + Editor | Editor mở duyệt `v2`; trước khi Editor bấm Approve, Author sửa `v2`; Editor bấm Approve | Server báo xung đột phiên bản (`UserError`), không công bố bản chưa review |
| `TC-MF04-03` | `KNW-FR-04.2` (`C07`) | Author / Editor | Gọi RPC `write()` hoặc `unlink()` lên bản ghi `v1` (`state = 'historical'`) | Server từ chối (`UserError`/`AccessError`), nội dung `v1` bất biến |
| `TC-MF04-04` | `KNW-FR-04.3` (`C10`, `C11`) | Editor + Reader bị thu hồi quyền | Editor Restore từ `v1` (khi đang ở `v2`); user bị thu hồi quyền ở `v2` thử mở bài | Sinh bản mới `v3` (còn đủ `v1, v2, v3`); user bị thu hồi quyền vẫn bị chặn |
