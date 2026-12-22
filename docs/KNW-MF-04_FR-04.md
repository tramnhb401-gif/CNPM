# ĐẶC TẢ FUNCTIONAL REQUIREMENTS — `KNW-MF-04` (`KNW-FR-04`)
## Cập nhật và đối chiếu phiên bản bài (`erp_knowledge_student` — Odoo 19.0 Community)

* **Mã truy vết:** `KNW-FR-04` → `KNW-MF-04` → `KNW-RQ-CORE-04` → `KNW-AC-04`
* **Căn cứ:** `README.md` (Baseline nhóm đã chốt — Mục 5.2, 7, 9, 11), `Knowledge/REQUIREMENTS.md`, `Knowledge/EXAMPLES.md` và quy chuẩn Buổi 2 CNPM 122005 (*Input – Constraints `C01..CN` – Output / Happy & Unhappy Cases*).
* **Thư mục triển khai:** `custom_addons/erp_knowledge_student/` (`depends: ['base', 'mail']`, đặt tài liệu yêu cầu tại `docs/01_requirements/`).
* **Ghi chú Gate G0 / ADR-001 (Logical Design):** Nếu native version history không đáp ứng đủ yêu cầu snapshot/conflict/quyền, tạo model riêng `erp.knowledge.version` sau khi chốt G0/ADR-001.
* **Model dự kiến liên quan:** `erp.knowledge.article`, `erp.knowledge.version`, `erp.knowledge.ai.proposal`.
* **4 Vai trò chuẩn MVP:** `Author` (Tác giả), `Reviewer` (Duyệt & công bố — One-step Approval), `Reader` (Người đọc), `Knowledge Admin` (Quản trị & Archive/Restore theo policy).
* **Phạm vi phân quyền MVP:** **`Owner + Group`** (không đưa `Company` vào phạm vi MVP theo `README.md` Mục 2.2 & 9.1).

---

## 1. Chuỗi phân rã yêu cầu (Requirement Breakdown)
* **Business Requirement:** Khi quy trình hoặc chính sách doanh nghiệp thay đổi, kho tri thức phải cho phép cập nhật bài viết qua quy trình **One-step Approval** mà vẫn bảo toàn toàn bộ lịch sử phiên bản cũ bất biến để đối soát và kiểm toán.
* **User Requirement (`KNW-MF-04`):** Với vai trò **Author**, **Reviewer** và **Knowledge Admin**, tôi muốn tạo bản cập nhật mới từ bài `Published`, đối chiếu diff, duyệt công bố phiên bản mới mà vẫn giữ nguyên bản cũ, và khôi phục (restore) bản lịch sử an toàn mà không mất lịch sử hay hồi sinh quyền cũ.
* **Scope đã chốt (MVP):** Quản lý lịch sử qua `erp.knowledge.version` (append-only, bất biến), quy trình 1 cấp duyệt (`Author` gửi → `Reviewer` duyệt/công bố hoặc trả về kèm lý do), chống xung đột phiên bản và audit đầy đủ 6 trường theo `README.md` Mục 11.3.

---

## 2. Danh sách Functional Requirements chi tiết

### `KNW-FR-04.1` — Tạo bản cập nhật (New Revision) từ phiên bản hiện hành
* **Actor:** `Author`, `Knowledge Admin`.
* **Precondition:** Bài viết đang ở trạng thái `state = 'published'` và đã có phiên bản hiện hành `current_version_id` (vd `v1`).

#### 1. Input (Tham số đầu vào)
| Trường (`field` dự kiến) | Kiểu dữ liệu | Bắt buộc | Mô tả |
| :--- | :--- | :---: | :--- |
| `article_id` | `fields.Many2one('erp.knowledge.article')` | Có | Bài tri thức gốc cần cập nhật |
| `base_version_id` | `fields.Many2one('erp.knowledge.version')` | Tự gán | Phiên bản hiện hành làm nền (`current_version_id`, vd `v1`) |
| `snapshot_content` | `fields.Html` | Có | Nội dung chỉnh sửa của bản mới (`sanitize=True`) |
| `source_version_snapshot` | `fields.Text` / `Json` | Có | Ảnh chụp nguồn tham khảo + `version` tại thời điểm sửa |
| `reason` | `fields.Text` | Có | Lý do thay đổi (tối thiểu 10 ký tự) |
| `expected_version_number` | `fields.Integer` | Tự gán | Số phiên bản hiện hành lúc Author bắt đầu sửa |

#### 2. Constraints / Conditions (Ràng buộc)
* **`C01` (Bài gốc phải đang công bố):** Chỉ cho tạo revision cập nhật từ bài `state == 'published'`; không tạo bản cập nhật trực tiếp cho bài đang `archived`.
* **`C02` (Bắt buộc lý do thay đổi):** `reason` không được trống và `len(reason.strip()) >= 10`.
* **`C03` (Đánh số phiên bản duy nhất & tăng dần):** `version_number = max(existing) + 1`, ràng buộc DB `UNIQUE(article_id, version_number)` và `CHECK(version_number > 0)` bằng `models.Constraint`.
* **`C04` (Không gián đoạn bản đang phục vụ):** Khi bản sửa `v2` đang ở trạng thái chờ duyệt (`pending_review` / `proposed`), `article.current_version_id` vẫn giữ là `v1` và **Reader trong Audience Group vẫn chỉ đọc `v1`**.
* **`C05` (Kiểm tra phiên bản nguồn — `EXAMPLES.md`):** Nếu bài tham chiếu nguồn `POLICY-A` có `version = 1` trong khi `current_version = 2` (nguồn lỗi thời), hệ thống ghi nhận issue và chặn duyệt công bố cho tới khi cập nhật nguồn hợp lệ.

#### 3. Output / System Response
* **Happy Case:** Tạo bản ghi mới trên `erp.knowledge.version` (`version_number = v1 + 1`, trạng thái `proposed` / `pending_review`, `author_id = env.user`); giữ nguyên `v1` (`current`); ghi audit log (`actor`, `timestamp`, `record`, `action='submit'`, `before/after`, `reason`).
* **Unhappy Cases:**
  * *Thiếu `reason` (`C02`):* Server ném `ValidationError("Vui lòng nhập lý do thay đổi tối thiểu 10 ký tự.")`.
  * *Bài đang `archived` (`C01`):* Server ném `UserError("Bài đã lưu trữ, không thể tạo bản cập nhật trực tiếp.")`.
  * *Nguồn tham chiếu lỗi thời (`C05`):* Hệ thống chặn công bố và yêu cầu đồng bộ phiên bản nguồn hiện hành.

---

### `KNW-FR-04.2` — Đối chiếu thay đổi (Diff), One-step Approval & Chống xung đột đồng thời
* **Actor:** `Reviewer` (duyệt/công bố hoặc trả về), `Author` (xem diff & xử lý khi bị trả về).
* **Precondition:** Có bản cập nhật `v2` đã được `Author` gửi duyệt (`submit` gắn với snapshot cụ thể).

#### 1. Input
| Trường / Hành động | Kiểu dữ liệu | Bắt buộc | Mô tả |
| :--- | :--- | :---: | :--- |
| `target_version_id` | `fields.Many2one('erp.knowledge.version')` | Có | Bản đề xuất đang trình duyệt (`v2`) |
| `compare_with_id` | `fields.Many2one('erp.knowledge.version')` | Có *(mặc định `current`)* | Bản gốc dùng để đối chiếu (`v1`) |
| `reviewed_hash` | `fields.Char` | Tự gán | Hash của snapshot `v2` tại thời điểm Reviewer mở xem |
| `decision` | Action (`approve` / `return`) | Có | Duyệt công bố (One-step) hoặc trả về Draft |
| `review_reason` | `fields.Text` | Có *(khi return)* | Lý do trả về để Author chỉnh sửa |

#### 2. Constraints / Conditions
* **`C06` (Tách biệt người tạo & người duyệt — `README.md` Mục 7.3):** **Author KHÔNG được tự approve/publish bản cập nhật của chính mình** (`target_version_id.author_id != env.user`). Reviewer cũng không âm thầm sửa nội dung thay Author.
* **`C07` (Phát hiện xung đột đồng thời — Optimistic Lock):** Khi Reviewer bấm **Approve**, server kiểm tra `base_version_id == article.current_version_id` VÀ `current_hash(v2) == reviewed_hash`. Nếu có bản khác chen ngang hoặc Author sửa sau khi submit/khi Reviewer đang xem → từ chối duyệt và yêu cầu gửi lại.
* **`C08` (Bất biến lịch sử — `KNW-AC-04`):** Khi `v2` thành `current`, tự động chuyển `v1` sang `historical` và gắn `v1.replaced_by_id = v2`. Bản `v1` bị **khóa chỉ đọc vĩnh viễn ở server** (chặn mọi `write()` sửa `snapshot_content` và chặn `unlink()`).
* **`C09` (Hết hiệu lực đề nghị cũ — `EXAMPLES.md`):** Khi `v2` công bố, mọi yêu cầu duyệt hoặc AI proposal cũ đang trỏ vào `v1` phải tự chuyển trạng thái thành `expired`.

#### 3. Output / System Response
* **Happy Case (Diff):** Hiển thị trực quan phần thêm/xóa giữa `v1` và `v2` kèm tác giả, thời điểm và `reason`.
* **Happy Case (Approve — One-step):** Cập nhật `v2` thành `current`, `v1` thành `historical`, cập nhật `article.current_version_id = v2`; ghi đủ 6 trường Audit (`actor`, `timestamp`, `record`, `action='approve/publish'`, `state/version trước–sau`, `reason`).
* **Unhappy Cases:**
  * *Author tự duyệt bài mình (`C06`):* Server ném `AccessError("Tác giả không được tự duyệt/công bố bài của chính mình.")`.
  * *Xung đột đồng thời (`C07`):* Server ném `UserError("Phiên bản đã thay đổi sau khi mở duyệt. Vui lòng kiểm tra lại và gửi duyệt bản mới.")`, rollback giao dịch.
  * *Gọi RPC sửa/xóa bản `historical` (`C08`):* Server ném `UserError` / `AccessError`.
  * *Bấm Return nhưng bỏ trống `review_reason`:* Server ném `ValidationError`.

---

### `KNW-FR-04.3` — Xem phiên bản lịch sử & Khôi phục phiên bản cũ (Safe Restore)
* **Actor:** `Reader` (chỉ xem bản được phép trong Audience Group), `Knowledge Admin` (thực hiện Restore theo policy).
* **Precondition:** Bài viết có ít nhất 1 phiên bản lịch sử (`historical`).

#### 1. Input
| Trường / Hành động | Kiểu dữ liệu | Bắt buộc | Mô tả |
| :--- | :--- | :---: | :--- |
| `restore_from_version_id` | `fields.Many2one('erp.knowledge.version')` | Có | Phiên bản lịch sử muốn khôi phục (vd `v1`) |
| `restore_reason` | `fields.Text` | Có | Lý do khôi phục (tối thiểu 10 ký tự) |

#### 2. Constraints / Conditions
* **`C10` (Quyền Restore theo policy — `README.md` Mục 7.2 & 7.3):** Chỉ `Knowledge Admin` (hoặc actor được cấp quyền theo policy đã chốt) mới được thực hiện Restore; `Reader` và `Author` thường bị chặn ở server (`AccessError`).
* **`C11` (Restore tạo revision mới — `KNW-RQ-CORE-04`):** Restore từ `v1` (khi đang ở `v2`) **tuyệt đối không xóa `v2` và không sửa đè `v1`**; bắt buộc tạo bản ghi mới **`v3`** (`version_number = 3`) copy nội dung từ `v1`, ghi `reason = "Restore từ v1: " + restore_reason`.
* **`C12` (Không hồi sinh quyền cũ — `README.md` Mục 7.3):** Restore chỉ khôi phục nội dung văn bản/cấu trúc, **tuyệt đối không tự khôi phục `audience_group_ids` hoặc quyền chia sẻ đã bị thu hồi ở thời điểm `v1`**.
* **`C13` (Truy vết Citation cố định):** Đường dẫn/citation cũ trỏ tới `v1` vẫn mở đúng nội dung `v1` (không bị thay âm thầm thành `v2`/`v3`), kèm banner: *"Đang xem phiên bản lịch sử `v1` — Đã được thay thế bởi bản hiện hành `v3`."*

#### 3. Output / System Response
* **Happy Case:** Tạo mới `v3` mang nội dung `v1`, chuyển `v2` sang `historical`, cập nhật `current_version_id = v3`, giữ nguyên `audience_group_ids` hiện hành; ghi đủ 6 trường Audit (`action='restore'`, `version: v2 -> v3 (from v1)`, `reason`).
* **Unhappy Cases:**
  * *User không có quyền gọi RPC Restore (`C10`):* Server ném `AccessError`.
  * *Thiếu `restore_reason`:* Server ném `ValidationError`.
  * *User đã bị rút khỏi Audience Group bấm vào link lịch sử `v1`:* Server chặn (`AccessError`), không lộ nội dung cũ.

---

## 3. Kịch bản kiểm thử (`KNW-MF-04`)

| Mã Test | Liên kết FR / Constraint | Actor kiểm thử | Thao tác thực hiện | Kết quả kỳ vọng (Assertion) |
| :--- | :--- | :--- | :--- | :--- |
| `TC-MF04-01` | `KNW-FR-04.1` (`C04`) | Author + Reader | Author tạo `v2` chờ duyệt cho bài đang `Published` (`v1`); Reader trong Audience Group mở xem bài | Reader vẫn thấy nguyên `v1`, không lộ nội dung chưa duyệt của `v2` |
| `TC-MF04-02` | `KNW-FR-04.2` (`C06`, `C07`) | Author + Reviewer | (a) Author tự bấm Approve `v2`; (b) Reviewer mở `v2`, Author sửa `v2` trước khi Reviewer bấm Approve | (a) Nhận `AccessError`; (b) Server báo xung đột phiên bản (`UserError`), không công bố bản chưa review |
| `TC-MF04-03` | `KNW-FR-04.2` (`C08`) | Author / Reviewer | Gọi RPC `write()` hoặc `unlink()` lên bản ghi `v1` (`historical`) | Server từ chối (`UserError`/`AccessError`), `v1` bất biến |
| `TC-MF04-04` | `KNW-FR-04.3` (`C11`, `C12`) | Knowledge Admin + Reader bị rút khỏi Group | Knowledge Admin Restore từ `v1` (đang ở `v2`); user bị rút khỏi Audience Group ở `v2` thử mở `v3` và `v1` | Sinh mới `v3` (còn đủ `v1 → v2 → v3`); user bị rút quyền vẫn nhận `AccessError` |
