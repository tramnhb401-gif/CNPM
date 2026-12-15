# Báo cáo thực hành cá nhân Odoo 19 Community

## 1. Thông tin sinh viên

| Hạng mục | Nội dung |
| --- | --- |
| Học phần | Công nghệ phần mềm (CNPM 122005) |
| Trường | Trường Đại học Giao thông vận tải Thành phố Hồ Chí Minh (UTH) |
| Họ và tên | **Nguyễn Phú Tứ** |
| Mã số sinh viên | `051207012286` |
| Tài khoản GitHub | [Nguyen-Phu-Tu](https://github.com/Nguyen-Phu-Tu) |
| Repo GitHub cá nhân | [Nguyen-Phu-Tu/odoo-19-erp-lab](https://github.com/Nguyen-Phu-Tu/odoo-19-erp-lab) |
| Repo GitHub nhóm | [tramnhb401-gif/CNPM](https://github.com/tramnhb401-gif/CNPM) |
| Jira của nhóm | [PMP – Backlog](https://danghuynhnganvy2410.atlassian.net/jira/software/projects/PMP/boards/2/backlog) |
| Thời gian thực hành | 11/12/2026 – 15/12/2026 |
| Tài liệu hướng dẫn | `Odoo_19_ERP_Docker_Custom_Module_Guide_Illustrated.pdf` |

**Mục tiêu của em** là theo dõi một đơn bán từ lúc giao hàng đến lúc lập hóa đơn, xây dựng chức năng quản lý thiết bị và bổ sung mã dự án vào báo giá. Em cũng tìm hiểu xem nhóm cần lưu những gì trên GitHub để một thành viên khác có thể cài đặt và kiểm tra lại bài làm.

## 2. Môi trường và cách hệ thống hoạt động

Em dùng [Docker Compose](../compose.yaml) để chạy Odoo 19 Community và PostgreSQL 15. Trình duyệt truy cập Odoo qua `127.0.0.1:8069`. Bên trong mạng của Compose, dịch vụ `web` kết nối đến PostgreSQL bằng tên dịch vụ `db` ở cổng `5432`.

| Thành phần | Vai trò trong bài thực hành |
| --- | --- |
| `web` | Chạy Odoo, tiếp nhận thao tác trên giao diện và xử lý nghiệp vụ bằng Python. |
| `db` | Chạy PostgreSQL, lưu các bản ghi như sản phẩm, đơn hàng và thiết bị. |
| `db_data` và `odoo_data` | Hai volume lần lượt giữ dữ liệu PostgreSQL và dữ liệu của Odoo, gồm kho tệp đính kèm (filestore). |
| `./addons` | Thư mục mã nguồn trên máy được gắn vào `/mnt/extra-addons` trong container `web`. |

## 3. Kết quả thực hành

### 3.1. Theo dõi một giao dịch qua ba ứng dụng

Em dùng mã sản phẩm `P001` (chuột USB) để đối chiếu số lượng trong kho với số lượng trên đơn bán và hóa đơn.

| Nơi kiểm tra | Kết quả quan sát |
| --- | --- |
| Inventory | Tồn thực tế (`On Hand`) là **7 chiếc**, khớp với kịch bản tồn đầu 0, nhập 10 và giao 3. |
| Sales | Đơn `S00003` có giá trị 450.000 đồng. |
| Invoicing | Hóa đơn `INV/2026/00002` liên kết với `S00003`, gồm 3 chiếc × 150.000 đồng = **450.000 đồng**. Hóa đơn ở trạng thái `Posted` và số tiền còn phải thu là 450.000 đồng. |

### 3.2. Xây dựng chức năng quản lý thiết bị

Trong `lab_equipment`, em tạo thiết bị `EQ-001` (Laptop Lab) thuộc nhóm Computers. Với số lượng 3 và đơn giá 12.000.000 đồng, hệ thống tính tổng **36.000.000 đồng**. Khi em chọn `Maintenance`, danh sách hiển thị thiết bị ở trạng thái bảo trì.

Em kiểm tra cách nút `Maintenance` hoạt động qua ba bước.

1. Nút `Maintenance` trong [giao diện thiết bị](../addons/lab_equipment/views/equipment_views.xml) gọi phương thức `action_maintenance()`.
2. Trong [mô hình thiết bị](../addons/lab_equipment/models/equipment.py), phương thức này gọi `write` để cập nhật trường `state` thành `maintenance`.
3. Danh sách hiển thị trạng thái mới và người dùng có thể lọc theo trường `state`.

### 3.3. Mở rộng chức năng bán hàng

Sau khi cài `lab_sale_extension`, em mở báo giá `S00004` cho dịch vụ lắp đặt `SV001` và thấy mã dự án `PRJ-2026-001` tại trường **Internal Project Code**. Giá dịch vụ là 100.000 đồng, thuế GTGT 10% là 10.000 đồng, tổng cộng **110.000 đồng**.

Ở bài thiết bị, em cần tạo hai mô hình mới để lưu nhóm và thiết bị. Với Sales, đơn bán đã có sẵn nên em dùng [`_inherit = "sale.order"`](../addons/lab_sale_extension/models/sale_order.py) để bổ sung trường mã dự án. Em dùng [XPath trong XML](../addons/lab_sale_extension/views/sale_order_views.xml) để đặt trường này ngay sau khách hàng trên biểu mẫu.

## 4. Kiểm thử và khôi phục dữ liệu

### Kiểm thử thủ công

Khi em nhập `-1` vào ô số lượng của `EQ-001`, biểu mẫu tạm hiển thị tổng giá trị **−12.000.000 đồng**. Em bấm lưu thì Odoo báo lỗi, đúng với ràng buộc `CHECK(quantity > 0)`. Sau đó em đưa số lượng về 3.

### Kiểm thử tự động

Em chạy bộ kiểm thử của `lab_equipment` trên cơ sở dữ liệu riêng `odoo_test`. Kết quả ghi nhận **4/4 ca kiểm thử đạt**, 0 thất bại, 0 lỗi và mã thoát 0. [Mã kiểm thử](../addons/lab_equipment/tests/test_equipment.py) · [Hướng dẫn chạy](../README.md#chạy-kiểm-thử-tự-động)

| Phương thức | Điều kiện đã kiểm tra | Kết quả |
| --- | --- | --- |
| `test_total_value` | Đổi số lượng từ 3 sang 2, tổng giảm từ 36 xuống 24 triệu đồng. | Đạt |
| `test_state_buttons` | Chuyển lần lượt sang In Use, Maintenance rồi Available. | Đạt |
| `test_internal_cannot_delete` | Người dùng nội bộ đọc được thiết bị và bị chặn khi xóa. | Đạt |
| `test_portal_cannot_read` | Người dùng Portal bị chặn khi đọc thiết bị qua ORM. | Đạt |

Hai ca phân quyền giúp em hiểu rằng một thao tác bị từ chối có thể là kết quả mong đợi. Chẳng hạn, `test_internal_cannot_delete` chỉ đạt khi người dùng nội bộ đọc được thiết bị và Odoo trả về `AccessError` khi người đó thử xóa. Em có thể đối chiếu quyền này trong [tệp phân quyền](../addons/lab_equipment/security/ir.model.access.csv).

### Phạm vi cần kiểm chứng thêm

Bốn ca tự động trên chỉ kiểm tra module thiết bị. Hai tình huống sau cần được kiểm tra riêng.

- **Sales.** Khi nhân bản báo giá, trường mã dự án trên bản sao phải trống theo thiết lập `copy=False`. Khi xác nhận báo giá gốc, cần kiểm tra đơn bán vẫn giữ mã `PRJ-2026-001`.
- **Khôi phục dữ liệu.** Database Manager đã hiển thị `odoo_restore_test`. Để đánh giá bản khôi phục, em cần đối chiếu `P001`, `S00003`, hóa đơn và `EQ-001` với bản gốc, đồng thời mở lại một tệp đã đính kèm trước khi sao lưu.

## 5. Những khó khăn em đã gặp và cách xử lý

| Tình huống | Cách em xác định nguyên nhân và xử lý |
| --- | --- |
| Đã chép addon Sales nhưng VS Code chỉ hiện Lab Equipment. | Em đối chiếu đường dẫn trong Docker Desktop, Terminal và File Explorer. Có hai thư mục dự án trùng tên. Em chép addon vào đúng thư mục `addons` mà Compose đang sử dụng, khởi động lại `web` và cập nhật danh sách ứng dụng. |
| Cần kiểm tra xem Odoo có nạp `equipment.py` hay chưa. | Em kiểm tra dòng `from . import equipment` trong [`models/__init__.py`](../addons/lab_equipment/models/__init__.py). Dòng này giúp Odoo nạp các lớp trong `equipment.py`. |
| Đã commit báo cáo nhưng GitHub vẫn hiển thị phiên bản trước. | Em kiểm tra Terminal để phân biệt bước đã làm và bước còn thiếu. Sau khi commit, em cần chạy `git push` rồi đối chiếu mã commit trên GitHub với mã trên máy. |

## 6. Em học được gì từ bài thực hành?

### Đọc một giao dịch từ nhiều góc nhìn

Điều giúp em hiểu rõ nhất về ERP là lần em đối chiếu đơn `S00003` với kho và hóa đơn. Lúc đầu, em chỉ chú ý đến tổng tiền 450.000 đồng. Khi xem thêm `On Hand` và `Amount Due`, em thấy kho còn 7 con chuột USB và khách vẫn còn phải trả đủ 450.000 đồng. Em hiểu rằng trạng thái `Posted` cho biết hóa đơn đã được ghi sổ. Để biết khách còn phải trả bao nhiêu, em cần xem số tiền còn phải thu.

### Hỏi rõ mỗi bản ghi đại diện cho điều gì

Khi chuyển `EQ-001` sang bảo trì, em tự hỏi nếu chỉ một trong ba laptop bị hỏng thì làm sao biết hai máy còn lại có thể sử dụng được hay không. Cả ba máy đang dùng chung một mã và một trạng thái. Dù tổng giá trị 36 triệu đồng hoàn toàn đúng, em vẫn chưa thể trả lời máy nào đang được sửa.

Nếu làm tiếp, câu đầu tiên em sẽ hỏi người phụ trách phòng máy là “Anh chị cần theo dõi số lượng theo lô hay tình trạng của từng máy?” Nếu cần theo dõi từng máy, em sẽ cấp cho mỗi chiếc một mã riêng và gắn lịch sử bảo trì với mã đó.

### Kiểm tra cả lúc sửa dữ liệu và lúc lưu

Khi nhập số lượng `-1`, em thấy tổng giá trị đổi ngay thành số âm. Đến khi bấm lưu, em mới thấy Odoo từ chối dữ liệu. Từ đó em phân biệt được hai việc trong mã nguồn. `@api.depends` cho Odoo biết khi nào cần tính lại tổng, còn `CHECK(quantity > 0)` quy định số lượng nào được phép lưu.

Khi đọc `test_total_value`, em hiểu thêm vì sao cần sửa một bản ghi đã tạo. Nếu chỉ kiểm tra 3 máy có tổng giá trị 36 triệu đồng, em có thể bỏ sót lỗi tổng tiền giữ nguyên khi số lượng giảm còn 2. Lần sau, em muốn bổ sung ca kiểm thử với số lượng `0` và `1` để kiểm tra đúng giới hạn của quy tắc này.

### Chia sẻ bài làm để người khác kiểm tra được

Em từng mở hai thư mục cùng tên và thắc mắc vì sao đã chép addon mà VS Code vẫn chưa hiện. Sau lần đó, em biết kiểm tra đường dẫn mà Docker Compose đang dùng trước khi sửa mã. Khi đưa bài lên GitHub, em cũng học cách phân biệt `commit` để ghi lại thay đổi trên máy và `push` để đưa các commit lên kho chung.

Nếu một bạn tải mã nguồn về mà chưa thấy đơn `S00003`, em sẽ giải thích rằng hai tệp CSV chỉ giúp tạo danh mục ban đầu. Đơn hàng được lưu trong cơ sở dữ liệu trên máy em. Vì vậy, khi nhờ bạn kiểm tra bài, em cần ghi rõ các bước tạo giao dịch và kết quả mong đợi để bạn có thể tự đối chiếu.

## 7. Đề xuất quản lý Odoo khi làm việc nhóm

| Thành phần | Cách quản lý em đề xuất |
| --- | --- |
| Mã nguồn, kiểm thử và tài liệu | Đưa `addons/`, các bài test, `README.md` và `docs/` lên Git để nhóm có thể xem lại từng thay đổi và cách kiểm chứng. |
| Môi trường triển khai | Quản lý [`compose.yaml`](../compose.yaml), [`.env.example`](../.env.example) và [`odoo.conf.example`](../config/odoo.conf.example). Docker Compose hiện dùng biến môi trường và cấu hình mặc định của Odoo. Tệp cấu hình Odoo mẫu là tùy chọn. |
| Dữ liệu mẫu | Đưa hai tệp CSV giả lập trong `data/` lên Git để các thành viên có cùng danh mục ban đầu. |
| Mật khẩu và bản sao lưu | Mỗi người tự tạo `.env` và cấu hình riêng trên máy. Dùng [`.gitignore`](../.gitignore) để bỏ qua các tệp này và thư mục sao lưu. Bản sao lưu có thể chứa thông tin khách hàng và tệp đính kèm, nên nhóm cần lưu riêng và giới hạn người được truy cập. |

Em đề xuất nhóm thử quy trình sau với một thay đổi nhỏ ở chức năng quản lý thiết bị.

1. **Thống nhất yêu cầu trên Jira.** Ghi rõ ai thực hiện, ai kiểm tra và kết quả cần đạt. Ví dụ, hệ thống phải từ chối số lượng 0 và cho phép lưu số lượng 1 khi các trường khác hợp lệ.
2. **Thực hiện trên nhánh riêng.** Người phụ trách bổ sung ca kiểm thử, chạy thử và mở pull request trên GitHub kèm kết quả.
3. **Kiểm tra chéo.** Một bạn khác làm theo README trên cơ sở dữ liệu mới, cài hai addon, chạy lại các bài kiểm thử và thử nhập 0 rồi 1 trên giao diện. Nếu thiếu bước cài đặt, nhóm bổ sung vào README trước khi gộp thay đổi.

## Phụ lục. Tái tạo danh mục trên cơ sở dữ liệu mới

1. Cài Contacts, Sales, Purchase và Inventory. Đặt tiền tệ của công ty là VND trước khi nhập giao dịch.
2. Trong Contacts, chọn Import records và tải [contacts.csv](../data/contacts.csv). Ghép `id` với External ID, `name` với Name, `ref` với Reference, `email` với Email. Bấm Test trước khi Import.
3. Từ danh sách Products của Sales, nhập [products.csv](../data/products.csv). Ghép `id` với External ID, `name` với Name, `default_code` với Internal Reference và `list_price` với Sales Price. Bấm Test, sửa lỗi nếu có rồi Import.
4. Đặt `P001`, `P002` và `KIT-01` thành Goods, bật Track Inventory. Đặt `SV001` thành Service. Kiểm tra thuế và giá mua theo kịch bản.
5. Khi nhập lại, đối chiếu External ID và các bản ghi đã có để tránh trùng dữ liệu.

**Tài liệu tham khảo** · *Odoo ERP 19 Community — Hướng dẫn triển khai Docker và phát triển module*, mục 4 (tr. 7–10), mục 7–8 (tr. 15–18), mục 9–11 (tr. 19–30), mục 12–14 (tr. 31–39).
