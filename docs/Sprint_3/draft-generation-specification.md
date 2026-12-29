# KNW-MF-07 — Tạo đề xuất bài tri thức từ hồ sơ đã giải quyết

**Nguyễn Phú Tứ · KNW Sprint 3 · Odoo 19 Community**  
[Phạm vi Jira PMP-121](https://danghuynhnganvy2410.atlassian.net/browse/PMP-121) · KNW-MF-05 và KNW-MF-07 · KNW-AI-02  
**Trạng thái** — Đặc tả phục vụ rà soát. Ví dụ là dữ liệu giả lập. Các kết quả dưới đây là tiêu chí kiểm thử.

## 1. Mục tiêu và truy vết

Một nhân viên xử lý thành công lỗi Wi-Fi. Từ phiếu đã đóng, biên tập viên muốn tạo hướng dẫn để đồng nghiệp có thể dùng lại. AI đề xuất nội dung kèm nguồn. Biên tập viên kiểm tra, chọn chủ đề và quyết định lưu nháp. Reviewer quyết định công bố trong một thao tác riêng.

| Yêu cầu chức năng (FR) | Luồng chính (MF) | Ràng buộc (RQ) | Tiêu chí chấp nhận (AC) |
| --- | --- | --- | --- |
| KNW-FR-05 · Liên kết, phân loại và lưu trữ | KNW-MF-05 | KNW-RQ-CORE-05 | KNW-AC-05 · Giữ nguồn, kiểm tra quyền, loại bài đã lưu trữ khỏi hướng dẫn hiện hành |
| KNW-FR-07 · Sinh đề xuất từ hồ sơ đã giải quyết | KNW-MF-07 | KNW-AI-02-RQ-01 đến 10 | KNW-AC-07 · Đề xuất có nguồn, có thể từ chối, có người kiểm tra và đáp ứng yêu cầu đánh giá tại mục 8 |
| KNW-FR-01 và KNW-FR-02 · Soạn và duyệt | KNW-MF-01 và KNW-MF-02 | KNW-RQ-CORE-01 và 02 | Tạo nháp riêng tư, chỉ công bố đúng bản được duyệt |

**Phân biệt hai luồng.** MF-07 tạo đề xuất từ Case. MF-05 tổ chức bài trong kho, kiểm tra liên kết và xử lý bài hết hiệu lực. Một hồ sơ nguồn có thể tồn tại trước khi có bài Knowledge. Việc chọn Topic cho bài không cấp quyền đọc hồ sơ gốc.

**Điều kiện vận hành.** Người dùng đã đăng nhập và được cấp quyền cho từng thao tác. Khi chạy thật, nhóm phải hoàn thành G0, G1 và có checkpoint nội bộ đã qua G2. Tài liệu này không chứng nhận các điều kiện đó đã đạt.

**Tác nhân và kích hoạt** — Người đọc được cấp quyền, biên tập viên hoặc người duyệt có thể yêu cầu gợi ý trong MF-01 hoặc MF-02 theo quyền từng thao tác. Chỉ chạy hàng loạt trong lịch và phạm vi đã duyệt. [MF-05](taxonomy-design.md) quy định cách phân loại và thu hồi bài sau này.

## 2. Input — Hồ sơ đầu vào · PMP-122

| Dữ liệu | Nguồn và cách sử dụng |
| --- | --- |
| Hồ sơ và phiên bản | Odoo đọc mã hồ sơ, trạng thái, phiên bản và công ty từ nguồn được phép. |
| Mô tả, điều kiện và ghi chú | Phân biệt triệu chứng, thao tác đã thử và thao tác thành công. Không suy diễn nguyên nhân khi phiếu chưa xác nhận. |
| Bằng chứng giải quyết | Cần xác nhận kết quả gắn với đúng hồ sơ và cách xử lý. Chỉ có trạng thái Closed chưa đủ. |
| Nguồn được phép sử dụng | Ghi mã nguồn, phiên bản, đoạn bằng chứng và phạm vi sử dụng. Quyền xem hồ sơ và quyền dùng dữ liệu để viết bài được kiểm tra riêng. |
| Bối cảnh yêu cầu | Odoo lấy người yêu cầu, nhóm và công ty từ phiên hợp lệ. Máy chủ ghi mốc chốt dữ liệu (cutoff), mã yêu cầu và phiên bản mô hình. |
| Phân loại khi lưu | Author chọn một Topic chính và có thể chọn nhiều Tag. Các trường này do Odoo quản lý. |

### Hồ sơ minh họa CASE-017

Phiếu thuộc công ty A, phiên bản 3, đã đóng. Mốc chốt là 09:00 UTC ngày 29/12/2026. Bảng dưới là các đoạn đã lọc thông tin cá nhân trong bản chụp SNAP-017. Mỗi mã đoạn chỉ có nghĩa trong đúng nguồn và phiên bản đã ghi.

| Mã đoạn | Nội dung tại thời điểm chốt |
| --- | --- |
| S1 | Máy Windows không kết nối được Wi-Fi nội bộ sau khi đổi mật khẩu mạng. |
| S2 | Đã khởi động lại máy nhưng vẫn chưa kết nối được. |
| S3 | Chọn quên mạng Wi-Fi đã lưu, sau đó kết nối lại bằng mật khẩu mới. |
| S4 | Người dùng xác nhận máy đã kết nối được và truy cập được trang nội bộ sau khi thực hiện S3. |
| S5 | Hướng dẫn chỉ áp dụng khi mật khẩu mạng đã đổi và người dùng có mật khẩu mới. |

## 3. Constraints — Kiểm tra và xử lý Case · PMP-123

1. **Giới hạn phạm vi.** Kiểm tra quyền thao tác, bản ghi, tệp, Owner, Group và Company. Mỗi bài thuộc một công ty. Không ghép dữ liệu của các khách hàng khác nhau trong cùng cuộc trao đổi.
2. **Chốt bằng chứng.** Chỉ lấy dữ liệu có trước hoặc đúng cutoff. Lưu bản chụp, mã băm và phiên bản nguồn trong Odoo. Loại tài liệu không còn hiệu lực và kiểm tra lại xem bằng chứng còn đủ hay không.
3. **Bảo vệ dữ liệu.** Che thông tin cá nhân và bí mật trước khi gửi. Không chuyển mật khẩu thực, tệp thô, tên khách hay bài đáp án chuẩn cho mô hình. Lưu loại và số lượng dữ liệu đã che.
4. **Xử lý nền.** Ghi yêu cầu và công việc vào hàng đợi trong cùng giao dịch. Trả mã theo dõi ngay. Khi chạy, kiểm tra lại quyền và nguồn trước khi gọi AI Service nội bộ.
5. **Kiểm tra đầu ra.** Đối chiếu từng nhận định và từng bước với đoạn nguồn. Chặn nội dung nhạy cảm, bước thất bại bị mô tả thành cách sửa và trích dẫn sai phiên bản. Khi bằng chứng không đủ, dừng đề xuất và ghi lý do.

## 4. Output — Cấu trúc đề xuất · PMP-124

Kết quả mong đợi cho CASE-017 là một đề xuất ở trạng thái `proposed`. Lúc này số bài mới trong Knowledge bằng **0**.

| Thành phần | Ví dụ hiển thị | Căn cứ |
| --- | --- | --- |
| Tiêu đề | Kết nối lại Wi-Fi nội bộ trên Windows sau khi đổi mật khẩu | S1 |
| Vấn đề | Máy Windows không kết nối được Wi-Fi sau khi đổi mật khẩu mạng. | S1 |
| Điều kiện | Người dùng có mật khẩu mới của mạng nội bộ. | S5 |
| Cách xử lý | 1. Quên mạng đã lưu. 2. Kết nối lại bằng mật khẩu mới. | S3 cho cả hai bước, S4 xác nhận kết quả |
| Giới hạn | Chỉ áp dụng cho trường hợp mật khẩu mạng đã đổi. | S5 |
| Cảnh báo | Khởi động lại máy đã thất bại nên không đưa vào hướng dẫn. | S2 |

Cùng với nội dung, giao diện hiển thị nguồn được phép xem, phiên bản, thời điểm chốt, mức chắc chắn hoặc thông tin về độ bất định, cảnh báo và báo cáo ẩn dữ liệu. Odoo lưu thêm mã lần chạy, bản chụp và phiên bản mô hình để truy vết.

## 5. Main Flow — Luồng chính thành công (Happy Case) · PMP-125 đến PMP-127

| Bước | Người hoặc thành phần | Thao tác và kết quả |
| --- | --- | --- |
| 1. Chọn hồ sơ | Người yêu cầu và Odoo | Chọn CASE-017. Máy chủ kiểm tra quyền, trạng thái đóng, S3, xác nhận S4 và phạm vi được phép biên soạn. Chốt bản chụp SNAP-017 của phiên bản 3. |
| 2. Kiểm tra đầu vào | Odoo | Kiểm tra cấu trúc, chất lượng và các đặc trưng tính tại cutoff. Tách đúng khách hàng, che dữ liệu nhạy cảm, loại thông tin đến sau cutoff. Thiếu dữ liệu thì trả lý do. |
| 3. Tạo yêu cầu | Odoo | Lưu mã chống trùng, phiên bản đầu vào, nguồn và mô hình. Đưa tác vụ vào hàng đợi và trả RUN-017 để theo dõi. |
| 4. Sinh nội dung | Worker và AI Service nội bộ | Kiểm tra lại quyền và nguồn. Worker gửi phần dữ liệu được phép. Mô hình nhóm đã fine-tune tạo bốn phần ở mục 4. Kiểm tra riêng tính có căn cứ và ẩn dữ liệu. |
| 5. Xác thực đề xuất | Odoo | Kiểm tra cấu trúc, từng trích dẫn và ngưỡng đã khóa. Lưu đề xuất kèm báo cáo che dữ liệu, cảnh báo bước chưa xác nhận. Nếu thiếu căn cứ thì trả abstained. |
| 6. Đối chiếu | Author | Xem song song nguồn được phép đọc, nội dung gợi ý, mức chắc chắn và cảnh báo. Kiểm tra S3 với S4, loại S2 khỏi hướng dẫn, chọn Topic Wi-Fi và Tag wifi, windows. |
| 7. Chấp nhận | Author và Odoo | Author chọn Chấp nhận. Máy chủ kiểm tra quyền, phiên bản nguồn và đề xuất, quy tắc nội dung và phân loại. Tạo đúng một Draft gắn với nguồn. Không công bố. |
| 8. Ghi nhận | Odoo | Ghi quyết định accepted và mã nháp cùng giao dịch với bước 7. Lưu người thao tác, thời điểm, lý do, phiên bản mô hình, bằng chứng và dấu vết nguồn. Chỉ đưa phản hồi vào phiên bản dữ liệu sau khi đã rà soát. |

**Hậu điều kiện** — CASE-017 giữ nguyên. Kết quả có thể là `proposed`, `abstained`, `failed` hoặc có quyết định `accepted`, `rejected` được ghi nhận. Đề xuất cũ hết hiệu lực khi nguồn hoặc quyền thay đổi. Chỉ khi chấp nhận thành công mới có bài nháp, với Author là Owner mặc định, đúng nhóm và công ty.

**Bàn giao sang MF-01 và MF-02** — Author gửi bản chụp nháp sang Pending Review. Reviewer duyệt đúng phiên bản để chuyển Published hoặc trả về Draft kèm lý do. Người chỉ được đọc bài công bố chưa thể xem nháp.

### 5.1. Sơ đồ hoạt động

```mermaid
flowchart TD
    A["1. Chọn Case và kiểm tra quyền"] --> B{"2. Dữ liệu và quyền hợp lệ?"}
    B -->|Không| C["Dừng và báo lỗi trong phạm vi được phép"]
    B -->|Có| D["3. Tạo yêu cầu và xếp hàng"]
    D --> E["4. Kiểm tra lại và chạy mô hình"]
    E --> F{"5. Kết quả đủ căn cứ?"}
    E -->|Lỗi dịch vụ sau các lần thử| G["Ghi failed"]
    F -->|Không| H["Ghi abstained và lý do"]
    F -->|Có| I{"6. Người dùng quyết định"}
    I -->|Sửa| J["Kiểm tra lại nội dung và nguồn"]
    J --> F
    I -->|Từ chối| K["Ghi rejected và lý do"]
    I -->|Chấp nhận| L{"7. Quyền và phiên bản còn hợp lệ?"}
    L -->|Không| M["Đánh dấu expired"]
    L -->|Có| N["Tạo một Draft và ghi accepted"]
    N --> O["8. Lưu dấu vết và quyết định"]
    K --> O
    M --> O
    G --> O
    H --> O
```

### 5.2. Luồng thay thế

- **Sửa tại bước 6.** Author sửa nội dung và ghi lý do. Kiểm tra lại các nhận định, bằng chứng và dữ liệu nhạy cảm tại bước 5 trước khi quyết định.
- **Từ chối tại bước 6.** Ghi lý do và chuyển sang bước 8 để lưu dấu vết. Bỏ qua bước tạo Draft.
- **Chưa quyết định.** Giữ trạng thái proposed. Khi mở lại, kiểm tra quyền và phiên bản trước khi cho xem.

## 6. Unhappy Case — Luồng ngoại lệ · PMP-127

| Mã | Điều kiện thử | Phản hồi mong đợi |
| --- | --- | --- |
| E01 | Phiếu còn mở hoặc thiếu S4 | Báo thiếu xác nhận cho người có quyền. Không gọi AI. |
| E02 | Người dùng công ty B yêu cầu hồ sơ riêng của A | Từ chối trước khi xếp hàng, không lộ tên, đoạn trích hoặc tệp. |
| E03 | Hội thoại có hai khách và thông tin cá nhân | Tách đúng khách và che dữ liệu. Nếu không tách an toàn, dừng xử lý. |
| E04 | Phiếu có cả S2 và S3, model chọn S2 làm giải pháp | Chặn hướng dẫn sai. Nếu không còn phương án được xác nhận, trả `abstained`. |
| E05 | Bằng chứng mâu thuẫn, tài liệu hết hạn hoặc độ tin cậy dưới ngưỡng | Ghi lý do từ chối đề xuất. Thiếu nguyên nhân nhưng có cách xử lý đã xác nhận thì chỉ mô tả điều biết chắc và cảnh báo phần thiếu. |
| E06 | Nguồn chuyển sang phiên bản 4 hoặc quyền bị thu hồi trước khi nhận kết quả | Đánh dấu `expired`, chặn xem hoặc áp dụng kết quả cũ. Yêu cầu mới phải qua kiểm tra lại. |
| E07 | Dịch vụ ngừng hoạt động hoặc hết thời gian chờ | Theo dõi và thử lại có giới hạn với lỗi tạm thời. Hết lượt chuyển `failed`. Người dùng vẫn có thể soạn bài thủ công. |
| E08 | Người dùng từ chối đề xuất | Ghi `rejected` và lý do. Không tạo bài, không sửa Case. |
| E09 | Gửi lại yêu cầu hoặc hai người chấp nhận cùng lúc | Cùng yêu cầu chỉ có một lần chạy. Cùng đề xuất chỉ tạo tối đa một nháp. |
| E10 | Bản nháp thay đổi khi Reviewer đang xem | Chặn duyệt bản đã cũ và yêu cầu gửi lại đúng phiên bản. |

## 7. Tiêu chí kiểm tra từng bản nháp · PMP-128

Người rà soát đánh dấu từng tiêu chí đạt hoặc chưa đạt, ghi mã đoạn liên quan và lý do nếu phải sửa.

- [ ] Đủ vấn đề, điều kiện, cách xử lý và giới hạn. Tiêu đề phản ánh đúng phạm vi.
- [ ] Từng bước có bằng chứng và có xác nhận kết quả. Không biến thao tác thất bại thành hướng dẫn.
- [ ] Không thêm nguyên nhân, số liệu hoặc phạm vi áp dụng thiếu căn cứ.
- [ ] Không còn dữ liệu nhạy cảm. Nguồn và quyền vẫn hợp lệ.
- [ ] Phân loại đúng, liên kết khả dụng, lưu thành Draft và giữ được lịch sử quyết định.

Nếu chưa đạt, sửa và kiểm tra lại hoặc từ chối. Kết quả đánh giá cả tập dữ liệu không thay thế việc kiểm tra một đề xuất cụ thể.

## 8. Đánh giá mô hình và bằng chứng nghiệm thu KNW-AC-07

| Mã KNW-AI-02 | Yêu cầu cần chứng minh khi nghiệm thu |
| --- | --- |
| RQ-01, RQ-03 | Ít nhất 500 cặp Case–bài có nguồn đã được rà soát và 100 đầu vào kiểm thử độc lập. Ít nhất 20% tập kiểm thử thiếu hoặc mâu thuẫn nguồn. Tách theo hồ sơ, tài liệu, hội thoại gốc và các biến thể. |
| RQ-02, RQ-06 | Nhóm tự fine-tune và lưu mã huấn luyện, cấu hình, seed, checkpoint, checksum. So với mẫu trích xuất và mô hình nền chưa fine-tune trên cùng dữ liệu. Thực hiện ít nhất hai thí nghiệm loại bỏ thành phần để đo đóng góp. |
| RQ-04, RQ-05 | Kiểm tra dẫn chứng, che dữ liệu, thiếu bước và tình huống khó kết hợp. Ví dụ một phiếu có thông tin cá nhân và bước thử thất bại. |
| RQ-07 | Khóa tiêu chí trước khi mở tập kiểm thử. Báo cáo theo bảng dưới, kèm khoảng tin cậy, nhóm lỗi, độ đầy đủ, tỷ lệ bị chặn và so sánh với đối chứng mạnh nhất. |
| RQ-08, RQ-09 | Kiểm tra quyền, phiên bản, xác nhận của con người, xử lý nền nội bộ, chống trùng và khả năng hoạt động khi dịch vụ lỗi. |
| RQ-10 | Chạy ít nhất 30 ca tích hợp, phân tích ít nhất 20 lỗi mô hình, tái lập từ mã nguồn sạch, trình diễn chấp nhận, từ chối và dịch vụ ngừng hoạt động. |

| Chỉ số theo chuẩn AI mục 5 | Tử số / mẫu số | Ngưỡng yêu cầu |
| --- | --- | --- |
| Nhận định có nguồn hỗ trợ | Số nhận định thực tế có căn cứ / tổng nhận định thực tế trong đầu ra được chấp nhận | ≥ 95% |
| Xử lý thiếu nguồn | Số ca thiếu nguồn được từ chối hoặc cảnh báo đúng / tổng ca thiếu nguồn | ≥ 90% |
| Đầy đủ trên ca có thể trả lời | Số đầu vào đủ căn cứ có đầu ra đủ ý / tổng đầu vào đủ căn cứ | ≥ 80% |

Đây là ngưỡng yêu cầu, chưa có số đo. Trường hợp mẫu số bằng 0 phải báo thiếu dữ liệu đánh giá. Các ví dụ tại mục 6 chỉ minh họa đặc tả. Bộ kiểm thử tích hợp đầy đủ nằm trong ma trận TC-MF07-01 đến TC-MF07-30 của đặc tả Sprint 2.

## 9. Tài liệu đối chiếu

- Tài liệu giảng viên, `Knowledge/REQUIREMENTS.md` mục 5, 6, 12, 13.2 và `AI_REQUIREMENTS_STANDARD.md` mục 5–7.
- [README của nhóm](https://github.com/tramnhb401-gif/CNPM/blob/main/README.md) mục 7–11, 19–20. Phạm vi quyền hiện tại gồm Owner, Group và Company.
- [Thiết kế Topic và Tag](taxonomy-design.md) · [Hợp đồng API tạo đề xuất](draft-generation-api.md).
