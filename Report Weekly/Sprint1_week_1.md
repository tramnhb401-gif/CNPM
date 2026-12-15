# WEEKLY REPORT — SPRINT 1 (PMP/W1.md)

## 1. Thông tin chung Sprint 1

| Hạng mục | Nội dung |
| :--- | :--- |
| **Học phần** | Công nghệ phần mềm (CNPM 122005) — ĐH Giao thông Vận tải TP.HCM |
| **Sprint** | Sprint 1 — PMP Sprint 1 Docker, Git & ERP |
| **Thời gian** | 10/12/2026 – 21: 00 15/12/2026 |
| **Mục tiêu Sprint** | Khởi động dự án, chuẩn hóa quy trình Jira/GitHub; Các thành viên dựng thành công Odoo 19 + PostgreSQL 15 từ repo Git chung; cài 6 app chuẩn, phân quyền 5 user, import Master Data CSV và nộp báo cáo .md trả lời câu hỏi quản lý Odoo trên Git. <br>  |
| **Repo GitHub** | https://github.com/tramnhb401-gif/CNPM |
| **Jira Board** | https://danghuynhnganvy2410.atlassian.net/jira/software/projects/PMP/boards/2/backlog |
| **Thành viên (4)** | Trâm (tramnhb401-gif — Leader), Vy (vy54), Huy (Victor-7z), Tứ (Nguyen-Phu-Tu) |
| **Người tổng hợp** | Trâm (tramnhb401-gif) — Ngày lập: 15/12/2026 |

---

## 2. Kế hoạch ban đầu (Sprint 1 Plan)
| Mã Task | Loại | Tên công việc | Reporter | Assignee | Estimate | Deadline |
| :--- | :---: | :--- | :--- | :--- | :---: | :---: |
| `PMP-19` | Parent | Tổng hợp cấu trúc Odoo 19 Docker, custom addons & báo cáo `.md` | Vy (`V`) | Trâm (`TB`) | `8h` *(tổng 4 subtask)* | `15/12/2026` |
| `PMP-27` | Subtask | Thực hành Odoo 19 & nộp báo cáo cá nhân `.md` (Vy) | Trâm (`TB`) | Vy (`V`) | `2h` | `15/12/2026` |
| `PMP-28` | Subtask | Thực hành Odoo 19 & nộp báo cáo cá nhân `.md` (Vũ Huy) | Trâm (`TB`) | Vũ Huy (`VH`) | `2h` | `15/12/2026` |
| `PMP-29` | Subtask | Thực hành Odoo 19 & nộp báo cáo cá nhân `.md` (Trâm) | Vy (`V`) | Trâm (`TB`) | `2h` | `15/12/2026` |
| `PMP-30` | Subtask | Thực hành Odoo 19 & nộp báo cáo cá nhân `.md` (Tứ) | Trâm (`TB`) | Tứ (`NT`) | `2h` | `15/12/2026` |
| `PMP-20` | Parent | Hoàn thiện Weekly Report Sprint 1 (`PMP/W1.md`) & tổng kết nhóm | Vy (`V`) | Trâm (`TB`) | `4h` | `15/12/2026` |

---

## 3. Kết quả thực tế & Bằng chứng nghiệm thu

| Mã Task | Trạng thái cuối Sprint | Link Commit / Pull Request | Bằng chứng thực tế |
| :--- | :---: | :--- | :--- |
| PMP-19 | `Done` *(sau khi merge PR #1)* | [PR #1](https://github.com/tramnhb401-gif/CNPM/pull/1) (`b0032b5`,`bbd9e02`, `5442fe7`, `666d1c9`) | 24 file sạch (`compose.yaml`, `.env.example`, `config/odoo.conf.example`, 2 custom addons, `data/*.csv`, 4 báo cáo `.md`), không lộ secrets |
| PMP-20 | `In Progress` / `Done` | https://github.com/tramnhb401-gif/CNPM | Báo cáo cá nhân `.md` & `PMP/W1.md` |
---

## 4. Tỷ lệ hoàn thành Sprint 1

* **Số lượng Task hoàn thành:** Task đạt `Done` 2/2 parent + 4/4 subtask → **`[100]%`**
* **Theo tổng thời gian ước tính (Effort):** `14h` / `14h` → **`[100]%`**

---

## 5. Đánh giá từng thành viên

| Thành viên | GitHub | Mức độ hoàn thành | Đóng góp nổi bật |  |
| :--- | :--- | :---: | :--- | :--- |
| **Trâm (Leader)** | `tramnhb401-gif` | `[100%]` | Quản lý repo `CNPM` và Jira, kết nối GitHub–Jira, viết báo cáo `Bao_cao_tong_hop_Odoo_19_GitHub.md` (`666d1c9`), tổng hợp `PMP/W1.md` và review PR #1 |  |
| **Vy** | `vy54` | `[100%]` | Hoàn thành trọn bộ lab Odoo 19, đại diện đăng tải cấu trúc `odoo-lab` + báo cáo `docs/Bao_cao_ca_nhan_Odoo19_Tuan1.md` và tạo PR #1 (`b0032b5`) |  |
| **Vũ Huy** | `Victor-7z` | `[100%]` | Hoàn thành báo cáo cá nhân `Odoo-Lab-Bao-Cao.md` và đẩy commit `5442fe7` gắn mã `PMP-19` | |
| **Tứ** | `Nguyen-Phu-Tu` | `[100%]` | Đã nộp báo cáo cá nhân `Odoo-Lab-Bao-Cao.md` và đẩy commit bbd9e02 ||

---

## 6. Kết quả Build / Run / Test (Minh chứng kỹ thuật)

* **Môi trường đã kiểm chứng:** odoo:19.0 (sha256:bbd1adfd309c51fe0f37bb5393cd7af7daf4b0618abffefea7809659a33d73a0) + postgres:15(sha256:868b5ee219026c0f34c99d696d4494ccb3705cf1a18bed1e0b9de64d9c011ccd).

* **Build & Run:** docker compose config --quiet & docker compose up -d chạy ổn định tại http://localhost:8069 (bind 127.0.0.1, không mở cổng PostgreSQL ra ngoài).

* **Kiểm thử nghiệp vụ (P2P & O2C):** P001 tồn kho nhảy đúng 0 → 10 (sau Receipt PO 1.000.000₫) → 7 (sau Delivery SO 450.000₫).

* **Custom Addons & Automated Test:** Cài đặt CLI -i lab_equipment,lab_sale_extension (Exit code: 0); chạy TransactionCase trên DB riêng odoo_test (--test-enable --test-tags /lab_equipment) đạt **4/4 pass (Exit code: 0)**.

* **Persistence & Backup/Restore:** docker compose down → up -d giữ nguyên dữ liệu; Backup ZIP (DB + filestore) và Restore sang odoo_restore_test thành công.
* **An toàn Git:** Đã kiểm tra git status & .gitignore — không commit .env, config/odoo.conf, backups/.

---

## 7. Tồn đọng (Backlog) & Phương án xử lý

| Mã Task / Vấn đề | Nguyên nhân | Người phụ trách | Hướng xử lý (chuyển sang Sprint 2) |
| :--- | :--- | :--- | :--- |
| Thống nhất phạm vi và hình thức nộp bài | Tuần đầu chưa thật sự nắm hết yêu cầu kỹ thuật của GV | Cả nhóm | Phân chia cùng nộp file báo cáo và thảo luận về quá trình thực hành Odoo 19, cử một đại diện đẩy git. |
|Quy trình nhánh Git và sử dụng Jira khó khăn | Sprint 1 còn đẩy chung nhánh feature, Jira chưa thể thành thục phân công đúng để sử dụng và tạo task cùng estimate chưa hợp lý còn hơi lộn xộn | Cả nhóm | Gửi gmail hỏi thầy chờ phản hồi và lên youtube tìm hiểu cách quản lý nhân sự bằng Jira. |

---

## 8. Kế hoạch Sprint 2 (`16/12/2026 – 22/12/2026`) & Biên bản họp

### 8.1. Mục tiêu dự kiến Sprint 2 
1. Chốt tên đề tài, phạm vi nghiệp vụ và các module Odoo cần phát triển với giảng viên.
2. Phân tích yêu cầu bài toán, lập danh sách yêu cầu chức năng & phi chức năng.

### 8.2. Biên bản họp Weekly Meeting (tối Thứ Ba `15/12/2026`)
* **Thời gian & hình thức:** `19:30`, Google Meet.
* **Tham dự:** 4/4 thành viên: Trâm, Vy, Huy, Tứ
* **Nội dung đã thống nhất:**
  1. Đã rà soát toàn bộ thành viên đều nắm vững câu trả lời *"Cần quản lý những gì của Odoo trên Git"* và quy trình dựng Docker/Odoo 19.
  2. Thống nhất review & merge PR #1 vào nhánh `main`, hoàn tất nộp bài trên Portal trước hạn `00:00 ngày 16/12/2026`.
  3. Chốt quy tắc Sprint 2: mọi task bắt buộc có `Reporter ≠ Assignee`, `Start Date`, `Due Date` (1–2 ngày), `Estimation` (giờ), nhánh riêng gắn mã `PMP-x` và Pull Request review trước khi `Done`.
