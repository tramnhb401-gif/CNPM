# Đồ án học phần **Công nghệ phần mềm (122005)** — Đại học Giao thông Vận tải TP.HCM (UTH).

## 1. Thông tin nhóm & Liên kết
- **Jira Board:**(https://danghuynhnganvy2410.atlassian.net/jira/software/projects/PMP/boards/2/backlog)
- **Repository:**(https://github.com/tramnhb401-gif/-noname-)

| STT | Họ và tên | MSSV | Vai trò | Git Username |
|---|---|---|---|---|
| 1 | Nguyễn Hổng Bảo Trâm | 079307041840 | Leader| tramnhb401-gif |
| 2 | Đặng Huỳnh Ngân Vy | 079307030003 |   | vy54 |
| 3 | Vũ Đỗ Quang Huy | 048207005589 || Victor-7z |
| 4 | Nguyễn Phú Tứ | 051207012286 | | Nguyen-Phu-Tu |


---

## 2. Mục tiêu và nguyên tắc thống nhất

Nhóm xây dựng phân hệ Knowledge trong Odoo để quản lý bài tri thức nội bộ theo vòng đời biên soạn, duyệt, công bố, phân loại, tìm kiếm và lưu lịch sử; đồng thời tích hợp hai chức năng AI theo đặc tả dự án.

### 2.1. Nguyên tắc kiến trúc

1. **Odoo là hệ thống quản lý nghiệp vụ chính:** bài viết, quyền, workflow, phiên bản, đề xuất AI, trạng thái và audit được quản lý tại Odoo.
2. **Ưu tiên mở rộng Knowledge native:** không tự tạo một kho bài viết song song nếu model native phù hợp và được phép sử dụng.
3. **Không đoán kỹ thuật:** model, field, selection value, method, view/action XML ID và security phải được kiểm tra trên đúng Odoo 19 đang chạy.
4. **Bảo mật tại server:** ẩn nút trên giao diện không thay thế ACL, record rule và kiểm tra quyền trong method/API.
5. **AI không tự công bố:** AI chỉ trả kết quả/đề xuất; người dùng có quyền phải kiểm tra và đưa nội dung qua workflow duyệt thông thường.
6. **Có truy vết:** thao tác quan trọng phải gắn người thực hiện, thời gian, nguồn, version và kết quả.
7. **Không báo cáo vượt hiện trạng:** phân biệt rõ thiết kế, mock, prototype, tích hợp thử nghiệm và E2E đã kiểm chứng.

### 2.2. Các phương án nhóm đã thống nhất

| Hạng mục | Phương án thống nhất | Quy tắc áp dụng |
|---|---|---|
| Nền tảng Knowledge | **ADR-001 chọn Custom** | Theo ADR-001, sử dụng `erp_knowledge_student`<br>với model dự kiến `erp.knowledge.article` trên Odoo 19.<br>Knowledge native chưa khả dụng trong môi trường đã kiểm tra => chọn phương án custom |
| Workflow | **One-step Approval** | `Draft → Pending Review → Published`; Reviewer duyệt/công bố hoặc trả về Draft kèm lý do. |
| Taxonomy | **Topic + Tag** | Topic phân cấp; Tag là từ khóa phẳng. Không tạo Category riêng trong MVP. |
| Quyền bài viết | **Owner + Group + Company** | 	Có vai trò Reader, Author, Reviewer, Knowledge Admin |
| Hạ tầng AI | **AI Service nội bộ** | Odoo → Queue → AI Service |
| AI output | **Proposal/Draft** | Không có luồng AI tự publish. Người dùng xác nhận và bài vẫn đi qua review workflow. |

**Lưu ý về quyết định Knowledge native:** G0 phải kiểm tra app/edition/quyền sử dụng. Nếu không thể dùng native, Leader lập/cập nhật ADR và nhóm mới chuyển sang model bài riêng `erp.knowledge.article`. Không tự ý tạo model song song trước quyết định này.

---

## 3. Môi trường phát triển

| Thành phần | Baseline |
|---|---|
| Odoo | 19.0 Community (`odoo:19.0`) |
| Database | PostgreSQL 15 (`postgres:15`) |
| Chạy local | Docker Compose |
| Hệ điều hành | Windows 10/11 (WSL 2), macOS |
| Công cụ | Docker Desktop, Git, VS Code |
| Odoo URL | `http://localhost:8069` |
| Biến cấu hình port | `ODOO_HTTP_PORT` |
| Database local của Leader | Leo |
| Docker project local | odoo-lab-correct |

Custom addon:
custom_addons/erp_knowledge_student

Container availability:
Confirmed

Không commit `.env`, `config/odoo.conf`, database dump, filestore, token, mật khẩu, dataset nhạy cảm, model checkpoint lớn hoặc file log có dữ liệu cá nhân. Dùng `.env.example` và tài liệu hướng dẫn để chia sẻ cấu hình mẫu.

---

## 4. Cấu trúc thư mục thống nhất

### 4.1. Cấu trúc repository

```text
.
├── compose.yaml
├── .env.example
├── .gitignore
├── config/
│   └── odoo.conf.example
├── addons/                         # Các addon lab đã có từ trước
│   ├── lab_equipment/
│   └── lab_sale_extension/
├── custom_addons/                  # Addon của đề tài Knowledge
│   └── erp_knowledge_student/
│       ├── __init__.py
│       ├── __manifest__.py
│       ├── models/
│       ├── services/
│       ├── security/
│       ├── views/
│       ├── data/
│       ├── demo/
│       ├── wizard/
│       ├── controllers/
│       └── tests/
├── Knowledge/
│   ├── README.md
│   ├── REQUIREMENTS.md
│   ├── CUSTOMIZATION.md
│   └── EXAMPLES.md
├── docs/
│   ├── 00_project-charter/
│   │   └── assumptions-and-g0.md
│   ├── 01_requirements/
│   ├── 02_design/
│   │   ├── native-model-inventory.md
│   │   ├── role-permission-matrix.md
│   │   ├── workflow-and-states.md
│   │   ├── taxonomy-design.md
│   │   ├── access-control-matrix.md
│   │   └── ai-infrastructure-design.md
│   ├── decisions/
│   │   └── ADR-001-knowledge-native-or-custom.md
│   ├── test/
│   └── reports/
├── PMP/
├── SRS/
├── SWD/
└── README.md
```

### 4.2. Quy tắc đặt tên

- Tên addon: `erp_knowledge_student`.
- Thư mục addon: `custom_addons/erp_knowledge_student/`.
- Python file và technical name dùng `snake_case`.
- XML ID đặt prefix nhất quán, ví dụ `erp_knowledge_student.view_...`, `erp_knowledge_student.group_...`.
- Tên model mới dùng prefix `erp.knowledge...`; không đặt trùng model native.
- Tên field mô tả đúng nghiệp vụ, không dùng cùng một tên cho hai ý nghĩa khác nhau.
- Tên branch: `feature/PMP-<id>-mo-ta-ngan`, `fix/PMP-<id>-mo-ta-ngan`, `docs/PMP-<id>-mo-ta-ngan`.

### 4.3. Trách nhiệm các thư mục trong addon

| Thư mục | Nội dung |
|---|---|
| `models/` | Model mới, model inheritance, field, constraint và business method |
| `services/` | Logic tích hợp AI service, retrieval, mapping và xử lý kết quả |
| `security/` | Groups, ACL, record rules |
| `views/` | Form/list/search, menu, action và view inheritance |
| `data/` | Dữ liệu cấu hình có XML ID ổn định, cron nếu được duyệt |
| `demo/` | Dữ liệu giả phục vụ demo/test; không dùng làm bằng chứng dữ liệu thật |
| `wizard/` | Wizard thao tác nhiều bước |
| `controllers/` | HTTP route nếu thực sự cần; phải kiểm tra authentication/authorization |
| `tests/` | Unit/TransactionCase/HttpCase và test phân quyền/tích hợp |

Mọi người có thể tạo file rỗng cho các thư mục không phải của mình. Tui khuyến khích nên có đầy đủ cấu trúc toàn project (kể cả folder đó mình chẳng đụng vào) ngay từ đầu sẽ dễ làm việc với nhau hơn.

---

## 5. Model và dữ liệu — quy ước chung trước khi code

### 5.1. Nguyên tắc chọn model bài viết

**Model bài viết là điểm cần G0 xác minh.**

| Trường hợp | Cách làm |
|---|---|
| Knowledge native có mặt, được phép dùng và model đáp ứng | Kế thừa model native bằng `_inherit`; dùng field/action native đã xác minh |
| Native có nhưng thiếu field hoặc nghiệp vụ | Mở rộng native; chỉ tạo model phụ cho snapshot, proposal, job hoặc dữ liệu quan hệ còn thiếu |
| Native không có/không được phép dùng/không đáp ứng yêu cầu cốt lõi | Chỉ sau ADR mới tạo model bài riêng `erp.knowledge.article` |

Không coi tên model dự kiến là tên kỹ thuật đã xác nhận. Tên model, field, method và XML ID phải lấy từ Developer Mode/source của đúng bản cài.

=>>**kết luận áp dụng thực tế là Custom**

### 5.2. Các model khái niệm của đồ án

Bảng dưới đây là **logical design**, không phải tuyên bố rằng các model đã tồn tại hoặc đã được tạo trong addon.

| Đối tượng | Technical name dự kiến | Trách nhiệm |
|---|---|---|
| Article | Native model đã xác minh; fallback mới là `erp.knowledge.article` | Bài tri thức chính |
| Article revision/snapshot | `erp.knowledge.version` (nếu native không đáp ứng) | Lưu snapshot bất biến và lịch sử nội dung |
| Topic | `erp.knowledge.topic` | Chủ đề phân cấp |
| Tag | Ưu tiên tag native nếu phù hợp; nếu không, đề xuất `erp.knowledge.tag` | Từ khóa phẳng |
| AI proposal | `erp.knowledge.ai.proposal` | Kết quả AI chờ người dùng xem xét |
| AI run/job | `erp.knowledge.ai.run` | Theo dõi request, trạng thái, retry và kết quả |
| Source reference | Chỉ tạo model riêng nếu quan hệ native không đủ | Lưu nguồn, version và provenance |

**Quy tắc:** không tạo các model phụ nếu model native đã có chức năng tương đương và đáp ứng bảo mật/AC. Mọi technical name mới phải được ghi trong `native-model-inventory.md` hoặc data dictionary trước khi merge.

### 5.3. Trường dữ liệu tối thiểu cần thống nhất

- Article: title, body/content, owner/author, topic, tags, workflow state, current version, source/reference và timestamps phù hợp.
- Version/snapshot: article reference, version number, snapshot content, author, created time, reason, source version và trạng thái review.
- AI proposal: task type, source record/version, requester, generated content/result, citations/source spans, model version, status, accepted/rejected reason.
- AI run/job: idempotency key, task type, requester, source snapshot, state, attempt count, created/started/finished time, error summary và result reference.

Tên field, kiểu dữ liệu, required, relation và compute/inverse chỉ chốt sau khi hoàn thành inventory và data dictionary.

---

## 6. G0 — cổng bắt buộc trước khi triển khai

G0 là bước xác minh nền tảng và chốt policy. Không được bỏ qua hoặc để mỗi thành viên tự quyết một phần kiến trúc.

### 6.1. Danh sách G0

| ID | Nội dung cần xác minh/chốt | Quyết định hiện tại | Bằng chứng/đầu ra |
|---|---|---|---|
| G0-01 | Odoo version/edition và Knowledge | Đã kiểm tra Odoo 19 Community; knowledge = uninstallable trong DB Leo. Chọn Custom theo ADR-001 | docs/G0/PMP-36-evidence.md |
| G0-02 | Technical names | base và mail đã xác minh; model và XML ID custom chờ triển khai | docs/02_design/native-model-inventory.md |
| G0-03 | Role và workflow | One-step Approval | `role-permission-matrix.md`, `workflow-and-states.md` |
| G0-04 | Taxonomy | Topic + Tag | `taxonomy-design.md` |
| G0-05 | Quyền bài viết/file | Owner + Group + Company | docs/02_design/access-control-matrix.md |
| G0-06 | Nguồn dữ liệu AI-02 | Chỉ case/ticket đã giải quyết, có xác nhận và được phép sử dụng; nguồn thực tế còn phải xác minh | Dataset/source manifest, quyền và redaction |
| G0-07 | Dataset AI-01 | Query–article/chunk relevance có nhãn người đánh giá và no-answer | Dataset card, split plan |
| G0-08 | Hạ tầng AI | AI service nội bộ qua HTTP | `ai-infrastructure-design.md` |
| G0-09 | Versioning, snapshot, conflict, audit, job | Dùng native nếu chứng minh đáp ứng; nếu thiếu thì custom phần thiếu | Design + test plan |
| G0-10 | Addon dependencies và tích hợp | `base`, `mail` là baseline public dependencies đã đối chiếu; dependency khác phải xác minh | Manifest/ADR |

### 6.2. Trạng thái quyết định

Sử dụng thống nhất:

- `Confirmed`: đã có bằng chứng hoặc người có thẩm quyền xác nhận.
- `Proposed`: đang đề xuất, chưa được duyệt.
- `Pending`: chưa đủ thông tin/quyết định.
- `Blocked`: không thể tiếp tục do thiếu quyền, dữ liệu, môi trường hoặc quyết định.
- `Implemented`: đã code nhưng chưa nghiệm thu.
- `Done`: AC đạt, test có bằng chứng và reviewer chấp nhận.

### 6.3. Cách xác minh native Odoo

1. Đăng nhập Odoo bằng tài khoản quản trị, xác nhận phiên bản/edition.
2. Kiểm tra Apps và module Knowledge đã cài.
3. Bật Developer Mode.
4. Mở màn hình Knowledge (nếu có), kiểm tra metadata/model/view/action/external ID.
5. Vào Technical → Database Structure → Models để kiểm tra field.
6. Kiểm tra ACL, record rules, groups và quyền attachment.
7. Nếu có source addons, đối chiếu Python/XML của đúng version.
8. Ghi bằng chứng và technical name vào `docs/02_design/native-model-inventory.md`.

**Không được** đoán `inherit_id`, state selection, action method hoặc XML ID dựa trên tên menu/hướng dẫn của version khác.

---

## 7. Workflow — One-step Approval

### 7.1. Luồng thống nhất

```text
Draft
  |
  | Author gửi duyệt
  v
Pending Review
  |                     |
  | Reviewer approve    | Reviewer return + reason
  v                     v
Published              Draft
  |
  | Knowledge Admin/actor có quyền archive
  v
Archived
```

### 7.2. Vai trò

| Vai trò | Quyền nghiệp vụ chính |
|---|---|
| Author | Tạo bài; sửa Draft của mình; gửi duyệt; không tự duyệt/công bố bài của mình |
| Reviewer | Xem bài chờ duyệt trong phạm vi được giao; approve/publish hoặc trả về Draft kèm lý do |
| Reader | Đọc bài Published nếu thuộc audience Group được cấp quyền |
| Knowledge Admin | Quản trị cấu hình Knowledge, taxonomy và archive theo policy |

MVP không tách Publisher thành role độc lập. Reviewer là vai trò duyệt và công bố. System Administrator có quyền kỹ thuật quản trị Odoo nhưng không được dùng quyền đó để bỏ qua audit/policy nghiệp vụ.

### 7.3. Quy tắc workflow

- Author không được tự approve/publish bài của mình.
- Return phải có reason; bài quay về Draft để Author chỉnh sửa và gửi lại.
- Reviewer không âm thầm sửa nội dung thay Author trong quy trình MVP.
- Khi submit, phải xác định snapshot/version được gửi duyệt.
- Nếu nội dung thay đổi sau submit hoặc trong lúc Reviewer đang xem, phát hiện version conflict và yêu cầu gửi lại.
- Published không được sửa trực tiếp làm thay đổi nội dung đã duyệt; sửa đổi phải tạo revision và đi qua review lại.
- AI proposal không phải Article Published và không bỏ qua workflow.
- Archive là hành động riêng có quyền; restore phải theo policy và không tự khôi phục quyền chia sẻ đã bị thu hồi.

### 7.4. State kỹ thuật

Các nhãn khái niệm ở trên là policy của nhóm. Nếu model native có state khác, phải lập mapping trong design; không tự ghi đè state native khi chưa đánh giá tác động. Chỉ bổ sung field/state custom khi cần và đã được duyệt.

---

## 8. Taxonomy — Topic + Tag

| Thành phần | Quy ước MVP |
|---|---|
| Topic | Cây phân cấp, tối đa 3 cấp |
| Primary Topic | Mỗi bài có một Topic chính |
| Tag | Phẳng, một bài có thể có nhiều Tag |
| Quản lý taxonomy | Knowledge Admin |
| Author | Chọn Topic và Tag khi soạn bài |
| Reviewer | Kiểm tra phân loại khi duyệt |
| Xóa | Ưu tiên archive/inactive thay vì hard delete taxonomy đã được sử dụng |

Ví dụ:

```text
Topic:
Nhân sự
└── Chế độ nhân viên
    └── Nghỉ phép

Tags:
annual-leave, leave-request, employee
```

Không tạo Category riêng trong MVP vì top-level Topic đã đóng vai trò nhóm chủ đề. Topic/Tag độc lập với workflow state.

---

## 9. Phân quyền — Owner + Group + Company
 Phần thay đổi quan trọng nhất

Article company: Một company cho mỗi bài
Default owner: Author
Cross-company sharing: Ngoài phạm vi MVP
Decision: Owner + Group + Company
- Owner: Người chịu trách nhiệm nội dung bài.
- Default Owner: Author.
- Group: Reader, Author, Reviewer, Knowledge Admin.
- Company: Mỗi bài thuộc một company.
- Chia sẻ liên company cần quyết định riêng.
Reason:
Đặc tả Knowledge yêu cầu kiểm chứng phạm vi
dữ liệu trên hai company.

Article ownership:
Mỗi bài thuộc một company.

Cross-company sharing:
Ngoài phạm vi MVP, trừ khi được duyệt riêng.

### 9.1. Phạm vi

- **Owner:** Người chịu trách nhiệm nội dung bài tri thức.
  Mặc định là Author tạo bài.
  Owner được chỉnh sửa bản nháp của mình theo workflow.
  Owner không tự duyệt hoặc công bố bài do mình soạn.

- **Group:** Nhóm vai trò và nhóm người dùng được phép
  tiếp cận bài tri thức theo phạm vi đã được giao.

- **Company:** Mỗi bài tri thức thuộc một company.
  Người dùng chỉ được làm việc với bài thuộc company
  mà mình được phép sử dụng.

- **Cross-company:** Chia sẻ bài giữa các company nằm
  ngoài phạm vi MVP. Nếu phát sinh nhu cầu, Leader
  ghi Change Request và cập nhật quyết định liên quan.

### 9.2. Vai trò

| Role | Trách nhiệm |
|---|---|
| Reader | Đọc bài Published trong phạm vi được phép |
| Author | Tạo, sửa Draft của mình và gửi duyệt |
| Reviewer | Duyệt hoặc trả bài trong phạm vi được giao |
| Knowledge Admin | Quản lý cấu hình Knowledge, Topic, Tag và lưu trữ theo chính sách |

Một người có thể có nhiều vai trò.

Dù có vai trò Reviewer, người dùng vẫn không được tự
duyệt bài do mình soạn.

MVP sử dụng một cấp duyệt. Reviewer thực hiện việc
duyệt và công bố bài.

### 9.3. Nguyên tắc sử dụng bài tri thức

- Quyền sử dụng bài được xác định theo Owner,
  Group và Company.
- Bài Draft chỉ dành cho người có trách nhiệm
  trong quá trình biên soạn và duyệt.
- Reader chỉ đọc bài Published trong phạm vi
  được phép.
- Reviewer chỉ duyệt phiên bản đã được gửi duyệt.
- Khi nội dung đã Published cần thay đổi,
  Author tạo revision mới và gửi duyệt lại.
- Bài đã Archived được giữ lịch sử và không còn
  xuất hiện trong danh sách bài đang sử dụng.
- Liên kết tới bài hoặc tệp khác không tự cấp thêm
  quyền sử dụng bài hoặc tệp đó.
- Kết quả tìm kiếm và kết quả AI phải tuân theo
  cùng phạm vi sử dụng bài.
- AI chỉ tạo Proposal hoặc Draft.
  Việc công bố vẫn do người có trách nhiệm thực hiện.
- Khi phạm vi sử dụng hoặc phiên bản nguồn thay đổi,
  kết quả AI đang chờ phải được xem xét lại
  trước khi chấp nhận.

### 9.4. Tình huống nghiệm thu nghiệp vụ

| ID | Tình huống | Kết quả mong đợi |
|---|---|---|
| AC-01 | Author tạo bài | Bài ở trạng thái Draft, có Owner và Company |
| AC-02 | Owner sửa Draft của mình | Cho phép theo workflow |
| AC-03 | Author gửi duyệt | Bài chuyển Pending Review |
| AC-04 | Author tự duyệt bài của mình | Không cho phép |
| AC-05 | Reviewer duyệt bài được giao | Published đúng phiên bản đã duyệt |
| AC-06 | Reviewer trả bài | Bài về Draft và có lý do |
| AC-07 | Reader đọc bài Draft | Không hiển thị bài |
| AC-08 | Người dùng ngoài Group được phép đọc | Không hiển thị bài riêng |
| AC-09 | Người dùng chỉ thuộc Company B xem bài của Company A | Không hiển thị bài |
| AC-10 | Bài liên kết tới bài khác | Quyền của từng bài được xác định riêng |
| AC-11 | Người dùng mất quyền sử dụng nguồn | Nguồn không còn được cung cấp cho người dùng |
| AC-12 | AI đề xuất từ nguồn đã thay đổi | Kết quả cần được kiểm tra lại |
| AC-13 | AI tạo bài từ case đã giải quyết | Tạo Proposal hoặc Draft, chờ người duyệt |
| AC-14 | Khôi phục phiên bản cũ | Tạo revision mới và giữ lịch sử |

### 9.5. Quyết định G0-05

Decision: Owner + Group + Company

- Mỗi bài có một Owner.
- Owner mặc định là Author.
- Mỗi bài thuộc một Company.
- Group xác định phạm vi sử dụng bài.
- Không tự duyệt bài của mình.
- Chia sẻ liên company ngoài phạm vi MVP.

Reason:
Đáp ứng yêu cầu quản lý bài theo người chịu trách nhiệm,
vai trò và đơn vị trong đặc tả Knowledge.

Evidence:
- docs/02_design/access-control-matrix.md
- docs/02_design/role-permission-matrix.md
- docs/02_design/workflow-and-states.md
- Knowledge/REQUIREMENTS.md

---
Status: Confirmed
Approved by: Trâm
Approval date: 27/12/2026

## 10. AI — AI Service nội bộ

### 10.1. Kiến trúc

```text
User
  |
  v
Odoo Add-on (authentication, ACL, business rules, request/job, audit)
  |
  | HTTP nội bộ
  v
AI Service (local/LAN)
  |
  +--> KNW-AI-01: Retrieval model
  |
  +--> KNW-AI-02: Draft generation model
  |
  v
Validated result + source/version/provenance
  |
  v
Odoo Proposal / Draft
  |
  v
Human review -> normal Knowledge workflow
```

Odoo quản lý người yêu cầu, quyền, nguồn, request/job, trạng thái, kết quả và quyết định của con người. AI Service thực hiện inference bằng model do nhóm huấn luyện/vận hành nội bộ.

### 10.2. Hai chức năng AI

| ID | Chức năng | Input | Output |
|---|---|---|---|
| KNW-AI-01 | Tìm tri thức theo câu hỏi có phiên bản và quyền | Query, bài/đoạn Published có quyền, taxonomy và version | Top-k article/chunk, citation, source/version, trạng thái no-answer/abstain |
| KNW-AI-02 | Tạo đề xuất bài tri thức từ hồ sơ đã giải quyết | Case/ticket đã đóng có xác nhận, ghi chú xử lý và nguồn được phép | Bài nháp có citations/source spans, redaction report và cảnh báo thiếu dữ kiện |

Yêu cầu train, dataset, split, baseline, ablation, metric và nghiệm thu chi tiết được quy định trong `Knowledge/REQUIREMENTS.md` và `AI_REQUIREMENTS_STANDARD.md`. README này không thay thế các tiêu chí đó.

### 10.3. Giao tiếp và job

- Odoo gọi AI Service qua HTTP nội bộ; endpoint, request/response schema và authentication phải được ghi trong `ai-infrastructure-design.md`.
- Tác vụ ngắn có thể gọi đồng bộ nếu timeout được kiểm soát.
- Tác vụ dài dùng request/job bất đồng bộ; không giữ Odoo HTTP worker chờ inference lâu.
- Job cần state, idempotency key, attempt count, timestamps, error code/summary và result reference.
- Retry chỉ áp dụng lỗi tạm thời; không retry lỗi nghiệp vụ như mất quyền hoặc thiếu nguồn.
- Khi model service down/timeout/OOM, trả trạng thái lỗi có thể theo dõi; Knowledge core vẫn hoạt động.
- Trước khi chấp nhận kết quả, kiểm tra lại source version, quyền và validator.
- Không log token, secret hoặc dữ liệu nhạy cảm.

### 10.4. Những điều cấm

- Không dùng API AI cloud bên thứ ba thay phần model nhóm phải tự train/fine-tune.
- Không gọi model nền nguyên trạng là model đã tự huấn luyện.
- Không tự động publish output AI.
- Không đưa dữ liệu cá nhân/secret vào dataset nếu chưa có quyền và redaction.
- Không dùng mock để báo cáo tích hợp E2E.

---

## 11. Versioning, snapshot, link và audit

### 11.1. Versioning

- Submit phải gắn với snapshot/version cụ thể.
- Reviewer duyệt đúng snapshot đã submit.
- Nội dung Published khi sửa phải tạo revision mới.
- Restore version cũ phải tạo revision mới, ghi lý do restore; không sửa/xóa version lịch sử.
- Nếu native version history đáp ứng đầy đủ yêu cầu và API/quyền, dùng native; nếu không, thiết kế model snapshot riêng sau khi được duyệt.

### 11.2. Link

- Link không cấp quyền.
- Kiểm tra quyền với bài đích khi mở/render/search/AI.
- Không lộ metadata hoặc snippet của bài đích nếu người dùng không có quyền.
- Bài archive hoặc mất quyền phải hiển thị trạng thái unavailable phù hợp, không tự trích nội dung cũ.

### 11.3. Audit

Các hành động cần truy vết: submit, approve, return, publish, archive/restore, thay quyền, tạo/chấp nhận/từ chối AI proposal và thay đổi source reference. Audit tối thiểu gồm actor, timestamp, record, action, state/version trước-sau và reason khi có.

---

## 12. Dependencies và manifest

Baseline dependency đã được đối chiếu trong tài liệu custom là:

```python
'depends': ['base', 'mail']
```

Chỉ thêm dependency khi:
1. module thực sự được cài trên môi trường đích;
2. đúng version Odoo 19;
3. được nhóm chấp nhận;
4. có lý do và được ghi trong `CUSTOMIZATION.md`/ADR.

Không khai báo dependency vào Knowledge native nếu module đó không tồn tại trong Odoo Community image của nhóm. Nếu môi trường có app Knowledge từ nguồn khác, phải xác minh nguồn cài, quyền sử dụng và technical module name trước.

---

## 13. Cài đặt và chạy local

Các lệnh dưới đây giả định repository đã có `compose.yaml`, `.env.example` và `config/odoo.conf.example`.

### 13.1. Khởi tạo

```bash
git clone https://github.com/tramnhb401-gif/-noname-.git
cd <ten-thu-muc-repo>

cp .env.example .env
cp config/odoo.conf.example config/odoo.conf
```

Mở hai file cấu hình local và đặt mật khẩu riêng. Không commit file thật.

### 13.2. Khởi động

```bash
docker compose config --quiet
docker compose up -d
docker compose ps
```

Truy cập `http://localhost:8069`.

### 13.3. Addons path

### Add-ons path

| Thành phần | Quy ước |
|---|---|
| Add-on Knowledge | `erp_knowledge_student` |
| Thư mục source | `custom_addons/erp_knowledge_student/` |
| Đường dẫn trong container | `/mnt/extra-addons/erp_knowledge_student/` |
| Trạng thái source trong container | Confirmed |
| Dependencies | `base`, `mail` |

Compose hiện mount `./addons` vào `/mnt/extra-addons`.

Khi triển khai Knowledge, nhóm cần cập nhật cấu hình
Compose để Odoo nhận `custom_addons`.

Sau khi cập nhật, xác minh module xuất hiện trong
container và được Odoo nhận diện trước khi đánh dấu
Verified.

Các addon `lab_equipment` và `lab_sale_extension`
là addon lab hiện có.

### 13.4. Cài/nâng cấp addon

Sau khi addon đã có manifest và được mount:

```bash
docker compose stop web
# Cài lần đầu:
docker compose run --rm web odoo -d odoo_lab -i erp_knowledge_student --stop-after-init --no-http
# Những lần sau thay -i bằng -u:
# docker compose run --rm web odoo -d odoo_lab -u erp_knowledge_student --stop-after-init --no-http
docker compose up -d web
```

Nếu service trong `compose.yaml` không tên `web`, thay bằng đúng service name. Chạy trên database test trước; không cài thử trên database demo/chính của nhóm.

### 13.5. Kiểm thử

- Dùng database riêng `odoo_test`.
- Chạy automated test theo tag addon sau khi test package đã được tạo.
- Test tối thiểu: install/upgrade, ACL/record rules, workflow, version conflict, attachment, link, idempotency, timeout/retry và AI service unavailable.
- Ghi lệnh chạy, kết quả và evidence vào `docs/test/`.

### 13.6. Backup

Backup database và filestore trước migration/upgrade lớn. Không chạy `docker compose down -v` nếu chưa chủ động muốn xóa volume dữ liệu.

---

## 14. Git, Jira và quy tắc phối hợp

### 14.1. Quy trình làm việc

1. Nhận task Jira và chuyển `In Progress`.
2. Cập nhật main trước khi tạo branch.
3. Tạo branch riêng gắn Jira key.
4. Commit nhỏ, mô tả rõ.
5. Push branch và tạo Pull Request.
6. Thành viên khác review; assignee xử lý comment.
7. Leader kiểm tra dependency, security, test và merge vào `main`.
8. Chỉ chuyển Jira `Done` khi PR đã merge và Acceptance Criteria/test đạt.

Ví dụ:

```bash
git checkout main
git pull
git checkout -b feature/PMP-29-topic-tag
git add .
git commit -m "PMP-29: Implement topic and tag taxonomy"
git push -u origin feature/PMP-29-topic-tag
```

### 14.2. Quy tắc tránh xung đột khi code song song

- Mỗi task phải ghi rõ file/thư mục được phép sửa và interface phụ thuộc.
- Không hai người tự định nghĩa cùng một model/field/XML ID.
- Trước khi code model, người phụ trách phải cập nhật data dictionary/model inventory và thông báo nhóm.
- Nếu cần dùng model/field của task khác, thống nhất technical name và contract trước khi import.
- Không sửa manifest/dependency/security group chung nếu chưa thông báo Leader.
- Không merge trực tiếp vào `main`; chỉ Leader tích hợp repo gốc.
- Nếu phát hiện README/ADR không khớp code, dừng phần phụ thuộc và tạo issue cập nhật quyết định; không tự chọn cách khác.

### 14.3. Definition of Done

Một task chỉ được xem là Done khi:
- Code đúng decision/ADR và technical contract chung.
- Có test phù hợp; test pass trên database test.
- Không có quyền vượt quá role/policy.
- Không hard-code secret hoặc dữ liệu cá nhân.
- Có log/evidence và tài liệu cần cập nhật.
- PR được review và Leader merge.

---

## 15. Phân công phạm vi theo module (định hướng)

Phân công chi tiết theo Jira có thể thay đổi, nhưng interface chung không thay đổi nếu chưa có quyết định mới.

| Workstream | Phạm vi | Tài liệu/đầu ra cần cập nhật |
|---|---|---|
| G0 / Architecture | Odoo edition, native inventory, ADR, module dependency, model contract | `assumptions-and-g0.md`, `native-model-inventory.md`, ADR |
| Core / Workflow | Article extension, state transition, submit/approve/return, snapshot/version | `workflow-and-states.md`, data dictionary, tests |
| Security / Taxonomy | Owner+Group, ACL/rules, attachment/link, Topic+Tag | `access-control-matrix.md`, `taxonomy-design.md`, security tests |
| AI / Integration / QA | Internal AI service, AI-01/02 contract, job, evaluation, integration tests | `ai-infrastructure-design.md`, dataset cards, test report |

Mỗi thành viên có thể hỗ trợ chéo, nhưng mỗi model/file cần một người chịu trách nhiệm chính và một người review.

---

## 16. Tài liệu chuẩn và thứ tự đọc

1. `README.md` — quyết định chung, quy tắc làm việc và cấu trúc repo.
2. `Knowledge/README.md` — mục lục tài liệu Knowledge.
3. `Knowledge/REQUIREMENTS.md` — yêu cầu, main flow, RQ và AC.
4. `Knowledge/CUSTOMIZATION.md` — kế hoạch chuyển thể/custom Odoo.
5. `Knowledge/EXAMPLES.md` — dữ liệu và tình huống minh họa.
6. `CUSTOMIZATION_GUIDE.md` — hướng dẫn custom Odoo chung.
7. `AI_REQUIREMENTS_STANDARD.md` — yêu cầu huấn luyện/đánh giá AI.
8. `REFERENCE_SOURCES.md` — nguồn tham khảo và giới hạn dẫn chứng.
9. `docs/00_project-charter/assumptions-and-g0.md` và các tài liệu trong `docs/02_design/` — quyết định chi tiết đã được xác nhận.

Nếu hai tài liệu mâu thuẫn:
1. Không tự chọn theo ý cá nhân.
2. Báo Leader và tạo Jira issue.
3. Leader kiểm tra SRS/đặc tả/biên bản họp và ghi ADR hoặc cập nhật decision record.
4. Cập nhật README cùng các tài liệu liên quan.
5. Sau đó mới tiếp tục phần code bị ảnh hưởng.

---

## 17. Workflow — Đang khá thống nhất
Workflow: One-step Approval
- Draft → Pending Review → Published → Archived.

Rules:
- Author tạo và gửi bài.
- Reviewer duyệt hoặc trả lại kèm lý do.
- Author không tự duyệt bài của mình.
- Chỉ công bố đúng phiên bản đã được duyệt.
- Sửa bài đã công bố tạo revision mới.
- AI chỉ tạo Proposal/Draft.

Return:
Pending Review → Draft, kèm lý do.

Version:
Bài đã công bố muốn chỉnh sửa phải tạo revision mới
và được duyệt lại.

AI:
Chỉ tạo Proposal/Draft.
Approved by: Trâm
Approval date: 27/12/2026
---


## 19. Topic và Tag — Cơ bản khớp  
D. Topic và Tag — Cơ bản khớp
| Taxonomy | Topic + Tag |
| Topic | Tối đa 3 cấp, mỗi bài có 1 Primary Topic, Topic đã dùng được lưu trữ khi ngừng sử dụng. |
| Tag | Nhiều từ khóa phẳng cho mỗi bài |
| Category | Không tạo riêng trong MVP |
| Archive | Giữ liên kết lịch sử |

## 20. AI Service — Chưa chốt queue
### AI Service và xử lý tác vụ

| Hạng mục | Quyết định | Trạng thái |
|---|---|---|
| AI Service | Chạy nội bộ Local/LAN | Confirmed |
| Queue | Tác vụ dài xử lý nền bằng background job | Confirmed |
| Queue framework | Chọn sau khi xác minh khả năng tương thích Odoo 19 | Confirmed |
| AI-01 Dataset | Câu hỏi và bài tri thức có nhãn relevance | PENDING_VERIFY |
| AI-02 Dataset | Hồ sơ đã giải quyết và bài tri thức được duyệt | PENDING_VERIFY |
| AI Output | Proposal/Draft, cần người dùng xem xét | Confirmed |
| AI Failure | Knowledge core tiếp tục hoạt động khi AI lỗi | Confirmed |

### Quy tắc dữ liệu AI

- KNW-AI-01 cần tối thiểu 500 contexts, 2.000 candidates,
  5.000 cặp có nhãn và 100 contexts test.
- KNW-AI-02 cần tối thiểu 500 cặp có nguồn được review
  và 100 input test.
- Chỉ sử dụng dữ liệu có nguồn và quyền sử dụng rõ ràng.
- Dữ liệu phải được chia theo nguồn gốc để tránh trùng
  giữa train và test.
- Chưa có bằng chứng đủ số lượng thì giữ PENDING_VERIFY.
- Người phụ trách AI cập nhật dataset card và manifest
  trong docs/02_design/.
### DEC-01 — Knowledge Native hay Custom

Decision: Custom Knowledge

Status: Accepted

Approved by: Trâm

Approval date: 27/12/2026

Reason:
- knowledge = uninstallable trong DB Leo.
- Không tìm thấy model chứa knowledge trong ir_model.
- Add-on Knowledge chưa xuất hiện trong container.

Implementation:
- Add-on: erp_knowledge_student
- Proposed model: erp.knowledge.article
- Dependencies: base, mail

Evidence:
- docs/G0/PMP-36-evidence.md
- docs/decisions/ADR-001-knowledge-native-or-custom.md
