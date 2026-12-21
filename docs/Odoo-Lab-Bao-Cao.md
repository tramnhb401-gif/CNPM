# Báo cáo thực hành: Odoo 19 Community trên Docker

Môn: Công nghệ phần mềm
Môi trường: Windows 11, Docker Desktop (WSL 2), Odoo 19.0 Community, PostgreSQL 15

## 1. Đã làm được gì

| # | Hạng mục | Kết quả |
|---|---|---|
| 1 | Cài Docker Desktop (WSL 2) | Chạy được `docker run hello-world` |
| 2 | Dựng Odoo + PostgreSQL bằng Docker Compose | Truy cập được `http://localhost:8069` |
| 3 | Tạo database `odoo_lab`, cài 6 app chuẩn | Contacts, CRM, Sales, Purchase, Inventory, Invoicing |
| 4 | Cấu hình công ty, dữ liệu mẫu | Vietnam, VND, 2 đối tác, 4 sản phẩm |
| 5 | Quy trình mua hàng (Purchase-to-Pay) | Hoàn tất |
| 6 | Quy trình bán hàng (Order-to-Cash) | Hoàn tất |
| 7 | Quy trình sản xuất (Manufacturing) | Hoàn tất |
| 8 | Repo Git trên GitHub | Hoàn tất |
| 9 | Custom module `lab_equipment` | Cài và kiểm thử xong |
| 10 | Custom module `lab_sales_extension` | Cài và kiểm thử xong |
| 11 | Phân quyền user nghiệp vụ | Hoàn tất |
| 12 | Backup và restore sang DB khác | Hoàn tất |

## 2. Các bước thực hiện

### Bước 1. Cài Docker Desktop
1. Bật Virtualization (Task Manager > Performance > CPU).
2. Cài WSL: `wsl --install`, khởi động lại máy.
3. Cài Docker Desktop, chọn backend WSL 2, đợi "Engine running".
4. Kiểm tra: `docker run hello-world`.

### Bước 2. Tạo cấu trúc dự án `odoo-lab`
```
odoo-lab/
├── compose.yaml
├── .env                 (không đưa lên Git)
├── .env.example
├── .gitignore
├── README.md
├── config/
│   ├── odoo.conf        (không đưa lên Git)
│   └── odoo.conf.example
├── addons/
│   ├── lab_equipment/
│   └── lab_sales_extension/
└── backups/             (không đưa lên Git)
```
- `compose.yaml`: 2 service là `db` (postgres:15) và `web` (odoo:19.0), 2 named volume `db_data`, `odoo_data`.
- `.env`: `ODOO_DB_USER`, `ODOO_DB_PASSWORD`, `ODOO_HTTP_PORT`.
- `config/odoo.conf`: `admin_passwd`, `addons_path`, `data_dir`, `list_db`, `workers`, `log_level`.

### Bước 3. Chạy hệ thống
```powershell
docker compose config --quiet   # kiểm tra cú pháp
docker compose pull             # tải image
docker compose up -d            # chạy nền
docker compose ps               # xem trạng thái
```
Mở `http://localhost:8069`.

### Bước 4. Tạo database và cài app
1. Điền form: Master Password (`admin_passwd`), Database Name `odoo_lab`, Country Vietnam, **bỏ chọn Demo Data**.
2. Apps > Activate lần lượt: Sales, Purchase, Inventory, CRM, Invoicing (Contacts cài kèm).
3. Không dùng các app có nút Upgrade (bản Enterprise).

### Bước 5. Cấu hình và dữ liệu mẫu
1. Công ty: `ABC Trading & Manufacturing`, Country Vietnam, Currency VND, Timezone `Asia/Ho_Chi_Minh`.
2. Contacts: `CUS001` Công ty Khách hàng ABC, `SUP001` Nhà cung cấp XYZ.
3. Sản phẩm (Goods, Track Inventory, tồn đầu 0):

| Mã | Tên | Giá mua | Giá bán |
|---|---|---|---|
| P001 | Chuột USB | 100,000 | 150,000 |
| P002 | Bàn phím USB | 200,000 | 300,000 |
| KIT-01 | Bộ bàn phím và chuột | 0 | 430,000 |
| SV001 | Dịch vụ lắp đặt (Service) | 0 | 100,000 |

### Bước 6. Mua hàng (Purchase-to-Pay)
1. Purchase > New RFQ: vendor SUP001, 10 P001, đơn giá 100,000.
2. Confirm Order, được PO `P00001`.
3. Receipt > Validate: tồn P001 = **10**.
4. Create Bill, Confirm, Pay: `BILL/2026/12/0001`.

### Bước 7. Bán hàng (Order-to-Cash)
1. Sales > New Quotation: customer CUS001, 3 P001, đơn giá 150,000.
2. Confirm, được `S00001`.
3. Delivery > Validate: tồn P001 = **7**.
4. Create Invoice, Confirm, Pay: `INV/2026/00001` (trạng thái PAID).

### Bước 8. Sản xuất (Manufacturing)
1. Cài app Manufacturing.
2. Nhập thêm P002 qua đơn mua và Receipt.
3. Tạo BoM: 1 KIT-01 = 1 P001 + 1 P002.
4. Tạo Manufacturing Order: 2 KIT-01, Confirm, Produce (`WH/MO/00001`).

### Bước 9. Quản lý bằng Git
1. Tạo `.env.example`, `config/odoo.conf.example` (mật khẩu giả), `addons/.gitkeep`, `README.md`.
2. `git init`, `git add .`, `git commit`, `git push` lên GitHub.
3. Kiểm tra `git status`: không có `.env` và `config/odoo.conf` thật.

### Bước 10. Custom module `lab_equipment` (quản lý thiết bị)
Cấu trúc: `__manifest__.py`, `models/equipment.py`, `security/ir.model.access.csv`, `data/category_data.xml`, `views/equipment_views.xml`.

- Model `lab.equipment.category` (danh mục) và `lab.equipment` (thiết bị): mã duy nhất, nhóm, ngày mua, số lượng, đơn giá VND, trạng thái (Available, In Use, Maintenance).
- `total_value = quantity × unit_price` là computed field có lưu (`store=True`).
- Ràng buộc: mã duy nhất, `quantity > 0`, `unit_price >= 0`.
- ACL: user nội bộ đọc, thêm, sửa; **không có quyền xóa** (`perm_unlink = 0`).
- Dữ liệu mẫu: 3 danh mục Computers, Network, Accessories.

Cài đặt (qua giao diện): `docker compose restart web` > bật Developer Mode > Apps > Update Apps List > bỏ bộ lọc Apps > tìm `Lab Equipment` > Activate.

Kiểm thử: thiết bị `EQ-001` (3 × 12,000,000) cho Total Value = 36,000,000; các nút trạng thái hoạt động; filter và group by theo category hoạt động; số lượng 0 hoặc âm, đơn giá âm, mã trùng đều bị từ chối.

### Bước 11. Custom module `lab_sales_extension` (mở rộng Sales)
Cấu trúc: `__manifest__.py` (depends `sale_management`), `models/sale_order.py`, `views/sale_order_views.xml`.

- Dùng `_inherit = 'sale.order'` (không có `_name`) để mở rộng model có sẵn, không sửa core.
- Thêm field `lab_project_code` (Internal Project Code), `copy=False` để không chép khi Duplicate.
- Dùng view inheritance: chèn field vào form báo giá sau ô Customer.

Kiểm thử: nhập `PRJ-2026-001`, lưu, tải lại vẫn còn; Confirm đơn bình thường; Duplicate đơn thì mã không bị chép.

### Bước 12. Phân quyền
1. Settings > Users & Companies > Users > New: tạo `sales_user`, Role = User (không phải Administrator).
2. Mục Sales chọn "User: Own Documents Only"; đặt mật khẩu bằng Change Password.
3. Đăng nhập thử trong cửa sổ ẩn danh:
   - Thấy app Sales và Lab Equipment, không thấy Settings.
   - Báo giá có ô Internal Project Code.
   - Thiết bị: đọc, thêm, sửa được, không xóa được.
   - Chỉ thấy báo giá của chính mình.

### Bước 13. Backup và restore
1. Mở `http://localhost:8069/odoo/database/manager`.
2. Backup `odoo_lab` định dạng **zip (include filestore)** bằng master password; lưu vào `backups/` (không đưa lên Git).
3. Restore sang DB mới `odoo_lab_restore_test` (không ghi đè DB đang dùng), tích Neutralize.
4. Đăng nhập DB mới, đối chiếu dữ liệu: chứng từ, tồn kho, hai module vẫn còn nguyên.

## 3. Ghi chú

- P002 = 2 (không phải 0) vì nhập kho hai lần, mỗi lần 2 chiếc (WH/IN/00002 và WH/IN/00003), sản xuất dùng 2. Quy trình vẫn đúng: 4 nhập − 2 tiêu hao = 2.
- Odoo tự gắn VAT 20% nên Total lớn hơn Subtotal (ví dụ 1,200,000 so với 1,000,000). Tiêu chí nghiệm thu tính theo Subtotal (trước thuế).

## 4. Nên đưa gì vào repo Git, không đưa gì

**Đưa vào:** `compose.yaml`, `.env.example`, `config/odoo.conf.example`, `.gitignore`, `README.md`, thư mục `addons/` (2 module tự viết), tài liệu.

**Không đưa vào:** `.env` và `config/odoo.conf` thật (chứa mật khẩu), `backups/`, dữ liệu thật, thư mục dữ liệu của Docker (volume).

Lý do: Git chỉ giữ source và cấu hình tái lập được. Mật khẩu và dữ liệu để ngoài; ai clone về chỉ cần tạo `.env` từ file mẫu rồi `docker compose up -d` là có đúng môi trường.
