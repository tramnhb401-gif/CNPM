# ĐẶC TẢ PHÂN HỆ — `MF-04`: QUẢN LÝ PHIÊN BẢN BÀI TRI THỨC (`PMP-88`)

* **Mã Jira:** `PMP-88` (gồm 5 subtask: `PMP-89`, `PMP-90`, `PMP-91`, `PMP-92`, `PMP-93`)
* **Đường dẫn nộp trên GitHub (`CNPM`):** `docs/01_requirements/MF-04_Article_Version_Spec.md`
* **Mã truy vết:** `KNW-FR-04` → `KNW-MF-04` → `KNW-RQ-CORE-04` → `KNW-AC-04`
* **Căn cứ:** `ADR-001`, `G0_odoo19.md` (`G0-02`, `G0-03`, `G0-05`, `G0-09`), `Knowledge/REQUIREMENTS.md`, `Knowledge/EXAMPLES.md`, `README.md`.

---

## 1. Phân tích yêu cầu Version History (`PMP-89`)

### 1.1. Mục tiêu nghiệp vụ
Khi quy trình hoặc chính sách doanh nghiệp thay đổi, bài tri thức cần cập nhật qua quy trình duyệt 1 cấp (**One-step Approval**) mà vẫn đảm bảo:
1. Không làm gián đoạn người đọc đang dùng phiên bản hiện hành (`v1`).
2. Giữ nguyên vẹn toàn bộ phiên bản cũ ở dạng chỉ đọc bất biến để đối soát và kiểm toán (`KNW-AC-04`).
3. Truy vết được nguồn tham khảo của từng phiên bản và không làm lộ lại quyền cũ khi khôi phục (`KNW-RQ-CORE-04`).

### 1.2. Từ điển dữ liệu bảng `erp.knowledge.version` (Chỉ thêm mới — Append-only)

| Tên trường | Kiểu Odoo 19 | Bắt buộc | Ràng buộc (`models.Constraint`) | Mô tả |
| :--- | :--- | :---: | :--- | :--- |
| `article_id` | `fields.Many2one('erp.knowledge.article')` | Có | `ondelete='restrict'` | Bài tri thức gốc |
| `version_number` | `fields.Integer` | Có | `UNIQUE(article_id, version_number)` và `CHECK(version_number > 0)` | Số phiên bản tăng dần (`1, 2, 3...`) |
| `state` | `fields.Selection` | Có | `proposed`, `current`, `historical`, `rejected`, `expired` | Trạng thái vòng đời phiên bản |
| `snapshot_content` | `fields.Html` | Có | Bật `sanitize=True` | Ảnh chụp toàn văn nội dung bài tại phiên bản này |
| `snapshot_hash` | `fields.Char` | Có | Mã băm SHA-256 của nội dung | Kiểm tra chống sửa ngầm khi duyệt (Optimistic Lock) |
| `source_version_snapshot` | `fields.Text` / `Json` | Có | — | Ảnh chụp nguồn tham khảo và phiên bản nguồn lúc tạo |
| `author_id` | `fields.Many2one('res.users')` | Có | Mặc định `env.user` | Người tạo đề xuất phiên bản |
| `company_id` | `fields.Many2one('res.company')` | Có | Cùng `article_id.company_id` | Cách ly multi-company (`G0-05`) |
| `reason` | `fields.Text` | Có | Tối thiểu 10 ký tự | Lý do cập nhật hoặc khôi phục |
| `base_version_id` | `fields.Many2one('erp.knowledge.version')` | Không | Trỏ về `current_version_id` lúc tạo | Phiên bản nền dùng để so sánh Diff và chống xung đột |
| `replaced_by_id` | `fields.Many2one('erp.knowledge.version')` | Không | Gán khi có bản mới thay thế | Chuỗi truy vết thay thế (`v1 → v2 → v3`) |
| `reviewed_by_id` | `fields.Many2one('res.users')` | Không | Khác `author_id` | Người duyệt hoặc trả về |
| `reviewed_at` | `fields.Datetime` | Không | — | Thời điểm quyết định |

### 1.3. Ba nguyên tắc bất biến
* Bản `historical` bị khóa sửa (`write`) và khóa xóa (`unlink`) vĩnh viễn ở máy chủ.
* Liên kết trích dẫn (citation) cũ trỏ tới `v1` luôn mở đúng nội dung `v1`, không tự đổi sang `v2`/`v3`.
* Mọi thao tác trên phiên bản đều ghi đủ **Audit 6 trường**.

---

## 2. Xác định thời điểm tạo Version (`PMP-90`)

Hệ thống chỉ tạo bản ghi mới trên `erp.knowledge.version` tại **3 mốc nghiệp vụ chính thức** (không tạo bản ghi rác mỗi khi tác giả bấm Save bản nháp):

| STT | Sự kiện nghiệp vụ | Có tạo bản ghi `version` mới không? | Chi tiết xử lý |
| :---: | :--- | :---: | :--- |
| 1 | Tác giả bấm Lưu (`Save`) nhiều lần khi bài mới ở `Draft` | Không | Chỉ cập nhật `body` trên `erp.knowledge.article` và tăng `version_lock`. |
| 2 | **Mốc 1:** Tác giả bấm Gửi duyệt (`Submit`) bài mới lần đầu | Có (tạo `v1`) | Tạo `v1` (`proposed`), chụp `snapshot_content` & `snapshot_hash`. Khi Reviewer duyệt → `v1` lên `current`. |
| 3 | **Mốc 2:** Tác giả bấm Tạo bản cập nhật (`New Revision`) từ bài đang `Published (v1)` | Có (tạo `v2`) | Tạo `v2` (`proposed`, `base_version_id = v1`). Trong lúc chờ duyệt, `v1` vẫn là `current`. Khi duyệt → `v2` lên `current`, `v1` về `historical`. |
| 4 | **Mốc 3:** Quản trị tri thức bấm Khôi phục (`Restore`) từ `v1` khi đang ở `v2` (`G0-09`) | Có (tạo `v3`) | Tạo mới `v3` (`current`) sao chép nội dung `v1`, chuyển `v2` về `historical`. Không xóa `v2`, không sửa `v1`. |
| 5 | Người duyệt bấm Trả về (`Return`) hoặc có bản khác công bố chen ngang | Không | Chuyển bản đề xuất hiện có sang `rejected` hoặc `expired`. |

### Sơ đồ chuỗi phiên bản (Version Lineage — `v1 → v2 → v3`)

```mermaid
flowchart LR
    V1["Phiên bản v1 (Lịch sử)"] -->|"Tác giả cập nhật và Người duyệt công bố"| V2["Phiên bản v2 (Lịch sử)"]
    V2 -->|"Quản trị tri thức khôi phục từ v1"| V3["Phiên bản v3 (Hiện hành)"]
    V1 -.->|"Sao chép nội dung, giữ nguyên quyền hiện tại"| V3
```

---

## 3. Xác định cách xem Version cũ (`PMP-91`)

1. **Tab Lịch sử phiên bản trên form bài viết:** Hiển thị danh sách chuẩn `<list>` Odoo 19 theo thứ tự mới nhất đến cũ nhất gồm: số phiên bản, trạng thái (`Hiện hành`, `Lịch sử`, `Đề xuất`), tác giả, thời gian tạo, người duyệt và lý do thay đổi.
2. **Chức năng So sánh thay đổi (Diff):** Cho phép chọn 2 phiên bản (mặc định so bản đề xuất với bản hiện hành) để tô màu phần thêm mới và phần bị xóa kèm thông tin người sửa và lý do.
3. **Chế độ xem bản lịch sử (Chỉ đọc + Cảnh báo):** Khi mở `v1` từ tab lịch sử hoặc đường dẫn trích dẫn cũ, giao diện khóa chỉnh sửa và hiển thị thanh thông báo: *"Đang xem phiên bản lịch sử `v1` — Đã được thay thế bởi bản hiện hành `v3`."*
4. **Kiểm tra quyền hiện hành khi xem bản cũ:** Người dùng muốn mở `v1` phải còn thuộc `audience_group_ids` và đúng `company_id` hiện tại của bài viết; nếu đã bị rút quyền thì máy chủ chặn (`AccessError`).

---

## 4. Xác định quy tắc sửa Article đã Published (`PMP-92`)

| Mã quy tắc | Tên quy tắc | Quy định thực thi tại máy chủ |
| :---: | :--- | :--- |
| `R01` | Cấm sửa đè bài đã công bố | Chặn mọi thao tác sửa trực tiếp `body` trên bài `published`/`archived` (`UserError`); muốn sửa bài `published` phải tạo `New Revision`. |
| `R02` | Không gián đoạn người đọc | Trong lúc `v2` đang chờ duyệt, `article.current_version_id` vẫn trỏ tới `v1` để người đọc sử dụng bình thường. |
| `R03` | Bắt buộc lý do và nguồn hợp lệ | Lý do thay đổi tối thiểu 10 ký tự; nếu nguồn tham chiếu lỗi thời (`POLICY-A` bản `v1` trong khi `current_version = 2` theo `EXAMPLES.md`) thì chặn công bố. |
| `R04` | Duyệt 1 cấp và cấm tự duyệt | Tác giả tạo `v2` không được tự duyệt (`author_id != env.user`); người duyệt không sửa ngầm `v2` thay tác giả. |
| `R05` | Chống xung đột đồng thời | Khi người duyệt mở xem `v2`, lưu `reviewed_hash`. Lúc bấm duyệt, nếu `v2` đã bị sửa hoặc `base_version_id != current_version_id` thì từ chối duyệt (`UserError`). |
| `R06` | Hết hiệu lực đề nghị cũ | Khi `v2` lên `current`, mọi yêu cầu duyệt treo hoặc đề xuất AI cũ đang bám `v1` tự chuyển sang `expired`. |
| `R07` | Khôi phục an toàn (`G0-09`) | Chỉ `Knowledge Admin` được khôi phục; tạo mới `v3` (không xóa `v2`); giữ nguyên quyền `Group`/`Company` hiện hành, không khôi phục quyền cũ đã bị thu hồi ở `v1`. |

---

## 5. Sơ đồ thiết kế, Main Flow và Exception Flow (`PMP-93`)

### 5.1. Sơ đồ ca sử dụng (Use Case Diagram — `MF-04`)

```mermaid
flowchart LR
    Author(["Tác giả (Author)"])
    Reviewer(["Người duyệt (Reviewer)"])
    Reader(["Người đọc (Reader)"])
    Admin(["Quản trị tri thức (Knowledge Admin)"])

    subgraph Sys["Hệ thống Knowledge — MF-04: Quản lý phiên bản bài viết"]
        UC1(("UC-07: Tạo bản cập nhật từ bài đã công bố"))
        UC2(("UC-08: Xem danh sách lịch sử phiên bản"))
        UC3(("UC-09: Đối chiếu thay đổi (Diff)"))
        UC4(("UC-10: Duyệt hoặc Trả về bản cập nhật"))
        UC5(("UC-11: Khôi phục phiên bản cũ an toàn"))
    end

    Author --- UC1
    Author --- UC2
    Author --- UC3
    Reviewer --- UC2
    Reviewer --- UC3
    Reviewer --- UC4
    Reader --- UC2
    Admin --- UC2
    Admin --- UC3
    Admin --- UC5
```

### 5.2. Sơ đồ luồng màn hình Web (Web Application Screen Flow — `MF-04`)
* **Mục đích:** Bổ sung nhánh màn hình quản lý phiên bản của `MF-04` để Leader ghép liền với nhánh `MF-01` vào sơ đồ Screen Flow toàn ứng dụng.

```mermaid
flowchart LR
    Menu["Phân hệ Knowledge"] --> PubList["Danh sách bài đã công bố"]
    PubList --> PubDetail["Chi tiết bài hiện hành (v1)"]

    PubDetail --> NewRev["Tạo bản cập nhật mới (Form v2)"]
    PubDetail --> HistTab["Tab Lịch sử phiên bản (List View)"]

    NewRev --> SubmitRev["Gửi duyệt phiên bản v2"]
    SubmitRev --> ReviewScreen["Màn hình Rà soát và So sánh Diff (Reviewer)"]
    ReviewScreen --> ApproveAct["Duyệt công bố (v2 lên Hiện hành)"]
    ReviewScreen --> ReturnAct["Trả về kèm lý do (v2 sang Bị trả về)"]

    HistTab --> OldView["Xem chi tiết bản cũ (Chỉ đọc + Banner)"]
    HistTab --> DiffView["So sánh 2 phiên bản (Diff View)"]
    HistTab --> RestoreModal["Hộp thoại Khôi phục an toàn (Admin tạo v3)"]
```

### 5.3. Sơ đồ hoạt động có phân làn (Activity Diagram with Swimlane — `MF-04`)

```mermaid
flowchart TD
    subgraph S_Author["Làn: Tác giả / Quản trị tri thức"]
        A1(["Bắt đầu cập nhật"]) --> A2["Mở bài đã công bố (v1) và bấm Tạo bản cập nhật"]
        A2 --> A3["Sửa nội dung, đồng bộ nguồn, nhập lý do và bấm Gửi duyệt"]
        AD1(["Bắt đầu khôi phục"]) --> AD2["Quản trị tri thức chọn bản v1 và nhập lý do khôi phục"]
    end

    subgraph S_Reviewer["Làn: Người duyệt (Reviewer)"]
        R1["Mở bản đề xuất v2, xem so sánh Diff và kiểm tra nguồn"]
        R2{"Nội dung đạt yêu cầu?"}
        R3["Bấm Trả về và nhập lý do"]
        R4["Bấm Duyệt công bố (1 cấp)"]
    end

    subgraph S_Server["Làn: Máy chủ Odoo 19 (Server)"]
        SV1["Kiểm tra bài đã công bố, lý do từ 10 ký tự và nguồn hợp lệ"]
        SV2["Tạo v2 (Đề xuất), chụp mã băm và giữ nguyên v1 là Hiện hành"]
        SV3["Chuyển v2 sang Bị trả về và ghi Audit"]
        SV4{"Kiểm tra người duyệt khác tác giả, khớp bản nền và khớp mã băm?"}
        SV5["Báo lỗi xung đột hoặc AccessError và Rollback"]
        SV6["Đưa v2 lên Hiện hành, v1 về Lịch sử, đề nghị cũ hết hiệu lực và ghi Audit"]
        SV7["Kiểm tra quyền Admin, tạo v3 từ nội dung v1, giữ nguyên quyền hiện tại và ghi Audit"]
        SV8(["Kết thúc"])
    end

    A3 --> SV1
    SV1 --> SV2
    SV2 --> R1
    R1 --> R2
    R2 -- "Không đạt" --> R3
    R3 --> SV3
    SV3 --> SV8
    R2 -- "Đạt" --> R4
    R4 --> SV4
    SV4 -- "Không hợp lệ" --> SV5
    SV5 --> SV8
    SV4 -- "Hợp lệ" --> SV6
    SV6 --> SV8

    AD2 --> SV7
    SV7 --> SV8
```

### 5.4. Luồng chính (Main Flow)
* **Luồng 1 — Cập nhật và duyệt bản mới (`v1 → v2`):**
  1. Tác giả mở bài đang `Published` (`v1`), bấm **Tạo bản cập nhật**.
  2. Tác giả chỉnh sửa nội dung, cập nhật nguồn tham khảo, nhập lý do thay đổi (tối thiểu 10 ký tự) và bấm **Gửi duyệt**.
  3. Máy chủ tạo bản `v2` (`proposed`), chụp `snapshot_hash`, giữ nguyên `v1` phục vụ người đọc, ghi Audit.
  4. Người duyệt mở `v2` (máy chủ lưu `reviewed_hash`), xem so sánh **Diff** giữa `v1` và `v2`, kiểm tra nguồn và phạm vi quyền.
  5. Người duyệt bấm **Duyệt công bố**; máy chủ xác minh người duyệt khác tác giả, khớp `base_version_id` và `reviewed_hash` → đưa `v2` lên `current`, chuyển `v1` về `historical` (`replaced_by_id = v2`), chuyển đề nghị/AI proposal cũ bám `v1` sang `expired`, ghi Audit 6 trường.
* **Luồng 2 — Khôi phục phiên bản cũ an toàn (`v1 → v3`):**
  1. Quản trị tri thức mở tab Lịch sử của bài đang ở `v2`, chọn `v1`, bấm **Khôi phục** và nhập lý do (tối thiểu 10 ký tự).
  2. Máy chủ tạo bản mới **`v3`** sao chép nội dung `v1`, chuyển `v2` sang `historical`, cập nhật bản hiện hành là `v3`, **giữ nguyên `audience_group_ids` và `company_id` hiện tại**, ghi Audit 6 trường.

### 5.5. Luồng ngoại lệ (Exception Flow)

| Mã | Tình huống ngoại lệ | Phản hồi của máy chủ và trạng thái dữ liệu |
| :--- | :--- | :--- |
| `EX-04-01` | Tạo bản cập nhật cho bài đang `Archived`, hoặc sửa trực tiếp `body` bài `Published` | Trả `UserError`; không thay đổi DB. |
| `EX-04-02` | Thiếu lý do (`< 10` ký tự) hoặc nguồn tham chiếu lỗi thời (`POLICY-A v1` so với `v2`) | Trả `ValidationError`; chặn gửi duyệt/công bố. |
| `EX-04-03` | Tác giả tự bấm duyệt bản `v2` do chính mình tạo | Trả `AccessError`. |
| `EX-04-04` | Xung đột đồng thời (bản `v2` bị sửa lúc người duyệt đang xem, hoặc có bản khác công bố chen ngang) | Lệch `reviewed_hash` hoặc `base_version_id` → trả `UserError`, rollback giao dịch. |
| `EX-04-05` | Gọi RPC sửa (`write`) hoặc xóa (`unlink`) bản ghi `v1` đang ở `historical` | Trả `UserError` / `AccessError`; `v1` giữ nguyên bất biến. |
| `EX-04-06` | Tài khoản không phải Admin gọi khôi phục, hoặc người đã bị rút khỏi Group/Company mở link `v1` cũ | Trả `AccessError`; không lộ nội dung cũ. |
