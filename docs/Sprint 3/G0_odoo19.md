## PHẦN A: 10 HẠNG MỤC G0 CHỐT TRÊN ODOO 19 (`G0-01` → `G0-10`)

### 1. `G0-01` — Xác minh Phiên bản, Edition & Sự tồn tại của app Knowledge
  * Phiên bản chính xác của Odoo (vd `19.0 Community`, image digest `odoo:19.0`), PostgreSQL (`postgres:15`).
  * Xác minh thực tế trên instance Docker của nhóm: **Odoo 19.0 Community KHÔNG có app `knowledge` native** .
  * Chốt phương án: xây custom addon `custom_addons/erp_knowledge_student` với model bài riêng `erp.knowledge.article`.
* **Chứng minh bằng code Powershell**
```bash
     odoo-lab-correct-db-1 psql -U odoo -d Leo -c "SELECT module, name, model FROM ir_model_data WHERE module = 'erp_knowledge_student' ORDER BY name;"
 module | name | model
--------+------+-------
(0 rows)

PS D:\Leo\BaiHoc\CNPM\Odoo_lab> docker exec odoo-lab-correct-db-1 psql -U odoo -d Leo -c "SELECT name, state FROM ir_module_module WHERE name IN ('knowledge','erp_knowledge_student');"
   name    |     state
-----------+---------------
 knowledge | uninstallable
(1 row)

PS D:\Leo\BaiHoc\CNPM\Odoo_lab> docker exec odoo-lab-correct-db-1 psql -U odoo -d Leo -c "SELECT model FROM ir_model WHERE model LIKE '%knowledge%';"
 model
-------
(0 rows)
```
## G0-01 — Version, Edition & Knowledge Availability

### Environment

- Odoo version: 19.0
- Edition: Community
- Image tag: `odoo:19.0`
- Image digest: PENDING_VERIFY
- PostgreSQL image: `postgres:15`
- Docker project: `odoo-lab-correct`
- Database: `Leo`
### Evidence

Module knowledge: uninstallable

Knowledge models in ir_model: 0 rows

Extra addons:
- lab_equipment
- lab_sale_extension

### Decision

Chọn Custom Knowledge.

Add-on:
`erp_knowledge_student`

Model:
`erp.knowledge.article`

Dependencies:
- base
- mail

### Reason

Knowledge Native chưa khả dụng trong môi trường
Odoo 19 đã kiểm tra.

### Status

Decision: Accepted
Implementation: Confirm

Approved by: Trâm
Approval date: 26/12/2026

*Cả nhóm lưu ý*
### 2. `G0-02` — Kiểm kê Model Native, Field, XML ID & Khác biệt cú pháp Odoo 19.0

# Native Model Inventory

## Native components

| Model | Purpose | Verification |
|---|---|---|
| res.users | User |Confirm
| res.groups | Role groups |Confirm
| res.company | Company |Confirm
| ir.attachment | Attachment |Confirm
| mail.thread | Chatter |Confirm
| mail.activity.mixin | Activity |Confirm

## Proposed custom models

| Model | Purpose | 
|---|---|---|
| erp.knowledge.article | Article |
| erp.knowledge.version | Revision |
| erp.knowledge.topic | Topic |
| erp.knowledge.tag | Tag |
| erp.knowledge.ai.run | AI execution |
| erp.knowledge.ai.proposal | AI proposal |

## Compatibility

- Odoo 19 list view: <list>
- View conditions: biểu thức invisible/readonly/required
- SQL constraints: models.Constraint
- Group field privilege_id: Confirm

## Approval

Reviewed by: Trâm
Date: 26/12/2026
Status: Pending
---

*Cả nhóm lưu ý*
### 3. `G0-03` — Chốt Vai trò (Roles) & Quy trình duyệt # Workflow and States

## Decision

One-step Approval

## Workflow

Draft → Pending Review → Published → Archived

## Business rules

- Author tạo và gửi bài duyệt.
- Reviewer có thể trả bài kèm lý do.
- Author không tự duyệt bài mình.
- Reviewer duyệt đúng phiên bản đã xem.
- Bài Published muốn sửa phải tạo revision mới.
- Restore tạo revision mới và giữ lịch sử.
- AI chỉ tạo đề xuất hoặc bản nháp.

## Status

Status: Confirmed
Approved by: Trâm
Approval date: 2026-12-26
---

*Phú Tứ lưu ý:*
### 4. `G0-04` — Chốt Phân loại Tri thức (Taxonomy)
### nội dung: Taxonomy-design.md###
# Taxonomy Design

## Decision

Topic + Tag

## Topic

Model: erp.knowledge.topic

- Tối đa 3 cấp.
- Mỗi bài có đúng 1 Primary Topic.
- Không cho phép quan hệ cha con tạo vòng lặp.

## Tag

Model: erp.knowledge.tag

- Danh sách từ khóa phẳng.
- Một bài có thể có nhiều tag.

## Administration

Knowledge Admin quản lý Topic và Tag.

## Archive

Giữ liên kết lịch sử khi Topic ngừng hoạt động.
Không chọn Topic đã lưu trữ cho bài mới.

## Status

Status: Confirmed
Approved by: Trâm
Approval date: 2026-12-26
---

*Cả nhóm lưu ý*

### 5. `G0-05` — Chốt Chính sách Phân quyền (`Owner + Group + Company`) & Bảo mật Server
- Owner là người chịu trách nhiệm nội dung bài.
- Group xác định phạm vi người dùng được đọc bài.
- Mỗi bài thuộc một Company.
- Chia sẻ liên company ngoài phạm vi MVP.

- Map dữ liệu vào field/currency/UoM/quan hệ của bản cài; lấy giá/tồn/quyền/consent từ server khi làm thật.
- Tạo ordinary user A/B, group và company test; snapshot/version và trace FR/MF.
- Thực hiện action có kiểm tra quyền server và validator phù hợp; giữ transaction, không tự commit hoặc viết state core.
- Nếu dùng queue_job, job/snapshot cùng transaction; rollback không để job mồ côi. Kết quả đề nghị khác trạng thái chứng từ thật.
## Version, quyền và đồng thời
1. Lưu snapshot v1 từ dữ liệu ngoại lệ.
2. Tạo yêu cầu kiểm tra, sửa thành v2 hợp lệ; kết quả cho v1 phải expired/rejected.
3. Chạy v2, giữ liên kết input/model/source version và quyền hiện hành.
4. User B cùng group không đọc được bản của A nếu policy owner-only; kiểm cả export/attachment/RPC và company khác.
5. Gọi action trực tiếp bằng RPC và gửi lại cùng business key; không tạo chứng từ/charge/job effect trùng.
6. Thu hồi group/nguồn khi job đang xử lý, test lại trước công bố; không `sudo()` để bỏ qua.

  * **Nguyên tắc bảo mật tại server:**
    * Khóa bằng ACL (`ir.model.access.csv`), Record Rules (`security/rules.xml`) và kiểm tra trong Python method (chặn cả UI, direct URL, RPC, Export CSV, Attachment download, Search/AI).
    * Link tới bài khác hoặc file đính kèm **không tự cấp quyền** cho người đọc.
    * Không dùng `sudo()` để né `AccessError` (chỉ được dùng nếu phạm vi cực hẹp và có lý do duyệt trong PR).
    * Tách rõ bài `Draft` / bài `Archived` / bài private ngoài Group hoặc ngoài Company: không lộ tiêu đề, snippet hay score.
* **File đầu ra cần nộp:** `docs/02_design/access-control-matrix.md`

---

### 6. `G0-06` — Chốt Nguồn dữ liệu & Hợp đồng tích hợp cho `KNW-AI-02` và Liên phân hệ
### KNW-MF-06 — Tìm tri thức theo câu hỏi có phiên bản và quyền

### AI-02 Dataset Readiness

Source: PENDING_VERIFY

Required:
- 500 cặp có nguồn được duyệt
- 100 input test
- Ít nhất 20% ca thiếu hoặc mâu thuẫn nguồn

Actual:
- Reviewed pairs: PENDING_VERIFY
- Test inputs: PENDING_VERIFY
- Hard cases: PENDING_VERIFY

Label reviewer: PENDING_VERIFY

Owner: Tứ 
Deadline: chưa có

Status: PENDING_VERIFY

- **Tác nhân chính:** Người đọc có quyền, biên tập viên và người duyệt tri thức; role cụ thể áp dụng theo từng thao tác, không cấp tất cả quyền cho mọi tác nhân.
- **Kích hoạt:** người dùng yêu cầu gợi ý tại KNW-MF-03; batch chỉ được chạy theo lịch/phạm vi đã duyệt.
- **Tiền điều kiện:** G0/G1 đã chốt; model qua G2, có checkpoint nội bộ; nguồn và người yêu cầu còn quyền; dữ liệu đáp ứng schema/cutoff.
- **Yêu cầu liên quan:** KNW-FR-06, toàn bộ KNW-AI-01-RQ-01..10 và chuẩn AI chung.

**Luồng chính**

1. Chọn hồ sơ/phạm vi; server xác minh quyền và chốt snapshot của Câu hỏi, bài/đoạn tri thức đã công bố, taxonomy và version.
2. Kiểm tra schema/chất lượng dữ liệu, tính feature tại cutoff; thiếu dữ kiện thì trả reason, không bịa target: Question–article/chunk relevance do người dùng nghiệp vụ đánh giá, có no-answer.
3. Tạo prediction request với idempotency key, input/source/model version; đưa job vào queue phù hợp và trả mã theo dõi.
4. Worker kiểm tra lại nguồn/quyền rồi chạy checkpoint do sinh viên huấn luyện: Fine-tune dual encoder hoặc learned sparse retrieval, hard negatives trùng từ khác điều kiện.
5. Validate kết quả và ngưỡng đã khóa; tạo đề nghị gồm Top-k bài/đoạn và phần giải thích khớp ý, source/version và trạng thái thiếu kết quả; output không đủ chắc được abstain.
6. Hiển thị dữ liệu gốc, gợi ý, bằng chứng và mức chắc chắn; người dùng so sánh, sửa hoặc từ chối với lý do.
7. Khi chấp nhận, kiểm tra lại quyền/version/validator và thực hiện đúng ranh giới: KNW-MF-03: trả đoạn có quyền và đường mở đúng phiên bản, không chỉ chọn theo keyword.
8. Lưu quyết định và artifact/source trace; thu hồi quyền hoặc đổi nguồn làm đề nghị cũ expired; feedback chỉ vào bộ dữ liệu phiên bản sau khi review.

### KNW-MF-07 — Tạo đề xuất bài tri thức từ hồ sơ đã giải quyết

- **Tác nhân chính:** Người đọc có quyền, biên tập viên và người duyệt tri thức; role cụ thể áp dụng theo từng thao tác, không cấp tất cả quyền cho mọi tác nhân.
- **Kích hoạt:** người dùng yêu cầu gợi ý tại KNW-MF-01/02; batch chỉ được chạy theo lịch/phạm vi đã duyệt.
- **Tiền điều kiện:** G0/G1 đã chốt; model qua G2, có checkpoint nội bộ; nguồn và người yêu cầu còn quyền; dữ liệu đáp ứng schema/cutoff.
- **Yêu cầu liên quan:** KNW-FR-07, toàn bộ KNW-AI-02-RQ-01..10 và chuẩn AI chung.

**Luồng chính**

1. Chọn hồ sơ/phạm vi; server xác minh quyền và chốt snapshot của Ticket/case đã đóng có xác nhận, ghi chú xử lý và nguồn được cho phép công bố.
2. Kiểm tra schema/chất lượng dữ liệu, tính feature tại cutoff; thiếu dữ kiện thì trả reason, không bịa target: Cặp case–article do biên tập viên duyệt, mỗi bước xử lý có source span và thông tin cần ẩn.
3. Tạo prediction request với idempotency key, input/source/model version; đưa job vào queue phù hợp và trả mã theo dõi.
4. Worker kiểm tra lại nguồn/quyền rồi chạy checkpoint do sinh viên huấn luyện: Fine-tune model sinh cấu trúc vấn đề–điều kiện–cách xử lý–giới hạn; kiểm tra groundedness và ẩn dữ liệu riêng.
5. Validate kết quả và ngưỡng đã khóa; tạo đề nghị gồm Bài nháp, citations, redaction report và cảnh báo thiếu bước đã xác nhận; output không đủ chắc được abstain.
6. Hiển thị dữ liệu gốc, gợi ý, bằng chứng và mức chắc chắn; người dùng so sánh, sửa hoặc từ chối với lý do.
7. Khi chấp nhận, kiểm tra lại quyền/version/validator và thực hiện đúng ranh giới: KNW-MF-01/02: tạo bản nháp để biên tập, không tự công bố hay vượt quyền nguồn.
8. Lưu quyết định và artifact/source trace; thu hồi quyền hoặc đổi nguồn làm đề nghị cũ expired; feedback chỉ vào bộ dữ liệu phiên bản sau khi review.
---

### 7. `G0-07` — Chốt Tính khả thi Dữ liệu & Protocol cho `KNW-AI-01`
Ghi vào:  ai01-dataset-card-and-split.md
# AI-01 Dataset Card
  * Nguồn dataset cho `KNW-AI-01` (Tìm tri thức theo câu hỏi có phiên bản & quyền): cặp *Question – Article/Chunk relevance* có nhãn người đánh giá + nhãn `no-answer`.
  * Xác nhận sàn dữ liệu (`DATA-04`): **500 contexts**, **2.000 candidates**, **5.000 cặp có nhãn**, **100 contexts test**, **≥ 30% hard negatives** (trùng từ khóa nhưng khác điều kiện).
  * Quy tắc chia dữ liệu chống leakage (`DATA-03`): Group split theo bài/tài liệu gốc (70/15/15), không để cùng bài xuất hiện ở cả train và test.
* **File đầu ra cần nộp:** `docs/02_design/ai01-dataset-card-and-split.md`
## Source

PENDING_VERIFY

## Label reviewer

PENDING_VERIFY

## Actual counts

Contexts: Pending verify
Candidates: Pending verify
Labeled pairs: Pending verify
Test contexts: Pending verify
Hard negatives: Pending verify

## Split

Đề xuất 70/15/15 theo nhóm tài liệu gốc.
Kiểm tra không trùng nguồn giữa các tập.

## Owner

Huy 

## Deadline

Chưa có

## Status

Pending verify

---

### 8. `G0-08` — Chốt Hạ tầng AI Nội bộ, Message Queue & Bảo mật Mạng (`LOCAL-01..03`)
# AI Infrastructure Design
 
 #### Ghi vào : ai-infrastructure-design.md
## Deployment

Local Docker / LAN

## Components

- Odoo 19
- PostgreSQL 15
- Job queue
- Local AI service
- Trained model artifacts

## Queue choice
PENDING_VERIFY

## Hardware

CPU: 13th Gen Intel(R) Core(TM) i5-13420H,  8 
RAM:  16870227968
GPU: LuminonCore IDDCX Adapter
Intel(R) UHD Graphics
NVIDIA GeForce RTX 3050 Laptop GPU

## Latency budget

AI-01: PENDING_VERIFY
AI-02: PENDING_VERIFY

## Failure policy

AI lỗi thì ghi nhận trạng thái và lý do.
Nghiệp vụ Knowledge cơ bản tiếp tục hoạt động.

## Status

Pending
  * **Kiến trúc bắt buộc (khớp `AI_REQUIREMENTS_STANDARD.md` + Buổi 3):**
    * Chạy **100% nội bộ (local/LAN)** bằng Docker (Odoo container ↔ **Message Queue như RabbitMQ / OCA `queue_job` 19.0** ↔ AI Service nội bộ / Ollama / model tự fine-tune).
    * **KHÔNG gọi đồng bộ trực tiếp** cho tác vụ dài (tránh timeout); **KHÔNG dùng API AI Cloud** (OpenAI, Gemini...) thay phần tự train.
    * Allowlist endpoint nội bộ cố định (không cho nhập URL tùy ý qua Settings), thiết kế kịch bản test **offline / deny-egress**.
  * **Chính sách vận hành & lỗi:** `idempotency_key` (DB `UNIQUE`), `attempt_count`, timeout, **chỉ retry lỗi tạm thời** (timeout/down/OOM), **tuyệt đối KHÔNG retry lỗi nghiệp vụ** (mất quyền, nguồn đổi version → chuyển `expired`). Khi AI down, Knowledge core (`KNW-MF-01..05`) vẫn chạy bình thường.
  * **Hardware & Latency budget (`SYS-04`):** Ghi rõ cấu hình máy chạy (CPU/RAM/GPU) và ngưỡng thời gian chấp nhận cho AI-01 (retrieval) và AI-02 (generation).
* **File đầu ra cần nộp:** `docs/02_design/ai-infrastructure-design.md`

---

### 9. `G0-09` — Chốt Thiết kế Versioning, Snapshot, Conflict, Audit & Kế hoạch Kiểm thử
v1 Published
v2 Published
Restore v1
v3 mới



### 10. `G0-10` — Chốt Dependencies, Manifest chuẩn & Quy trình Git/PR

## Cấu trúc đề xuất
* erp_knowledge_student/
* ├── __init__.py
* ├── __manifest__.py
* ├── models/
* ├── views/
* ├── security/
* ├── data/
* └── tests/

Mainfest chốt:
```python
{
    'name': 'ERP Knowledge Student',
    'version': '19.0.1.0.0',
    'license': 'LGPL-3',
    'depends': ['base', 'mail'],
    'data': [],
    'installable': True,
}
```
Quy trình nhóm
- Mỗi task có mã PMP.
- Branch gắn mã task.
- Commit ghi mã PMP.
- Thành viên mở PR.
- Leader review và merge.
- Mỗi thành viên phụ trách ít nhất một luồng từ thiết kế đến kiểm thử.

---

| Hạng mục | Trạng thái |
|---|---|
| Tổng hợp yêu cầu | `Documented` |
| Xác minh Knowledge Native | `Verified` trong phạm vi môi trường đã kiểm tra |
| ADR-001 — Custom | `Accepted` |
| Roles / Company | Cần đồng bộ xác nhận |
| Workflow / Topic / Tag | Có nội dung, cần thống nhất trạng thái |
| AI-01 / AI-02 | `PENDING_VERIFY` |
| Hạ tầng AI | `Pending` |
| Kế hoạch test | Đã có bản đề xuất |
| **G0 tổng thể** | **Pending** |

| G0 | Trạng thái hiện tại phù hợp |
|---|---|
| G0-01 | Custom đã chọn |
| G0-02 | Pending xác minh technical names |
| G0-03 | Confirmed nếu đã duyệt |
| G0-04 | Confirmed nếu đã duyệt |
| G0-05 | Cần xác nhận trạng thái |
| G0-06 | `PENDING_VERIFY` |
| G0-07 | `PENDING_VERIFY` |
| G0-08 | Pending |
| G0-09 | Có kế hoạch sơ bộ |
| G0-10 | Có manifest mẫu |
| **G0 tổng thể** | **Pending** |
