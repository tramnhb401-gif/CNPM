# ĐẶC TẢ PHÂN HỆ — MF-02: RÀ SOÁT VÀ DUYỆT CÔNG BỐ BÀI TRI THỨC (PMP-156)

* **Mã Jira:** PMP-156 (điền mã task và subtask theo Jira của nhóm)
* **Đường dẫn nộp trên GitHub (CNPM):** docs/01_requirements/MF-02_Review_Publish_Spec.md
* **Mã truy vết:** KNW-FR-02 → KNW-MF-02 → KNW-RQ-CORE-02 → KNW-AC-02
* **Căn cứ:** ADR-001 (Custom erp_knowledge_student, depends: ['base', 'mail']), G0_odoo19.md (G0-01..G0-05, G0-09, G0-10), README.md (mục 7, 9, 11), Knowledge/REQUIREMENTS.md, MF-01.
* **Trạng thái tài liệu:** Proposed. G0 tổng thể đang Pending, nên model, field và method dưới đây là thiết kế, chưa được cài hay kiểm chứng.

---

## 0. Đối chiếu G0 cho MF-02

| G0 | Nội dung áp dụng vào MF-02 | Trạng thái trong tài liệu |
| :--- | :--- | :--- |
| G0-01 | Odoo 19.0 Community, model custom erp.knowledge.article | Đã chọn Custom |
| G0-02 | mail.thread, mail.activity.mixin, res.users, res.groups, res.company | Native đã xác nhận; technical name custom còn Pending |
| G0-03 | One-step Approval: Draft → Pending Review → Published | Confirmed |
| G0-04 | Reviewer kiểm tra Topic + Tag khi duyệt | Confirmed |
| G0-05 | Owner + Group + Company, không tự duyệt | README ghi Confirmed; bảng tổng cuối file G0 ghi "Cần xác nhận" |
| G0-09 | Snapshot, phát hiện xung đột phiên bản, audit | Mới có kế hoạch sơ bộ |
| G0-10 | depends: ['base', 'mail'], không thêm dependency | Có manifest mẫu |

---

## 1. Actor và quyền của Actor

| Actor | Vai trò trong MF-02 | Quyền được phép | Giới hạn bị chặn ở máy chủ |
| :--- | :--- | :--- | :--- |
| **Người duyệt (Reviewer)** | Actor chính | Xem bài pending_review trong phạm vi được giao, xem snapshot, nguồn, tệp và phạm vi đọc; duyệt công bố hoặc trả về kèm lý do. | Không sửa nội dung; không duyệt bài mình là Owner hoặc người gửi; không xử lý bài của Company khác. |
| **Tác giả (Author)** | Actor chính | Gửi duyệt bài nháp của mình, xem góp ý, sửa và gửi lại. | Không tự duyệt, kể cả khi có thêm role Reviewer. |
| **Quản trị tri thức (Knowledge Admin)** | Hỗ trợ | Cấu hình nhóm Reviewer, gán lại người duyệt. | Không bỏ qua quy tắc không tự duyệt và audit. |
| **Người đọc (Reader)** | Tác nhân bị cách ly | Đọc phiên bản đã công bố thuộc Group và Company của mình. | Không thấy bài chờ duyệt, snapshot hay ghi chú duyệt. |

---

## 2. Yêu cầu chức năng chi tiết

### 2.1. KNW-FR-02.1 — Gửi duyệt và chốt snapshot
* **Actor:** Author (là owner_id).
* **Tiền điều kiện:** Bài ở draft.

| Đầu vào | Kiểu Odoo 19 | Bắt buộc | Mô tả |
| :--- | :--- | :---: | :--- |
| article_id | Many2one | Có | Bài cần gửi |
| reviewer_id | Many2one('res.users') | Không | Người duyệt được chỉ định *(đề xuất)*; để trống thì mọi Reviewer cùng Company |
| submit_note | Text | Không | Ghi chú cho người duyệt |

* **Ràng buộc:**
  * **C13:** Chỉ owner_id được gửi bài draft của mình.
  * **C14:** Đủ thông tin tối thiểu: name, body, primary_topic_id (đang active), audience_group_ids, source_ref_ids.
  * **C15:** reviewer_id phải có role Reviewer, cùng Company và khác người gửi, khác owner_id.
  * **C16:** Mỗi bài chỉ có tối đa một phiên bản đang pending.
* **Đầu ra:** Tạo bản ghi erp.knowledge.version (snapshot, review_state = 'pending'), bài chuyển pending_review, tạo Activity cho người duyệt, ghi Audit.

### 2.2. KNW-FR-02.2 — Mở và rà soát phiên bản gửi duyệt
* **Actor:** Reviewer.
* **Đầu vào:** version_id đang pending.
* **Nội dung phải kiểm tra:**

| Nhóm | Câu hỏi rà soát |
| :--- | :--- |
| Nội dung | Đúng, đủ, trình bày rõ, không chứa dữ liệu nhạy cảm? |
| Nguồn | Có nguồn, đúng phiên bản, còn quyền sử dụng? |
| Phân loại | Primary Topic và Tag phù hợp? |
| Phạm vi quyền | audience_group_ids và company_id đúng đối tượng? |
| Tệp và liên kết | Người đọc có quyền với tệp và bài liên kết? Liên kết hỏng? |
| Bài từ AI | Các đoạn có source span khớp nguồn? Có cảnh báo thiếu dữ kiện? |

* **Ràng buộc:**
  * **C17:** Reviewer chỉ đọc nội dung; không write() vào body, name hay snapshot.
  * **C18:** Màn hình duyệt ghi nhớ version_id và version_lock tại lúc mở.
* **Đầu ra:** Hiển thị snapshot và kết quả kiểm tra để Reviewer quyết định.

### 2.3. KNW-FR-02.3 — Trả về bản nháp kèm góp ý
* **Đầu vào:** version_id, review_note.
* **Ràng buộc:**
  * **C19:** review_note bắt buộc, không chỉ gồm khoảng trắng.
  * **C20:** Chỉ trả được phiên bản đang pending, người trả đúng phạm vi.
* **Đầu ra:** Phiên bản thành returned, bài về draft, lưu người và thời điểm quyết định, thông báo tác giả.

### 2.4. KNW-FR-02.4 — Duyệt và công bố đúng phiên bản
* **Đầu vào:** version_id, expected_version_lock, review_note (tùy chọn).
* **Ràng buộc:**
  * **C21 (Không tự duyệt):** Người duyệt khác owner_id và submitted_by.
  * **C22 (Xung đột phiên bản):** expected_version_lock phải bằng version_lock hiện tại; phiên bản phải còn pending.
  * **C23 (Kiểm tra lại):** Tại lúc duyệt, kiểm tra lại quyền, Company, Topic, nguồn và tệp.
  * **C24 (Một hiệu lực):** Khóa hàng khi xử lý; bấm hai lần hoặc hai người cùng duyệt chỉ tạo một quyết định.
  * **C25 (Không đi tắt):** Chặn đổi state, current_version_id, review_state qua create()/write()/RPC/import.
* **Đầu ra:** Phiên bản approved; bài published; current_version_id trỏ đúng snapshot; ghi reviewer_id, reviewed_at, published_at; ghi Audit.
* **Chỉ mục:** Tìm kiếm chỉ lấy current_version_id của bài published. Cập nhật chỉ mục AI thuộc MF-06 (Pending), lỗi AI không được chặn công bố.

### 2.5. Quy tắc khi tác giả sửa sau khi gửi *(đề xuất)*
Tác giả được sửa, nhưng phiên bản đang chờ chuyển superseded, bài về draft, version_lock tăng và phải gửi lại. Mọi thay đổi name, body, nguồn, tệp, Topic, Tag, nhóm đọc đều tăng version_lock.

---

## 3. Sơ đồ thiết kế

### 3.1. Use Case Diagram

mermaid
flowchart LR
    Author(["Tác giả (Author)"])
    Reviewer(["Người duyệt (Reviewer)"])

    subgraph Sys["Knowledge — MF-02: Rà soát và duyệt công bố"]
        UC7(("UC-07: Gửi duyệt"))
        UC8(("UC-08: Mở và rà soát phiên bản"))
        UC9(("UC-09: Trả về kèm góp ý"))
        UC10(("UC-10: Duyệt và công bố"))
        UC11(("UC-11: Xem kết quả và lịch sử duyệt"))
    end

    Author --- UC7
    Author --- UC11
    Reviewer --- UC8
    Reviewer --- UC9
    Reviewer --- UC10
    Reviewer --- UC11


| Mã UC | Tên | Actor | Tiền điều kiện | Mô tả ngắn | Hậu điều kiện |
| :--- | :--- | :--- | :--- | :--- | :--- |
| UC-07 | Gửi duyệt | Tác giả | Bài draft, đủ thông tin | Chốt snapshot và gửi | pending_review |
| UC-08 | Rà soát phiên bản | Người duyệt | Có phiên bản pending | Kiểm tra nội dung, nguồn, quyền | Sẵn sàng quyết định |
| UC-09 | Trả về | Người duyệt | Phiên bản pending | Ghi lý do | Bài draft, phiên bản returned |
| UC-10 | Duyệt công bố | Người duyệt | Phiên bản pending, không tự duyệt | Công bố đúng snapshot | Bài published |
| UC-11 | Xem lịch sử duyệt | Tác giả, Người duyệt | Có quyền với bài | Xem ai quyết định, khi nào, lý do | Không đổi dữ liệu |

### 3.2. Sơ đồ luồng màn hình

mermaid
flowchart LR
    Menu["Phân hệ Knowledge"] --> Mine["Bài của tôi"]
    Menu --> Queue["Chờ tôi duyệt"]
    Mine --> Draft["Form bài nháp"]
    Draft --> Submit["Hộp thoại Gửi duyệt"]
    Queue --> Review["Màn hình rà soát snapshot"]
    Review --> Approve["Xác nhận công bố"]
    Review --> Return["Hộp thoại Trả về (bắt buộc lý do)"]
    Draft --> History["Tab Lịch sử duyệt"]
    Review --> History


### 3.3. Activity Diagram có phân làn

mermaid
flowchart TD
    subgraph L_Author["Làn: Tác giả"]
        A1(["Bắt đầu"]) --> A2["Bấm Gửi duyệt"]
        A3["Sửa bài theo lỗi hoặc góp ý"] --> A2
    end

    subgraph L_Server["Làn: Máy chủ Odoo 19"]
        S1{"Đủ thông tin và đúng quyền?"}
        S2["Chốt snapshot, chuyển Pending Review, báo Reviewer"]
        S3["Báo lỗi và Rollback"]
        S4{"Phiên bản còn khớp và hợp lệ?"}
        S5["Công bố, cập nhật current_version_id, ghi Audit"]
        S6["Báo xung đột, yêu cầu tải lại hoặc gửi lại"]
        S7["Chuyển về Draft, lưu lý do, ghi Audit"]
        S8(["Kết thúc"])
    end

    subgraph L_Reviewer["Làn: Người duyệt"]
        R1["Mở phiên bản và rà soát"]
        R2{"Đạt yêu cầu?"}
        R3["Nhập lý do trả về"]
        R4["Bấm Duyệt và công bố"]
    end

    A2 --> S1
    S1 -- "Không" --> S3
    S3 --> A3
    S1 -- "Có" --> S2
    S2 --> R1
    R1 --> R2
    R2 -- "Không đạt" --> R3
    R3 --> S7
    S7 --> A3
    R2 -- "Đạt" --> R4
    R4 --> S4
    S4 -- "Không" --> S6
    S4 -- "Có" --> S5
    S5 --> S8


### 3.4. Sơ đồ trạng thái

mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> PendingReview: Author gửi duyệt
    PendingReview --> Published: Reviewer duyệt
    PendingReview --> Draft: Reviewer trả về kèm lý do
    PendingReview --> Draft: Author sửa sau gửi
    Published --> Archived: MF-05


---

## 4. Luồng chính — Main Flow

* **Kích hoạt:** Tác giả gửi duyệt.
* **Tiền điều kiện:** Bài nháp đủ thông tin tối thiểu; có ít nhất một Reviewer hợp lệ.
* **Các bước:**
  1. Tác giả bấm **Gửi duyệt**, chọn người duyệt (nếu có).
  2. Máy chủ kiểm tra C13–C16, chốt snapshot, chuyển pending_review, tạo Activity.
  3. Reviewer mở mục **Chờ tôi duyệt** và mở phiên bản trình duyệt.
  4. Reviewer kiểm tra nội dung, nguồn, phân loại và phạm vi quyền.
  5. Reviewer ghi góp ý hoặc chấp nhận, rồi bấm **Duyệt và công bố**.
  6. Máy chủ kiểm tra C21–C24.
  7. Máy chủ chốt thời điểm công bố (published_at = thời điểm duyệt), công bố đúng snapshot, ghi Audit và thông báo tác giả.
* **Hậu điều kiện:** Bài có quyết định, có phiên bản công bố và truy được người quyết định.

**Luồng thay thế A1 — Trả về:** Tại bước 5, Reviewer chọn **Trả về**, nhập lý do; bài về draft; tác giả sửa và gửi lại thành phiên bản mới.

**Luồng thay thế A2 — Bản sửa của bài đã công bố (giao với MF-04):** Dùng lại bước gửi và duyệt ở trên. Trong lúc chờ, bài vẫn published và người đọc vẫn thấy current_version_id cũ; chỉ phiên bản mới ở trạng thái pending. Trả về thì bản cũ giữ nguyên.

---

## 5. Luồng ngoại lệ — Exception Flow

| Mã | Tình huống | Phát hiện | Phản hồi và trạng thái dữ liệu |
| :--- | :--- | :--- | :--- |
| EX-09 | Gửi duyệt thiếu nội dung, nguồn hoặc nhóm đọc | C14 | ValidationError nêu trường thiếu; giữ draft |
| EX-10 | Người không phải Owner gửi bài | C13 | AccessError |
| EX-11 | Gửi hai lần liên tiếp | C16, C24 | Lần sau nhận UserError; không tạo phiên bản trùng |
| EX-12 | Tự duyệt hoặc tự trả bài của mình | C21 | AccessError |
| EX-13 | Reviewer khác Company hoặc ngoài phạm vi | Record rule | AccessError, không lộ tiêu đề |
| EX-14 | Tác giả sửa sau khi Reviewer đã mở | C22 | UserError "phiên bản đã thay đổi"; không công bố |
| EX-15 | Trả về không có lý do | C19 | ValidationError |
| EX-16 | Hai Reviewer cùng quyết định | C24 | Một người thành công, người kia nhận thông báo đã xử lý |
| EX-17 | Nguồn, tệp hoặc Topic mất hiệu lực trước khi duyệt | C23 | Chặn công bố; Reviewer trả về kèm lý do |
| EX-18 | Gọi RPC đổi thẳng state = 'published' | C25 | AccessError; không đổi dữ liệu |
| EX-19 | Lỗi giữa chừng khi công bố | Transaction | Rollback toàn bộ; bài vẫn pending_review |
| EX-20 | Không còn Reviewer hợp lệ | C15 | Chặn gửi, báo liên hệ Knowledge Admin |

---

## 6. Thiết kế dữ liệu — 3 mức

### 6.1. Concept
Article, Version, Review Decision, User, Group, Company, Activity, Audit Message.

Trong MVP một cấp duyệt, Review Decision được lưu ngay trên Version, không tạo model riêng.

### 6.2. Logic (ERD)

mermaid
erDiagram
    ARTICLE ||--o{ VERSION : "có các phiên bản"
    ARTICLE |o--o| VERSION : "current_version_id"
    USER ||--o{ VERSION : "gửi duyệt (submitted_by)"
    USER |o--o{ VERSION : "quyết định (reviewer_id)"
    COMPANY ||--o{ ARTICLE : "sở hữu"
    ARTICLE }o--o{ GROUP : "nhóm được đọc"


### 6.3. Physical — erp.knowledge.version

| Tên trường | Kiểu Odoo 19 | Bắt buộc | Ràng buộc / Mặc định |
| :--- | :--- | :---: | :--- |
| article_id | Many2one('erp.knowledge.article') | Có | ondelete='restrict' |
| version_no | Integer | Có | UNIQUE(article_id, version_no) bằng models.Constraint |
| name, body, summary | Char, Html, Text | Theo bài | Bất biến sau khi tạo |
| source_snapshot | Json | Có | Nguồn kèm phiên bản |
| metadata_snapshot | Json | Có | Topic, Tag, nhóm đọc, tệp |
| base_version_lock | Integer | Có | version_lock lúc gửi |
| submitted_by, submitted_at | Many2one, Datetime | Có | Máy chủ tự gán |
| submit_note | Text | Không | — |
| review_state | Selection | Có | pending, approved, returned, superseded |
| reviewer_id | Many2one('res.users') | Khi có quyết định hoặc được chỉ định | C15, C21 |
| reviewed_at, review_note | Datetime, Text | Theo quyết định | review_note bắt buộc khi trả về |

**Bổ sung trên erp.knowledge.article:** published_at (Datetime). Kế thừa mail.thread, mail.activity.mixin.

**Method dự kiến:** action_submit_review(), action_approve_publish(version_id, expected_version_lock), action_return_draft(version_id, review_note).

**Lưu ý hiện thực:**
* Reviewer không có quyền ghi nội dung, nên method duyệt kiểm tra quyền trước, rồi mới dùng sudo() hẹp cho các trường trạng thái. README yêu cầu ghi lý do này trong PR.
* Người đọc phải đọc từ current_version_id, không đọc article.body, để bản nháp sửa đổi không bị lộ.
* Audit ghi vào chatter: actor, thời gian, version, trạng thái trước/sau, lý do. Cần nhóm xác nhận chatter đã đủ, vì quản trị viên có thể xóa message.

---

## 7. Tiêu chí nghiệm thu — Acceptance Criteria

| Mã AC | Kịch bản (Given – When – Then) | Liên kết |
| :--- | :--- | :--- |
| AC-MF02-01 | **Given** bài draft đủ thông tin; **When** Owner gửi duyệt; **Then** bài pending_review, có đúng 1 phiên bản pending. | C13–C16 |
| AC-MF02-02 | **Given** bài thiếu nguồn; **When** gửi duyệt; **Then** ValidationError, bài vẫn draft. | C14 |
| AC-MF02-03 | **Given** user vừa là Author vừa là Reviewer; **When** duyệt bài của mình qua nút hoặc RPC; **Then** AccessError. | C21 |
| AC-MF02-04 | **Given** Reviewer đã mở v1; **When** tác giả sửa rồi Reviewer bấm duyệt; **Then** báo xung đột, không công bố. | C22, KNW-RQ-CORE-02 |
| AC-MF02-05 | **Given** phiên bản pending; **When** trả về không lý do; **Then** bị chặn. Có lý do thì bài về draft. | C19 |
| AC-MF02-06 | **Given** phiên bản hợp lệ; **When** Reviewer duyệt; **Then** nội dung công bố trùng snapshot đã duyệt, truy được người và thời điểm. | KNW-AC-02 |
| AC-MF02-07 | **Given** bài pending_review; **When** Reader tìm kiếm, mở URL, search_read, Export hoặc tải tệp; **Then** không thấy bài. | G0-05 |
| AC-MF02-08 | **Given** hai Reviewer cùng mở; **When** cả hai quyết định; **Then** chỉ một quyết định được lưu. | C24 |
| AC-MF02-09 | **Given** user Company B; **When** gọi method duyệt bài Company A; **Then** AccessError. | G0-05 |
| AC-MF02-10 | **Given** bài v1 published có v2 đang chờ; **When** Reader mở; **Then** chỉ thấy v1. | MF-04 |

---

## 8. Điểm cần Leader chốt trước khi code

1. **Phạm vi Reviewer:** README ghi "trong phạm vi được giao" nhưng chưa định nghĩa. Tài liệu đề xuất reviewer_id, để trống thì mọi Reviewer cùng Company.
2. **Sửa sau khi gửi:** Cho sửa và hủy phiên bản chờ (mục 2.5), hay khóa bài khi pending_review?
3. **"Chốt thời điểm công bố":** MVP công bố ngay khi duyệt, chưa hẹn giờ.
4. **G0-05:** Thống nhất trạng thái giữa README và bảng tổng của G0.
5. **Ranh giới MF-04:** Ai hiện thực luồng A2.
6. **Đồng bộ với MF-01:** MF-01 cần tăng version_lock cho cả nguồn, tệp, phân loại và nhóm đọc.
