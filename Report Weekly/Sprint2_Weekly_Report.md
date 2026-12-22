# WEEKLY REPORT — SPRINT 2

## 1. Thông tin chung

| Hạng mục | Nội dung |
|---|---|
| Học phần | Công nghệ phần mềm (CNPM 122005) — UTH |
| Sprint | Sprint 2 — Phân tích yêu cầu, thống nhất phạm vi và chuẩn bị triển khai Knowledge |
| Thời gian | 16/12/2026 – 22/12/2026 |
| Mục tiêu | Tìm hiểu Business Requirement; chốt Scope; phân công và bóc tách FR; làm rõ hai chức năng AI; thống nhất tên và khung module; phác thảo Activity Diagram. |
| Repository | https://github.com/tramnhb401-gif/-noname- |
| Jira Board | https://danghuynhnganvy2410.atlassian.net/jira/software/projects/PMP/boards/2/backlog |
| Thành viên | Trâm (Leader — `tramnhb401-gif`), Vy (`vy54`), Huy (`Victor-7z`), Tứ (`Nguyen-Phu-Tu`) |
| Người tổng hợp | Nguyễn Hồng Bảo Trâm |
| Ngày lập | [20/12/2026] |

---

## 2. Kế hoạch Sprint 2

### 2.1. Mục tiêu

1. Làm rõ Business Requirement và thống nhất phạm vi In-scope/Out-of-scope.
2. Lập danh sách FR và phân công người phụ trách/review.
3. Bóc tách FR thành luồng xử lý, dữ liệu vào/ra, điều kiện, ngoại lệ và Acceptance Criteria thành file báo cáo .md
4. Làm rõ đầu vào/đầu ra và cách hoạt động của hai chức năng AI.
5. Thống nhất tên kỹ thuật, cấu trúc và tạo khung addon/module.
6. Phác thảo Activity Diagram cho các luồng nghiệp vụ đã thống nhất.

### 2.2. Danh sách Jira

| Mã Task | Công việc | Đầu ra dự kiến | Reporter | Assignee | Estimate | Deadline |
|---|---|---|---|---|---:|---|
| `PMP-31` | Tìm hiểu Business Requirement, chốt Scope và phân công FR | Business Requirement; In-scope/Out-of-scope; danh sách FR và bảng phân công | Trâm | Cả nhóm | 3 | |
| `PMP-32` | Bóc tách FR chi tiết 01, 02, 03 | Đặc tả FR-01, FR-02, FR-03; luồng chính/ngoại lệ; dữ liệu; Acceptance Criteria | Trâm | Vy, Huy, Tứ | 3 | 19/12/2026 |
| `PMP-33` | Bóc tách FR chi tiết 04, 05, 06 | Đặc tả FR-04, FR-05, FR-06; luồng chính/ngoại lệ; dữ liệu; Acceptance Criteria | Trâm | Vy, Huy, Tứ | 3 | 19/12/2026 |
| `PMP-34` | Bóc tách FR chi tiết 07, 2 models AI | Đặc tả FR-07 và hai chức năng AI; input/output, vai trò, luồng xử lý|  Trâm | Trâm, Vy, Huy, Tứ | 3 | 19, 20 /12 |
| `PMP-35` | Thống nhất tên và khai báo khung module | Tên addon/module; cấu trúc thư mục; manifest và file khởi tạo | Trâm | Trâm, Vy | 2 | 21 /12/2026 |
| `PMP-36` | Phác thảo Activity Diagram và vẽ diagram | Activity Diagram; file nguồn và hình xuất để đưa vào tài liệu | Trâm | Vy, Huy, Tứ | 3 | 22 /12/2026 |

### 2.3. Definition of Done

- Có đầu ra đúng mô tả task và được lưu trong repository/tài liệu chung.
- Nội dung thống nhất với Scope và quyết định chung của nhóm.
- Có người review; góp ý quan trọng đã xử lý hoặc được ghi thành tồn đọng.
- Nếu có code: ghi rõ môi trường, cách chạy thử và kết quả kiểm tra.
- Có link Jira, commit/PR hoặc đường dẫn tài liệu để đối chiếu.
- Trạng thái trong báo cáo khớp trạng thái Jira.

---

## 3. Kết quả thực tế và bằng chứng nghiệm thu

| Mã Task | Trạng thái cuối Sprint | Kết quả thực tế || Người review |
|---|---|---|---|---|
| `PMP-31` | ` Done` | [Business Requirement, Scope, danh sách và phân công FR] | | Trâm |
| `PMP-32` | ` Done` | [Kết quả thực tế FR-01, FR-02, FR-03] |  | Trâm |
| `PMP-33` | ` Done` | [Kết quả thực tế FR-04, FR-05, FR-06] | | Trâm |
| `PMP-34` | ` Done` | [Kết quả FR-07 và hai chức năng AI] || Trâm |
| `PMP-35` | ` Done` | [Tên module, cấu trúc đã tạo, kết quả kiểm tra] | | Trâm |
| `PMP-36` | `Blocked` | Diagram chưa hoàn thành và lưu tồn đọng vào Sprint 3 | | Trâm |

### 3.1. Quyết định đã thống nhất

> 

| Nội dung | Quyết định/kết luận | Trạng thái | Bằng chứng |
|---|---|---|---|
| Business Requirement | Xây dựng phân hệ Knowledge trong Odoo để quản lý tri thức nội bộ: tạo và chỉnh sửa bài viết, phân loại, phân quyền truy cập, duyệt và công bố, tìm kiếm và lưu lịch sử phiên bản. Tích hợp AI hỗ trợ tìm kiếm tri thức và tạo bài viết nháp từ dữ liệu nghiệp vụ đã xử lý. | Confirmed | 	README.md – Mục 2; Knowledge/REQUIREMENTS.md |
| Scope | 	In-scope: Quản lý bài viết Knowledge; quy trình Draft → Pending Review → Published; Topic + Tag; phân quyền Owner + Group; quản lý phiên bản; hai chức năng AI. Out-of-scope: Không xây dựng CMS riêng song song; không thêm Company vào phạm vi MVP; AI không tự động công bố bài viết; không dùng API AI cloud bên thứ ba thay cho model nhóm phải tự huấn luyện | Confirmed | README.md – Mục 2.2, 7, 8, 9, 10 |
| Phân công FR | 	Chia nhóm FR-01 đến FR-07 và hai chức năng AI theo các task PMP-32, PMP-33, PMP-34, PMP-35, trong đó các thành viên asignee theo từng subtask. Người phụ trách và người review cụ thể cần đối chiếu bảng phân công Jira/biên bản họp. | Confirmed  | Jira PMP-31 đến PMP-35; bảng phân công FR |
| Tên addon/module | Thống nhất tên addon là erp_knowledge_student, đặt tại custom_addons/erp_knowledge_student/. | Confirmed  | README.md – Mục 4.1, 4.2 |
| Khung module | Thống nhất cấu trúc gồm models/, services/, security/, views/, data/, demo/, wizard/, controllers/, tests/. Sử dụng Odoo ORM; các thành viên tuân thủ chung tên model, field, XML ID và dependency. | Confirmed | README.md – Mục 4.1, 4.3, 14 |
| Activity Diagram | Mô hình các luồng | Pending | Jira PMP-36 tạm lưu đọng Sprint sai |
| Hai chức năng AI | KNW-AI-01: Tìm kiếm tri thức theo câu hỏi, trả về bài viết/đoạn nội dung liên quan kèm nguồn và phiên bản. KNW-AI-02: Tạo đề xuất bài viết Knowledge từ case/ticket đã giải quyết và được phép sử dụng; kết quả là Draft/Proposal để con người kiểm tra, không tự công bố. | Confirmed | README.md – Mục 10.2; AI_REQUIREMENTS_STANDARD.md; Knowledge/REQUIREMENTS.md |

---

## 4. Tỷ lệ hoàn thành Sprint 2

- Tổng số task: **6**.
- Số task Done: **5/5** parent + subtask **9/9**.
- Tỷ lệ hoàn thành: **100%**.

* **Theo tổng thời gian ước tính (Effort):** `14h` / `14h` → **`100%`**
---

## 5. Đánh giá đóng góp từng thành viên
| Thành viên | GitHub | Mức độ hoàn thành | Khó khăn hỗ trợ|  |
| :--- | :--- | :---: | :--- | :--- |
| **Trâm (Leader)** | `tramnhb401-gif` | 100% | Chưa thể chia task Jira và quản lý branch một cách thống nhất, từ đầu chia nhầm FR07, FR06 cho 2 models AI không khớp  |  |
| **Vy** | `vy54` | 100% |  4 đứa không hiểu ý nhau, mỗi đứa mỗi suy nghĩ nên bị rối loạn và còn xung đột nhiều  |
| **Vũ Huy** | `Victor-7z` |100%  | Đọc TẤT CẢ tài liệu đều bị khó hiểu | |
| **Tứ** | `Nguyen-Phu-Tu` |100%  | Đầu tiên là chưa thành thạo phân rã functional chức năng, đặc biệt là xác định các ràng buộc và trường hợp ngoại lệ (do bản thân chưa hiểu ý đồng đội) Chưa nắm được quy trình thống nhất Jira và Git, mất nhiều thời gian vì thống nhất tên model và các task vụ, dẫn đến phải điều chỉnh một số tài liệu. |


---

## 6. Tồn đọng, rủi ro và phương án xử lý

| Vấn đề/task liên quan | Ảnh hưởng | Nguyên nhân | Người phụ trách | Hướng xử lý | Hạn xử lý |
|---|---|---|---|---|---|
| PMP-45, 46, 47, 48 | Hai model Ai bị chia sai và chia cho các thành viên làm nhiều lần | Leader chia sai task và nhiệm vụ ngay từ đầu | Trâm, Vy, Huy, Tứ | Phân chia lại vào Sprint sau | Tuần sau |
| PMP-35 | Phải viết lại file Readme.md, thống nhất nhiều lần | Phương án đề cử do nhóm chốt chưa khớp với yêu cầu thầy | Trâm | Sửa lại các đề cử phù hợp theo requitement | tuần sau |


### 6.1. Nội dung chuyển sang Sprint tiếp theo

- FR/Acceptance Criteria còn thiếu
- Diagram cần chỉnh sửa
- Khung module chưa kiểm tra được
- Quyết định còn Pending/Blocked

---

## 7. Kế hoạch Sprint tiếp theo và biên bản họp

### 7.1. Mục tiêu dự kiến

1. Chỉnh sửa file Readme.md và phân công lại FR cho các thành viên.
2. Hoàn thiện Activity Diagram và tài liệu thiết kế.
3. Bắt đầu triển khai phần module đã được thống nhất.

### 7.2. Biên bản họp Sprint Review/Planning

| Hạng mục | Nội dung |
|---|---|
| Thời gian | [Ngày 22/12/2026, 18 giờ -20 giờ] |
| Hình thức | [Google Meet] |
| Thành viên tham dự | 4/4 |
| Nội dung đã báo cáo | 5 luồng FR, 2 models AI, Readme.md |
| Quyết định đã chốt | Chốt được report |
| Vấn đề chưa giải quyết | Chỉnh sửa file Readme.md và phân công lại FR cho các thành viên. Vẽ các luông Activity Diagram và chốt tài liệu thiết kế. |
| Người ghi biên bản | Trâm |

---

## 8. Tổng kết Sprint 2

### 8.1. Kết quả đạt được

- Kết quả đã hoàn thành (như mục 3.1)

### 8.2. Bài học kinh nghiệm

- Phải đọc kỹ requirement của thầy hơn để chốt phương án.
- Vấn đề trong phân công, estimate, trao đổi và review.
- Cần kỹ càng từ bước chia công việc hơn.

### 8.3. Đánh giá chung
Nhóm chưa có file chốt cuối cùng nên còn gặp khó khăn,
---
**Người tổng hợp:** Trâm
**Ngày cập nhật cuối:** [22/16/2026]  
**Phiên bản:** `v1.0`
