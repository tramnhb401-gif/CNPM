# MA TRẬN VAI TRÒ VÀ PHÂN QUYỀN — `erp_knowledge_student` (`PMP-130`)

* **Mã Jira:** `PMP-130` (Đề xuất quyền Article và workflow)
* **Đường dẫn nộp trên GitHub (`CNPM`):** `docs/02_design/role-permission-matrix.md`
* **Căn cứ:** `ADR-001-knowledge-native-or-custom.md` (Đã duyệt 26/12/2026), `G0_odoo19.md` (`G0-02`, `G0-03`, `G0-05`), `Knowledge/REQUIREMENTS.md`, `Knowledge/CUSTOMIZATION.md`, `README.md`.
* **Nền tảng:** Odoo 19.0 Community (`custom_addons/erp_knowledge_student`, `depends: ['base', 'mail']`).

---

## 1. Nguyên tắc phân quyền

1. **Quan hệ giữa User và Role là nhiều–nhiều (`n–n`):** Một tài khoản (`res.users`) có thể được gán nhiều nhóm quyền (`res.groups`) cùng lúc. Ví dụ: một trưởng bộ phận có thể vừa là `Author` vừa là `Reviewer`, nhưng hệ thống vẫn chặn không cho tự duyệt bài do chính mình tạo.
2. **Phạm vi kiểm soát dữ liệu (`Owner + Group + Company` theo `G0-05` & `ADR-001`):**
   * **Owner (`owner_id`):** Quản lý bản nháp (`Draft`) do mình tạo.
   * **Group (`audience_group_ids`):** Xác định nhóm phòng ban được phép đọc bài đã công bố (ví dụ: Nhân sự, Kế toán, Kỹ thuật).
   * **Company (`company_id`):** Mỗi bài thuộc một công ty, cách ly dữ liệu giữa các công ty theo chuẩn multi-company của Odoo (đáp ứng `G0-05` đã chốt ngày 27/12/2026). Chia sẻ liên công ty (Cross-company sharing) nằm ngoài phạm vi MVP, trừ khi có quyết định riêng.
3. **Kiểm tra quyền tại máy chủ (Server-side):**
   * Áp dụng đủ 3 lớp: ACL (`ir.model.access.csv`), Record Rules (`security/rules.xml`) và kiểm tra trong hàm Python.
   * Chặn đồng nhất trên giao diện web, đường dẫn trực tiếp (URL), gọi RPC, xuất file (Export), tải tệp đính kèm (`ir.attachment`), tìm kiếm và AI.
   * Liên kết bài viết hoặc tệp đính kèm không tự cấp quyền cho người đọc; không dùng `sudo()` để bỏ qua kiểm tra quyền; không gỡ cài đặt module (uninstall) để tạm ẩn tính năng.

---

## 2. Sơ đồ phân cấp 4 vai trò (Sơ đồ kế thừa nhóm quyền — Role Hierarchy)

```mermaid
flowchart BT
    R["Người đọc (Reader)"]
    A["Tác giả (Author)"]
    RV["Người duyệt (Reviewer)"]
    AD["Quản trị tri thức (Knowledge Admin)"]

    A -->|"Kế thừa quyền đọc"| R
    RV -->|"Kế thừa quyền đọc"| R
    AD -->|"Kế thừa quyền tác giả"| A
    AD -->|"Kế thừa quyền duyệt"| RV
```

| Nhóm kỹ thuật dự kiến (`res.groups`) | Vai trò | Phạm vi công việc chính |
| :--- | :--- | :--- |
| `erp_knowledge_student.group_knowledge_reader` | Người đọc (`Reader`) | Tìm kiếm, đọc bài đã công bố trong phạm vi `Group` và `Company` của mình; xem bản lịch sử được phép. |
| `erp_knowledge_student.group_knowledge_author` | Tác giả (`Author`) | Tạo bài nháp, chỉnh sửa bản nháp của mình, gửi duyệt, tạo bản cập nhật từ bài đã công bố. |
| `erp_knowledge_student.group_knowledge_reviewer` | Người duyệt (`Reviewer`) | Xem bài chờ duyệt, đối chiếu thay đổi (Diff), duyệt công bố (1 cấp) hoặc trả về kèm lý do. |
| `erp_knowledge_student.group_knowledge_admin` | Quản trị tri thức (`Knowledge Admin`) | Quản lý danh mục Chủ đề (`Topic`) và Thẻ (`Tag`), lưu trữ (`Archive`) và khôi phục phiên bản (`Restore`). |

---

## 3. Bảng phân quyền chi tiết theo nghiệp vụ

| STT | Chức năng / Thao tác | Reader | Author | Reviewer | Knowledge Admin | Ghi chú kiểm tra tại máy chủ |
| :---: | :--- | :---: | :---: | :---: | :---: | :--- |
| 1 | Đọc bài `Published` trong đúng Group và Company | Có | Có | Có | Có | Bài đã công bố, user thuộc nhóm được đọc và đúng công ty |
| 2 | Đọc bài `Published` ngoài Group hoặc khác Company | Không | Không | Không | Không | Chặn bằng Record Rule, trả lỗi `AccessError` |
| 3 | Tạo bài tri thức mới | Không | Có | Không | Có | Tự động khởi tạo ở trạng thái `Draft`, gán `owner_id` và `company_id` |
| 4 | Xem và sửa bài `Draft` của chính mình | Không | Có | Không | Có | Chỉ cho phép khi bài ở `Draft` và user là `owner_id` |
| 5 | Xem hoặc sửa bài `Draft` của người khác | Không | Không | Không | Không | Không cho phép Reviewer sửa ngầm bản nháp thay Author |
| 6 | Gửi duyệt bài (`Draft` sang `Pending Review`) | Không | Có | Không | Có | Chỉ chủ sở hữu bài được gửi khi đã đủ tiêu đề, chủ đề và nguồn |
| 7 | Xem bài `Pending Review` và so sánh Diff | Không | Chỉ bài mình | Có | Có | Reader không được truy cập bài chờ duyệt |
| 8 | Duyệt và công bố (`Pending Review` sang `Published`) | Không | Không | Có | Có | Người duyệt bắt buộc khác tác giả và nội dung chưa đổi lúc đang xem |
| 9 | Trả bài về nháp (`Pending Review` sang `Draft`) | Không | Không | Có | Có | Bắt buộc nhập lý do trả về (`review_reason`) |
| 10 | Sửa trực tiếp nội dung bài đang `Published` | Không | Không | Không | Không | Cấm sửa đè trực tiếp, phải tạo bản cập nhật mới theo `MF-04` |
| 11 | Tạo bản cập nhật (`New Revision`) từ bài `Published` | Không | Có | Có | Có | Bài gốc phải đang `Published` và nhập lý do tối thiểu 10 ký tự |
| 12 | Sửa hoặc xóa phiên bản lịch sử (`Historical`) | Không | Không | Không | Không | Khóa chỉ đọc vĩnh viễn ở máy chủ để giữ bằng chứng đối soát |
| 13 | Lưu trữ bài (`Published` sang `Archived`) | Không | Không | Không | Có | Ghi nhật ký Audit; loại bài khỏi tìm kiếm hiện hành và AI |
| 14 | Khôi phục phiên bản cũ (`Safe Restore`) | Không | Không | Không | Có | Tạo phiên bản mới (`v3`), không xóa `v2`, không khôi phục quyền cũ |
| 15 | Quản lý `Topic` và `Tag` | Không | Không | Không | Có | Ưu tiên ẩn (`active = False`) thay vì xóa cứng danh mục đã dùng |

---

## 4. Bảng đề xuất cấu hình ACL (`ir.model.access.csv`) & Record Rules

| Model | Reader (Đọc/Sửa/Tạo/Xóa) | Author (Đọc/Sửa/Tạo/Xóa) | Reviewer (Đọc/Sửa/Tạo/Xóa) | Admin (Đọc/Sửa/Tạo/Xóa) | Quy tắc Record Rule chính (`security/rules.xml`) |
| :--- | :---: | :---: | :---: | :---: | :--- |
| `erp.knowledge.article` | 1 / 0 / 0 / 0 | 1 / 1 / 1 / 0 | 1 / 1 / 0 / 0 | 1 / 1 / 1 / 0 | Tách dữ liệu theo `company_id`; Reader chỉ đọc `published` thuộc `audience_group_ids`; Author chỉ sửa `draft` của mình. |
| `erp.knowledge.version` | 1 / 0 / 0 / 0 | 1 / 1 / 1 / 0 | 1 / 1 / 0 / 0 | 1 / 1 / 1 / 0 | Tách theo `company_id`; chặn mọi thao tác sửa/xóa khi `state = 'historical'`. |
| `erp.knowledge.topic` | 1 / 0 / 0 / 0 | 1 / 0 / 0 / 0 | 1 / 0 / 0 / 0 | 1 / 1 / 1 / 0 | Chỉ cho chọn Topic có `active = True` khi tạo bài mới. |
| `erp.knowledge.tag` | 1 / 0 / 0 / 0 | 1 / 0 / 0 / 0 | 1 / 0 / 0 / 0 | 1 / 1 / 1 / 0 | Mọi vai trò đều xem được; chỉ Knowledge Admin được thêm/sửa/ẩn. |

*(Toàn bộ model nghiệp vụ tắt quyền xóa cứng `unlink = 0`, chỉ dùng cơ chế lưu trữ `Archive` để bảo toàn dữ liệu kiểm toán).*
