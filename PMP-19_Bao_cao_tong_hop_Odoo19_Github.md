# BÁO CÁO TỔNG KẾT THỰC HÀNH
# TRIỂN KHAI ODOO 19 COMMUNITY, QUY TRÌNH ERP, CUSTOM ADDON VÀ GIT/GITHUB

## I. THÔNG TIN CHUNG

| Hạng mục | Nội dung |
|---|---|
| Học phần | Công nghệ phần mềm |
| Tên bài thực hành | Odoo 19 Community – Docker và phát triển module |
| Hệ điều hành | Windows |
| Dòng lệnh | Windows PowerShell 5.1 |
| ERP | Odoo 19.0 Community (`odoo:19.0`) |
| Cơ sở dữ liệu | PostgreSQL 15 (`postgres:15`) |
| Công cụ | Docker Desktop, Docker Compose, Git |
| Thư mục dự án | `D:\Leo\BaiHoc\CNPM\Odoo_lab` |
| Địa chỉ truy cập local | `http://localhost:8069` |
| Database nghiệp vụ | `odoo_lab` |
| Database kiểm thử/khôi phục | `odoo_test`, `odoo_restore_test` |
| GitHub repository | `https://github.com/tramnhb401-gif/Odoo_19_ERP_Lab` |
| Nhánh | `main` |
| Commit đầu tiên | `827de38` – `Initial Odoo 19 ERP lab project` |

Báo cáo được tổng hợp theo đúng thứ tự các mục trong tài liệu hướng dẫn 40 trang, từ mục 1 đến mục 15. Nội dung phản ánh kết quả đã thực hiện trên máy Windows của dự án. Những nội dung chỉ là kiến thức tham khảo, chưa thực hiện hoặc chưa có bằng chứng kiểm tra được ghi rõ, không tự nhận là đã hoàn thành.

## II. MỤC TIÊU VÀ PHẠM VI THỰC HÀNH

1. Hiểu kiến trúc ERP và vai trò của Odoo Community.
2. Cài đặt, chuẩn bị Docker và triển khai Odoo 19 cùng PostgreSQL 15.
3. Khởi tạo database, cấu hình Odoo và đăng nhập hệ thống.
4. Làm quen các ứng dụng nghiệp vụ CRM, Sales, Purchase, Inventory, Invoicing và Manufacturing.
5. Khai báo dữ liệu nền và dữ liệu mẫu.
6. Thực hiện các quy trình liên thông P2P, O2C và Manufacturing.
7. Tìm hiểu kiến trúc addon, ORM, model, field, view và security.
8. Phát triển addon `lab_equipment`.
9. Phát triển addon mở rộng Sales `lab_sale_extension`.
10. Kiểm thử chức năng, quyền truy cập và dữ liệu.
11. Sao lưu, phục hồi database và filestore.
12. Viết tài liệu dự án và quản lý mã nguồn bằng Git/GitHub.

---

# III. KẾT QUẢ THỰC HIỆN THEO CÁC MỤC TRONG PDF

## MỤC 1. TỔNG QUAN ERP VÀ KIẾN TRÚC
**Vị trí trong PDF: trang 2–4**

### 1.1. Kiến thức đã tìm hiểu

ERP (Enterprise Resource Planning) là hệ thống hoạch định nguồn lực doanh nghiệp, tích hợp dữ liệu và quy trình của nhiều bộ phận trên một hệ thống thống nhất. Trong Odoo, các ứng dụng nghiệp vụ dùng chung dữ liệu và liên kết chứng từ.

Ví dụ:
- Sales tạo báo giá và đơn bán hàng.
- Khi xác nhận đơn bán, hệ thống có thể tạo giao dịch giao hàng trong Inventory.
- Hóa đơn khách hàng được tạo từ đơn bán theo chính sách lập hóa đơn.
- Thanh toán được ghi nhận và đối soát trong Invoicing/Accounting.

Đã phân biệt Odoo Community và Enterprise:
- Community là phiên bản mã nguồn mở, có các chức năng ERP cốt lõi.
- Enterprise bổ sung các ứng dụng/tính năng thương mại và cần giấy phép phù hợp.

### 1.2. Kiến trúc tổng thể

Mô hình triển khai thực tế của bài lab gồm:
- Odoo 19: tầng ứng dụng ERP, xử lý giao diện và logic nghiệp vụ.
- PostgreSQL 15: lưu trữ dữ liệu quan hệ.
- Filestore: lưu các tệp đính kèm và dữ liệu nhị phân của Odoo.
- Custom addons: chứa phần mở rộng do người thực hành phát triển.

### 1.3. Kết quả

**ĐÁNH GIÁ: HOÀN THÀNH PHẦN KIẾN THỨC VÀ ÁP DỤNG.**

Đã triển khai đúng phiên bản Odoo 19 Community và PostgreSQL 15 trong môi trường local. Không triển khai hệ thống production; bài thực hành giới hạn ở môi trường local.

## MỤC 2. CÀI ĐẶT DOCKER DESKTOP
**Vị trí trong PDF: trang 5–6**

### 2.1. Công cụ và môi trường

Đã chuẩn bị môi trường Windows với:
- Docker Desktop.
- Docker Engine và Docker Compose.
- Git.
- Windows PowerShell 5.1.

Thông tin phiên bản từng được ghi nhận trong quá trình chuẩn bị:
- Docker Engine: 29.9.3.
- Docker Compose: v5.7.0.
- Git: 2.56.1.

### 2.2. Kiểm tra Docker

Các lệnh kiểm tra đã sử dụng:

```powershell
docker version
docker compose version
docker run --rm hello-world
```

Mục đích:
- Xác nhận Docker CLI kết nối được Docker Engine.
- Xác nhận Docker Compose hoạt động.
- Chạy container mẫu `hello-world` để kiểm tra khả năng tải image và chạy container.

### 2.3. Kết quả

**ĐÁNH GIÁ: HOÀN THÀNH.**

Docker Desktop và Docker Compose đã được sử dụng để triển khai Odoo. Không ghi nhận việc cần cài lại Docker trong giai đoạn hoàn thiện dự án.

## MỤC 3. CHUẨN BỊ DOCKER IMAGE
**Vị trí trong PDF: trang 7**

### 3.1. Các image sử dụng

| Image | Vai trò |
|---|---|
| `odoo:19.0` | Ứng dụng Odoo 19 Community |
| `postgres:15` | Máy chủ cơ sở dữ liệu PostgreSQL 15 |

Image là khuôn mẫu để tạo container. Container là instance được tạo và chạy từ image.

### 3.2. Kiểm tra image và cấu hình

Các thao tác Docker được sử dụng trong quá trình triển khai gồm:

```powershell
docker image ls
docker compose pull
docker compose config --quiet
```

`docker compose pull` tải image được khai báo trong Compose; `docker compose config --quiet` kiểm tra cấu hình Compose có hợp lệ hay không.

### 3.3. Kết quả

**ĐÁNH GIÁ: HOÀN THÀNH Ở MỨC TRIỂN KHAI.**

Hai image Odoo 19 và PostgreSQL 15 đã được sử dụng để chạy hệ thống. Báo cáo không ghi image digest vì chưa có kết quả digest được lưu làm bằng chứng nghiệm thu.

## MỤC 4. TRIỂN KHAI BẰNG DOCKER COMPOSE
**Vị trí trong PDF: trang 8–9**

### 4.1. Cấu trúc triển khai

Dự án được đặt tại:

```text
D:\Leo\BaiHoc\CNPM\Odoo_lab
```

Docker Compose quản lý hai service:

| Service | Chức năng |
|---|---|
| `web` | Chạy Odoo 19 |
| `db` | Chạy PostgreSQL 15 |

Các thành phần lưu trữ:
- Named volume `db_data`: dữ liệu PostgreSQL.
- Named volume `odoo_data`: dữ liệu Odoo, bao gồm filestore.
- Bind mount `./config/odoo.conf` vào cấu hình Odoo.
- Bind mount `./addons` vào thư mục custom addons của container.

### 4.2. Khởi động và kiểm tra

Lệnh khởi động:

```powershell
cd D:\Leo\BaiHoc\CNPM\Odoo_lab
docker compose up -d
docker compose ps
```

Xem log:

```powershell
docker compose logs web
docker compose logs db
```

Các thao tác quản lý nhanh được bổ sung trong `package.json`, ví dụ `npm run start`, `npm run stop`, `npm run status`, `npm run logs`, `npm run open`.

### 4.3. Bảo vệ dữ liệu

Đã phân biệt:
- `docker compose stop`: dừng container, giữ nguyên container và dữ liệu.
- `docker compose down`: gỡ container/network, named volume vẫn được giữ nếu không yêu cầu xóa.
- `docker compose down -v`: xóa cả named volumes, có nguy cơ làm mất database và dữ liệu Odoo.

Trong quá trình thực hành, không dùng `down -v` như một cách xử lý lỗi thông thường.

### 4.4. Kết quả

**ĐÁNH GIÁ: HOÀN THÀNH.**

Odoo và PostgreSQL đã chạy bằng Docker Compose; người thực hành truy cập được Odoo qua `http://localhost:8069`.

## MỤC 5. KHỞI TẠO VÀ CẤU HÌNH HỆ THỐNG
**Vị trí trong PDF: trang 10–11**

### 5.1. Database

Database nghiệp vụ chính:

```text
odoo_lab
```

Các database khác được sử dụng trong quá trình thực hành:
- `odoo_test`: môi trường riêng phục vụ kiểm thử addon.
- `odoo_restore_test`: database riêng dùng kiểm tra phục hồi backup.

Đã từng gặp lỗi `Database creation error: Access Denied`. Quá trình xử lý giúp phân biệt Master Password của Odoo với mật khẩu đăng nhập người dùng ERP và mật khẩu PostgreSQL.

### 5.2. Cấu hình Odoo

File cấu hình local:

```text
config/odoo.conf
```

File mẫu an toàn được đưa vào Git:

```text
config/odoo.conf.example
```

Các thiết lập quan trọng gồm:
- `admin_passwd`: Master Password quản trị database của Odoo.
- `addons_path`: đường dẫn custom addons.
- `data_dir`: nơi lưu dữ liệu Odoo.
- `list_db`: cấu hình hiển thị/chọn database.
- `workers`: số worker của Odoo.
- `log_level`: mức log.

Cần phân biệt ba loại thông tin xác thực:
1. PostgreSQL role password.
2. Odoo Master Password.
3. Mật khẩu tài khoản đăng nhập Odoo (ví dụ tài khoản Admin).

Không đưa mật khẩu thật vào Git.

### 5.3. Kết quả

**ĐÁNH GIÁ: HOÀN THÀNH CẤU HÌNH VÀ SỬ DỤNG.**

Database `odoo_lab` được dùng cho các nghiệp vụ chính. `odoo_test` và `odoo_restore_test` được tách riêng để tránh kiểm thử/khôi phục trực tiếp trên database đang thực hành.

## MỤC 6. CÁC MODULE NGHIỆP VỤ CHÍNH
**Vị trí trong PDF: trang 12–15**

### 6.1. Contacts và CRM

Đã sử dụng Contacts để quản lý khách hàng và nhà cung cấp. Odoo có thể dùng cùng một đối tác cho nhiều vai trò, không cần tạo bản ghi trùng chỉ vì đối tác vừa là khách hàng vừa là nhà cung cấp.

CRM được tìm hiểu như nơi quản lý cơ hội bán hàng, giai đoạn, doanh thu dự kiến và hoạt động chăm sóc khách hàng.

### 6.2. Sales

Đã tạo báo giá, chọn khách hàng, thêm sản phẩm, số lượng, đơn giá và xác nhận báo giá thành Sales Order.

Đã phân biệt:
- Quotation: báo giá.
- Sales Order: đơn bán hàng đã xác nhận.
- Delivery: chứng từ giao hàng.
- Customer Invoice: hóa đơn khách hàng.
- Payment: thanh toán.

### 6.3. Purchase

Đã tạo RFQ, chọn nhà cung cấp và sản phẩm, nhập số lượng/đơn giá, xác nhận thành Purchase Order. Sau đó xử lý Receipt và Vendor Bill.

Trong quá trình làm, có tình huống đơn giá hiển thị bằng 0; đã phải kiểm tra và nhập lại đơn giá trước khi tiếp tục. Trên Odoo 19, một số nút có thể mang tên `Upload Bill` thay vì `Create Bill` như hướng dẫn phiên bản cũ.

### 6.4. Inventory

Đã sử dụng kho để theo dõi tồn hàng, Receipt, Delivery và các giao dịch liên quan. Đã phân biệt:
- On Hand: tồn thực tế hiện có.
- Forecasted: tồn dự kiến sau khi tính các giao dịch đến/đi.
- Receipt: nhập kho.
- Delivery: xuất/giao kho.

Không sửa trực tiếp `stock.quant` bằng SQL để điều chỉnh tồn kho; sử dụng giao dịch kho hoặc kiểm kê.

### 6.5. Invoicing

Đã tạo hóa đơn khách hàng, Post hóa đơn và Register Payment. Đã xác nhận hóa đơn chuyển sang trạng thái Paid trong quy trình O2C.

Đã tìm hiểu Vendor Bill trong quy trình mua hàng. Trạng thái thanh toán còn phụ thuộc cấu hình journal và reconciliation.

### 6.6. Manufacturing

Đã sử dụng Manufacturing để tạo BOM và lệnh sản xuất thành phẩm KIT-01.

### 6.7. Các ứng dụng khác

Employees, Project, POS và Website/eCommerce được trình bày trong tài liệu như các ứng dụng có thể mở rộng. Không có bằng chứng dự án đã triển khai đầy đủ các quy trình này.

### 6.8. Kết quả

**ĐÁNH GIÁ: HOÀN THÀNH CÁC ỨNG DỤNG TRỌNG TÂM CỦA BÀI LAB.**

Các ứng dụng được thực hành thực tế gồm Contacts, CRM/Sales, Purchase, Inventory, Invoicing và Manufacturing. Employees, Project, POS, Website/eCommerce chỉ xem xét ở mức tham khảo, không báo cáo là đã nghiệm thu.

## MỤC 7. KHAI BÁO DANH MỤC VÀ NHẬP DỮ LIỆU
**Vị trí trong PDF: trang 15–17**

### 7.1. Master data và transaction data

Đã tìm hiểu sự khác nhau:
- Master data: dữ liệu nền dùng chung như sản phẩm, đối tác, kho, đơn vị tính và nhóm sản phẩm.
- Transaction data: chứng từ phát sinh như đơn bán, đơn mua, phiếu kho, hóa đơn và lệnh sản xuất.

Dữ liệu nền cần được chuẩn hóa trước khi phát sinh giao dịch.

### 7.2. Đối tác và sản phẩm mẫu

| Nhóm | Mã | Tên/mô tả |
|---|---|---|
| Khách hàng | `CUS001` | Công ty Khách hàng ABC |
| Nhà cung cấp | `SUP001` | Nhà cung cấp XYZ |
| Sản phẩm | `P001` | Chuột USB |
| Sản phẩm | `P002` | Bàn phím USB |
| Sản phẩm | `KIT-01` | Bộ bàn phím và chuột |
| Dịch vụ | `SV001` | Dịch vụ lắp đặt |

Giá mẫu theo tài liệu:
- P001: giá mua 100.000 VND, giá bán 150.000 VND.
- P002: giá mua 200.000 VND, giá bán 300.000 VND.
- KIT-01: giá bán 430.000 VND.
- SV001: giá bán 100.000 VND.

### 7.3. CSV và mã tham chiếu

Dữ liệu mẫu nằm trong:
- `data/contacts.csv`
- `data/products.csv`

Đã làm rõ rằng `CUS001` là giá trị Reference của đối tác, không nhất thiết là tên hiển thị trong ô Customer dạng many2one. Khi chọn khách hàng trong Sales, cần tìm theo tên đối tác, ví dụ `Cong ty Khach hang ABC`, rồi xác nhận đúng bản ghi.

Đã phân biệt:
- External ID: định danh kỹ thuật dùng import/export và tham chiếu dữ liệu.
- Reference: mã tham chiếu nghiệp vụ của đối tác.
- Internal Reference: mã nội bộ sản phẩm.

### 7.4. Kết quả

**ĐÁNH GIÁ: ĐÃ KHAI BÁO VÀ SỬ DỤNG DỮ LIỆU MẪU.**

Các đối tác và sản phẩm mẫu được sử dụng trong những quy trình nghiệp vụ tiếp theo. Việc import CSV cần map đúng cột và đúng loại bản ghi; không nhập mã Reference vào ô tìm kiếm Customer nếu giao diện đang tìm theo tên.

## MỤC 8. THỰC HÀNH QUY TRÌNH ERP LIÊN THÔNG
**Vị trí trong PDF: trang 17–18**

### 8.1. Purchase-to-Pay (P2P)

Quy trình đã thực hành:
1. Tạo RFQ mua hàng.
2. Chọn nhà cung cấp SUP001.
3. Thêm sản phẩm và số lượng.
4. Nhập/kiểm tra đơn giá.
5. Confirm thành Purchase Order.
6. Mở Receipt, kiểm tra số lượng thực nhận và Validate.
7. Tạo Vendor Bill, kiểm tra số lượng/đơn giá, Post và thực hiện thanh toán khi đủ điều kiện.

Đã gặp trường hợp đơn giá hiển thị 0 và xử lý bằng cách kiểm tra lại đơn giá trước khi xác nhận chứng từ.

**Kết quả:** Đã thực hành quy trình mua hàng, nhận hàng và xử lý hóa đơn nhà cung cấp. Không dùng số liệu giả định trong PDF làm số liệu thực tế nếu không có bằng chứng tương ứng.

### 8.2. Order-to-Cash (O2C)

Sales Order đã thực hiện:

| Thuộc tính | Giá trị |
|---|---|
| Sales Order | `S00004` |
| Khách hàng | `CUS001` – Công ty Khách hàng ABC |
| Sản phẩm | `P001` – Chuột USB |
| Số lượng | 3 |
| Đơn giá | 150.000 VND |
| Tổng tiền | 450.000 VND |

Các bước đã xác nhận:
1. Tạo và Confirm Sales Order `S00004`.
2. Tạo Delivery.
3. Đối chiếu đúng sản phẩm P001 và số lượng giao.
4. Validate Delivery.
5. Tạo Customer Invoice.
6. Post hóa đơn.
7. Register Payment.
8. Xác nhận hóa đơn hiển thị Paid.

Sau đó người thực hành đã xóa Sales Order `S00004` và nhận thấy tồn kho không tự tăng trở lại. Nguyên nhân là xóa Sales Order không tự đảo ngược một stock move đã được Validate. Đã tạo Return từ Delivery đã hoàn tất và Validate phiếu trả hàng. Việc trả hàng phải được thực hiện bằng chứng từ kho, không chỉ xóa đơn bán.

**Lưu ý về tồn kho:** Các giá trị tồn kho từng được xác nhận tại những thời điểm khác nhau trong quá trình thực hành. Không coi một giá trị cũ là số tồn hiện tại sau khi đã phát sinh Delivery, Manufacturing và Return.

### 8.3. Manufacturing và BOM

Đã tạo BOM cho `KIT-01`, sử dụng P001 và P002 làm nguyên vật liệu. Đã tạo và hoàn tất lệnh sản xuất 2 KIT-01.

Một lần kiểm tra tồn kho sau sản xuất ghi nhận:
- P001 = 2
- P002 = 0
- KIT-01 = 2

Đây là kết quả đã được người thực hành xác nhận ở thời điểm kiểm tra; tồn kho có thể thay đổi nếu tiếp tục giao dịch hoặc trả hàng.

### 8.4. Kết quả

**ĐÁNH GIÁ: P2P, O2C VÀ MANUFACTURING ĐÃ ĐƯỢC THỰC HÀNH.**

O2C đã đi qua các bước giao hàng, hóa đơn và thanh toán. Đã phát hiện và xử lý đúng nguyên tắc rằng xóa Sales Order không tự hoàn kho sau khi Delivery đã Validate; cần Return để ghi nhận hàng trả về.

## MỤC 9. KIẾN TRÚC ADDON VÀ ORM
**Vị trí trong PDF: trang 19–21**

### 9.1. Các mức tùy biến

Đã tìm hiểu ba mức:
- Configuration: cấu hình danh mục, route, thuế, nhóm quyền.
- Low-code: sử dụng công cụ cấu hình giao diện/tính năng khi phù hợp.
- Custom addon: viết Python, XML, CSV và các thành phần mở rộng khi cần logic nghiệp vụ mới.

Nguyên tắc thực hiện: không sửa trực tiếp source core Odoo; tạo addon riêng và kế thừa model/view chuẩn.

### 9.2. Cấu trúc module

Đã áp dụng các thành phần:
- `__manifest__.py`: tên, phiên bản, dependency và dữ liệu module.
- `__init__.py`: import package Python.
- `models/`: model, field, constraint và business methods.
- `views/`: giao diện XML, action và menu.
- `security/`: ACL, group và record rule.
- `data/`: dữ liệu khởi tạo.
- `tests/`: automated tests.

### 9.3. ORM và kế thừa

Đã sử dụng:
- `models.Model` cho dữ liệu nghiệp vụ lưu trữ.
- `fields.Char`, `fields.Float`, `fields.Integer`, `fields.Selection`, `fields.Many2one` và các loại field phù hợp.
- `_name` khi tạo model mới.
- `_inherit` khi mở rộng model hiện có.
- `@api.depends` cho field tính toán.
- SQL constraints để bảo vệ tính hợp lệ dữ liệu.

### 9.4. Kết quả

**ĐÁNH GIÁ: HOÀN THÀNH VÀ ĐÃ ÁP DỤNG VÀO HAI ADDON.**

Kiến thức ORM và cấu trúc addon được áp dụng trực tiếp trong `lab_equipment` và `lab_sale_extension`.

## MỤC 10. CUSTOM MODULE QUẢN LÝ THIẾT BỊ
**Vị trí trong PDF: trang 22–27**

### 10.1. Mục tiêu

Phát triển module `lab_equipment` để quản lý thiết bị phòng lab, bao gồm danh mục thiết bị, thông tin thiết bị, số lượng, đơn giá, tổng giá trị, trạng thái và quyền truy cập.

### 10.2. Cấu trúc chính

```text
addons/lab_equipment/
├── __init__.py
├── __manifest__.py
├── data/
│   └── category_data.xml
├── models/
│   ├── __init__.py
│   └── equipment.py
├── security/
│   └── ir.model.access.csv
├── tests/
│   ├── __init__.py
│   └── test_equipment.py
└── views/
    └── equipment_views.xml
```

### 10.3. Model

Hai model chính:
- `lab.equipment.category`: danh mục thiết bị.
- `lab.equipment`: thông tin thiết bị.

Các chức năng đã xây dựng:
- Khai báo thông tin và mã thiết bị.
- Liên kết thiết bị với danh mục.
- Lưu số lượng và đơn giá.
- Tính `total_value`.
- Quản lý trạng thái Available, In Use và Maintenance.
- Phương thức chuyển trạng thái.
- List/form views, menu và action.
- Dữ liệu danh mục khởi tạo.
- ACL cho người dùng nội bộ và Portal.

### 10.4. Ràng buộc dữ liệu

Các ràng buộc được ghi nhận trong kết quả kiểm tra:

| Ràng buộc | Ý nghĩa | Kết quả được ghi nhận |
|---|---|---|
| Unique code | Mã thiết bị không trùng | PASS |
| Unique category name | Tên danh mục không trùng | PASS |
| `quantity > 0` | Số lượng phải lớn hơn 0 | PASS |
| `unit_price >= 0` | Đơn giá không âm | PASS |

### 10.5. Quyền truy cập

| Nhóm | Read | Create | Write | Delete |
|---|---:|---:|---:|---:|
| Internal User | Có | Có | Có | Không |
| Portal User | Không | Không | Không | Không |

Đã kiểm tra Internal User không được xóa thiết bị và Portal User không được đọc dữ liệu thiết bị.

### 10.6. Automated tests

Các test tập trung vào:
1. Tính tổng giá trị thiết bị.
2. Chuyển trạng thái thiết bị.
3. Internal User không được xóa.
4. Portal User không được đọc.

Kết quả được ghi nhận: **4/4 PASS**.

### 10.7. Kết quả

**ĐÁNH GIÁ: HOÀN THÀNH.**

Module `lab_equipment` đã được cài đặt, sử dụng, có giao diện, dữ liệu mẫu, ACL, ràng buộc và automated tests. Kết quả test 4/4 PASS đã được ghi nhận trong quá trình thực hành.

## MỤC 11. CUSTOM MODULE MỞ RỘNG SALES
**Vị trí trong PDF: trang 28–30**

### 11.1. Mục tiêu

Mở rộng model chuẩn `sale.order` để lưu mã dự án nội bộ gắn với đơn bán hàng, không tạo một model Sales Order riêng và không sửa source core.

### 11.2. Cấu trúc

```text
addons/lab_sale_extension/
├── __init__.py
├── __manifest__.py
├── models/
│   ├── __init__.py
│   └── sale_order.py
└── views/
    └── sale_order_views.xml
```

### 11.3. Field mở rộng

```python
lab_project_code = fields.Char(
    string='Internal Project Code',
    copy=False,
    index=True,
    help='Internal reference linking this order to a project.',
)
```

Ý nghĩa:
- `fields.Char`: lưu chuỗi ký tự.
- `string`: nhãn hiển thị trên giao diện.
- `copy=False`: không sao chép giá trị field khi duplicate đơn.
- `index=True`: tạo chỉ mục để hỗ trợ truy vấn.
- `help`: mô tả trợ giúp cho người dùng.

View được mở rộng bằng XPath để đặt trường `Internal Project Code` trong form Sales Order.

### 11.4. Kiểm thử thủ công

Các test case trong PDF:
- SO-T01: nhập mã dự án vào quotation, lưu và mở lại để kiểm tra giá trị còn nguyên.
- SO-T02: duplicate quotation có mã dự án; bản sao không được giữ giá trị do `copy=False`.
- SO-T03: Confirm quotation và kiểm tra quy trình chuẩn tiếp tục hoạt động.

**Tình trạng:** SO-T01 và SO-T02 từng được ghi nhận là đã kiểm tra trong báo cáo trước, nhưng lịch sử thao tác sau đó có nhầm lẫn giữa mã test case và số chứng từ Odoo. Vì vậy, không khẳng định cả hai đã được nghiệm thu lại đầy đủ ở trạng thái hiện tại. SO-T03 được ghi nhận là **chưa hoàn tất/chưa có bằng chứng PASS**.

SO-T01/SO-T02/SO-T03 là mã ca kiểm thử, không phải tên đơn hàng hoặc giá trị cần nhập vào trường Customer hay Internal Project Code. `S00004` là số chứng từ Sales Order đã dùng cho quy trình O2C trước đó; không nên tái sử dụng hoặc chỉnh sửa chứng từ này để làm test case mới.

### 11.5. Kết quả

**ĐÁNH GIÁ: ADDON ĐÃ ĐƯỢC XÂY DỰNG VÀ CÀI ĐẶT; UAT CÒN CẦN HOÀN TẤT/ĐỐI CHIẾU.**

Field `lab_project_code` đã được xác nhận tồn tại trong database phục hồi. Các ca UAT cần được đối chiếu trên một quotation thử nghiệm riêng, không dùng lại `S00004`.

## MỤC 12. KIỂM THỬ, PHÂN QUYỀN VÀ BẢO MẬT
**Vị trí trong PDF: trang 31–33**

### 12.1. Manual Test / UAT

Các ca kiểm thử Sales được định nghĩa trong tài liệu:
- SO-T01: lưu và mở lại mã dự án.
- SO-T02: duplicate và xác nhận `copy=False`.
- SO-T03: confirm quotation, kiểm tra luồng chuẩn.

Kết quả hiện tại:
- SO-T01: cần đối chiếu lại bằng chứng thao tác cuối.
- SO-T02: cần đối chiếu lại bằng chứng thao tác cuối.
- SO-T03: chưa có bằng chứng PASS.

Không ghi nhận PASS cho ca chưa xác minh.

### 12.2. Automated test với TransactionCase

Module `lab_equipment` có test dùng `TransactionCase`. Kết quả được ghi nhận trong dự án: **4/4 PASS**.

Các nội dung:
- Tính toán `total_value`.
- Chuyển trạng thái.
- Quyền xóa của Internal User.
- Quyền đọc của Portal User.

Môi trường test riêng `odoo_test` được sử dụng để không chạy test phá hủy trên database nghiệp vụ `odoo_lab`.

### 12.3. ACL và Record Rule

Đã cấu hình ACL trong `security/ir.model.access.csv` để kiểm soát quyền CRUD theo model và nhóm người dùng.

Đã kiểm tra một số hành vi quyền cụ thể:
- Internal User được đọc/tạo/sửa nhưng không được xóa thiết bị.
- Portal User không được đọc thiết bị.

ACL và Record Rule là hai lớp khác nhau:
- ACL xác định quyền thao tác trên model.
- Record Rule giới hạn tập bản ghi mà người dùng được phép truy cập.

**Tình trạng:** ACL và các kiểm tra quyền nêu trên đã được thực hiện. Chưa có bằng chứng đầy đủ để khẳng định đã xây dựng và nghiệm thu riêng mọi kịch bản Record Rule trong tài liệu.

### 12.4. Kết quả

**ĐÁNH GIÁ: AUTOMATED TEST VÀ CÁC KIỂM TRA ACL CHÍNH ĐÃ PASS; UAT SALES VÀ PHẠM VI RECORD RULE CÒN CẦN ĐỐI CHIẾU.**

## MỤC 13. VẬN HÀNH, BACKUP VÀ XỬ LÝ LỖI
**Vị trí trong PDF: trang 34–36**

### 13.1. Backup database và filestore

File backup đã tạo:

```text
backups\odoo_lab_2026-12-14_12-00-30.zip
```

Dung lượng ghi nhận: 6.618.686 bytes.

ZIP có:
- `dump.sql`
- `manifest.json`
- `filestore/`

### 13.2. Restore và kiểm chứng

Đã restore backup sang database riêng `odoo_restore_test`, không ghi đè database gốc `odoo_lab`.

Kết quả kiểm tra sau restore:

| Thành phần | Số lượng |
|---|---:|
| Partners | 12 |
| Sales Orders | 4 |
| Deliveries | 6 |
| Invoices | 4 |
| Manufacturing Orders | 3 |
| Equipment records | 2 |
| Equipment categories | 3 |
| Filestore files | 463 |
| Unique attachment paths được đối chiếu | 463 |

Đã xác nhận:
- `lab_equipment` được cài đặt.
- `lab_sale_extension` được cài đặt.
- Field `sale.order.lab_project_code` tồn tại.
- Số file filestore được kiểm tra khớp số đường dẫn attachment duy nhất.

**Kết luận:** backup/restore ZIP có database dump và filestore đã được kiểm chứng trên database riêng.

### 13.3. SQL dump riêng

Tài liệu có hướng dẫn tạo PostgreSQL custom-format dump riêng bằng `pg_dump -Fc`, sau đó sao chép file dump ra thư mục backups và dùng `pg_restore` khi phục hồi.

Chưa có bằng chứng độc lập đủ rõ để kết luận thao tác SQL dump riêng này đã được thực hiện và nghiệm thu. Vì vậy, chỉ xác nhận backup ZIP/restore đã kiểm chứng; không đánh dấu SQL dump riêng là PASS.

### 13.4. Đổi mật khẩu database

Tài liệu hướng dẫn đổi mật khẩu PostgreSQL role và cập nhật cấu hình môi trường. Chưa có bằng chứng xác nhận đã hoàn tất quy trình đổi mật khẩu database theo mục này. Không xem việc thay đổi `.env` đơn thuần là đã đổi mật khẩu role trong PostgreSQL.

### 13.5. Troubleshooting

Trong quá trình thực hành đã gặp và xử lý các nhóm vấn đề:
- Database creation báo Access Denied.
- Đơn giá Purchase hiển thị 0.
- Không thấy Register Payment hoặc Smart Button ở vị trí dự kiến.
- Delivery không khớp sản phẩm.
- Khác biệt nhãn nút/giao diện giữa Odoo 19 và hướng dẫn phiên bản cũ.
- Nhầm lẫn giữa xóa Sales Order và hoàn tác giao dịch kho.

Bài học: kiểm tra log, trạng thái chứng từ, đúng database, đúng sản phẩm và đúng bước nghiệp vụ trước khi thao tác tiếp.

### 13.6. Dockerfile và dependency bổ sung

Mục Dockerfile/dependency bổ sung là phần tùy chọn. Hai addon hiện tại không yêu cầu cài thêm thư viện Python ngoài môi trường Odoo đã dùng.

**Tình trạng: CHƯA THỰC HIỆN – KHÔNG PHẢI BLOCKER CỦA BÀI LAB HIỆN TẠI.**

### 13.7. Production checklist

Các yêu cầu production được tìm hiểu ở mức checklist:
- HTTPS và reverse proxy.
- Bảo vệ secret.
- Phân quyền PostgreSQL tối thiểu.
- Tách môi trường development/test/production.
- Monitoring và backup định kỳ.
- Kiểm soát nguồn addon và quy trình nâng cấp.

Dự án hiện là local lab; chưa triển khai production đầy đủ.

### 13.8. Kết quả

**ĐÁNH GIÁ: BACKUP/RESTORE ZIP ĐÃ PASS; SQL DUMP RIÊNG, ĐỔI MẬT KHẨU VÀ PRODUCTION DEPLOYMENT CHƯA ĐƯỢC XÁC NHẬN.**

## MỤC 14. ĐỀ XUẤT MỞ RỘNG VÀ BÀI TẬP DỰ ÁN
**Vị trí trong PDF: trang 37–38**

### 14.1. Khảo sát trước triển khai ERP

Đã tìm hiểu các nội dung cần khảo sát khi triển khai ERP thực tế:
- Cơ cấu tổ chức và phạm vi doanh nghiệp.
- Quy trình hiện tại (AS-IS) và quy trình mục tiêu (TO-BE).
- Danh mục và dữ liệu nền.
- Tài chính, phân quyền và tích hợp.
- Yêu cầu phi chức năng, báo cáo và chuyển đổi dữ liệu.
- Kế hoạch go-live.

Đây là nội dung kiến thức/định hướng; chưa phải một dự án khảo sát ERP độc lập tại doanh nghiệp.

### 14.2. Project-based learning

Các nhóm công việc của bài lab đã thực hiện:
1. Dựng Docker, Odoo và PostgreSQL.
2. Khởi tạo database, cấu hình và dữ liệu mẫu.
3. Thực hành các luồng nghiệp vụ ERP trọng tâm.
4. Phát triển addon quản lý thiết bị.
5. Mở rộng Sales Order bằng field mã dự án.
6. Kiểm thử, phân quyền và backup/restore.

Các quy trình nâng cao ngoài phạm vi trên chưa được xác nhận hoàn tất.

### 14.3. Git và tài liệu

Đã tạo các tài liệu trong `docs/`:

| Tệp | Nội dung |
|---|---|
| `SRS.md` | Software Requirements Specification |
| `SWD.md` | Software Design |
| `TEST_PLAN.md` | Test Plan |
| `DATA_DICTIONARY.md` | Data Dictionary |
| `ROLE_MATRIX.md` | Role/Permission Matrix |
| `DEPLOYMENT.md` | Deployment Guide |

Ngoài ra có `README.md` giới thiệu dự án và cách triển khai.

### 14.4. Rubric và Definition of Done

Đã dùng rubric/Definition of Done trong PDF làm tiêu chí tự rà soát, gồm:
- Clone repo và cấu hình môi trường.
- Cài module và dữ liệu mẫu.
- Chạy các luồng P2P/O2C.
- Kiểm tra addon và quyền.
- Backup/restore cả attachment.
- Không đưa secret vào Git.
- Ghi rõ giới hạn và lỗi còn tồn tại.

Chưa có điểm chấm chính thức từ giảng viên nên không tự quy đổi thành điểm số.

### 14.5. Kết quả

**ĐÁNH GIÁ: CÁC TÀI LIỆU KỸ THUẬT VÀ QUẢN LÝ SOURCE ĐÃ HOÀN THÀNH; CÁC TIÊU CHÍ NÂNG CAO/NGHIỆM THU CUỐI CẦN ĐỐI CHIẾU.**

## MỤC 15. TÀI LIỆU THAM KHẢO
**Vị trí trong PDF: trang 39–40**

Mục này liệt kê các nguồn tham khảo về:
- Docker Desktop, Docker Official Images và Docker Compose.
- Odoo 19 Community và tài liệu người dùng.
- Contacts, Sales, Purchase, Inventory, Accounting và Manufacturing.
- Odoo ORM, security, view inheritance, testing và command-line interface.
- Mã nguồn Odoo 19 và các tài liệu phát triển addon.

Đây là danh mục tài liệu tham khảo, không phải một quy trình thao tác cần thực hiện trong Odoo.

Tài liệu cũng nêu rõ ví dụ trong PDF là hướng dẫn và dữ liệu giả lập; cần chạy checkpoint, test và restore trên môi trường thực tế trước khi nghiệm thu. Báo cáo này vì vậy phân biệt kết quả thực tế với nội dung chỉ được giới thiệu trong tài liệu.

---

# IV. TỔNG HỢP TRẠNG THÁI HOÀN THÀNH

| Mục PDF | Nội dung | Trạng thái |
|---|---|---|
| 1 | Tổng quan ERP và kiến trúc | Hoàn thành phần kiến thức, đã áp dụng |
| 2 | Cài Docker Desktop | Hoàn thành |
| 3 | Chuẩn bị Docker image | Hoàn thành ở mức triển khai |
| 4 | Docker Compose | Hoàn thành |
| 5 | Khởi tạo/cấu hình hệ thống | Hoàn thành |
| 6 | Các module nghiệp vụ | Hoàn thành các ứng dụng trọng tâm |
| 7 | Danh mục và dữ liệu | Đã thực hiện |
| 8 | P2P, O2C, Manufacturing | Đã thực hành |
| 9 | Kiến trúc addon và ORM | Hoàn thành, đã áp dụng |
| 10 | `lab_equipment` | Hoàn thành; automated tests 4/4 PASS |
| 11 | `lab_sale_extension` | Addon hoàn thành; UAT cần đối chiếu |
| 12 | Testing, ACL, security | Automated tests/ACL chính đã kiểm tra; UAT và Record Rule còn điểm cần xác minh |
| 13 | Backup/restore và vận hành | ZIP backup/restore PASS; một số mục vận hành nâng cao chưa xác nhận |
| 14 | Đề xuất mở rộng/PBL/Git/docs | Phần trọng tâm hoàn thành; tiêu chí nghiệm thu cuối còn rà soát |
| 15 | Tài liệu tham khảo | Đã sử dụng làm nguồn hướng dẫn |

## V. CÁC KẾT QUẢ NỔI BẬT

1. Triển khai được Odoo 19 Community và PostgreSQL 15 bằng Docker Compose trên Windows.
2. Tạo và sử dụng database nghiệp vụ `odoo_lab`; tách database test và restore.
3. Thực hành các ứng dụng Contacts, Sales, Purchase, Inventory, Invoicing và Manufacturing.
4. Hoàn thành luồng O2C với Sales Order `S00004`, giao hàng, Post Invoice và thanh toán Paid; sau đó xử lý hàng trả bằng Return thay vì kỳ vọng xóa đơn sẽ tự hoàn kho.
5. Tạo BOM và sản xuất 2 sản phẩm `KIT-01`.
6. Phát triển addon `lab_equipment`, gồm model, field, constraint, views, menu, ACL và automated tests.
7. Automated tests của `lab_equipment` đạt 4/4 PASS theo kết quả đã ghi nhận.
8. Phát triển addon `lab_sale_extension`, bổ sung field `lab_project_code` vào `sale.order`.
9. Tạo backup ZIP chứa database dump, manifest và filestore; restore sang `odoo_restore_test` và đối chiếu dữ liệu/attachment.
10. Tạo sáu tài liệu kỹ thuật trong `docs/`.
11. Commit và push dự án lên GitHub; commit đầu tiên `827de38`, nhánh `main`.

## VI. CÁC NỘI DUNG CÒN CẦN HOÀN THIỆN HOẶC XÁC MINH

1. Hoàn tất và lưu bằng chứng UAT SO-T01, SO-T02, SO-T03 trên các quotation thử nghiệm riêng. Không sử dụng lại Sales Order `S00004`.
2. Kiểm tra rõ phạm vi Record Rule nếu yêu cầu của giảng viên bao gồm kiểm thử Record Rule riêng, không chỉ ACL.
3. Nếu cần đủ mục vận hành 13, thực hiện và lưu bằng chứng SQL dump riêng; hiện mới xác nhận ZIP backup/restore.
4. Xác minh quy trình đổi mật khẩu PostgreSQL role nếu được yêu cầu.
5. Rà soát README và kiểm tra khả năng clone-and-run trên môi trường sạch nếu rubric yêu cầu.
6. Không coi local lab là production deployment; HTTPS/reverse proxy, monitoring và hardening production chưa được triển khai đầy đủ.

## VII. KẾT LUẬN

Bài thực hành đã hoàn thành phần lớn mục tiêu trọng tâm của tài liệu: triển khai Odoo 19 Community bằng Docker, cấu hình PostgreSQL, làm quen và vận hành các ứng dụng ERP, thực hiện các quy trình mua hàng – bán hàng – sản xuất, phát triển hai custom addon, kiểm thử chức năng và quyền truy cập, backup/restore dữ liệu, viết tài liệu kỹ thuật và quản lý mã nguồn bằng Git/GitHub.

Kết quả quan trọng là người thực hành đã hiểu được mối liên hệ giữa các chứng từ ERP, cấu trúc module Odoo, cách kế thừa model chuẩn, cách kiểm soát quyền và tầm quan trọng của backup database đi kèm filestore. Các nội dung chưa được xác minh hoặc chưa hoàn tất đã được liệt kê riêng, nhằm bảo đảm báo cáo phản ánh đúng quá trình thực hiện thay vì đánh dấu hoàn thành toàn bộ khi chưa có bằng chứng.

**Repository:** `https://github.com/tramnhb401-gif/Odoo_19_ERP_Lab`

---

*Ghi chú: Báo cáo sử dụng dữ liệu demo của bài lab. Các số lượng tồn kho chỉ phản ánh thời điểm đã kiểm tra và có thể thay đổi khi phát sinh giao dịch mới. Không đưa mật khẩu, secret hoặc file backup vào repository công khai.*
