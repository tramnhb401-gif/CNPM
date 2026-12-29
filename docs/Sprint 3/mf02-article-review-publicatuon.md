# MF-02 — Article Review & Publication Specification

## 1. Document Information

| Field | Value |
|---|---|
| Main Flow | KNW-MF-02 |
| Jira | PMP-156 |
| Project | Odoo 19 Custom Knowledge |
| Owner | Trâm |
| Status | Proposed |
| Reviewer | PENDING_VERIFY |
| Review date | PENDING_VERIFY |

## 2. Objective

Thiết kế quy trình rà soát và duyệt công bố
bài tri thức trên Odoo 19.

Bài được công bố phải đúng phiên bản đã được
người duyệt xác nhận.

Quyết định duyệt hoặc trả bài phải có lịch sử
người thực hiện và thời điểm.

## 3. Requirement Traceability

| Requirement | Nội dung |
|---|---|
| KNW-FR-02 | Hệ thống hỗ trợ rà soát và duyệt công bố bài |
| KNW-MF-02 | Quy trình tác giả gửi và người duyệt xem xét |
| KNW-RQ-CORE-02 | Phiên bản gửi duyệt, người duyệt và phạm vi công bố |
| KNW-AC-02 | Bản công bố đúng bản đã duyệt và truy được người quyết định |

Source:
Knowledge/REQUIREMENTS.md

Traceability:
docs/G0/PMP-35-RTM.md

## 3. Requirement Traceability

| Requirement | Nội dung |
|---|---|
| KNW-FR-02 | Hệ thống hỗ trợ rà soát và duyệt công bố bài |
| KNW-MF-02 | Quy trình tác giả gửi và người duyệt xem xét |
| KNW-RQ-CORE-02 | Phiên bản gửi duyệt, người duyệt và phạm vi công bố |
| KNW-AC-02 | Bản công bố đúng bản đã duyệt và truy được người quyết định |

Source:
Knowledge/REQUIREMENTS.md

Traceability:
docs/G0/PMP-35-RTM.md

## 4. Actors

| Role | Responsibility |
|---|---|
| Author | Soạn bài, gửi duyệt, sửa bài bị trả |
| Reviewer | Xem xét, duyệt hoặc trả lại bài |
| Reader | Đọc bài đã được công bố trong phạm vi |
| Knowledge Admin | Quản lý cấu hình và danh mục Knowledge |

## Business Rules

- Một người có thể có nhiều vai trò.
- Author không tự duyệt bài mình soạn.
- Reviewer duyệt đúng phiên bản đã xem.
- Reviewer trả bài phải ghi lý do.
- AI không tự công bố bài.

## 5. Workflow

Workflow type: One-step Approval

```text
Draft
  |
  | Submit
  v
Pending Review
  |
  +---- Return + Reason ----> Draft
  |
  | Approve
  v
Published
  |
  | Archive
  v
Archived
```

### Rules

- Author tạo bài ở Draft.
- Author gửi bài sang Pending Review.
- Reviewer duyệt đúng phiên bản được gửi.
- Reviewer có thể trả bài về Draft kèm lý do.
- Bài Published muốn sửa phải tạo revision mới.
- AI chỉ tạo Proposal hoặc Draft.

## 6. State Transition

| Action | From | To | Actor |
|---|---|---|---|
| Create | None | Draft | Author |
| Submit | Draft | Pending Review | Author |
| Approve | Pending Review | Published | Reviewer |
| Return | Pending Review | Draft | Reviewer |
| Archive | Published | Archived | Người được giao |

### Conditions

- Submit cần có nội dung bắt buộc.
- Approve cần đúng phiên bản đã gửi.
- Return cần có lý do.
- Không tự duyệt bài mình.
- Sửa bài đã Published tạo revision mới.

## 7. Main Flow

### Preconditions

- Article tồn tại ở Draft.
- Nội dung bắt buộc đã hoàn thành.
- Author có phạm vi làm việc phù hợp.

### Steps

1. Author hoàn thành bài nháp.
2. Author gửi duyệt.
3. Hệ thống ghi nhận phiên bản gửi.
4. Reviewer mở phiên bản đó.
5. Reviewer xem nội dung, nguồn và phạm vi công bố.
6. Reviewer đồng ý.
7. Hệ thống xác nhận phiên bản vẫn còn hợp lệ.
8. Hệ thống công bố đúng phiên bản đã duyệt.
9. Hệ thống lưu người duyệt và thời điểm.
10. Bài được tìm thấy trong phạm vi công bố.

### Postconditions

- Article được Published.
- Có phiên bản được duyệt.
- Có quyết định và thời điểm duyệt.

## 8. Alternative Flows

### AF-01 — Return

1. Reviewer nhận thấy bài chưa đạt.
2. Reviewer nhập lý do trả bài.
3. Bài quay về Draft.
4. Author chỉnh sửa và gửi lại.

### AF-02 — Version Conflict

1. Author gửi phiên bản v1.
2. Reviewer mở v1.
3. Author thay đổi nội dung thành v2.
4. Hệ thống phát hiện phiên bản đã thay đổi.
5. Không công bố v2 bằng quyết định duyệt v1.
6. Author gửi lại phiên bản mới.

### AF-03 — Self Approval

1. Author cố duyệt bài do mình soạn.
2. Thao tác bị từ chối theo policy.
3. Bài không được công bố.

### AF-04 — Incomplete Draft

1. Author gửi bài thiếu thông tin bắt buộc.
2. Hệ thống thông báo thông tin còn thiếu.
3. Bài vẫn ở Draft.

## 9. Data Contract

| Data | Meaning | Status |
|---|---|---|
| Article | Bài tri thức | Proposed |
| Submitted revision | Phiên bản gửi duyệt | Proposed |
| Author | Người soạn | Proposed |
| Reviewer | Người duyệt | Proposed |
| Review decision | Kết quả duyệt | Proposed |
| Review reason | Lý do trả bài | Proposed |
| Reviewed time | Thời điểm quyết định | Proposed |
| Company | Đơn vị sở hữu bài | Proposed |
| Audience group | Nhóm người đọc | Proposed |

### Proposed Odoo Model

- erp.knowledge.article
- erp.knowledge.version

### Module

erp_knowledge_student

### Dependencies

- base
- mail

### Verification

Tên field, method và XML ID cụ thể:
PENDING_VERIFY

## 10. Acceptance Criteria

| ID | Scenario | Expected Result |
|---|---|---|
| MF02-AC01 | Gửi Draft hợp lệ | Pending Review |
| MF02-AC02 | Reviewer duyệt | Published đúng phiên bản |
| MF02-AC03 | Reviewer trả bài | Draft và có lý do |
| MF02-AC04 | Author tự duyệt | Không được công bố |
| MF02-AC05 | Bài đổi sau khi gửi | Yêu cầu duyệt lại |
| MF02-AC06 | Bài thiếu dữ liệu | Không chuyển sang Review |
| MF02-AC07 | Xem lịch sử quyết định | Có người và thời điểm duyệt |

Main acceptance requirement:
KNW-AC-02

Bản công bố đúng bản được duyệt
và truy được người quyết định.

## 11. Test Cases

| Test ID | Input/Action | Expected Result |
|---|---|---|
| MF02-T01 | Author gửi Draft hợp lệ | Pending Review |
| MF02-T02 | Reviewer duyệt v1 | Published v1 |
| MF02-T03 | Reviewer trả bài có lý do | Draft |
| MF02-T04 | Author tự duyệt | Bài không được công bố |
| MF02-T05 | Bài đổi từ v1 sang v2 | Báo xung đột phiên bản |
| MF02-T06 | Gửi bài thiếu nội dung | Giữ Draft |
| MF02-T07 | Xem quyết định duyệt | Có reviewer và thời điểm |
| MF02-T08 | AI tạo bài | Chờ người dùng xem xét |

## Test Status

Test design: Proposed

Execution evidence: PENDING_VERIFY

## 12. Review Record

Document: MF-02 Article Review & Publication Specification

Reviewed by: Trâm
Review date: 

Result: [Accepted / Changes Requested]

Comments:
[Nhận xét thực tế]

Approved by: [Người duyệt thực tế]
Approval date: [Ngày thực tế]

| File | Nội dung cần giống |
|---|---|
| `README.md` | One-step Approval |
| `workflow-and-states.md` | Draft → Review → Published |
| `role-permission-matrix.md` | Author và Reviewer |
| `access-control-matrix.md` | Owner + Group + Company |
| `PMP-35-RTM.md` | FR-02, MF-02, RQ-CORE-02, AC-02 |
| `ADR-001` | Custom Knowledge |
