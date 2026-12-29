# WEEKLY REPORT — KNW SPRINT 3 (Odoo 19 Custom Knowledge)

## 1. Thông tin chung Sprint 3

| Hạng mục | Nội dung |
| :--- | :--- |
| **Học phần** | Công nghệ phần mềm (CNPM 122005) — ĐH Giao thông Vận tải TP.HCM |
| **Dự án** | Odoo 19 Custom Knowledge |
| **Sprint** | KNW Sprint 3 — Phân tích, đặc tả nghiệp vụ và chốt nền tảng G0 |
| **Thời gian** | 25/12/2026 – 29/12/2026 |
| **Mục tiêu Sprint** | Hoàn thiện đặc tả các Main Flow, taxonomy và access policy; rà soát ADR/G0; chuẩn bị nền tảng custom add-on erp_knowledge_student trước khi triển khai sâu. |
| **Repo GitHub** | https://github.com/tramnhb401-gif/Odoo_19_ERP_Lab |
| **Jira Board** | https://danghuynhnganvy2410.atlassian.net/jira/software/projects/PMP/boards/2/backlog |
| **Thành viên (4)** | Trâm (Leader), Vy, Huy, Tứ |
| **Người tổng hợp** | Trâm — Ngày chốt số liệu: 29/12/2026 |
| **Trạng thái báo cáo** | Leader đã duyệt theo bản báo cáo cung cấp; các hạng mục G0 vẫn còn Pending/PENDING_VERIFY. |

---

## 2. Kế hoạch ban đầu (Sprint 3 Plan)

Sprint 3 tập trung vào phân tích yêu cầu, xác nhận nền tảng Odoo 19 Community, thống nhất quyết định kiến trúc và hoàn thiện đặc tả nghiệp vụ cho các Main Flow của phân hệ Knowledge.

| Mã Task | Loại | Tên công việc | Assignee | Trạng thái Jira | Deadline |
| :--- | :---: | :--- | :--- | :---: | :---: |
| PMP-35 | Parent | Requirement & Scope Analysis | Trâm Nguyễn | In Review | 26/12/2026 |
| PMP-36 | Parent | Odoo 19 Community Validation | Trâm Nguyễn | In Review | 26/12/2026 |
| PMP-73 | Parent | ADR-001 & G0 Decision Log | Trâm Nguyễn | In Review | 26/12/2026 |
| PMP-80 | Parent | MF-01 Article Management Specification | Vy | In Review | 29/12/2026 |
| PMP-88 | Parent | MF-04 Article Version Specification | Vy | In Review | 29/12/2026 |
| PMP-102 | Parent | MF-03 AI-01 Retrieval Specification | Vũ Đỗ Quang Huy | In Review | 29/12/2026 |
| PMP-124 | Parent | MF-05 Draft Generation Specification | Nguyễn Phú Tứ | In Review | 29/12/2026 |
| PMP-129 | Parent | Taxonomy & Access Policy Specification | Trâm Nguyễn | In Review | 29/12/2026 |
| PMP-146 | Parent | G0 Review & Approval | Trâm Nguyễn | In Progress/ Blocked | 29/12/2026 |
| PMP-156 | Parent | MF-02 Article Review & Publication Specification | Trâm Nguyễn | In Progress | 29/12/2026 |

**Quy mô Sprint theo báo cáo nguồn:** 12 task cha, 75 subtask, tổng cộng 87 issue.

---
# 3. Kết quả thực tế & Bằng chứng nghiệm thu

### 3.1. Kết quả thực tế theo Jira

Bảng dưới đây ghi nhận kết quả theo các task cha được liệt kê trong phạm vi báo cáo. Cột **Lead review** phản ánh việc Trâm rà soát nội dung/bằng chứng; cột **Trạng thái Jira** vẫn giữ nguyên trạng thái được ghi nhận trong dữ liệu xuất Jira. Review nội bộ không tự động làm thay đổi trạng thái Jira hoặc đồng nghĩa task đã Done.

| Jira Key | Nội dung | Assignee | Kết quả thực tế / Bằng chứng | Lead review | Trạng thái Jira |
|---|---|---|---|---|---|
| PMP-35 | Requirement & Scope Analysis | Trâm Nguyễn | Có tài liệu RTM tại docs/G0/PMP-35-RTM.md. | Lead tự rà soát tài liệu phụ trách; cần tiếp tục đối chiếu yêu cầu và bằng chứng nguồn. Đây không phải review độc lập. | Done |
| PMP-36 | Odoo 19 Community Validation | Trâm Nguyễn | Có tài liệu evidence tại docs/G0/PMP-36-evidence.md. | Lead tự rà soát; cần ghi rõ ngày, nguồn và kết quả kiểm tra để đủ căn cứ xác minh. Đây không phải review độc lập. | Done |
| PMP-73 | ADR-001 & G0 Decision Log | Trâm Nguyễn | Decision log ghi ADR-001 là Accepted; trạng thái tổng thể G0 vẫn là Pending. | Lead tự rà soát quyết định và log. Chấp nhận ADR-001 không đồng nghĩa G0 đã đóng. | Done |
| PMP-80 | MF-01 Article Management Specification | Vy | Đã nhận đặc tả có actor, yêu cầu, sơ đồ, luồng chính/ngoại lệ, mô hình dữ liệu và Acceptance Criteria. | Đã review nội dung Check list G0, bám sát Workflow, có diagram đầy đủ | Done |
| PMP-88 | MF-04 Article Version Specification | Vy | Đã nhận đặc tả về vòng đời phiên bản, quy tắc tạo bản mới, giữ bản hiện hành khi chờ duyệt và khôi phục thành bản mới. | Đã review nội dung; cần làm rõ thời điểm tạo version và bước phê duyệt khi khôi phục| Done |
| PMP-102 | MF-03 AI-01 Retrieval Specification | Vũ Đỗ Quang Huy | Đã nhận đặc tả AI-01 để review; báo cáo riêng được dẫn tại docs/reports/weekly-03-huy.md. | Đã tiếp nhận để review, chưa xác minh đủ bằng chứng dữ liệu, đánh giá AI. Chưa có dataset card, nhãn, split và kết quả đánh giá trước khi kết luận readiness. Nếu chỉ nộp riêng MF03 thì ổn, có đầy đủ yêu cầu diagram, RTM, ACl | In Review/ Done |
| PMP-124 | MF-05 Draft Generation Specification | Nguyễn Phú Tứ | Đã nhận đặc tả Draft Generation; báo cáo riêng được dẫn tại docs/reports/weekly-03-tu.md. Nội dung hiện có sử dụng ví dụ giả lập. | Đã tiếp nhận để review, chưa xác minh đủ bằng chứng nguồn dữ liệu AI-02, chưa định nghĩa rõ trạng thái job. Cần manifest, nguồn được phép, cặp dữ liệu đã duyệt và test set. | In Review |
| PMP-129 | Taxonomy & Access Policy Specification | Trâm Nguyễn | Có nội dung taxonomy và access policy trong bộ hồ sơ G0. CSV mới ghi nhận PMP-130 dưới PMP-129. | Lead tự rà soát; cần làm rõ phạm vi thao tác của Knowledge Admin khi đồng thời là tác giả và quy tắc không tự duyệt. Leader review trạng thái/người phụ trách PMP-130 trên Jira. | Done |
| PMP-146 | G0 Review & Approval | Trâm Nguyễn | Công việc review và tổng hợp điều kiện đóng G0 đang được thực hiện; các điểm còn thiếu được liệt kê tại mục 5. | **Chưa thể xác nhận nghiệm thu G0** vì AI-01/AI-02, hạ tầng/queue AI và phê duyệt tài liệu còn Pending/PENDING_VERIFY. | In progress|
| PMP-156 | MF-02 Article Review & Publication Specification | Trâm Nguyễn | Có tài liệu docs/02_design/mf02-article-review-publication.md, gồm truy vết FR/MF/RQ/AC, luồng gửi–rà soát–trả về–công bố, sơ đồ, thiết kế dữ liệu dự kiến và AC-MF02-01 đến AC-MF02-10. Tài liệu hiện ghi Proposed. | Lead tự rà soát; **chưa có review độc lập hoặc xác nhận phê duyệt**. Cần chốt phạm vi Reviewer, sửa sau gửi, thời điểm công bố và ghi người/ngày duyệt thực tế. | In Progress |

### 3.2. Các điểm cần thống nhất trước khi nghiệm thu

- **Thời điểm tạo version:** workflow mô tả tạo phiên bản khi gửi duyệt hoặc sửa bài; MF-04 mô tả tạo bản khi gửi lần đầu, tạo bản cập nhật hoặc khôi phục. Cần thống nhất để tránh tạo version mới khi chỉ lưu nháp.
- **Khôi phục phiên bản:** workflow mô tả khôi phục lên Current; MF-04 mô tả khôi phục thành bản mới. Cần ghi rõ có cần qua bước phê duyệt hay không.
- **Nguồn tham chiếu:** MF-01 nêu trường nguồn có thể là Text hoặc One2many; MF-04 nêu kiểu cho ảnh chụp nguồn. Cần chốt kiểu dữ liệu và cách liên kết nguồn theo từng version trong thiết kế chung.
- **AI-01 và AI-02:** đã có đặc tả để review nhưng bằng chứng dataset, nguồn dữ liệu, chia tập và kết quả đánh giá vẫn PENDING_VERIFY.
- **G0:** ADR-001 đã Accepted, nhưng G0 tổng thể vẫn Pending; không ghi G0 hoàn tất cho đến khi đủ bằng chứng và có phê duyệt thực tế.

---

## 4. Tỷ lệ hoàn thành Sprint 3

- **Theo trạng thái Jira:** Xét theo các task parent có 7 task done, 3 in review, 2 in progress, 2 to do
- **Theo effort:** Chưa có dữ liệu Estimate đầy đủ để tính tỷ lệ theo thời gian.
- **Theo G0:** ADR-001 đã Accepted, nhưng G0 tổng thể vẫn Pending.
- **Theo đầu ra nghiệp vụ:** Các đặc tả chính đã được xây dựng và đưa vào review; chưa đồng nghĩa với việc các task đã Done hoặc chức năng đã được triển khai, kiểm thử.

---

## 5. Đánh giá từng thành viên

| Thành viên | Kết quả / Đóng góp nổi bật | Việc còn tiếp tục |
| :--- | :--- | :--- |
| **Trâm (Leader)** |  Điều phối phân tích yêu cầu, xác nhận nền tảng Odoo 19, ADR/G0, Taxonomy & Access Policy và đặc tả MF-02; tổng hợp kết quả Sprint. | Hoàn tất review, xác nhận các quyết định MF-02, bổ sung minh chứng và điều phối đóng G0. |
| **Vy** |Xây dựng đặc tả MF-01 Article Management và MF-04 Article Version. | Xử lý nhận xét review, thống nhất quy tắc versioning và cập nhật trạng thái/bằng chứng Jira. |
| **Vũ Đỗ Quang Huy** | Xây dựng đặc tả MF-03 / AI-01 Retrieval và báo cáo công việc cá nhân. | Bổ sung bằng chứng dataset, nhãn, chia tập và kết quả đánh giá AI-01. |
| **Nguyễn Phú Tứ** |Xây dựng đặc tả Draft Generation và báo cáo công việc cá nhân. | Bổ sung manifest, nguồn dữ liệu được phép, dữ liệu đã duyệt và tập kiểm thử AI-02. |

---

## 6. Kết quả Build / Run / Test & Quyết định kỹ thuật

### 6.1. Quyết định nền tảng

- ADR-001: **Accepted** — sử dụng custom add-on erp_knowledge_student, không sử dụng native Knowledge.
- Dependencies được xác định: base, mail.
- G0 tổng thể: **Pending**.

### 6.2. Kiểm tra trạng thái Git, môi trường Odoo và DB

Trong quá trình triển khai thử nghiệm custom add-on erp_knowledge_student, Leader đã kiểm tra trạng thái repository, môi trường Docker, cấu trúc dữ liệu và quyền truy cập trên DB Leo.

#### 6.2.1. Trạng thái Git

| Hạng mục | Kết quả kiểm tra |
|---|---|
| Repository | D:\Leo\BaiHoc\CNPM\Odoo_lab |
| Branch | feature/Trâm |
| HEAD | 827de38 — Initial Odoo 19 ERP lab project |
| Working tree | Chưa sạch; còn thay đổi chưa commit |
| File đã sửa | .env.example, README.md, compose.yaml |
| File/thư mục mới chưa được Git theo dõi | custom_addons/, Weekly_report_03.md, docs/, Knowledge/, PMP/, SRS/, SWD/, config/odoo.conf.backup, package.json|

**Nhận xét:** Các thay đổi phục vụ triển khai và tài liệu dự án đã xuất hiện trong working tree, nhưng chưa có commit riêng ghi nhận bộ thay đổi này. Vì vậy, 827de38 chỉ là commit hiện tại được kiểm tra, không đại diện cho toàn bộ trạng thái mã nguồn đang làm việc. Cần rà soát file trước khi stage và tạo commit phù hợp.

#### 6.2.2. Trạng thái môi trường và cơ sở dữ liệu

| Hạng mục | Kết quả thực tế |
|---|---|
| Database container | odoo-lab-db-1 — image postgres:15, trạng thái healthy |
| Odoo container | odoo-lab-web-1 — image odoo:19.0, đang chạy |
| Port mapping | 127.0.0.1:8069 → 8069/tcp |
| Database được kiểm tra | Leo |
| web.base.url | http://localhost:8069 |
| Bảng custom | public.erp_knowledge_article đã được tạo |
| Security groups | Đã nạp 4 nhóm: reader, author, reviewer, admin (ID 17–20) |
| Quyền Administrator | uid = 1 (Administrator) đã được gán gid = 20 (Knowledge / Admin) |
| Dữ liệu kiểm thử | Bảng erp_knowledge_article hiện có 0 bản ghi |

**Nhận xét:** Môi trường Odoo 19 và PostgreSQL đã chạy; cấu trúc bảng custom và các nhóm quyền đã xuất hiện trên DB Leo. Đây là bằng chứng cho bước triển khai kỹ thuật ban đầu của module, chưa phải bằng chứng hoàn tất các luồng nghiệp vụ hoặc kiểm thử phân quyền.

#### 6.2.3. Kiểm thử giao diện và các phần chưa hoàn tất

| Hạng mục | Trạng thái | Ghi chú |
|---|---|---|
| Docker DB/Web | Đã chạy | DB healthy, Web đang chạy |
| Tạo bảng custom | Đã xác minh | public.erp_knowledge_article |
| Nạp security groups | Đã xác minh | Đủ 4 nhóm quyền |
| Gán quyền Knowledge Admin | Đã xác minh | Administrator (uid=1) được gán nhóm Admin (gid=20) |
| Tạo dữ liệu bài viết kiểm thử | Chưa thực hiện | Hiện có 0 bản ghi |
| Kiểm thử giao diện | Chưa hoàn tất | Gặp lỗi ERR_TOO_MANY_REDIRECTS khi thao tác trên trình duyệt |
| Kiểm thử đủ 4 vai trò | Chưa hoàn tất | Chưa có kết quả kiểm thử độc lập cho từng vai trò |
| Kiểm thử workflow và AI | Chưa hoàn tất | Chưa có bằng chứng chạy end-to-end |

#### 6.2.4. Kết luận và công việc tiếp theo

- **Đã xác minh kỹ thuật:** Môi trường Odoo 19 và PostgreSQL hoạt động; module erp_knowledge_student đã tạo bảng public.erp_knowledge_article, nạp đủ 4 security groups và gán nhóm Knowledge / Admin cho tài khoản Administrator trên DB Leo.
- **Chưa hoàn tất:** Chưa có commit riêng cho bộ thay đổi hiện tại; bảng bài viết chưa có dữ liệu kiểm thử; chưa hoàn tất kiểm thử UI, 4 vai trò, workflow và AI. Giao diện hiện còn gặp lỗi ERR_TOO_MANY_REDIRECTS.
- **Hướng xử lý tiếp theo:** Rà soát working tree và tạo commit có phạm vi rõ ràng; xử lý lỗi chuyển hướng; tạo dữ liệu kiểm thử; kiểm tra quyền theo từng vai trò và thực hiện các luồng nghiệp vụ trước khi kết luận module đạt yêu cầu.

**Lưu ý về phạm vi xác nhận:** Các kết quả trên phản ánh trạng thái tại thời điểm kiểm tra trên DB Leo. Không sử dụng các kết quả này để kết luận toàn bộ G0 đã hoàn tất hoặc toàn bộ module đã nghiệm thu.
### 6.3. Trạng thái G0

| Hạng mục | Trạng thái |
| :--- | :---: |
| ADR-001 — Custom Knowledge | Accepted |
| Workflow, Taxonomy & Access Policy | Đã có nội dung đặc tả|
| AI-01 Retrieval | Pending |
| AI-02 Draft Generation | Pending |
| Hạ tầng / queue AI | Pending |
| G0 tổng thể | **Pending** |

---

## 7. Tồn đọng (Backlog) & Phương án xử lý

| Vấn đề | Người phụ trách | Hướng xử lý |
| :--- | :--- | :--- |
| Chưa xác minh đầy đủ dữ liệu và kết quả đánh giá AI-01 | Huy | Bổ sung dataset card, thông tin nhãn/chia tập và kết quả đánh giá. |
| Chưa xác minh nguồn dữ liệu và manifest AI-02 | Tứ | Bổ sung manifest, nguồn dữ liệu được phép, dữ liệu đã duyệt và tập test. |
| Hạ tầng / queue AI chưa được chốt | Trâm điều phối| Chốt phương án, tiêu chí vận hành và kế hoạch kiểm thử. |
| MF-02 còn Proposed, chưa xác nhận đầy đủ quyết định nghiệp vụ và người duyệt | Trâm | Hoàn tất review, cập nhật quyết định và trạng thái tài liệu/Jira. |
| Các đặc tả đang In Review | Owner tương ứng; Trâm điều phối | Tiếp nhận nhận xét, cập nhật tài liệu và xác nhận kết quả review trên Jira. |
| Quy tắc versioning giữa workflow và MF-04 chưa thống nhất | Vy | Thống nhất thời điểm tạo phiên bản và cách khôi phục. |
| Phạm vi issue/subtask của Sprint cần đối chiếu | Trâm | Đối chiếu lại Sprint trên Jira trước khi chốt tổng issue và tỷ lệ hoàn thành. |

---

## 8. Kế hoạch Sprint tiếp theo & Biên bản họp

### 8.1. Mục tiêu dự kiến

1. Hoàn tất review và cập nhật các đặc tả nghiệp vụ đang In Review.
2. Chốt các nội dung còn Pending của G0, đặc biệt là AI-01, AI-02 và hạ tầng AI.
3. Hoàn thiện bằng chứng cho custom add-on erp_knowledge_student, đưa mã nguồn lên nhánh/PR và cài thử trên DB test.
4. Tiếp tục tổng hợp Screen Flow cho các Main Flow, bảo đảm liên kết với đặc tả tương ứng.
5. Đối chiếu Jira và cập nhật trạng thái task theo Acceptance Criteria thực tế.
6. Gộp/chốt spec còn thiếu; cài sạch module trên DB odoo_lab (groups, ACL, rules, 6 model khung); Huy/Tứ chốt tình trạng dataset AI-01/02 (blocker rõ)

### 8.2. Nội dung cần chốt tại Weekly Meeting

- Xác nhận các tài liệu đã review, người duyệt và ngày duyệt.
- Thống nhất các điểm còn khác nhau trong workflow và versioning.
- Xác nhận owner và kế hoạch hoàn tất AI-01, AI-02, hạ tầng AI.
- Xác nhận phạm vi Sprint và các issue còn thiếu trên báo cáo Jira.
- Thống nhất điều kiện để chuyển các task từ In Review/In Progress sang Done.
---

## 9. Xác nhận & Nguồn dữ liệu

| Hạng mục | Giá trị |
| :--- | :--- |
| **Ngày chốt số liệu** | 29/12/2026 |
| **Nguồn trạng thái công việc** | Các task Jira được liệt kê trong báo cáo Sprint 3 |
| **Tổng quy mô ghi nhận** | 12 task cha, 75 subtask, 87 issue|
| **Người kiểm tra độc lập** | Leader |
| **Người duyệt** | Leader |
| **Kết quả** | Leader đã duyệt; G0 tổng thể vẫn Pending |

---

## 10. Nguồn tài liệu trong repo

- docs/G0/G0_odoo19.md
- docs/G0/PMP-35-RTM.md
- docs/G0/PMP-36-evidence.md
- docs/G0/PMP-73-decision-log.md
- docs/G0/G0-mvp-baseline.md
- docs/G0/G0-spec-and-closure.md
- docs/decisions/ADR-001-knowledge-native-or-custom.md
- docs/01_requirements/MF-02_Review_Publish_Spec.md
- docs/02_design/ai-infrastructure-design.md
- docs/reports/weekly-03-huy.md
- docs/reports/weekly-03-tu.md

