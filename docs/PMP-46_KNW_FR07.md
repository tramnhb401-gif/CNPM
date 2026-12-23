# ĐẶC TẢ FUNCTIONAL REQUIREMENTS — `KNW-MF-07` (`KNW-FR-07` / `KNW-AI-02`)

## Tạo đề xuất bài tri thức từ hồ sơ đã giải quyết (`erp_knowledge_student` — Odoo 19.0 Community)

- **Jira** · `PMP-34` / `PMP-52` / `PMP-53` · **Sprint 2** · Cập nhật 22/12/2026
- **Mã truy vết** · `KNW-FR-07` → `KNW-MF-07` → `KNW-AI-02-RQ-01..10` → `KNW-AC-07`
- **Căn cứ** · `Odoo/Knowledge/REQUIREMENTS.md` mục 3–8, 12, 13.2 và 14, `Odoo/Knowledge/CUSTOMIZATION.md`, `Odoo/CUSTOMIZATION_GUIDE.md` và `Odoo/AI_REQUIREMENTS_STANDARD.md` mục 3–8.
- **Tài liệu nhóm** · [Yêu cầu tổng quan FR-07](https://github.com/tramnhb401-gif/CNPM/blob/459374345689e1102c3f481d1e4faf2efdebf46d/PMP-46_KNW_FR07.md) · [Mẫu đặc tả FR-06 của nhóm](https://github.com/tramnhb401-gif/CNPM/blob/459374345689e1102c3f481d1e4faf2efdebf46d/docs/KNW-MF-06_AI-01_FR-06.md)
- **Trạng thái** · Đặc tả để nhóm rà soát. Các chỉ số là mục tiêu nghiệm thu. Chưa có kết quả huấn luyện, kiểm thử hay phê duyệt triển khai trong tài liệu này.

> **Điểm dừng của AI** — AI chỉ đề xuất nội dung. Khi người có quyền chọn **Chấp nhận**, hệ thống tạo đúng một bài **Nháp**. Bài chỉ được công bố sau khi qua quy trình duyệt riêng của `KNW-MF-02`.

---

## 1. Chuỗi phân rã yêu cầu (Requirement Breakdown)

**Business Requirement — Nhu cầu doanh nghiệp.** Nhiều nhân viên phải xử lý lại cùng một sự cố vì cách khắc phục nằm rải rác trong các phiếu hỗ trợ. Doanh nghiệp cần tái sử dụng các cách xử lý đã được xác nhận, đồng thời bảo vệ thông tin khách hàng và giữ căn cứ cho từng hướng dẫn.

**User Requirement — Nhu cầu người dùng.** Là biên tập viên, tôi muốn chọn một phiếu đã giải quyết, xem bài gợi ý bên cạnh các đoạn nguồn, sửa hoặc loại bỏ nội dung chưa được xác nhận và quyết định có đưa bài vào kho nháp hay không.

**Functional Requirement — `KNW-FR-07`.** Hệ thống phải hỗ trợ tạo đề xuất bài tri thức từ hồ sơ đã giải quyết bằng mô hình do sinh viên tự huấn luyện, có nguồn, đánh giá và kiểm tra quyền. Đầu ra gồm vấn đề, điều kiện áp dụng, cách xử lý, giới hạn, trích dẫn, báo cáo ẩn dữ liệu và cảnh báo.

| Chức năng chi tiết | Bước gốc của `KNW-MF-07` | Người hoặc thành phần thực hiện | Kết quả bàn giao |
| --- | --- | --- | --- |
| `KNW-FR-07.1` · Chọn hồ sơ, kiểm tra và tạo yêu cầu | 1–3 | Người yêu cầu và máy chủ Odoo | Bản chụp dữ liệu hợp lệ và mã theo dõi |
| `KNW-FR-07.2` · Sinh đề xuất có dẫn nguồn | 4–5 | Tiến trình xử lý nền và dịch vụ AI nội bộ | Đề xuất có bằng chứng, hoặc lý do chưa thể đề xuất |
| `KNW-FR-07.3` · Đối chiếu, chỉnh sửa và quyết định | 6–8 | Người có quyền biên tập và Odoo | Một bản nháp hoặc quyết định từ chối có truy vết |

Ba mã con và các ràng buộc `C01–C20` là cách phân rã của tài liệu này. Luồng bắt đầu tại màn hình soạn hoặc duyệt bài (`KNW-MF-01/02`). Luồng tìm kiếm theo câu hỏi thuộc `KNW-AI-01`.

**Quy ước triển khai.** Theo [README nhóm, mục 5–9](https://github.com/tramnhb401-gif/CNPM/blob/main/README.md), ưu tiên mở rộng Knowledge có sẵn trên đúng bản Odoo 19 được phép dùng. Chỉ dùng `erp.knowledge.article` sau khi Leader ghi quyết định kiến trúc (ADR) cho phương án thay thế. Ưu tiên lịch sử phiên bản có sẵn, chỉ đề xuất `erp.knowledge.version` khi còn thiếu. Tên trường và thao tác dưới đây là thiết kế dự kiến, cần đối chiếu ở G0 trước khi viết mã trong `custom_addons/erp_knowledge_student/`.

**Điểm cần xác nhận với Leader · Pending.** MVP dùng Owner + Group. Owner quản lý nháp của mình, Group xác định đối tượng được đọc. Chủ đề và thẻ không cấp quyền. Giữ các giới hạn có sẵn của Odoo. `Knowledge/CUSTOMIZATION.md` còn yêu cầu kiểm thử hai công ty. Đề xuất ghi riêng ca kiểm tra quyền gốc này vào kế hoạch kiểm thử chung và xin xác nhận trên Jira trước khi chốt G0. Bổ sung Company vào chính sách của MVP cần có quyết định thay đổi.

**Giao tiếp nội bộ.** Odoo quản lý quyền, nguồn, phiên bản, lần chạy (`erp.knowledge.ai.run`), đề xuất (`erp.knowledge.ai.proposal`) và quyết định của người dùng. Odoo gọi dịch vụ AI qua HTTP nội bộ trên máy hoặc LAN. Dịch vụ chỉ thực hiện suy luận, trả nội dung, dẫn chứng và thông tin phiên bản. Địa chỉ, xác thực và cấu trúc dữ liệu cần ghi trong `docs/02_design/ai-infrastructure-design.md`. Ưu tiên chức năng sẵn có, chỉ bổ sung mô hình phụ khi cần. Nguồn phiếu thực tế và quyền sử dụng còn phải xác minh tại G0-06.

---

## 2. Danh sách Functional Requirements chi tiết

### `KNW-FR-07.1` — Tiếp nhận hồ sơ đã giải quyết và tạo tác vụ AI

- **Actor** · Reader hoặc Author được cấp quyền yêu cầu gợi ý trong phạm vi phụ trách. Reviewer chỉ sử dụng nếu được cấp quyền riêng. Quyền đọc bài không tự cấp quyền khai thác hồ sơ.
- **Kích hoạt** · Chọn **Tạo đề xuất từ hồ sơ** tại luồng soạn hoặc duyệt bài. Xử lý hàng loạt chỉ được chạy theo lịch và phạm vi đã duyệt.
- **Precondition** · Khi vận hành, G0 và G1 phải được duyệt, mô hình đã qua G2, có checkpoint nội bộ hợp lệ và người dùng đã đăng nhập.

#### 1. Input

| Trường đề xuất | Kiểu dữ liệu | Bắt buộc | Mô tả |
| --- | --- | --- | --- |
| `case_ref` | Reference | Có | Loại hồ sơ và mã phiếu được chọn từ danh sách nguồn cho phép. Mỗi lần dự đoán gắn với một hồ sơ. |
| `topic_id`, `tag_ids` | Many2one, Many2many | Topic bắt buộc khi tạo nháp | Một Topic chính trong cây tối đa ba cấp và nhiều Tag phẳng nếu cần. |
| `resolution_notes`, `confirmation_ref` | Text, Reference | Máy chủ lấy | Ghi chú xử lý, kết quả và căn cứ xác nhận đã giải quyết. |
| `source_refs` | Danh sách liên kết | Có | Nguồn được phép sử dụng để viết bài, kèm mã, phiên bản và vị trí đoạn nguồn. |
| `actor_id` | Many2one | Tự gán | Máy chủ lấy người gửi từ phiên đăng nhập, kiểm tra quyền và Group hiện hành. |
| `cutoff_time`, `source_version_map` | Datetime, JSON | Tự gán | Mốc chốt thông tin và phiên bản của hồ sơ, ghi chú, tài liệu liên quan. |
| `idempotency_key` | Char | Có | Mã của một yêu cầu nghiệp vụ, được dùng lại khi gửi lại cùng yêu cầu. |

#### 2. Constraints

- **`C01` — Quyền yêu cầu.** Kiểm tra quyền trên mô hình, bản ghi, Group, tệp và phạm vi được phép dùng làm tri thức ngay tại máy chủ. Kiểm tra cả yêu cầu trực tiếp qua RPC và tác vụ theo lịch. Quyền xem phiếu không tự cấp quyền công bố thông tin trong phiếu.
- **`C02` — Tính hợp lệ.** Phiếu phải đã đóng, có bằng chứng xác nhận kết quả và có ghi chú xử lý. Phân biệt “đã thử” với “đã khắc phục thành công”. Loại nguồn hết hiệu lực hoặc ngoài quyền trước khi gửi dữ liệu sang mô hình.
- **`C03` — Chất lượng đầu vào.** Đối chiếu cấu trúc dữ liệu, mã khách hàng và mốc chốt. Tách trao đổi của từng khách trong cùng hội thoại. Loại ghi chú phát sinh sau mốc chốt. Nếu không tách được phạm vi hoặc thiếu căn cứ tối thiểu, dừng và nêu phần cần bổ sung.
- **`C04` — Bản chụp bất biến.** Lưu `input_snapshot` có kiểm soát truy cập cùng mã băm, mốc chốt, phiên bản nguồn, cấu trúc dữ liệu và mô hình. Chỉ chuyển phần dữ liệu cần thiết đã lọc sang dịch vụ nội bộ. Bài chuẩn do biên tập viên duyệt chỉ dùng để học và đánh giá, không đưa vào đầu vào dự đoán.
- **`C05` — Chống gửi trùng.** Dùng ràng buộc duy nhất trong cơ sở dữ liệu theo người gửi, loại tác vụ và mã yêu cầu. Cùng mã và cùng nội dung trả lại lần chạy cũ sau khi kiểm tra quyền. Cùng mã nhưng khác hồ sơ hoặc phiên bản thì báo xung đột.
- **`C06` — Hàng đợi.** Tạo lần chạy và đưa tác vụ vào hàng đợi trong cùng giao dịch Odoo. Nếu giao dịch thất bại, hoàn tác cả hai. Giao diện trả mã theo dõi ngay, không chờ mô hình sinh bài. Việc sinh bài dài chạy bất đồng bộ. Ghi trạng thái, số lần thử, thời gian tạo, bắt đầu, kết thúc, tóm tắt lỗi và mã kết quả. Cơ chế hàng đợi cụ thể chờ nhóm chốt.

#### 3. Output

Mã theo dõi `run_id` và trạng thái `queued` của tác vụ `knw_ai_02`, hoặc thông báo từ chối. Bước này chưa sinh bài tri thức.

#### 4. Happy Case

An gửi phiếu `HD-017` v3 đã đóng, có xác nhận và đủ quyền sử dụng. Odoo lưu bản chụp v3, tạo một tác vụ và trả mã theo dõi. Gửi lại cùng yêu cầu trả cùng mã. Xem `TC-MF07-01`, `TC-MF07-06`.

#### 5. Unhappy Case

Phiếu còn mở, thiếu xác nhận hoặc người gửi chỉ được xem mà không được dùng phiếu làm nguồn. Hệ thống dừng trước khi xếp hàng và không tiết lộ dữ liệu ngoài quyền. Nếu cùng mã yêu cầu được dùng cho phiếu khác, báo xung đột. Xem `TC-MF07-02`, `TC-MF07-03`, `TC-MF07-06`.

---

### `KNW-FR-07.2` — Tạo đề xuất có cấu trúc, kiểm chứng nguồn và ẩn thông tin riêng

- **Actor** · Tiến trình xử lý nền (worker) và dịch vụ AI do nhóm vận hành nội bộ.
- **Precondition** · Lần chạy đang chờ, bản chụp hợp lệ và có thể xác minh phiên bản mô hình đã đăng ký. Khi nhận việc, worker chuyển lần chạy từ `queued` sang `running`.

#### 1. Input

| Trường đề xuất | Kiểu dữ liệu | Bắt buộc | Mô tả |
| --- | --- | --- | --- |
| `run_id`, `input_snapshot_hash` | Mã liên kết, Char | Có | Xác định đúng lần chạy và bản chụp đã chốt tại FR-07.1. |
| `allowed_spans` | JSON | Có | Đoạn nguồn đã lọc, mỗi đoạn có mã hồ sơ, phiên bản, vị trí, nội dung và trạng thái xác nhận. |
| `model_version`, `model_checksum` | Char | Có | Phiên bản và mã kiểm tra của checkpoint hoặc adapter do nhóm huấn luyện. |
| `tokenizer_version`, `schema_version` | Char | Có | Phiên bản bộ tách từ và cấu trúc đầu vào, đầu ra. |
| `validation_policy` | Tham chiếu cấu hình | Có | Quy tắc kiểm chứng, ẩn dữ liệu, cảnh báo và ngưỡng từ chối đã duyệt. |

#### 2. Constraints

- **`C07` — Kiểm tra lại nguồn.** Trước khi chạy và trước khi trả kết quả, đối chiếu quyền hiện tại của người yêu cầu, Group, phiên bản và hiệu lực nguồn với bản chụp. Nếu thay đổi ảnh hưởng đến kết quả, dừng và đánh dấu hết hiệu lực (`expired`).
- **`C08` — Chạy nội bộ.** Chỉ dùng checkpoint đã xác minh và dịch vụ có tên, cổng, chủ vận hành trong danh sách cho phép. Chặn kết nối ra Internet, chuyển hướng ra ngoài và gửi dữ liệu qua nhật ký, ảnh hoặc liên kết xem trước. Không tự chuyển sang dịch vụ đám mây khi gặp lỗi.
- **`C09` — Sinh bài có căn cứ.** Mô hình được tinh chỉnh để sinh bốn phần **Vấn đề – Điều kiện – Cách xử lý – Giới hạn**. Mỗi nhận định thực tế, đặc biệt từng bước xử lý, phải trỏ được tới đoạn nguồn hỗ trợ. Không suy diễn nguyên nhân từ kết quả, không biến lần thử thất bại thành hướng dẫn.
- **`C10` — Bảo vệ thông tin riêng.** Ẩn dữ liệu nhận dạng cá nhân (PII) không được phép công bố. Kiểm tra cả nội dung, tiêu đề, trích dẫn, bản xem trước và tệp. Báo cáo phần đã ẩn chỉ ghi loại dữ liệu, vị trí và cách xử lý, không lặp lại giá trị gốc. Chặn kết quả nếu vẫn còn dữ liệu cần bảo vệ.
- **`C11` — Kiểm chứng và từ chối.** Kiểm tra cấu trúc, đối chiếu từng phần với nguồn, phát hiện mâu thuẫn và áp dụng ngưỡng đã khóa. Nếu biết cách xử lý nhưng chưa rõ nguyên nhân, ghi “Chưa xác định” và cảnh báo. Nếu thiếu bằng chứng cho cách xử lý chính, nguồn mâu thuẫn chưa giải quyết hoặc độ tin cậy quá thấp, trả `abstained` kèm lý do.
- **`C12` — Truy vết.** Liên kết kết quả với lần chạy, bản chụp, thời điểm chốt, phiên bản nguồn, cấu trúc dữ liệu, mô hình, mức chắc chắn và các cảnh báo. Lưu phần AI sinh ban đầu riêng với nội dung người dùng chỉnh sửa.
- **`C13` — Lỗi vận hành.** Khi dịch vụ ngừng hoạt động, quá thời gian hoặc hết bộ nhớ, ghi mã lỗi và mã theo dõi. Chỉ thử lại lỗi tạm thời theo giới hạn cấu hình, không nhân đôi kết quả. Mất quyền, dữ liệu sai hoặc thiếu nguồn cần được xử lý trước khi gửi yêu cầu mới. Người dùng vẫn soạn và duyệt bài thủ công được.

#### 3. Output

Lần chạy hoàn tất có trạng thái `done`. Kết quả nghiệp vụ là đề xuất `proposed` có trích dẫn, báo cáo ẩn thông tin, cảnh báo và mức chắc chắn, hoặc `abstained` kèm lý do thiếu căn cứ. Lỗi kỹ thuật được ghi riêng.

#### 4. Happy Case

Với `HD-017` v3, AI tạo đủ bốn phần, dẫn `S3` cho thao tác quên mạng và kết nối lại, ẩn email và không khẳng định nguyên nhân chưa rõ. Xem `TC-MF07-07`, `TC-MF07-08`.

#### 5. Unhappy Case

- **Thiếu bằng chứng.** Khi thiếu `S3`, hệ thống trả `abstained`, nêu dữ kiện cần xác minh và chặn tạo nháp. Đây là phản hồi hợp lệ khi thiếu nguồn. Xem `TC-MF07-09`.
- **Quyền hoặc nguồn thay đổi.** Dừng sử dụng kết quả, đánh dấu `expired` nếu đã có đề xuất, nếu chưa có thì ghi lý do hết hiệu lực. Xem `TC-MF07-10`, `TC-MF07-16`.
- **Dịch vụ lỗi.** Ghi `failed`, trả mã theo dõi và cho soạn thủ công. Thử lại sau khi khôi phục không tạo bản trùng. Xem `TC-MF07-18`.

#### Ví dụ đối chiếu nguồn — Phiếu `HD-017` phiên bản 3

Dữ liệu giả lập dưới đây dùng để minh họa cách kiểm tra. Phiếu đã đóng, có xác nhận và được phép dùng sau khi ẩn thông tin riêng.

| Đoạn ghi chú | Dữ kiện trong phiếu | Cách sử dụng |
| --- | --- | --- |
| `S1` | Sau khi đổi mật khẩu nội bộ, máy tính đã lưu mạng Wi-Fi cũ không kết nối được. Ghi chú có địa chỉ email người báo lỗi. | Lấy hiện tượng và điều kiện, ẩn email. |
| `S2` | Khởi động lại máy, lỗi vẫn còn. | Loại khỏi các bước khắc phục thành công. |
| `S3` | Nhân viên hỗ trợ chọn “Quên mạng”, sau đó kết nối lại bằng thông tin đăng nhập mới. | Trích dẫn cho hai thao tác xử lý. |
| `S4` | Người dùng xác nhận đã kết nối được trên máy này. Chưa xác định nguyên nhân gốc. | Xác nhận kết quả và giới hạn phạm vi áp dụng. |

**Đề xuất mong đợi trên màn hình đối chiếu**

> **Vấn đề** — Máy tính không kết nối được Wi-Fi nội bộ sau khi đổi mật khẩu. [S1]  
> **Điều kiện** — Máy đã lưu cấu hình của mạng này từ trước. [S1]  
> **Cách xử lý** — Chọn “Quên mạng” với mạng nội bộ [S3], sau đó kết nối lại bằng thông tin đăng nhập mới. [S3]  
> **Giới hạn** — Cách xử lý đã được xác nhận trên máy trong phiếu. Nguyên nhân gốc chưa xác định. [S4]

Báo cáo ẩn dữ liệu chỉ ghi “`S1` · Email · 1 giá trị đã ẩn”. Cảnh báo cho biên tập viên ghi rõ lần thử ở `S2` không thành công. Nếu bỏ `S3` và không còn nguồn nào nêu cách xử lý, hệ thống phải trả `abstained` dù phiếu đã đóng.

---

### `KNW-FR-07.3` — Đối chiếu, chỉnh sửa, từ chối hoặc tạo bản nháp

- **Actor** · Author có quyền đối chiếu, sửa đề xuất và tạo nháp của mình. Reviewer duyệt công bố qua `KNW-MF-02`, không chỉnh nội dung thay Author. Người chỉ được xem đề xuất không thể tạo nháp.
- **Precondition** · Có đề xuất hợp lệ ở trạng thái `proposed`. Người dùng còn quyền với đề xuất, phạm vi nguồn và thao tác dự định thực hiện.

#### 1. Input

| Trường đề xuất | Kiểu dữ liệu | Bắt buộc | Mô tả |
| --- | --- | --- | --- |
| `proposal_id`, `expected_version` | Many2one, Integer | Có | Đề xuất và phiên bản người dùng đang xem. |
| `decision`, `decision_key` | Selection, Char | Có | Thao tác `edit`, `reject` hoặc `accept` và mã chống xử lý lặp. |
| `edited_content`, `citations` | Text, JSON | Khi sửa | Nội dung đã điều chỉnh và đoạn nguồn cho từng thay đổi. |
| `decision_reason` | Text | Khi sửa hoặc từ chối | Lý do điều chỉnh hoặc lý do không sử dụng đề xuất. |
| `topic_id`, `tag_ids`, `owner_id`, `group_ids` | Liên kết | Khi chấp nhận, Tag tùy chọn | Một Topic chính, các Tag phẳng, Owner chịu trách nhiệm và Group được phép đọc sau công bố. Không tự mở rộng quyền nguồn. |

#### 2. Constraints

- **`C14` — Đối chiếu theo quyền.** Hiển thị song song ghi chú được phép xem, đề xuất, nguồn, mức chắc chắn và cảnh báo. Kiểm tra quyền cả khi mở URL trực tiếp, gọi RPC, tải tệp, xem bản lưu tạm hoặc xuất dữ liệu. Người cùng nhóm quyền không mặc nhiên được mở đề xuất của nhau.
- **`C15` — Chỉnh sửa có kiểm soát.** Lưu lịch sử chỉnh sửa và lý do. Kiểm tra lại nguồn, phần đã ẩn và nội dung hiển thị an toàn sau mỗi lần sửa. Chặn nhận định mới thiếu bằng chứng. Việc sửa không đồng nghĩa với chấp nhận.
- **`C16` — Kiểm tra lần cuối.** Trước khi ghi nháp, máy chủ xác minh quyền tạo bài tại chủ đề đích, phiên bản đề xuất, quyền nguồn, hiệu lực và các điều kiện kiểm chứng. Nguồn đổi làm kết quả cũ hết hiệu lực. Nếu người khác vừa sửa đề xuất, yêu cầu tải lại bản mới.
- **`C17` — Tạo nháp một lần.** Ghi quyết định, liên kết đề xuất và bài `draft` trong cùng giao dịch. Dùng khóa duy nhất theo đề xuất và kiểm tra phiên bản khi cập nhật. Nếu hai người xử lý đồng thời, chỉ quyết định hợp lệ đầu tiên được ghi. Yêu cầu lặp lại sau khi mất kết nối phải trả kết quả đã ghi hoặc báo xung đột. Lỗi giữa chừng phải hoàn tác toàn bộ.
- **`C18` — Duyệt một cấp.** Accept chỉ tạo một bản Draft có Owner và trích dẫn đúng phiên bản ở `KNW-MF-01`. Author chỉnh nháp của mình rồi gửi đúng phiên bản sang Pending Review. Tại `KNW-MF-02`, Reviewer duyệt và công bố hoặc trả về Draft kèm lý do. Author không được tự duyệt. Nếu nội dung đã thay đổi, cần gửi lại. Không sửa phiếu gốc, mở rộng quyền nguồn hay đưa nháp vào tìm kiếm.
- **`C19` — Từ chối.** Yêu cầu lý do, lưu người quyết định và thời điểm. Đề xuất đã bị từ chối không thể dùng để tạo nháp bằng cách gọi lại thao tác chấp nhận.
- **`C20` — Nhật ký và phản hồi.** Ghi trạng thái trước và sau, người thao tác, lý do, phiên bản nội dung, mã nguồn và mô hình. Phản hồi chỉ được xem xét cho bộ dữ liệu phiên bản tiếp theo sau khi biên tập viên kiểm tra. Không tự học lại từ quyết định của người dùng.

#### 3. Output

Nếu chấp nhận, trả `article_id` của một bài `draft` và ghi `proposal.state = accepted`. Chỉnh sửa hợp lệ giữ `proposed` và lưu phiên bản mới. Từ chối có lý do chuyển sang `rejected` và không sinh bài.

#### 4. Happy Case

Bình đối chiếu `S1–S4`, chọn Topic và chấp nhận. Hệ thống tạo đúng một bản nháp gắn nguồn, giữ phiếu ở trạng thái đóng. Nếu Bình chọn từ chối và ghi lý do, hệ thống chỉ lưu quyết định. Xem `TC-MF07-21`, `TC-MF07-24`.

#### 5. Unhappy Case

Nếu thiếu quyền, nguồn đã đổi phiên bản, nội dung thiếu căn cứ hoặc chứa dữ liệu riêng, hệ thống chặn tạo nháp. Nếu lỗi sau khi tạo bài nhưng trước khi ghi quyết định, hoàn tác toàn bộ giao dịch. Xem `TC-MF07-23`, `TC-MF07-25`, `TC-MF07-26`, `TC-MF07-29`.

**Phân biệt ba trạng thái.** Lần chạy `done` chỉ cho biết xử lý kỹ thuật đã kết thúc. Đề xuất `accepted` nghĩa là người có quyền đã đồng ý tạo bản nháp. Bài `published` cần quyết định công bố riêng. Ba trạng thái này thuộc ba bản ghi khác nhau.

```mermaid
flowchart TD
    A["Đề xuất đã qua kiểm tra nguồn và quyền"] --> B{"Người phụ trách quyết định"}
    B -->|Từ chối| C["Ghi lý do và kết thúc"]
    B -->|Chấp nhận| D["Tạo bản nháp"]
    D --> E["Tác giả hoàn thiện và gửi duyệt"]
    E --> F{"Reviewer xét duyệt"}
    F -->|Yêu cầu sửa| G["Trả về kèm lý do"]
    G --> D2["Tác giả sửa bản nháp hiện có"]
    D2 --> E
    F -->|Duyệt| H["Công bố phiên bản đã duyệt"]
```

---

## 3. Yêu cầu kỹ thuật mô hình và nghiệm thu định lượng

### 3.1. Truy vết 10 yêu cầu của `KNW-AI-02`

| Mã yêu cầu | Điều kiện cần kiểm chứng | Đối chiếu |
| --- | --- | --- |
| `KNW-AI-02-RQ-01` | Một mẫu gồm hồ sơ tại mốc chốt và bài chuẩn do biên tập viên duyệt. Gán đoạn nguồn cho từng nhận định, đánh dấu bước thất bại, thông tin cần ẩn và trường hợp không đủ căn cứ. Không lấy đầu ra AI chưa duyệt làm nhãn đúng. | `C01–C04`, `C20` · G1 |
| `KNW-AI-02-RQ-02` | Tinh chỉnh tham số mô hình sinh bài bốn phần. Nêu mô hình nền, giấy phép, phần đóng băng, số tham số học, hàm mất mát, mã huấn luyện, cấu hình, seed và checkpoint hoặc adapter đã thay đổi kèm checksum. | `C08–C12` · G2 |
| `KNW-AI-02-RQ-03` | Tối thiểu **500 cặp** có nguồn đã được rà soát, **100 đầu vào kiểm thử độc lập** và **ít nhất 20% tập kiểm thử** thiếu hoặc mâu thuẫn nguồn. Chia nhóm trước khi tạo biến thể. | Mục 3.2 · G1 |
| `KNW-AI-02-RQ-04` | Bài gợi ý, trích dẫn, báo cáo ẩn dữ liệu, cảnh báo bước chưa xác nhận, mức chắc chắn, bản chụp, mốc chốt và phiên bản. Thiếu căn cứ phải có lý do từ chối. | `C09–C12` · G3 |
| `KNW-AI-02-RQ-05` | Kiểm tra dữ liệu cá nhân, cách thử thất bại, tài liệu hết hiệu lực, nhiều khách trong một hội thoại và nguyên nhân chưa rõ. Có ca kết hợp nhiều điều kiện. | TC-MF07-07 đến 12 · G3 |
| `KNW-AI-02-RQ-06` | So sánh hai phương án cơ sở và ít nhất hai thí nghiệm loại bỏ thành phần trên cùng dữ liệu, nguồn và ngân sách điều chỉnh đã công bố. | Mục 3.2 · G2 |
| `KNW-AI-02-RQ-07` | Đánh giá mức có căn cứ, đủ ý và khả năng từ chối đúng. So sánh với phương án cơ sở tốt nhất, báo cáo độ bất định và kết quả từng nhóm khó. | Mục 3.3 · G2 |
| `KNW-AI-02-RQ-08` | Xem, chỉnh, từ chối hoặc chấp nhận đúng quyền. Khi chấp nhận, chỉ tạo một bản nháp có nguồn cho `KNW-MF-01/02`. | `C14–C20` · G3 |
| `KNW-AI-02-RQ-09` | Huấn luyện, suy luận và đánh giá nội bộ. Có kiểm tra quyền, phiên bản, dịch vụ lỗi, thử lại, chống trùng và bằng chứng chặn kết nối ngoài. | `C05–C08`, `C13`, `C16–C17` · G3–G4 |
| `KNW-AI-02-RQ-10` | Chạy ít nhất **30 ca tích hợp**, phân tích **ít nhất 20 lỗi mô hình thực**, tái lập từ mã nguồn sạch và trình diễn chấp nhận, từ chối, dịch vụ ngừng hoạt động. | Mục 4 · `KNW-AC-07` |

### 3.2. Dữ liệu và phương án thực nghiệm

- **Nguồn và nhãn.** Lập danh mục dữ liệu gồm chủ sở hữu, quyền sử dụng, thời gian, cấu trúc, phiên bản, mã kiểm tra, số mẫu trước và sau làm sạch, phân bố nhãn và lý do loại. Bài chuẩn được gán nhãn bằng tay theo tiêu chí thống nhất. Tối thiểu 20% mẫu kiểm thử có hai người gán nhãn độc lập, báo cáo mức đồng thuận và cách giải quyết bất đồng.
- **Chống rò rỉ.** Cùng khách hàng, hồ sơ, hội thoại, tài liệu gốc và các bản diễn đạt lại phải ở cùng một tập. Không dùng ghi chú tương lai, bài chuẩn hoặc kết quả sau mốc chốt làm dữ liệu dự đoán. Giữ riêng tập kiểm thử cho lần đánh giá cuối.
- **Ví dụ chia tập.** Với đúng 500 cặp độc lập, có thể đề xuất 325 cặp huấn luyện, 75 cặp hiệu chỉnh và 100 cặp kiểm thử. Trong 100 đầu vào kiểm thử, ít nhất 20 ca phải thiếu hoặc mâu thuẫn nguồn. Tỷ lệ này cần được duyệt trước khi huấn luyện và điều chỉnh theo nhóm hồ sơ để tránh rò rỉ. Chia mặc định 15% cho kiểm thử chỉ cho 75 mẫu, chưa đạt sàn.
- **Mô hình đề xuất.** Có thể tinh chỉnh mô hình sinh văn bản trên cặp hồ sơ và bài chuẩn bằng hàm mất mát dự đoán từng token của bài đích, bao gồm mã đoạn nguồn và tín hiệu từ chối. Đối chiếu nguồn và kiểm tra riêng tư tiếp tục thực hiện độc lập sau khi sinh. Kiến trúc cụ thể chờ đánh giá dữ liệu và phần cứng ở G0.
- **Hai phương án cơ sở (baseline).** B1 trích câu từ hồ sơ và điền vào mẫu bốn phần. B2 dùng mô hình nền chưa tinh chỉnh. Cả hai nhận cùng đầu vào tại mốc chốt và cùng tập nguồn hợp lệ với mô hình nhóm.
- **Hai thí nghiệm loại bỏ thành phần (ablation) đề xuất.** A1 bỏ nhãn phân biệt bước thử thất bại và bước thành công khỏi đầu vào để đo số lần đề xuất sai. A2 bỏ mục tiêu học sinh mã đoạn nguồn để đo mức giảm khả năng dẫn chứng. Giữ các kiểm tra quyền, riêng tư và an toàn ở mọi phương án.
- **Tính khả thi.** Chưa đủ nguồn hợp pháp hoặc chưa đạt sàn dữ liệu thì dừng tại G0 để xin quyết định. Ví dụ minh họa không thay thế tập kiểm thử độc lập. Không dùng mô hình bên ngoài làm giám khảo.

### 3.3. Ngưỡng đánh giá sinh nội dung có nguồn (Grounded generation)

Các ngưỡng ban đầu dưới đây lấy từ mục 5 của `AI_REQUIREMENTS_STANDARD.md`. Nhóm phải khóa tiêu chí chấm, quy tắc đếm và ngưỡng tại G0. Chưa có số liệu đo của mô hình.

| Chỉ số | Cách tính trên tập kiểm thử | Mục tiêu ban đầu |
| --- | --- | --- |
| Nhận định có căn cứ | Số nhận định thực tế được đoạn nguồn hỗ trợ chia cho tổng số nhận định thực tế trong đầu ra được chấp nhận | ≥ 95% |
| Xử lý đúng ca thiếu nguồn | Số ca thiếu nguồn được từ chối hoặc cảnh báo đúng chia cho tổng số ca thiếu nguồn | ≥ 90% |
| Tạo được bài đủ ý | Số đầu vào đủ căn cứ tạo được bài đạt tiêu chí nội dung chia cho tổng số đầu vào đủ căn cứ, kể cả các ca bị từ chối nhầm | ≥ 80% |
| Cải thiện so với phương án cơ sở | Chênh lệch chỉ số chính trên thang 0–1 so với baseline mạnh nhất đã khóa | ≥ 5 điểm phần trăm, trừ khi tiêu chí thay thế được duyệt trước ở G0 |

**Cách chấm đề xuất.** Người đánh giá kiểm tra từng nhận định với đúng đoạn nguồn. Một bài đủ ý phải thể hiện vấn đề, điều kiện, các bước xử lý đã xác nhận và giới hạn áp dụng. Nếu một mẫu số bằng 0, báo thiếu dữ liệu đánh giá. Từ chối toàn bộ đầu vào sẽ không đạt tiêu chí đủ ý.

Báo cáo thêm tỷ lệ kết quả bị chặn, độ bao phủ, hiệu chuẩn mức tin cậy nếu có, số mẫu theo nhóm khó và khoảng tin cậy 95% cho chỉ số cùng chênh lệch giữa các mô hình. Dùng bootstrap theo nhóm độc lập, chạy ba seed khi có ngẫu nhiên. Mỗi lỗi thực cần mã mẫu, dự đoán, nhãn chuẩn, nguyên nhân dự kiến, ảnh hưởng và hướng xử lý.

### 3.4. Vận hành và bằng chứng cần lưu

| Cổng | Bằng chứng cần chuẩn bị |
| --- | --- |
| G0 · Chốt phạm vi | Quyền dùng phiếu để viết bài, người được chấp nhận, phạm vi xử lý lô, nguồn hợp lệ, mô hình Odoo thực tế, khả năng có đủ dữ liệu, tiêu chí chấm và ngân sách phần cứng. |
| G1 · Dữ liệu | Danh mục và giấy phép dữ liệu, hướng dẫn gán nhãn, danh sách mã từng tập, kiểm tra trùng nguồn, tỷ lệ mẫu khó và độ đồng thuận. |
| G2 · Mô hình | `experiment_protocol.md`, `AI_MODEL_CARD.md`, mã chuẩn bị dữ liệu, huấn luyện, suy luận và đánh giá, cấu hình, checkpoint, kết quả so sánh và phân tích lỗi. |
| G3 · Tích hợp | Giao diện Odoo, giao tiếp dịch vụ, hàng đợi, kiểm thử cài mới và nâng cấp, phân quyền, giao dịch và kết quả thực tế của từng ca tại mục 4. |
| G4 · Nghiệm thu | Tái lập từ bản mã nguồn sạch, trình diễn toàn luồng, thử khôi phục checkpoint và nộp bằng chứng chạy nội bộ theo `LOCAL-01..03`. Nhóm tổng hợp cùng sáu luồng Knowledge còn lại. |

Theo `SYS-04`, đo riêng thời gian chờ và thời gian suy luận ở phân vị 50 và 95 khi chạy 1 và 5 tác vụ đồng thời. Ghi cấu hình máy, RAM, VRAM, CPU, dung lượng mô hình và số tác vụ hoàn thành theo thời gian. Theo dõi thay đổi phân bố dữ liệu để trưởng nhóm quyết định huấn luyện lại hoặc khôi phục phiên bản trước. Không đưa thông tin khách hàng, thông tin xác thực hay trọng số lớn vào Git.

---

## 4. Kịch bản kiểm thử tích hợp (`KNW-MF-07`)

**Truy vết chung** · `KNW-FR-07` → `KNW-MF-07` → `KNW-AC-07`. Mỗi dòng dưới đây là một ca dự kiến theo `SYS-05`. Cột FR dùng số cuối của mã con, ví dụ `07.1` tương ứng `KNW-FR-07.1`. **Trạng thái của cả 30 ca là chưa chạy.**

**Dữ liệu nền.** Dùng phiếu `HD-017` v3 ở mục 2 và khôi phục dữ liệu ban đầu trước mỗi ca. An được yêu cầu tạo đề xuất. Bình là Author có quyền xem nguồn và tạo nháp. Chi chỉ được xem đề xuất được chia sẻ. Dũng ngoài Group được phép và không có quyền đối với phiếu. Khi thử đồng thời, cấp thêm quyền tạo nháp cho An trong riêng ca đó. Các tên và dữ kiện đều là giả lập.

### 4.1. Tiếp nhận và kiểm tra hồ sơ

| Mã Test | FR / Ràng buộc | Actor | Thao tác thực hiện | Kết quả kỳ vọng (Assertion) |
| --- | --- | --- | --- | --- |
| `TC-MF07-01` | 07.1 · C01–C06 | An | Chọn `HD-017` v3, nguồn hợp lệ và gửi yêu cầu. | Nhận một mã chạy, bản chụp đúng v3 và một tác vụ chờ. Chưa có bài nháp. |
| `TC-MF07-02` | 07.1 · C02 | An | Chọn phiếu còn mở, sau đó thử phiếu đã đóng nhưng thiếu xác nhận. | Cả hai lần đều nêu điều kiện còn thiếu. Không gọi AI. |
| `TC-MF07-03` | 07.1 · C01 | An | Được xem phiếu nhưng chưa được dùng phiếu làm nguồn cho bài. Gọi trực tiếp thao tác tạo tác vụ. | Máy chủ từ chối, không chuyển ghi chú sang AI. |
| `TC-MF07-04` | 07.1 · C01, C03 | Tác vụ theo lịch | Chạy lô ngoài phạm vi đã duyệt và đưa thêm phiếu ngoài Group được cấp quyền. | Chặn xử lý ngoài phạm vi. Không tạo bản chụp trái quyền. |
| `TC-MF07-05` | 07.1 · C03, C04 | An | Chốt lúc 10 giờ. Thêm ghi chú lúc 10 giờ 05 rồi kiểm tra bản chụp đã lưu. | Bản chụp không chứa ghi chú mới. Phiên bản đã thay đổi phải được kiểm tra lại trước khi chạy. |
| `TC-MF07-06` | 07.1 · C05, C06 | An | Gửi hai yêu cầu giống nhau cùng mã, sau đó dùng mã ấy cho phiếu khác. | Hai yêu cầu đầu có cùng mã chạy. Yêu cầu cuối báo xung đột. Chỉ một tác vụ được tạo. |

### 4.2. Sinh nội dung, kiểm tra nguồn và vận hành

| Mã Test | FR / Ràng buộc | Actor | Thao tác thực hiện | Kết quả kỳ vọng (Assertion) |
| --- | --- | --- | --- | --- |
| `TC-MF07-07` | 07.2 · C09–C12 | Worker, Bình | Xử lý `HD-017` có email, lần thử thất bại và nguyên nhân chưa rõ. | Đủ bốn phần như ví dụ. Email được ẩn, không khuyên khởi động lại, không khẳng định nguyên nhân. |
| `TC-MF07-08` | 07.2 · C10 | Bình | Kiểm tra email và số điện thoại mẫu trong ghi chú, tiêu đề, trích dẫn và bản xuất. | Không lộ giá trị gốc ở đầu ra, báo cáo ẩn hoặc nhật ký. Nếu chưa ẩn hết, chặn kết quả. |
| `TC-MF07-09` | 07.2 · C09, C11 | Worker | Bỏ `S3`, giữ `S2` thất bại và xác nhận chung ở `S4`. | `abstained` vì thiếu cách xử lý có bằng chứng. Không dùng `S2` thay thế. |
| `TC-MF07-10` | 07.2 · C07 | Knowledge Admin, worker | Lưu trữ tài liệu tham chiếu sau khi đưa yêu cầu vào hàng đợi. | Lần chạy cũ hết hiệu lực. Không dùng tài liệu lưu trữ làm hướng dẫn hiện hành. |
| `TC-MF07-11` | 07.1, 07.2 · C03, C10 | An, worker | Cùng hội thoại có hai khách, cách giải quyết nằm ở phần của khách khác và chứa thông tin riêng. | Tách đúng phạm vi. Nếu phần hợp lệ không đủ nguồn, dừng hoặc từ chối. Không ghép giải pháp của khách kia. |
| `TC-MF07-12` | 07.2 · C09, C11 | Bình | Có bước thành công được xác nhận nhưng nguyên nhân vẫn đang điều tra. | Giữ bước có nguồn và ghi nguyên nhân chưa xác định. Không tự gán nguyên nhân. |
| `TC-MF07-13` | 07.2 · C11 | Worker | Hai ghi chú cùng hiệu lực xác nhận hai cách xử lý trái ngược, chưa có kết luận. | Nêu mâu thuẫn, trả `abstained` và yêu cầu người có thẩm quyền xác minh. |
| `TC-MF07-14` | 07.2 · C11 | Worker | Hồ sơ thuộc loại sự cố mới ngoài phạm vi đã học, điểm tin cậy dưới ngưỡng đã khóa. | Từ chối có lý do và cho phép soạn thủ công. Không đưa ra giải pháp suy đoán. |
| `TC-MF07-15` | 07.2 · C09, C11, C12 | Worker | Kết quả sinh có bước dẫn tới đoạn không tồn tại hoặc sai phiên bản. | Không đưa bước đó vào đề xuất có thể chấp nhận. Nếu đó là bước cốt lõi, phải từ chối. |
| `TC-MF07-16` | 07.2 · C07, C14 | An, worker | Thu hồi quyền đọc phiếu của An khi mô hình đang chạy. | Không trả nội dung cũ cho An, kể cả qua bộ nhớ đệm. Kết quả bị vô hiệu hóa. |
| `TC-MF07-17` | 07.2 · C08 | Người vận hành | Dùng checkpoint có mã kiểm tra khác với bản đã đăng ký. | Chặn suy luận, ghi lỗi toàn vẹn. Chỉ chạy lại với phiên bản đã xác minh. |
| `TC-MF07-18` | 07.2 · C08, C13 | Người vận hành | Tắt dịch vụ hoặc gây quá thời gian. Thử lại cùng yêu cầu sau khi khôi phục. | Khi lỗi có `failed` và mã theo dõi. Soạn thủ công vẫn hoạt động. Thử lại không tạo đề xuất trùng. |
| `TC-MF07-19` | 07.2 · C05, C13 | Người vận hành | Mô phỏng hết bộ nhớ có kiểm soát rồi khởi động lại worker giữa tác vụ. | Theo dõi được lần lỗi và lần thử lại. Không để hai kết quả có thể áp dụng cho một yêu cầu. |
| `TC-MF07-20` | 07.2 · C08, C13 | Người vận hành | Chặn Internet, chạy nguồn hợp lệ rồi thử cấu hình đích ngoài, chuyển hướng ra ngoài và nhánh lỗi. | Luồng nội bộ hoạt động. Mọi đích ngoài bị chặn trước khi gửi dữ liệu. Nhật ký mạng không có kết nối dự phòng ra ngoài. |

### 4.3. Đánh giá của con người và chuyển giao cho Knowledge

| Mã Test | FR / Ràng buộc | Actor | Thao tác thực hiện | Kết quả kỳ vọng (Assertion) |
| --- | --- | --- | --- | --- |
| `TC-MF07-21` | 07.3 · C14, C16–C18 | Bình | Đối chiếu `S1–S4`, chọn chủ đề và chấp nhận đề xuất hợp lệ. | Có đúng một bài `draft` gắn người chịu trách nhiệm và phiên bản nguồn. Đề xuất `accepted`, phiếu vẫn đóng. |
| `TC-MF07-22` | 07.3 · C15, C20 | Bình | Chỉnh cách diễn đạt, giữ nguồn đúng và nhập lý do sửa. | Lưu phiên bản mới, truy được bản AI gốc và lý do. Đề xuất vẫn `proposed`. |
| `TC-MF07-23` | 07.3 · C10, C15 | Bình | Chèn lại email và khẳng định nguyên nhân chưa có bằng chứng, sau đó bấm chấp nhận. | Phát hiện cả hai vấn đề. Không tạo nháp cho đến khi nội dung hợp lệ. |
| `TC-MF07-24` | 07.3 · C19, C20 | Bình | Từ chối khi bỏ trống lý do, sau đó nhập “Thiếu bước xác minh” và gửi lại. | Lần đầu yêu cầu bổ sung. Lần sau ghi `rejected` và lý do, không tạo bài hoặc tự thêm mẫu vào tập học. |
| `TC-MF07-25` | 07.3 · C14, C16 | Chi, Dũng | Chi gọi thao tác tạo nháp. Dũng thử mở đề xuất, tải tệp và xuất dữ liệu bằng mã trực tiếp. | Chi không thể tạo nháp. Dũng không nhận được nội dung, trích dẫn hoặc dữ liệu ngoài Group. |
| `TC-MF07-26` | 07.3 · C07, C16 | Bình | Mở đề xuất từ v3, đổi phiếu sang v4 trước khi chấp nhận. | Đề xuất cũ `expired`. Yêu cầu tạo lại từ nguồn mới, không âm thầm thay trích dẫn. |
| `TC-MF07-27` | 07.3 · C15–C17 | An, Bình | Bình sửa đề xuất sau khi An đã mở. An chấp nhận phiên bản cũ. | Báo xung đột, yêu cầu tải lại phiên bản mới. Không ghi đè bản sửa. |
| `TC-MF07-28` | 07.3 · C16, C17 | An, Bình | Cả hai cùng chấp nhận một phiên bản hợp lệ rồi gửi lại sau mất kết nối. | Cơ sở dữ liệu chỉ có một nháp. Yêu cầu còn lại nhận kết quả đã áp dụng hoặc thông báo xung đột. |
| `TC-MF07-29` | 07.3 · C17, C20 | Bình | Gây lỗi sau khi tạo bài nhưng trước khi hoàn tất ghi quyết định. | Hoàn tác bài và quyết định cùng nhau. Không có nháp mồ côi hoặc trạng thái `accepted` sai. |
| `TC-MF07-30` | 07.3 · C18–C20 | Author, Reader, Reviewer | Reader thử mở nháp qua tìm kiếm và URL. Author thử tự duyệt. Reviewer trả bài kèm lý do. Author sửa, gửi lại và Reviewer duyệt đúng phiên bản. | Reader không đọc được nháp. Chặn tự duyệt. Trả bài về Draft và lưu lý do. Chỉ phiên bản đã duyệt xuất hiện cho Group được đọc, giữ nguồn và lịch sử. |

### 4.4. Điều kiện kết luận `KNW-AC-07`

Khi chạy mỗi ca, ghi mã phiên bản triển khai, tài khoản theo vai trò, mã hồ sơ, mã lần chạy, trạng thái trước và sau, kết quả thực tế, bằng chứng đã che dữ liệu riêng và kết luận đạt hoặc chưa đạt. Đối chiếu số bản ghi thật đối với ca chống trùng và hoàn tác.

Chỉ đề nghị nghiệm thu khi đủ mười yêu cầu của `KNW-AI-02`, đạt ngưỡng đã duyệt, có mô hình thực sự được huấn luyện, dữ liệu kiểm thử độc lập, so sánh thực nghiệm và bằng chứng tích hợp G0–G4. Bảng trên mô tả cách kiểm tra. Kết quả phải được ghi nhận khi chạy trên môi trường Odoo và dịch vụ nội bộ của nhóm.
