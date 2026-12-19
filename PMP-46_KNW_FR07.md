# Báo cáo yêu cầu chức năng KNW-FR-07
## Tạo đề xuất bài tri thức từ hồ sơ đã giải quyết

**Phân hệ:** Odoo Knowledge  
**Add-on custom đề xuất:** `erp_knowledge_student`  
**Mã yêu cầu:** `KNW-FR-07`  
**Main flow:** `KNW-MF-07`  
**Tiêu chí chấp nhận:** `KNW-AC-07`  
**Task AI liên quan:** `KNW-AI-02`  
**Baseline kỹ thuật:** Odoo 19.0  
**Trạng thái:** Đặc tả yêu cầu; chưa phải bằng chứng chức năng đã được lập trình, cài đặt hoặc nghiệm thu.

---

## 1. Mục đích

KNW-FR-07 yêu cầu hệ thống hỗ trợ **tạo đề xuất bài tri thức từ hồ sơ đã giải quyết** bằng mô hình AI do sinh viên tự huấn luyện. Hệ thống sử dụng ticket/case đã đóng và được xác nhận để tạo bản nháp tri thức có cấu trúc, kèm nguồn tham chiếu và thông tin cần ẩn.

AI chỉ tạo **đề xuất/bản nháp**. AI không được tự công bố bài, vượt quyền truy cập nguồn hoặc tự thay đổi chứng từ nghiệp vụ gốc. Nội dung phải được con người kiểm tra, chỉnh sửa và duyệt.

## 2. Tác nhân

| Tác nhân | Trách nhiệm |
|---|---|
| Người đọc có quyền | Yêu cầu tạo đề xuất trong phạm vi được cấp quyền. |
| Biên tập viên | Kiểm tra nội dung, nguồn và dữ liệu riêng tư; chỉnh sửa hoặc từ chối đề xuất. |
| Người duyệt tri thức | Xem xét và quyết định theo quy trình duyệt đã được xác nhận. |
| AI worker | Xử lý job bằng checkpoint do nhóm tự huấn luyện và trả về đề xuất có truy vết. |

Quyền phải được kiểm tra tại máy chủ cho từng thao tác. Không mặc định mọi tác nhân đều có toàn bộ quyền.

## 3. Điều kiện trước khi thực hiện

1. Các gate G0/G1 đã được chốt.
2. Model đã qua G2 và có checkpoint nội bộ.
3. Người yêu cầu còn quyền truy cập hồ sơ nguồn.
4. Hồ sơ nguồn đã đóng, có xác nhận và được phép sử dụng để tạo tri thức.
5. Dữ liệu đáp ứng schema, cutoff và yêu cầu chất lượng đã thống nhất.
6. Phạm vi xử lý/batch (nếu có) đã được phê duyệt.

## 4. Input – Dữ liệu đầu vào

| Nhóm dữ liệu | Nội dung |
|---|---|
| Hồ sơ nguồn | Ticket/case đã đóng và có xác nhận. |
| Nội dung xử lý | Ghi chú xử lý, các bước đã thực hiện và kết quả. |
| Nguồn tham chiếu | Tài liệu hoặc nguồn được cho phép công bố. |
| Nhãn/ground truth | Cặp case–article do biên tập viên duyệt; mỗi bước xử lý có source span và thông tin cần ẩn. |
| Metadata | Mã hồ sơ, người yêu cầu, quyền truy cập, phiên bản nguồn, cutoff và schema version. |

Không được tự suy ra nhãn đúng từ output của model. Nếu thiếu nguồn hoặc dữ kiện, hệ thống phải trả lý do/cảnh báo thay vì tự tạo nội dung không có căn cứ.

## 5. Ràng buộc và logic xử lý

### 5.1. Ràng buộc nghiệp vụ

- Chỉ sử dụng ticket/case đã đóng, có xác nhận và nguồn được phép công bố.
- Không đưa dữ liệu cá nhân hoặc nội dung riêng tư vào bài đề xuất khi chưa được phép; phải kiểm tra và lập redaction report.
- Mỗi bước xử lý được đề xuất phải truy được về đoạn nguồn (source span).
- Tài liệu hết hiệu lực, nguồn bị thu hồi hoặc người dùng mất quyền phải làm đề xuất liên quan dừng hoặc hết hiệu lực.
- Đề xuất không được tự động công bố; việc áp dụng phải qua kiểm tra quyền, phiên bản, validator và xác nhận của con người.
- Giữ riêng trạng thái đề xuất với trạng thái của hồ sơ/chứng từ gốc.

### 5.2. Ràng buộc kỹ thuật

- Model phải do nhóm tự huấn luyện/fine-tune; không dùng API bên thứ ba để thay phần học bắt buộc.
- Job phải có idempotency key, retry, timeout và trạng thái failed có thể truy vết.
- Lưu input snapshot, model version, source/schema version và artifact trace.
- Kiểm tra lại quyền và phiên bản nguồn trước khi worker xử lý và trước khi người dùng chấp nhận kết quả.
- Khi model timeout, down hoặc OOM, job phải báo lỗi có mã theo dõi; luồng nghiệp vụ gốc vẫn hoạt động.
- Khi gửi lại cùng yêu cầu hoặc có thao tác đồng thời, không được tạo hiệu ứng nghiệp vụ trùng.

## 6. Xử lý AI bắt buộc – KNW-AI-02

### 6.1. Phần model phải học

Fine-tune model sinh nội dung có cấu trúc theo các phần:

1. Vấn đề.
2. Điều kiện.
3. Cách xử lý.
4. Giới hạn.

Model phải kiểm tra groundedness (nội dung có căn cứ từ nguồn) và ẩn dữ liệu riêng. Phải nộp train code, objective/loss, cấu hình, seed, artifact checksum và checkpoint/adapter có thay đổi tham số.

### 6.2. Quy mô dữ liệu và chia tập

Yêu cầu tối thiểu theo đặc tả:

- 500 cặp có nguồn được review.
- 100 input test.
- Ít nhất 20% ca thiếu hoặc mâu thuẫn nguồn.
- Chia tập theo tài liệu/case/thread/record gốc và các biến thể để tránh leakage.
- Tập test độc lập phải có human rubric, source spans và input no-answer.
- Không dùng model ngoài làm judge.

Nếu chưa có đủ dữ liệu hợp lệ, phải dừng tại G0 để xử lý dữ liệu; không tạo dữ liệu ngẫu nhiên chỉ nhằm đạt số lượng.

### 6.3. Baseline và ablation

Hai baseline tối thiểu:

- Extractive summary/template.
- Model nền chưa fine-tune.

Các baseline phải dùng cùng split và input/candidate pool. Cần thực hiện ít nhất hai ablation theo chuẩn AI của dự án. Nếu baseline chỉ là một họ rule/model, cần bổ sung đối chứng thống kê hoặc backbone đóng băng để đủ hai đối chứng hợp lệ.

### 6.4. Đánh giá chất lượng

Sử dụng nhóm metric **Grounded generation** theo chuẩn AI chung. Báo cáo cần có metric chính/phụ, confidence interval (CI), kết quả theo slices, calibration/coverage nếu phù hợp và so sánh với baseline mạnh nhất đã khóa.

Phải phân tích ít nhất 20 lỗi model. Không tự hạ ngưỡng sau khi mở tập test. Ngưỡng là yêu cầu nghiệm thu cần khóa trước khi train/đánh giá, không phải kết quả đã đạt.

## 7. Output – Kết quả đầu ra

Hệ thống trả về một **đề xuất bài tri thức**, gồm:

| Thành phần | Mô tả |
|---|---|
| Bản nháp | Nội dung có cấu trúc: vấn đề, điều kiện, cách xử lý và giới hạn. |
| Citations | Liên kết đến hồ sơ/tài liệu nguồn và source spans tương ứng. |
| Redaction report | Báo cáo thông tin riêng tư đã phát hiện/ẩn. |
| Cảnh báo | Bước xử lý thiếu xác nhận, nguồn thiếu/mâu thuẫn hoặc nội dung chưa đủ căn cứ. |
| Metadata truy vết | Input snapshot, cutoff, model version, source/schema version và trạng thái xử lý. |
| Trạng thái | `proposed`, `abstained`, `failed`, hoặc quyết định `accepted`/`rejected` sau khi người dùng xử lý. |

Nếu không đủ căn cứ, model phải abstain (không đưa ra đề xuất chắc chắn) và nêu lý do.

## 8. Main flow – KNW-MF-07

1. Người dùng chọn hồ sơ hoặc phạm vi cần tạo đề xuất.
2. Máy chủ xác minh quyền và chốt snapshot của ticket/case đã đóng, ghi chú xử lý và nguồn được phép công bố.
3. Hệ thống kiểm tra schema và chất lượng dữ liệu, tính feature tại cutoff. Nếu thiếu dữ kiện, trả về lý do; không tự tạo ground truth.
4. Hệ thống tạo prediction request có idempotency key, input/source/model version; đưa job vào queue và trả mã theo dõi.
5. Worker kiểm tra lại nguồn và quyền, sau đó chạy checkpoint do sinh viên huấn luyện.
6. Hệ thống validate kết quả và ngưỡng đã khóa; tạo bản nháp kèm citations, redaction report và cảnh báo thiếu bước đã xác nhận. Kết quả không đủ chắc phải abstain.
7. Người dùng xem dữ liệu gốc, đề xuất, bằng chứng và mức chắc chắn; có thể chỉnh sửa hoặc từ chối kèm lý do.
8. Khi người dùng chấp nhận, hệ thống kiểm tra lại quyền, version và validator; chỉ tạo bản nháp để biên tập theo KNW-MF-01/02, không tự công bố.
9. Hệ thống lưu quyết định và artifact/source trace. Nếu quyền bị thu hồi hoặc nguồn thay đổi, đề xuất cũ phải hết hiệu lực. Feedback chỉ được đưa vào bộ dữ liệu phiên bản sau khi review.

**Hậu điều kiện:** Có kết quả `proposed`, `abstained`, `failed` hoặc quyết định `accepted`/`rejected` có truy vết. Không thay đổi chứng từ gốc khi model lỗi hoặc khi người dùng chưa chấp nhận.

## 9. Ngoại lệ và tình huống cần kiểm thử

| Tình huống | Hành vi mong đợi |
|---|---|
| Case có PII | Phát hiện/ẩn dữ liệu riêng; thể hiện trong redaction report. |
| Giải pháp đã thử nhưng thất bại | Không trình bày như cách xử lý thành công; cảnh báo hoặc loại phần không được xác nhận. |
| Tài liệu nguồn hết hiệu lực | Dừng hoặc đánh dấu đề xuất hết hiệu lực; không dùng làm hướng dẫn hiện hành. |
| Nhiều khách hàng chung một thread | Không trộn dữ liệu giữa khách hàng; kiểm tra quyền và nguồn. |
| Nguyên nhân chưa xác định | Cảnh báo/abstain, không tự khẳng định nguyên nhân. |
| Nguồn hoặc quyền thay đổi trong lúc job chạy | Dừng hoặc đánh dấu expired; không áp dụng kết quả từ snapshot cũ. |
| Model timeout/down/OOM | Job failed có mã theo dõi; retry phải chống trùng. |
| Hai người cùng chấp nhận hoặc gửi lại request | Chỉ có một hiệu ứng nghiệp vụ; request còn lại nhận conflict hoặc kết quả đã áp dụng. |

Ngoài các tình huống đơn lẻ, cần kiểm thử ít nhất hai điều kiện khó cùng xuất hiện trong một ca.

## 10. Tiêu chí chấp nhận – KNW-AC-07

KNW-FR-07 chỉ được nghiệm thu khi:

1. Hoàn thành 10 yêu cầu `KNW-AI-02-RQ-01` đến `KNW-AI-02-RQ-10`.
2. Đạt ngưỡng nhóm Grounded generation đã khóa từ G0.
3. Có dữ liệu/benchmark phù hợp cho các tình huống khó.
4. Có ít nhất 30 ca kiểm thử tích hợp.
5. Có checkpoint thực sự được học và bằng chứng so sánh baseline/ablation.
6. Có demo chấp nhận/từ chối đề xuất và tình huống model down.
7. Có ít nhất 20 lỗi model được phân tích.
8. Có thể chạy lại đánh giá từ checkout sạch với dữ liệu test độc lập.
9. Có test matrix truy vết `KNW-FR-07 → KNW-MF-07 → KNW-AC-07`.

Không được nghiệm thu chỉ bằng prompt, screenshot hoặc output ghi cứng.

## 11. Định hướng triển khai trên Odoo 19

Theo tài liệu chuyển thể, add-on custom đề xuất là `erp_knowledge_student`, với public dependencies đã xác minh là `base` và `mail`. Model đề xuất cho AI proposal/run là tên thiết kế của đồ án, không phải model vendor đã được xác nhận.

Trước khi code cần xác minh edition/app Knowledge, model, field, state và external XML ID thực tế ở G0. Tài liệu hiện tại chưa xác nhận add-on đã được lập trình/cài đặt hoặc model AI đã được train.

Các điểm triển khai cần lưu ý:

- Tách model đề xuất AI khỏi chứng từ/hồ sơ gốc.
- Có snapshot bất biến, business key, expected version và xử lý conflict.
- Thiết lập group, ACL, record rules và kiểm tra quyền ở server.
- Job/worker phải có timeout, retry, actor/company, chống lặp và kiểm tra nguồn/quyền hiện hành.
- Có test install/upgrade, ordinary user, RPC/export/attachment và thu hồi quyền.
- Chỉ Leader tích hợp vào repository gốc theo quy ước dự án.

## 12. Bằng chứng cần nộp

- Ma trận truy vết `KNW-FR-07 → KNW-MF-07 → KNW-AC-07 → KNW-AI-02-RQ-01..10`.
- Tập dữ liệu, schema, manifest, quy tắc gán nhãn và cách chia train/validation/test.
- Train code, cấu hình, seed, objective/loss, checkpoint/adapter và checksum.
- Kết quả baseline, ít nhất hai ablation, metric, CI/slices và phân tích lỗi.
- Ít nhất 30 ca tích hợp, gồm quyền, PII, nguồn hết hiệu lực, timeout/down, retry và xử lý đồng thời.
- Bằng chứng cài mới/upgrade trên môi trường Odoo/PostgreSQL test.
- Demo quy trình người dùng xem, chỉnh sửa, chấp nhận hoặc từ chối đề xuất.

## 13. Kết luận

KNW-FR-07 là chức năng AI hỗ trợ biên tập tri thức từ hồ sơ đã giải quyết. Giá trị của chức năng không chỉ nằm ở việc sinh nội dung, mà còn ở khả năng chứng minh nội dung có nguồn, bảo vệ dữ liệu riêng tư, tôn trọng quyền truy cập và giữ con người trong vòng kiểm duyệt.

**Nguyên tắc nghiệm thu cốt lõi:** AI tạo đề xuất có căn cứ; con người quyết định; hệ thống lưu đầy đủ nguồn, phiên bản, quyền và lịch sử xử lý.
