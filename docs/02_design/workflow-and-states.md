# THIẾT KẾ WORKFLOW VÀ TRẠNG THÁI — `erp_knowledge_student` (`PMP-130`)

* **Mã Jira:** `PMP-130` (Đề xuất quyền Article và workflow)
* **Đường dẫn nộp trên GitHub (`CNPM`):** `docs/02_design/workflow-and-states.md`
* **Căn cứ:** `G0_odoo19.md` (`G0-03` đã duyệt 26/12/2026, `G0-09`), `ADR-001`, `Knowledge/REQUIREMENTS.md` (Mục 4, 6, 12), `README.md` (Mục 7 và 11).

---

## 1. Quy trình duyệt một cấp (One-step Approval)

Nhóm thống nhất dùng quy trình duyệt một cấp: `Reviewer` vừa là người rà soát vừa là người công bố (không tách vai trò `Publisher` riêng trong MVP).

### 1.1. Sơ đồ trạng thái (State Machine Diagram) của Bài tri thức (`erp.knowledge.article`)

* **Loại sơ đồ:** Sơ đồ trạng thái (UML State Machine Diagram) — mô tả vòng đời của 1 bài tri thức từ lúc tạo nháp đến lúc lưu trữ.

```mermaid
stateDiagram-v2
    state "Nháp (Draft)" as Draft
    state "Chờ duyệt (Pending Review)" as Pending
    state "Đã công bố (Published)" as Published
    state "Đã lưu trữ (Archived)" as Archived

    [*] --> Draft : Tác giả tạo bài mới
    Draft --> Pending : Tác giả gửi duyệt kèm nguồn và snapshot
    Pending --> Draft : Người duyệt trả về kèm lý do
    Pending --> Published : Người duyệt chấp thuận công bố
    Published --> Published : Cập nhật bản mới hoặc khôi phục qua MF-04
    Published --> Archived : Quản trị tri thức lưu trữ bài
    Archived --> [*]
```

### 1.2. Sơ đồ trạng thái (State Machine Diagram) của Phiên bản bài (`erp.knowledge.version`)

* **Loại sơ đồ:** Sơ đồ trạng thái (UML State Machine Diagram) — mô tả vòng đời của từng bản chụp phiên bản (`v1`, `v2`, `v3`...) gắn với bài tri thức.

```mermaid
stateDiagram-v2
    state "Đề xuất (Proposed)" as Proposed
    state "Hiện hành (Current)" as Current
    state "Bị trả về (Rejected)" as Rejected
    state "Hết hiệu lực (Expired)" as Expired
    state "Lịch sử (Historical)" as Historical

    [*] --> Proposed : Tạo phiên bản mới khi gửi duyệt hoặc sửa bài
    Proposed --> Current : Người duyệt chấp thuận công bố
    Proposed --> Rejected : Người duyệt trả về kèm lý do
    Proposed --> Expired : Có bản mới hơn công bố hoặc nguồn thay đổi
    Current --> Historical : Bị thay thế bởi phiên bản mới hơn
    Historical --> [*]
```

---

## 2. Bảng chi tiết chuyển đổi trạng thái

| Trạng thái đầu | Hành động (Method dự kiến) | Trạng thái đích | Vai trò thực hiện | Điều kiện kiểm tra bắt buộc | Kết quả xử lý tại hệ thống |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *(Chưa có)* | `create()` | `draft` | Author, Admin | Tiêu đề 5–255 ký tự; Topic hợp lệ (tối đa 3 cấp); không tạo vòng lặp bài cha–con | Gán `owner_id`, `company_id`, `state = 'draft'`, `version_lock = 1`; ghi nhật ký Audit |
| `draft` | `action_submit()` | `pending_review` | Author (`owner_id`) | Đã có nội dung `body`, có nguồn tham khảo hợp lệ đúng phiên bản hiện hành | Chụp snapshot và mã băm `snapshot_hash` trên bảng `erp.knowledge.version`; ghi Audit |
| `pending_review` | `action_return()` | `draft` | Reviewer, Admin | Bắt buộc nhập lý do trả về (`review_reason`) | Chuyển bản đề xuất sang `rejected`; trả bài về `draft` cho Author tự sửa; ghi Audit |
| `pending_review` | `action_approve()` | `published` | Reviewer, Admin | Người duyệt khác tác giả; `snapshot_hash` khớp `reviewed_hash`; khớp `base_version_id` | Chuyển bản mới lên `current`; bản cũ (nếu có) về `historical`; các đề nghị cũ về `expired`; ghi Audit 6 trường |
| `published` | `action_create_revision()` | `published` (kèm bản `proposed`) | Author, Reviewer, Admin | Nhập lý do sửa tối thiểu 10 ký tự; nguồn tham khảo còn hiệu lực | Tạo bản `v(n+1)` ở trạng thái `proposed`; giữ nguyên `v(n)` cho người đọc sử dụng |
| `published` | `action_restore_version()` | `published` (lên `v3`) | Knowledge Admin | Chọn 1 bản `historical` (`v1`); nhập lý do khôi phục tối thiểu 10 ký tự | Tạo mới `v3` sao chép nội dung `v1`; `v2` về `historical`; giữ nguyên quyền Group/Company hiện tại; ghi Audit |
| `published` | `action_archive()` | `archived` | Knowledge Admin | Nhập lý do lưu trữ | Loại bài khỏi tìm kiếm hiện hành và AI; các liên kết tới bài hiển thị `unavailable`; ghi Audit |

---

## 3. Bảy quy tắc nghiệp vụ bắt buộc (Theo `G0-03` & `G0-09`)

1. Tác giả không được tự duyệt hoặc tự công bố bài do chính mình viết.
2. Người duyệt không tự ý sửa ngầm nội dung bản nháp thay tác giả; nếu chưa đạt phải trả về kèm lý do.
3. Khi gửi duyệt phải chốt rõ bản chụp (snapshot); nếu tác giả sửa sau khi người duyệt đã mở xem thì hệ thống phát hiện xung đột (`reviewed_hash`) và chặn duyệt.
4. Bài đã công bố (`Published`) không được sửa đè trực tiếp; mọi chỉnh sửa phải tạo phiên bản mới theo `MF-04` và đi qua duyệt lại.
5. Phiên bản lịch sử (`Historical`) là bất biến (chỉ đọc vĩnh viễn ở máy chủ, không sửa/xóa).
6. Khôi phục phiên bản cũ (`Restore`) luôn tạo phiên bản mới (`v3`), không xóa `v2` và không khôi phục quyền chia sẻ cũ đã bị thu hồi.
7. Mọi đầu ra của AI chỉ dừng ở mức đề xuất (`Proposal`) hoặc bản nháp (`Draft`), tuyệt đối không bỏ qua quy trình duyệt.

---

## 4. Yêu cầu ghi nhật ký kiểm toán (Audit Log — 6 trường bắt buộc)

Mọi hành động chuyển trạng thái, thay đổi quyền hoặc nguồn tham khảo phải lưu đủ 6 thông tin:
1. Người thực hiện (`actor`)
2. Thời điểm thực hiện (`timestamp`)
3. Bản ghi bị tác động (`record`: bài viết / phiên bản)
4. Hành động (`action`: tạo, gửi duyệt, duyệt, trả về, khôi phục, lưu trữ)
5. Trạng thái / phiên bản trước và sau (`before – after`)
6. Lý do thực hiện (`reason`)
