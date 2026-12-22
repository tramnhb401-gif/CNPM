# KNW-FR-02: Rà soát và duyệt công bố bài

- **Jira:** PMP-41
- **Phân hệ:** Knowledge, add-on `erp_knowledge_student` (Odoo 19.0 Community, PostgreSQL 15)
- **Truy vết:** KNW-FR-02 → KNW-MF-02 → KNW-RQ-CORE-02 → KNW-AC-02
- **Nguồn:** `REQUIREMENTS.md` (mục 4, 5, 6, 8, 12), bảng quy ước tên của nhóm
- **Trạng thái tài liệu:** bóc tách yêu cầu để thiết kế. Chưa có code, chưa kiểm chứng trên Odoo.

> **Quy ước đọc:** mục ghi **"Đề bài"** lấy từ tài liệu của thầy. Mục ghi **"Đề xuất"** là đề xuất để nhóm chốt ở G0, **không phải yêu cầu của thầy**.

## 1. Thông tin chung

| Mục | Nội dung |
|---|---|
| Yêu cầu | Hệ thống phải hỗ trợ rà soát và duyệt công bố bài |
| Kết quả mong đợi | Bài có quyết định và có phiên bản được công bố |
| Tác nhân chính | Người duyệt (`group_editor`) |
| Tác nhân phụ | Tác giả (`group_author`) |
| Kích hoạt | Tác giả gửi duyệt |
| Tiền điều kiện | Bài nháp đã đủ thông tin tối thiểu |
| Hậu điều kiện | Bài có quyết định duyệt, có phiên bản được công bố, truy được người quyết định |

## 2. Luồng chính (Đề bài)

1. Người duyệt mở **phiên bản được trình duyệt** (bản snapshot lúc tác giả gửi).
2. Kiểm tra nội dung, nguồn và phạm vi quyền.
3. Ghi góp ý hoặc chấp nhận.
4. Chốt thời điểm công bố.
5. Công bố **đúng phiên bản đã duyệt**, cập nhật chỉ mục được phép.

## 3. Nhánh thay thế và ngoại lệ

| Tình huống | Hệ thống xử lý | Nguồn |
|---|---|---|
| Tác giả sửa sau khi gửi | Phải trình bản mới; phát hiện **xung đột phiên bản**, không công bố bản chưa review | Đề bài |
| Không đạt | Trả về nháp kèm góp ý | Đề bài |
| Thiếu thông tin tối thiểu khi gửi | Báo thiếu, bài vẫn ở `draft` | Đề xuất |
| Hai người duyệt cùng một bài | Chỉ người đến trước có hiệu lực, người sau nhận thông báo đã xử lý | Đề xuất (theo yêu cầu "hai người xử lý cùng hồ sơ") |
| Bấm duyệt hai lần (mạng chậm) | Chỉ tính một lần (chống trùng) | Đề bài (idempotency) |
| Người duyệt mất quyền giữa chừng | Kiểm tra lại quyền lúc công bố, chặn nếu không còn quyền | Đề xuất |

## 4. Quy tắc nghiệp vụ

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-01 | Nội dung công bố phải chỉ rõ **người chịu trách nhiệm** và **phiên bản** | Đề bài |
| BR-02 | Bản nháp và ghi chú biên tập **không hiện** cho người chỉ có quyền đọc | Đề bài |
| BR-03 | Liên kết tới bài hoặc file khác **không tự cấp quyền** cho người đọc | Đề bài |
| BR-04 | Bản công bố phải **đúng bản đã duyệt** | AC-02 |
| BR-05 | Hành động nhạy cảm phải ghi người thao tác, thời điểm, trạng thái trước và sau, lý do | Đề bài (truy vết) |
| BR-06 | Sửa đồng thời phải bị phát hiện bằng so sánh số phiên bản (expected version) | Đề bài (RQ-CORE-02) |

## 5. Dữ liệu và trạng thái

**Vòng đời bài (Đề bài):** `draft` → `pending_review` → `published`, nhánh từ chối quay về `draft`.
**Vòng đời phiên bản (Đề bài):** `proposed` → `approved` → `current` → `historical`.

| Chuyển trạng thái | Ai thực hiện | Điều kiện | Nguồn |
|---|---|---|---|
| `draft` → `pending_review` | Tác giả | Đủ thông tin tối thiểu | Đề bài |
| `pending_review` → `published` | Người duyệt | Chấp nhận **và** bản chưa bị sửa sau khi gửi | Đề bài |
| `pending_review` → `draft` | Người duyệt | Từ chối kèm lý do | Đề bài |
| `draft` → `published` | **Bị cấm** | Không được bỏ qua bước duyệt | Suy ra từ vòng đời |

**Dữ liệu cần dùng (theo bảng model của nhóm):**

| Model | Field liên quan FR-02 |
|---|---|
| `erp.knowledge.article` | `state`, `reviewer_id`, `current_version_id`, `published_at`, `version_lock` |
| `erp.knowledge.article.version` | `state`, `body_snapshot`, `change_reason`, `editor_id`, `approved_by`, `approved_at` |

Cần thêm chỗ lưu **lý do và nội dung góp ý** khi từ chối (đề xuất: ghi vào chatter của `mail.thread` hoặc field riêng, nhóm chốt ở PMP-34).

## 6. Phân quyền

| Hành động | Người đọc | Tác giả | Người duyệt |
|---|---|---|---|
| Gửi duyệt bài của mình | Không | Có | Có |
| Duyệt, từ chối, công bố | Không | Không | Có |
| Xem bài `pending_review` | Không | Bài của mình | Có |

Quyền kiểm tra ở **server**, kể cả mở URL trực tiếp, gọi RPC, xuất file (Đề bài). Chi tiết ACL và record rule thuộc PMP-35.

## 7. Liên hệ với các luồng khác

| Luồng | Quan hệ |
|---|---|
| MF-01 | Cung cấp bản nháp đầu vào |
| MF-04 | Bản sửa dùng lại chính quy trình duyệt này |
| MF-05 | Sau khi công bố, cập nhật chỉ mục |
| KNW-AI-02 | Bài nháp do AI sinh phải qua duyệt này mới được công bố |

