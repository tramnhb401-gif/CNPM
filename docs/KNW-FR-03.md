# KNW-FR-03 — Tìm và đọc tri thức nội bộ

**Nguyễn Phú Tứ** · Sprint 2 · `PMP-32` / `PMP-42` · Cập nhật 22/12/2026  
**Phân hệ** Knowledge · Odoo 19.0 · **Trạng thái** Bản phân tích để nhóm rà soát, chưa kiểm thử trên Odoo.

> Nhân viên cần tìm hướng dẫn kết nối Wi-Fi. Có ba bài cùng chứa từ khóa, nhưng chỉ một bài vừa được công bố vừa thuộc phạm vi người này được đọc. Người này phải tìm thấy đúng bài đó, biết đang đọc phiên bản nào và mở được tài liệu nguồn nếu có quyền.

## 1. Yêu cầu và phạm vi

Mã **FR** xác định chức năng, **MF** mô tả luồng chính, **RQ-CORE** nêu ràng buộc bắt buộc và **AC** là tiêu chí chấp nhận. Bảng kiểm thử ở mục 7 viết gọn các mã này bằng cách bỏ tiền tố `KNW-`.

| Mã gốc | Nội dung theo `Knowledge/REQUIREMENTS.md` ngày 16/12/2026 |
| --- | --- |
| `KNW-FR-03` · mục 5 | Hệ thống phải hỗ trợ tìm và đọc tri thức nội bộ. Người dùng tìm được tri thức có ngữ cảnh nguồn. |
| `KNW-MF-03` · mục 6 | Tìm theo từ khóa hoặc chủ đề, đọc bài, mở nguồn và tùy chọn gửi phản hồi. |
| `KNW-RQ-CORE-03` · mục 12 | Lọc quyền và hiệu lực trước khi truy xuất và xếp hạng. Bài riêng tư không được lộ qua đoạn trích, điểm số hoặc gợi ý tiêu đề. |
| `KNW-AC-03` · mục 6 | Kết quả không lộ nội dung bài nháp hoặc chủ đề bị giới hạn. |

**Nhu cầu người dùng.** Là người đọc, tôi muốn tìm hướng dẫn đang có hiệu lực và kiểm tra nguồn của hướng dẫn đó để biết mình có thể áp dụng quy trình nào.

| Thành phần | Đặc tả |
| --- | --- |
| Tác nhân chính | Reader có quyền tra cứu. Group của người đọc quyết định bài đã công bố nào được phép xuất hiện. |
| Kích hoạt | Người dùng cần hướng dẫn để giải quyết một công việc. |
| Tiền điều kiện | Người dùng đã đăng nhập, chức năng đang bật và người dùng có quyền tra cứu trong ít nhất một phạm vi. Có quyền tra cứu vẫn có thể nhận danh sách rỗng. |
| Đầu vào | Từ khóa, Topic hoặc Tag. Máy chủ xác định người dùng, nhóm được cấp, ngôn ngữ và phiên bản còn hiệu lực. |
| Đầu ra | Kết quả phù hợp có phiên bản và thời điểm công bố. Khi mở bài, người đọc thấy nội dung, người chịu trách nhiệm và các nguồn được phép. |
| Hậu điều kiện | Người đọc xác định đúng hướng dẫn và nguồn. Thao tác đọc không thay đổi bài. Phản hồi nếu có gắn với phiên bản đã đọc. |

**Ranh giới.** `KNW-FR-02` cung cấp bản công bố. `KNW-FR-04` quản lý lịch sử và bản sửa. `KNW-FR-05` cung cấp phân loại, liên kết và trạng thái lưu trữ. Tìm theo câu hỏi bằng mô hình tự huấn luyện thuộc `KNW-FR-06`. Kết quả từ luồng đó cũng phải qua kiểm tra quyền và phiên bản của FR-03.


### `KNW-FR-03.1` — Tìm bài theo từ khóa và bộ lọc

#### 1. Input

Người đọc nhập từ khóa, có thể chọn Topic và các Tag. Hệ thống lấy danh tính và nhóm quyền từ phiên đăng nhập.

#### 2. Constraints

`C01` Bộ lọc chỉ thu hẹp phạm vi. `C02` Trước khi xếp hạng, loại bài ngoài quyền, bản chưa công bố và bài hết hiệu lực. Áp dụng cùng quy tắc cho gợi ý và số đếm.

#### 3. Output

Danh sách bài được phép đọc, kèm phiên bản công bố và thông tin nguồn được phép hiển thị. Nếu danh sách rỗng, trả thông báo chung.

#### 4. Happy Case

An tìm “Wi-Fi” và chọn Mạng nội bộ. Kết quả chỉ có `KB-01` v2, dù tác giả đang soạn v3. Xem `TC-03-01`, `TC-03-02`.

#### 5. Unhappy Case

An tìm cụm từ chỉ xuất hiện trong v3 chưa duyệt. Hệ thống trả “Không tìm thấy bài phù hợp” và không gợi ý tên bài từ bản nháp. Xem `TC-03-02`, `TC-03-03`.

### `KNW-FR-03.2` — Đọc bài và mở tài liệu nguồn

#### 1. Input

Người đọc chọn mã bài và phiên bản từ kết quả hoặc URL trực tiếp. Khi mở nguồn, yêu cầu kèm mã tài liệu và phiên bản nguồn.

#### 2. Constraints

`C03` Không tiết lộ dữ liệu ngoài quyền. `C04` Kiểm tra lại quyền và hiệu lực khi mở từng bài, tệp hoặc bản xem trước. Quyền đọc bài không tự cấp quyền tải nguồn.

#### 3. Output

Nội dung đúng phiên bản, thời điểm công bố, người chịu trách nhiệm và liên kết nguồn hợp lệ. Nếu phiên bản đã thay đổi, thông báo cho người đọc.

#### 4. Happy Case

An mở `KB-01` v2 rồi mở `POLICY-A` v2. Cả hai khớp phiên bản đã dẫn và An có quyền đọc từng tài liệu. Xem `TC-03-01`.

#### 5. Unhappy Case

Nếu chỉ mất quyền đọc nguồn, An vẫn đọc được bài nhưng không xem trước hoặc tải tệp. Nếu mất quyền đọc bài sau khi tìm, cả URL cũ cũng bị chặn. Xem `TC-03-04`, `TC-03-12`.

### `KNW-FR-03.3` — Gửi phản hồi cho một phiên bản

#### 1. Input

Người đọc gửi mã bài, phiên bản đang đọc, nội dung phản hồi và mã yêu cầu. Hệ thống xác định người gửi từ phiên đăng nhập.

#### 2. Constraints

`C05` Xác thực người gửi và quyền đọc trước khi ghi. Một yêu cầu gửi lại với cùng mã và cùng nội dung chỉ tạo một phản hồi. Nếu ghi lỗi, hoàn tác toàn bộ lần ghi đó.

#### 3. Output

Xác nhận phản hồi đã ghi nhận cho đúng bài và phiên bản, hoặc thông báo không thể lưu.

#### 4. Happy Case

An gửi `FB-01` cho `KB-01` v2. Hệ thống lưu một phản hồi gắn với An và v2. Gửi lại cùng yêu cầu vẫn chỉ có một bản ghi. Xem `TC-03-08`.

#### 5. Unhappy Case

Khi ghi phản hồi mới với mã khác, giao dịch gặp lỗi. Hệ thống báo chưa lưu, không để lại bản ghi dở và giữ nguyên `FB-01`. Xem `TC-03-08`.

**Ví dụ.** An tìm thấy bản công bố v2 trong khi tác giả đang trình v3. Reviewer chỉ được duyệt đúng bản đã gửi. Nếu nội dung thay đổi giữa lúc duyệt, tác giả phải trình lại. Cho đến khi v3 được công bố hợp lệ, kết quả tìm kiếm vẫn dùng v2.

## 2. Luồng chính KNW-MF-03

| Bước | Người đọc | Hệ thống | Kết quả quan sát được |
| --- | --- | --- | --- |
| 1 | Nhập “Wi-Fi”, chọn Topic hoặc lọc bằng Tag. | Chỉ hiển thị bộ lọc trong phạm vi được phép. | Người đọc nhìn thấy các điều kiện đang chọn. |
| 2 | Yêu cầu tìm. | Lọc theo quyền thực tế, Group được đọc và phiên bản Published còn hiệu lực trước khi tìm, tính điểm, tạo đoạn trích hay gợi ý. | Chỉ bài hợp lệ tham gia tìm kiếm. |
| 3 | Xem và chọn kết quả. | Trả tiêu đề, chủ đề, phiên bản, thời điểm công bố theo múi giờ người dùng và đoạn trích được phép. | Người đọc nhận ra bản hướng dẫn phù hợp. |
| 4 | Mở bài, có thể mở thêm nguồn. | Kiểm tra lại quyền và hiệu lực của bài. Khi mở nguồn, kiểm tra riêng quyền đọc và phiên bản của từng bài hoặc tệp được dẫn. | Đọc đúng bản công bố và đối chiếu được nguồn hợp lệ. |
| 5 | Gửi nhận xét về chất lượng nếu cần. | Kiểm tra quyền, lưu phản hồi theo bài và phiên bản đã đọc, xác nhận khi lưu thành công. | Người đọc có thể kết thúc mà không gửi nhận xét. |

## 3. Nhánh thay thế và ngoại lệ

Hai nhánh đầu bám sát mục 6. Các nhánh còn lại cụ thể hóa quy tắc về quyền, lịch sử và tích hợp ở mục 3–8 và 12.

| Nhánh | Tại bước | Điều kiện | Cách xử lý và kết quả |
| --- | --- | --- | --- |
| A1 | 3 | Không có kết quả hợp lệ | Hiện “Không tìm thấy bài phù hợp trong phạm vi bạn được phép xem”. Cho đổi từ khóa hoặc bỏ bộ lọc. Không nêu số bài bị ẩn. |
| E1 | 4 | Mất quyền đọc tệp sau khi mở bài | Chặn cả xem trước và tải trực tiếp. Hiện “Nguồn không khả dụng”. Vẫn cho đọc bài nếu quyền bài còn hiệu lực. |
| E2 | 4 | Quyền bài bị thu hồi, bài bị lưu trữ hoặc người dùng mở URL ngoài phạm vi | Kiểm tra lại tại máy chủ, từ chối trả nội dung và gợi ý tìm lại. Không dùng bản xem trước đã lưu để đi vòng quyền. |
| A2 | 4 | Bản công bố thay đổi sau khi tìm | Báo đã có phiên bản mới và cho mở bản hiện hành. Đường dẫn ghi rõ phiên bản cũ phải giữ đúng đích lịch sử theo quyền, không tự đổi nội dung. |
| E3 | 4 | Dịch vụ nguồn không phản hồi | Giữ liên kết và phiên bản gốc. Báo tạm thời chưa mở được nguồn và cho thử lại. Không xác nhận đã tải thành công. |
| E4 | 5 | Phản hồi gửi lặp hoặc ghi dữ liệu thất bại | Cùng mã yêu cầu chỉ tạo một phản hồi. Nếu ghi lỗi, hoàn tác phần ghi dở và cho gửi lại. |

## 4. Sơ đồ hoạt động

```mermaid
flowchart TD
    A(["Người đọc mở tra cứu"]) --> B["Chọn từ khóa, Topic hoặc Tag"]
    B --> C["Máy chủ lọc quyền và hiệu lực"]
    C --> D["Tìm và xếp hạng trong tập hợp lệ"]
    D --> E{"Có kết quả?"}
    E -->|Không| F["Báo phạm vi và cho đổi bộ lọc"]
    F --> B
    E -->|Có| G["Hiện phiên bản và thời điểm"]
    G --> H{"Khi mở, bài còn hợp lệ?"}
    H -->|Không| I["Chặn nội dung cũ và cho tìm lại"]
    I --> Z(["Kết thúc"])
    H -->|Có| J["Đọc bài và xem thông tin nguồn"]
    J --> K{"Mở nguồn?"}
    K -->|Có| L{"Đúng bản và có quyền?"}
    L -->|Có| M["Mở đúng bản nguồn"]
    L -->|Không| N["Báo nguồn không khả dụng"]
    K -->|Không| O{"Gửi phản hồi?"}
    M --> O
    N --> O
    O -->|Có| P["Ghi nhận theo phiên bản đã đọc"]
    O -->|Không| Z
    P --> Z
```

## 5. Quy tắc khi trả kết quả

| Tình huống | Kết quả phải trả cho người chỉ có quyền đọc |
| --- | --- |
| Bản v2 đang công bố, v3 đang chờ duyệt | Dùng tiêu đề, đoạn trích và nội dung của v2. Không lấy ghi chú biên tập hoặc dữ liệu của v3. |
| Có quyền đọc bài nhưng thiếu quyền tệp | Mở bài bình thường. Ẩn chi tiết nhạy cảm của tệp và chặn tải tệp. |
| Có đường dẫn trực tiếp đến bài riêng tư | Đường dẫn không cấp thêm quyền. Máy chủ từ chối trả nội dung, kể cả khi gọi trực tiếp hoặc xuất dữ liệu. |
| Chỉ mục còn giữ bài đã lưu trữ | Loại bài theo trạng thái nguồn trước tìm kiếm. Khi mở kết quả cũ, kiểm tra lại trên hồ sơ gốc. |
| Bài cũ có bài thay thế | Chỉ hiển thị đường dẫn đến bài thay thế khi bài đó còn hiệu lực và người đọc được phép xem. Giữ nguyên tham chiếu lịch sử. |

## 6. Đề xuất khai báo trên Odoo 19

**Quy ước triển khai.** Theo [README nhóm, mục 5–9](https://github.com/tramnhb401-gif/CNPM/blob/main/README.md), ưu tiên mở rộng Knowledge có sẵn trên đúng bản Odoo 19 được phép dùng. Chỉ dùng `erp.knowledge.article` sau khi Leader ghi quyết định kiến trúc (ADR) cho phương án thay thế. Ưu tiên lịch sử phiên bản có sẵn, chỉ đề xuất `erp.knowledge.version` khi còn thiếu. Tên trường và thao tác dưới đây là thiết kế dự kiến, cần đối chiếu ở G0 trước khi viết mã trong `custom_addons/erp_knowledge_student/`.

**Điểm cần xác nhận với Leader · Pending.** MVP dùng Owner + Group. Owner quản lý nháp của mình, Group xác định đối tượng được đọc. Chủ đề và thẻ không cấp quyền. Giữ các giới hạn có sẵn của Odoo. `Knowledge/CUSTOMIZATION.md` còn yêu cầu kiểm thử hai công ty. Đề xuất ghi riêng ca kiểm tra quyền gốc này vào kế hoạch kiểm thử chung và xin xác nhận trên Jira trước khi chốt G0. Bổ sung Company vào chính sách của MVP cần có quyết định thay đổi.

| Giao diện / thao tác máy chủ đề xuất | Dữ liệu chính và kiểu dự kiến | Kiểm soát bắt buộc | Bước |
| --- | --- | --- | --- |
| Tra cứu · `search_articles` | `query`, `topic_id`, `tag_ids`, `locale` | ACL, quy tắc bản ghi và Group. Dùng cùng phạm vi cho gợi ý, đếm, xuất dữ liệu và kết quả. | 1–3 |
| Chi tiết · `open_article` | `article_id`, `current_version_id` (liên kết), `published_at` (ngày giờ), `title`, `body_html`, người chịu trách nhiệm | Xác minh lại phiên bản đang mở, trạng thái và quyền. Lọc nội dung nguy hiểm khi hiển thị Markdown hoặc HTML. | 4 |
| Tài liệu tham khảo · `open_source` | Mã nguồn, loại hồ sơ, phiên bản nguồn và liên kết tệp | Documents kiểm tra quyền trên đúng tệp và phiên bản. Áp dụng cả khi mở qua Helpdesk hoặc Discuss. | 4 |
| Phản hồi · `submit_feedback` | Mã yêu cầu, mã bài, mã phiên bản, nhận xét (văn bản), người gửi và thời điểm | Lấy người gửi từ phiên đăng nhập. Kiểm tra quyền khi ghi, dùng khóa duy nhất chống gửi lặp và giao dịch của Odoo để hoàn tác khi lỗi. | 5 |

Khi trao đổi giữa các phân hệ, gửi mã hồ sơ nguồn, mã yêu cầu hoặc sự kiện và phiên bản dữ liệu. Nếu chức năng bị tạm ngưng, chặn yêu cầu mới ở máy chủ và giữ trạng thái tác vụ đang chạy để đối soát. Với kết quả tìm theo câu hỏi từ `KNW-AI-01`, kiểm tra lại quyền trước khi trả đoạn trích và mở đúng phiên bản nguồn.

## 7. Kịch bản nghiệm thu

**Dữ liệu minh họa.** Mỗi ca bắt đầu lại từ dữ liệu dưới đây. An là Reader thuộc Technical, Bình là Reader chỉ thuộc HR. Cả hai dùng tiếng Việt. Các mã và nội dung đều là ví dụ.

| Mã | Hồ sơ | Quyền và trạng thái ban đầu |
| --- | --- | --- |
| `KB-01` | Kết nối Wi-Fi nội bộ · Topic Mạng nội bộ · Tag `wifi`, `windows` · nguồn `POLICY-A` v2 | Group Technical. An đọc được bài và nguồn. Bài v2 đã công bố, v3 chờ duyệt. Bình ngoài nhóm. |
| `KB-02` | Wi-Fi cho khách | Bản nháp của tác giả, An không được đọc. |
| `KB-03` | Wi-Fi phòng máy chủ · Tag `wifi`, `windows` | Bài Published chỉ dành cho nhóm quản trị máy chủ. An và Bình không thuộc nhóm này. |
| `KB-04` | Cấu hình mạng mới | Bài đã công bố, An có quyền xem. Dùng làm bài thay thế khi kiểm tra lưu trữ ở `KNW-FR-05`. |

**Tiêu chí trọng tâm `KNW-AC-03`.** Người chỉ có quyền đọc không thể suy ra nội dung nháp hoặc chủ đề bị giới hạn từ dữ liệu được trả về. Các mã `TC` dưới đây là ca kiểm thử đề xuất trong tài liệu này.

| Mã ca | Thao tác kiểm tra | Kết quả mong đợi | Truy vết |
| --- | --- | --- | --- |
| TC-03-01 | An tìm “Wi-Fi”, mở bài rồi mở nguồn. | Chỉ có `KB-01` v2. Thấy thời điểm công bố, người chịu trách nhiệm và mở đúng `POLICY-A` v2. | MF-03, bước 1–4 |
| TC-03-02 | An chọn chủ đề Mạng nội bộ. Sau đó tìm một cụm chỉ xuất hiện trong bản v3. | Lần đầu thấy bản v2. Lần sau nhận thông báo rỗng trong phạm vi cho phép. Không lộ nội dung v3. | AC-03, A1 |
| TC-03-03 | An gõ “Wi-Fi”, kiểm tra cả gợi ý, dữ liệu trả về và tập bài đưa vào bước xếp hạng. | `KB-02` và `KB-03` bị loại trước xếp hạng. Không có mã, tiêu đề, đoạn trích, điểm hay số đếm tiết lộ hai bài. | RQ-CORE-03, AC-03 |
| TC-03-04 | Thu hồi quyền `POLICY-A` sau khi An mở `KB-01`. Thử xem trước và dùng URL tải trực tiếp. | Cả hai lần mở nguồn đều bị chặn. An vẫn đọc được v2 của bài. | MF-03, E1 |
| TC-03-05 | Bình dùng URL của An để mở `KB-01`, gọi RPC và xuất dữ liệu. | Cả ba cách đều không trả nội dung, tiêu đề hay tệp ngoài quyền. | AC-03, E2 |
| TC-03-06 | Sau khi tìm, cho công bố v3 rồi mở kết quả v2. | Có thông báo thay đổi. Nếu được phép xem lịch sử, liên kết v2 vẫn chỉ đến v2. | MF-03, A2 |
| TC-03-07 | Giữ kết quả cũ, thực hiện lưu trữ `KB-01` theo FR-05 rồi tìm lại và mở liên kết cũ. | Bài biến mất khỏi kết quả hiện hành ngay cả khi chỉ mục cũ còn tồn tại. Không trả lại đoạn trích cũ. | RQ-CORE-03, E2 |
| TC-03-08 | An gửi hai lần cùng một phản hồi với mã `FB-01`. Thử thêm một lần với mã khác và gây lỗi giữa lúc ghi. | Chỉ có một phản hồi `FB-01` gắn v2. Không còn bản ghi dở của lần bị lỗi. | MF-03, E4 |
| TC-03-09 | Ngắt dịch vụ nguồn khi mở tệp. Hiển thị bài mẫu có Markdown chứa mã thực thi. | Báo nguồn tạm thời không khả dụng và cho thử lại. Nội dung hiển thị không chạy mã nhúng. | E3, mục 8 |
| TC-03-10 | An chọn Topic Mạng nội bộ và hai Tag `wifi`, `windows`. | Tìm được `KB-01` v2. `KB-03` không xuất hiện dù trùng cả hai thẻ. | C01–C03 |
| TC-03-11 | Reader thử mở trực tiếp URL của `KB-02` và bản v3 chưa duyệt của `KB-01`. | Không đọc được bản nháp, bản chờ duyệt hoặc ghi chú biên tập. | C02, C04 |
| TC-03-12 | An tìm thấy `KB-01`, sau đó bị gỡ khỏi Technical trước khi mở. | Chặn mở và không trả lại đoạn trích từ bộ nhớ đệm ở lần yêu cầu tiếp theo. | C04 |

**Trạng thái kiểm thử.** Cả 12 ca đều chưa chạy. Khi nghiệm thu, lưu tài khoản theo vai trò, Group và quyền của tài khoản, dữ liệu trước và sau, kết quả thực tế cùng ảnh hoặc nhật ký đã che thông tin nhạy cảm. Riêng TC-03-03 cần bằng chứng từ máy chủ về tập bài trước xếp hạng.

**Yêu cầu chung khi triển khai.** Dùng HTTPS, bảo vệ thông tin xác thực và kiểm thử bằng người dùng thông thường. Mục 8 đề xuất ít nhất 90% yêu cầu API thông thường hoàn tất trong 5 giây với 100 người dùng đồng thời trên cấu hình đã thống nhất. Chỉ ghi kết quả sau khi đo thực tế.

## 8. Điểm cần chốt trước khi triển khai (G0)

| Người xác nhận | Câu hỏi cần quyết định |
| --- | --- |
| Chủ nghiệp vụ và Knowledge Admin | Ai được xem bản lịch sử? Khi chọn nhiều Tag, tìm bài khớp tất cả hay chỉ cần một Tag? |
| Chủ nghiệp vụ | Tìm trong tiêu đề, từ khóa hay cả nội dung? Xử lý tìm kiếm tiếng Việt không dấu và phản hồi chất lượng theo quy tắc nào? |
| Trưởng nhóm và người phụ trách Odoo | Bản cài có ứng dụng Knowledge nào? Mô hình, trường phiên bản, nhóm quyền, giao diện và chức năng nguồn nào dùng lại được? |

**Căn cứ đối chiếu.** `Knowledge/REQUIREMENTS.md` mục 3–8, 10–12, 13.1 và 14. Phương án kỹ thuật tham khảo `Knowledge/CUSTOMIZATION.md` và `CUSTOMIZATION_GUIDE.md`. Cặp phiên bản `POLICY-A` dựa trên `Knowledge/EXAMPLES.md`. Tên thao tác, dữ liệu minh họa và mã ca kiểm thử do người viết đề xuất.
