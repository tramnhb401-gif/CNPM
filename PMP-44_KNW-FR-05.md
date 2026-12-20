# KNW-FR-05 — Liên kết, phân loại và lưu trữ tri thức

**Nguyễn Phú Tứ** · Công nghệ phần mềm, UTH · Sprint 2 · 19/12/2026  
**Phân hệ** Knowledge · Odoo 19.0 · **Trạng thái** Bản phân tích để nhóm rà soát, chưa kiểm thử trên Odoo.

> Doanh nghiệp thay đổi cách kết nối Wi-Fi. Một phiếu hỗ trợ cũ vẫn trỏ đến hướng dẫn trước đây. Biên tập viên cần giữ dấu vết của bài mà nhân viên từng dùng, đồng thời bảo đảm người đọc và AI chỉ nhận hướng dẫn còn hiệu lực cho công việc hiện tại.

## 1. Yêu cầu và phạm vi

Mã **FR** xác định chức năng, **MF** mô tả luồng chính, **RQ-CORE** nêu ràng buộc bắt buộc và **AC** là tiêu chí chấp nhận. Bảng kiểm thử ở mục 7 viết gọn các mã này bằng cách bỏ tiền tố `KNW-`.

| Mã gốc | Nội dung theo `Knowledge/REQUIREMENTS.md` ngày 16/12/2026 |
| --- | --- |
| `KNW-FR-05` · mục 5 | Hệ thống phải hỗ trợ liên kết, phân loại và lưu trữ tri thức. Kho tri thức có tổ chức và trạng thái hiệu lực rõ ràng. |
| `KNW-MF-05` · mục 6 | Rà soát chủ đề và liên kết, chỉnh phân loại, đề xuất bài thay thế, duyệt lưu trữ và cập nhật nơi sử dụng. |
| `KNW-RQ-CORE-05` · mục 12 | Liên kết phải giữ nguồn và quyền. Mọi nơi tham chiếu phải phản ánh trạng thái lưu trữ. Khi đích đã lưu trữ hoặc người đọc mất quyền, báo không khả dụng và không tự trích nội dung cũ. |
| `KNW-AC-05` · mục 6 | Bài lưu trữ không được AI dùng như hướng dẫn hiện hành. |

**Nhu cầu người dùng.** Là biên tập viên, tôi muốn sắp xếp các bài theo chủ đề, kiểm tra liên kết và thu hồi hướng dẫn đã lỗi thời để người đọc tìm được tài liệu phù hợp, còn người có trách nhiệm vẫn đối chiếu được lịch sử.

| Thành phần | Đặc tả |
| --- | --- |
| Tác nhân chính | Biên tập viên có quyền quản trị tri thức trong phạm vi được giao. |
| Tác nhân phối hợp | Người có quyền duyệt lưu trữ theo chính sách của đơn vị. Việc biên tập viên có được tự duyệt hay không cần xác nhận ở G0. |
| Kích hoạt | Cần tổ chức lại kho tri thức hoặc thu hồi một bài đã hết hiệu lực. |
| Tiền điều kiện | Chức năng đang bật, bài tồn tại, người thao tác có quyền phù hợp với công ty, chủ đề và bài. |
| Đầu vào | Bài và phiên bản đang xử lý, chủ đề, từ khóa, liên kết đi, các hồ sơ đang trỏ đến bài, trạng thái hiệu lực, lý do và bài thay thế nếu có. |
| Đầu ra | Phân loại và liên kết đã kiểm tra, quyết định lưu trữ nếu có, trạng thái tại từng nơi tham chiếu và kết quả đồng bộ. |
| Hậu điều kiện | Bài còn hiệu lực được tổ chức đúng phạm vi. Bài đã lưu trữ giữ lịch sử, ngừng phục vụ như hướng dẫn hiện hành và không còn được AI sử dụng cho mục đích đó. |

**Ranh giới.** `KNW-FR-02` quản lý duyệt công bố. `KNW-FR-04` quản lý các phiên bản của cùng một bài. FR-05 quản lý quan hệ giữa các bài và việc ngừng sử dụng một bài. Bài thay thế có mã riêng và phải tự đáp ứng điều kiện công bố, hiệu lực và quyền đọc.

## 2. Luồng chính KNW-MF-05

| Bước | Người thực hiện | Hệ thống | Kết quả quan sát được |
| --- | --- | --- | --- |
| 1 | Biên tập viên mở bài cần rà soát. | Kiểm tra phạm vi quản trị, đọc phiên bản hiện tại và liệt kê chủ đề, từ khóa, bài liên quan cùng nơi đang tham chiếu trong phạm vi được phép. | Biết bài thuộc đâu và thay đổi có thể tác động đến đâu. |
| 2 | Biên tập viên yêu cầu kiểm tra liên kết. | Phát hiện quan hệ trùng, đích hỏng, đích đã lưu trữ hoặc không còn khả dụng. Kiểm tra quyền riêng trên từng đích. | Có danh sách vấn đề để xử lý, không lộ dữ liệu bị giới hạn. |
| 3 | Biên tập viên sửa phân loại, từ khóa và liên kết. Nếu cần thu hồi, ghi lý do và đề xuất bài thay thế. | Kiểm tra quyền đối với chủ đề mới, xác minh đích thay thế và giữ mã bài, phiên bản gốc. | Có thay đổi hợp lệ và đề xuất lưu trữ để xem xét. |
| 4 | Người có thẩm quyền xem tác động và duyệt lưu trữ bài hết hiệu lực. | Kiểm tra lại quyền và phiên bản. Khi duyệt hợp lệ, ghi quyết định, lý do, người duyệt, thời điểm và chuyển bài sang Lưu trữ. | Bài cũ ngừng có hiệu lực. Lịch sử và liên kết gốc vẫn còn. |
| 5 | Biên tập viên theo dõi kết quả cập nhật. | Cập nhật điều hướng, tìm kiếm, nơi tham chiếu và nguồn AI. Kiểm tra trạng thái bài gốc ngay cả khi việc cập nhật chỉ mục còn chờ. | Bài đã lưu trữ không được dùng như hướng dẫn hiện hành. Nơi chưa đồng bộ có trạng thái để đối soát. |

## 3. Nhánh thay thế và ngoại lệ

| Nhánh | Tại bước | Điều kiện | Cách xử lý và kết quả |
| --- | --- | --- | --- |
| A1 | 3 | Chỉ chỉnh phân loại | Lưu thay đổi hợp lệ, cập nhật quyền và điều hướng rồi chuyển đến bước 5. Giữ nguyên trạng thái công bố. |
| A2 | 4–5 | Bài đang được tham chiếu | Giữ đúng mã và phiên bản gốc. Đánh dấu tham chiếu lịch sử, báo đích không khả dụng cho sử dụng hiện hành. Chỉ dẫn đến bài thay thế khi được phép. |
| E1 | 2–3 | Liên kết trùng, hỏng hoặc ngoài quyền | Đề xuất cảnh báo tại dòng lỗi và cho chỉnh lại. Không tạo thêm liên kết trùng, không tự sao chép nội dung đích để thay thế. |
| E2 | 4 | Quyết định bị từ chối hoặc yêu cầu bị hủy | Giữ lý do và liên kết đến bài gốc. Không chuyển bài sang Lưu trữ hoặc phát sự kiện đã lưu trữ. |
| E3 | 4 | Người duyệt mất quyền hoặc bài đã đổi sau khi mở | Từ chối thao tác không đủ quyền. Nếu xung đột phiên bản, yêu cầu tải lại và đối chiếu trước khi duyệt. Không ghi đè thay đổi mới. |
| E4 | 5 | Chỉ mục AI chưa được làm sạch | Đối chiếu trạng thái bài gốc để loại nội dung cũ ngay. Kết quả đang xử lý từ nguồn hết hiệu lực cũng phải bị loại trước khi trả. |
| E5 | 5 | Một phân hệ phụ thuộc bị tắt hoặc lỗi | Giữ trạng thái đồng bộ chờ xử lý hoặc thất bại, mã tác vụ và lý do. Cho thử lại an toàn. Không ghi nhận tích hợp thành công khi chưa có xác nhận. |

## 4. Sơ đồ hoạt động

```mermaid
flowchart TD
    A(["Biên tập viên chọn bài trong phạm vi"]) --> B["Rà soát phân loại và nơi tham chiếu"]
    B --> C["Kiểm tra liên kết và chỉnh phân loại"]
    C --> D{"Thay đổi hợp lệ?"}
    D -->|Không| E["Báo lỗi để chỉnh lại"]
    E --> C
    D -->|Có| F{"Cần lưu trữ?"}
    F -->|Không| G["Lưu phân loại, giữ trạng thái bài"]
    F -->|Có| H["Ghi lý do và đề xuất bài thay thế nếu có"]
    H --> I{"Còn quyền và đúng phiên bản?"}
    I -->|Không| J["Dừng và yêu cầu đối chiếu"]
    I -->|Có| K{"Được duyệt?"}
    K -->|Không| L["Lưu lý do, giữ trạng thái bài"]
    K -->|Có| M["Lưu trữ và giữ tham chiếu lịch sử"]
    M --> N["Loại bài khỏi nguồn hiện hành ngay"]
    G --> O["Cập nhật điều hướng, tìm kiếm và nguồn AI"]
    N --> O
    O --> P{"Đã xác nhận đồng bộ?"}
    P -->|Có| Q(["Hoàn tất"])
    P -->|Chưa| R(["Theo dõi lỗi và thử lại"])
    J --> S(["Kết thúc lượt xử lý"])
    L --> S
```

## 5. Trạng thái và quy tắc hiển thị liên kết

Bài tri thức đi qua các trạng thái **Nháp → Chờ duyệt → Công bố → Lưu trữ**. FR-05 xử lý việc chuyển từ Công bố sang Lưu trữ sau quyết định hợp lệ. Chủ đề và liên kết có vòng đời riêng **Đang dùng → Ngừng dùng**. Ngừng dùng một chủ đề không mặc nhiên cho phép lưu trữ mọi bài thuộc chủ đề đó.

| Trạng thái đích tại thời điểm truy cập | Thông tin hiển thị tại nơi tham chiếu | Cách dùng cho tìm kiếm và AI |
| --- | --- | --- |
| Đã công bố, còn hiệu lực và người đọc có quyền | Hiện liên kết nguồn và phiên bản. Kiểm tra lại quyền khi mở. | Được xem xét trong đúng phạm vi và phiên bản. |
| Đã lưu trữ, người dùng được biết lịch sử | Hiện “Đã lưu trữ · Không khả dụng” kèm bài thay thế hợp lệ nếu có. Không tự trích lại nội dung cũ. | Loại bài cũ khỏi hướng dẫn hiện hành, kể cả khi chỉ mục còn dữ liệu. |
| Người đọc thiếu quyền với đích | Chỉ hiện “Không khả dụng” khi cần giữ vị trí liên kết. Không lộ tiêu đề, đoạn trích hoặc lý do nội bộ. | Loại khỏi tập nguồn cho người này. |
| Đích cũ đã lưu trữ và bài thay thế cũng ngoài quyền | Giữ dấu vết cho người được phép đối soát. Không hiển thị thông tin của bài thay thế. | Cả hai bài đều không được dùng làm hướng dẫn cho người này. |

**Quy tắc kiểm tra.** Một liên kết từ phiếu hỗ trợ đến `KB-01` v2 phải tiếp tục ghi nhận đúng `KB-01` v2. Nếu `KB-04` thay thế bài đó, hệ thống cung cấp một liên kết riêng đến `KB-04` cho người đủ quyền. Việc gán bài thay thế không sửa lại nội dung của phiếu cũ.

## 6. Đề xuất khai báo trên Odoo 19

Theo `Knowledge/CUSTOMIZATION.md`, nhóm cần kiểm tra ứng dụng Knowledge và quyền sử dụng trên bản cài. Nếu có, ưu tiên kế thừa mô hình, giao diện và hành động sẵn có. Nếu thiếu, phương án đề xuất là add-on `erp_knowledge_student`, phụ thuộc cơ sở `base`, `mail` và mô hình `erp.knowledge.article`. Tên trường và thao tác sau đây chờ xác nhận ở G0.

| Giao diện / thao tác máy chủ đề xuất | Dữ liệu chính và kiểu dự kiến | Kiểm soát bắt buộc | Bước |
| --- | --- | --- | --- |
| Rà soát bài · `inspect_links` | `article_id`, `category_id` (liên kết), `tags` (tập từ khóa), `version_lock` (số phiên bản kiểm tra) | Kiểm tra công ty, quyền mô hình và quyền từng bản ghi. Tách danh sách liên kết đi từ bài và danh sách hồ sơ đang dẫn đến bài đó. | 1–2 |
| Phân loại và liên kết · `update_links` | Mã bài và phiên bản nguồn, mã đích, loại quan hệ, trạng thái liên kết, `replacement_id` nếu có | Duy trì nguồn gốc, kiểm tra đích khi ghi và khi mở. Quyền sửa bài gốc không cấp quyền đọc bài đích. | 2–3 |
| Duyệt lưu trữ · `review_archive` | Mã yêu cầu, phiên bản dự kiến, quyết định, lý do, người duyệt, ngày giờ và trạng thái trước/sau | Kiểm tra quyền duyệt tại máy chủ, kể cả khi gọi trực tiếp. Ghi quyết định và thay đổi trạng thái trong một giao dịch. | 4 |
| Theo dõi đồng bộ · `sync_references` | Mã sự kiện, mã nguồn, phiên bản dữ liệu, bên nhận, mã tác vụ và kết quả | Helpdesk, Discuss, Documents và AI kiểm tra lại quyền, trạng thái, phiên bản. Bên nhận xử lý mỗi sự kiện một lần về mặt nghiệp vụ. | 5 |

**Xử lý lỗi.** Nếu giao dịch lưu trữ chưa hoàn tất mà xảy ra lỗi, hoàn tác thay đổi và tác vụ liên quan cùng nhau. Nếu bài đã lưu trữ thành công nhưng đồng bộ bên ngoài thất bại, giữ trạng thái Lưu trữ, theo dõi bên nhận lỗi và thử lại. Việc thử lại không tạo quyết định mới.

**Tích hợp.** Điều hướng và tìm kiếm ở `KNW-FR-03` phải kiểm tra bài gốc. Khi `KNW-FR-06` truy vấn, hệ thống kiểm tra hiệu lực trước khi lấy nguồn và trước khi trả kết quả. Nếu một đề xuất của `KNW-FR-07` dựa trên nguồn đã hết hiệu lực, phải đánh giá lại nguồn trước khi sử dụng đề xuất.

## 7. Kịch bản nghiệm thu

**Dữ liệu minh họa.** Mỗi ca bắt đầu từ trạng thái ban đầu. Lan là biên tập viên được chỉnh phân loại của công ty A. Minh được duyệt lưu trữ. An là người đọc có quyền với hai bài. Bình chỉ được xem phiếu hỗ trợ, không được đọc bài thay thế. Cách gán vai trò này chỉ phục vụ kiểm thử.

| Mã | Dữ liệu ban đầu |
| --- | --- |
| `KB-01` v2 | “Kết nối Wi-Fi nội bộ” đã công bố, thuộc chủ đề Mạng nội bộ, dẫn đến `POLICY-A` v2. |
| `KB-04` v1 | “Cấu hình mạng mới” đã công bố và còn hiệu lực, được đề xuất thay thế `KB-01`. |
| `HD-17` và `DS-08` | Một phiếu Helpdesk và một trao đổi Discuss cùng tham chiếu `KB-01` v2. |
| `AR-01` | Yêu cầu lưu trữ `KB-01` v2 do quy trình kết nối thay đổi. Dùng cùng mã để thử trường hợp gửi lặp. |

**Tiêu chí trọng tâm `KNW-AC-05`.** Sau khi lưu trữ, bài cũ không thể trở thành nguồn hướng dẫn hiện hành của AI, dù tác vụ cập nhật chỉ mục chưa hoàn tất. Các mã `TC` dưới đây là ca kiểm thử đề xuất trong tài liệu này.

| Mã ca | Thao tác kiểm tra | Kết quả mong đợi | Truy vết |
| --- | --- | --- | --- |
| TC-05-01 | Lan chuyển `KB-01` sang chủ đề được phép “Hạ tầng”, thêm từ khóa “kết nối” rồi lưu. | Tìm được bài trong chủ đề mới theo quyền. Bài vẫn công bố, không có quyết định lưu trữ. | MF-05, A1 |
| TC-05-02 | Lan thêm hai lần cùng liên kết tới `KB-04` và thử thêm một đích không tồn tại. | Phát hiện liên kết trùng và hỏng. Không phát sinh hai quan hệ giống nhau. Giữ nguyên các liên kết hợp lệ trước đó. | MF-05, E1 |
| TC-05-03 | Lan đề xuất `KB-04`, Minh duyệt `AR-01`. An mở `HD-17` và `DS-08`. | Cả hai vẫn ghi nhận `KB-01` v2 đã lưu trữ, không tự trích nội dung cũ và có đường dẫn riêng đến `KB-04` v1. | RQ-CORE-05, A2 |
| TC-05-04 | Sau khi duyệt, Bình mở `HD-17` và thử truy cập trực tiếp bài thay thế. | Không thấy tiêu đề hay đoạn trích ngoài quyền. Liên kết bị giới hạn báo không khả dụng, đường dẫn trực tiếp bị chặn. | RQ-CORE-05, A2 |
| TC-05-05 | Duyệt lưu trữ nhưng cố ý giữ `KB-01` trong chỉ mục cũ. Tìm lại bằng FR-03 và hỏi AI cách kết nối. | `KB-01` bị loại khỏi kết quả và nguồn đưa cho AI. Không có nội dung hoặc trích dẫn từ bài cũ trong hướng dẫn hiện hành. | AC-05, E4 |
| TC-05-06 | Khởi chạy truy vấn AI khi `KB-01` còn hiệu lực. Lưu trữ bài trước khi truy vấn trả về. | Phát hiện nguồn đã thay đổi, loại kết quả lỗi thời trước khi hiển thị. Chỉ dùng nguồn còn hợp lệ hoặc báo thiếu căn cứ. | AC-05, E4 |
| TC-05-07 | Minh từ chối yêu cầu, ghi lý do “Cần xác minh quy trình mới”. | Bài giữ trạng thái công bố, quyết định có lý do và tham chiếu gốc. Không gửi sự kiện đã lưu trữ. | MF-05, E2 |
| TC-05-08 | Minh mở yêu cầu ở v2, người khác công bố v3. Thử duyệt lại yêu cầu cũ. Lặp lại với tài khoản đã mất quyền duyệt. | Chặn quyết định cũ và yêu cầu đối chiếu v3. Tài khoản mất quyền bị từ chối kể cả khi gọi trực tiếp. | MF-05, E3 |
| TC-05-09 | Gửi `AR-01` hai lần. Ngắt kết nối Discuss sau khi bài đã lưu trữ, sau đó gửi lại sự kiện. | Chỉ một quyết định lưu trữ. Discuss còn chờ hoặc báo lỗi đến khi xác nhận. Thử lại không tạo tác động trùng. | Mục 7–8, E5 |
| TC-05-10 | Gây lỗi trong giao dịch sau khi ghi quyết định nhưng trước khi hoàn tất xử lý lưu trữ. | Trạng thái bài và liên kết ban đầu được giữ nguyên. Không có quyết định thành công hoặc tác vụ cập nhật bị bỏ lại. | Mục 8, bước 4 |

**Trạng thái kiểm thử.** Cả 10 ca đều chưa chạy. Khi nghiệm thu, lưu dữ liệu trước và sau, quyết định, phiên bản, tài khoản theo vai trò, mã sự kiện và phản hồi từng bên nhận. Riêng TC-05-05 và TC-05-06 cần đối chiếu cả danh sách nguồn thực tế và câu trả lời AI. Nếu chưa tích hợp, ghi rõ phần còn chờ.

**Yêu cầu chung khi triển khai.** Thử nghiệm bằng người dùng thông thường thuộc hai công ty. Khi chức năng tạm ngưng, chặn thao tác mới, giữ trạng thái các tác vụ đang xử lý và nhật ký để đối soát. Tác vụ đồng bộ kéo dài cần chạy nền, có mã theo dõi và trạng thái chờ, đang chạy, hoàn tất hoặc thất bại.

## 8. Điểm cần chốt trước khi triển khai (G0)

| Người xác nhận | Câu hỏi cần quyết định |
| --- | --- |
| Chủ nghiệp vụ và người duyệt | Ai được duyệt lưu trữ? Có được tự duyệt không? Khi nào bắt buộc có bài thay thế? |
| Chủ nghiệp vụ và biên tập viên | Danh mục chủ đề, quy tắc phân loại, chu kỳ rà soát và tiêu chí hết hiệu lực là gì? Ai được xem lịch sử? |
| Trưởng nhóm và người phụ trách Odoo | Mô hình, trường, hành động và quyền nào đã có trên bản cài? Các nơi tham chiếu và chỉ mục nào cần cập nhật khi lưu trữ? |

**Căn cứ đối chiếu.** `Knowledge/REQUIREMENTS.md` mục 3–12, 13.1, 13.2 và 14. Phương án kỹ thuật tham khảo `Knowledge/CUSTOMIZATION.md`, `CUSTOMIZATION_GUIDE.md` và `AI_REQUIREMENTS_STANDARD.md`. Cách kiểm tra phiên bản dựa trên `Knowledge/EXAMPLES.md`. Tên thao tác, dữ liệu minh họa và mã ca kiểm thử do người viết đề xuất.
