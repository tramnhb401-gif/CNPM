# ĐẶC TẢ FUNCTIONAL REQUIREMENTS — `KNW-MF-06` (`KNW-FR-06` / `KNW-AI-01`)
## Tìm tri thức theo câu hỏi có phiên bản và quyền (`erp_knowledge_student` — Odoo 19.0 Community)

* **Mã truy vết:** `KNW-FR-06` → `KNW-MF-06` → `KNW-AI-01` (`KNW-AI-01-RQ-01..10`) → `KNW-AC-06`
* **Căn cứ:** `Odoo/Knowledge/REQUIREMENTS.md` (Mục 13.1), `Odoo/Knowledge/CUSTOMIZATION.md`, `Odoo/CUSTOMIZATION_GUIDE.md` và quy chuẩn Buổi 2 CNPM 122005 (*Input – Constraints `C01..CN` – Output / Happy & Unhappy Cases*).
* **Phạm vi Odoo 19 & Local AI (Gate G0):** Triển khai bằng custom addon `addons/erp_knowledge_student/` (`depends: ['base', 'mail']`) kết nối tới **Local AI Service nội bộ** (chạy offline, **không gọi API AI Cloud bên ngoài** như OpenAI/Gemini).
* **Model Odoo 19 liên quan:** `erp.knowledge.article`, `erp.knowledge.article.version`, `erp.knowledge.category`, `erp.knowledge.ai.run`, `erp.knowledge.ai.proposal`.
* **Nhóm quyền liên quan:** `group_reader` (Người đọc), `group_author` (Tác giả), `group_editor` (Biên tập / Người duyệt).

---

## 1. Chuỗi phân rã yêu cầu (Requirement Breakdown)
* **Business Requirement:** Doanh nghiệp cần công cụ tìm kiếm ngữ nghĩa nội bộ giúp nhân viên hỏi bằng ngôn ngữ tự nhiên (kể cả tiếng Việt không dấu, hỏi nhiều ý) và nhận được đúng đoạn trích dẫn kèm phiên bản hiệu lực mà không làm rò rỉ tài liệu mật/nháp.
* **User Requirement (`KNW-MF-06`):** Với vai trò **Người đọc / Tác giả / Biên tập có quyền**, tôi muốn đặt câu hỏi tại màn hình tìm kiếm (`KNW-MF-03`) và nhận top-k bài/đoạn tri thức khớp ý kèm giải thích, mã bài, phiên bản hiện hành và đường dẫn mở đúng phiên bản — hoặc thông báo từ chối trả lời (`abstained`) nếu kho tri thức không đủ căn cứ.
* **Scope đã chốt:** Tích hợp model retrieval do nhóm tự fine-tune (Dual Encoder hoặc Learned Sparse Retrieval với hard negatives), chạy bất đồng bộ qua queue, lọc quyền trước khi truy xuất và chỉ giữ kết quả ở dạng đề xuất (`proposal`) có con người xác nhận.

---

## 2. Danh sách Functional Requirements chi tiết

### `KNW-FR-06.1` — Tiếp nhận câu hỏi, lọc quyền tiền truy xuất & tạo AI Search Job
* **Actor:** Người đọc (`group_reader`), Tác giả (`group_author`), Biên tập (`group_editor`).
* **Precondition:** Gate G0/G1 đã chốt, model `KNW-AI-01` đã qua G2 và đăng ký checkpoint nội bộ hợp lệ; user đã đăng nhập, thuộc ít nhất `group_reader`.

#### 1. Input (Tham số đầu vào)
| Trường (`field` Odoo 19) | Kiểu dữ liệu | Bắt buộc | Mô tả |
| :--- | :--- | :---: | :--- |
| `query_text` | `fields.Text` | Có | Câu hỏi ngôn ngữ tự nhiên (tiếng Việt có dấu/không dấu, đơn ý hoặc đa ý) |
| `category_ids` | `fields.Many2many('erp.knowledge.category')` | Không | Bộ lọc phạm vi chủ đề (nếu người dùng muốn thu hẹp) |
| `top_k` | `fields.Integer` | Có *(mặc định `5`)* | Số lượng kết quả tối đa cần trả về (`1 <= top_k <= 20`) |
| `idempotency_key` | `fields.Char` | Có *(tự sinh)* | Khóa chống gửi trùng yêu cầu (`UNIQUE` trong DB) |
| `actor_id` | `fields.Many2one('res.users')` | Tự gán | Người gửi câu hỏi (`env.user`) |
| `company_id` | `fields.Many2one('res.company')` | Tự gán | Công ty hiện hành của người dùng |

#### 2. Constraints / Conditions (Ràng buộc)
* **`C01` (Quyền truy vấn):** Chỉ user nội bộ có quyền từ `group_reader` trở lên mới được gửi yêu cầu; `base.group_portal` và user không có quyền bị chặn tại server (`AccessError`).
* **`C02` (Câu hỏi hợp lệ):** `query_text` không được rỗng; độ dài `3 <= len(query_text.strip()) <= 1000`; `1 <= top_k <= 20`.
* **`C03` (Lọc quyền & hiệu lực trước retrieval — `KNW-RQ-CORE-03`):** Server Odoo bắt buộc lọc tập ứng viên (`candidate pool`) bằng Record Rules của chính `actor_id` trước khi gửi sang AI Service: chỉ lấy các bài `state == 'published'`, `version.state == 'current'`, thuộc `company_id` và phạm vi quyền đọc của `actor_id`. **Tuyệt đối loại trừ bài `draft`, `pending_review`, `archived` và bài riêng tư không có quyền.**
* **`C04` (Chống gửi trùng — Idempotency):** Ràng buộc `UNIQUE(idempotency_key)` qua `models.Constraint` trên `erp.knowledge.ai.run`; gửi lại cùng `idempotency_key` trả về mã job hiện có, không tạo job trùng.
* **`C05` (Snapshot bất biến):** Lưu cố định `input_snapshot_hash`, `cutoff_time`, `source_version_map` và `model_version` ngay khi tạo job để truy vết và kiểm tra stale sau này.
* **`C06` (Chạy nền bất đồng bộ):** Không gọi model AI đồng bộ trong `onchange`, `compute` hay RPC chờ; đưa job vào queue (`OCA queue_job` 19.0 hoặc `ir.cron` chia lô) trong cùng transaction ORM (rollback phải hủy enqueue, không dùng `env.cr.commit()` thủ công).

#### 3. Output / System Response
* **Happy Case:** Tạo bản ghi `erp.knowledge.ai.run` (`task_type = 'knw_ai_01'`, `state = 'queued'`), trả về mã theo dõi `run_id` để người dùng theo dõi tiến độ (`queued → running → done/failed`).
* **Unhappy Cases:**
  * *Vi phạm `C01`:* Server ném `AccessError`.
  * *Vi phạm `C02`:* Server ném `ValidationError("Câu hỏi phải dài từ 3 đến 1000 ký tự.")`.
  * *Tập ứng viên sau khi lọc quyền rỗng (`0` bài được phép đọc):* Không cần gọi model AI; trả ngay trạng thái `abstained` với lý do `"Không có tài liệu công bố nào trong phạm vi quyền của bạn"`.
  * *Gửi trùng `idempotency_key` (`C04`):* Trả về bản ghi `run_id` đã tồn tại, không tạo thêm job mới.

---

### `KNW-FR-06.2` — Thực thi truy xuất bằng Local Model tự học & sinh Proposal có trích dẫn
* **Actor:** Worker nội bộ (`queue_job` / `ir.cron`) & **Local AI Service** (container/process nội bộ).
* **Precondition:** Có bản ghi `erp.knowledge.ai.run` ở trạng thái `queued`; checkpoint model đã xác minh checksum.

#### 1. Input
| Trường / Payload | Kiểu dữ liệu | Bắt buộc | Mô tả |
| :--- | :--- | :---: | :--- |
| `run_id` | `fields.Many2one('erp.knowledge.ai.run')` | Có | Bản ghi job đang thực thi |
| `allowed_chunks` | JSON List | Có | Danh sách đoạn tri thức đã lọc ACL (kèm `article_id`, `version_number`, `text`) |
| `model_version` | `fields.Char` | Có | Phiên bản checkpoint do sinh viên huấn luyện |
| `model_checksum` | `fields.Char` | Có | Mã SHA-256 kiểm tra tính toàn vẹn của artifact checkpoint |
| `abstain_threshold` | `fields.Float` | Có | Ngưỡng độ tin cậy tối thiểu đã khóa từ Gate G0 |

#### 2. Constraints / Conditions
* **`C07` (Chạy nội bộ 100% — `LOCAL-01..03`):** Adapter Odoo chỉ được gọi endpoint nội bộ đã allowlist (mạng nội bộ Docker/localhost); không bật provider/API cloud bên ngoài (OpenAI, Gemini, Anthropic...). Phải chạy được ở chế độ offline/deny-egress.
* **`C08` (Kiểm tra lại quyền & nguồn trước khi chạy):** Worker xác minh lại `actor_id` vẫn còn quyền và các bài trong `source_version_map` chưa bị `archived` hoặc đổi phiên bản trước khi thực thi. Nếu đã thay đổi → dừng job và đánh dấu `expired`.
* **`C09` (Xử lý 5 nhóm ca khó bắt buộc — `KNW-AI-01-RQ-05`):**
  1. *Bài bị thu hồi (`archived`):* Bị loại hoàn toàn, không xuất hiện trong top-k.
  2. *Hai phiên bản mâu thuẫn:* Chỉ lấy bản `current` mới nhất; nếu hai bài công bố khác nhau có thông tin mâu thuẫn → gắn cảnh báo mâu thuẫn kèm mã cả 2 bài để người dùng kiểm tra.
  3. *Câu hỏi tiếng Việt không dấu:* Model vẫn truy xuất được đoạn khớp nghĩa (không chỉ khớp từ khóa chính xác).
  4. *Câu hỏi nhiều ý:* Trả về đoạn chứng cứ bao phủ các ý chính hoặc chỉ rõ ý nào chưa tìm thấy tài liệu.
  5. *Quyền vừa đổi:* Loại ngay tài liệu mất quyền, không lộ qua snippet hay điểm số.
* **`C10` (Cơ chế từ chối trả lời — `abstained`):** Nếu điểm tin cậy cao nhất thấp hơn `abstain_threshold` hoặc không có đoạn chứng cứ đủ căn cứ → bắt buộc đặt `proposal.state = 'abstained'` kèm lý do thiếu căn cứ, **tuyệt đối không bịa câu trả lời**.
* **`C11` (Đầy đủ truy vết đầu ra — `KNW-AI-01-RQ-04`):** Mỗi kết quả hợp lệ trong `erp.knowledge.ai.proposal` phải lưu: `top_k_results_json` (mã bài, tiêu đề, `version_number`, đoạn trích, điểm tin cậy, giải thích khớp ý), `input_snapshot_hash`, `cutoff_time`, `model_version`, `source_version`.
* **`C12` (Chịu lỗi vận hành — Fault Tolerance):** Khi Local AI Service bị `timeout`, `down` hoặc `OOM` → đánh dấu `run.state = 'failed'` kèm `error_message` và mã theo dõi; hỗ trợ retry có giới hạn chống trùng; **luồng tìm kiếm thường `KNW-MF-03` vẫn hoạt động bình thường**.

#### 3. Output / System Response
* **Happy Case (Có kết quả):** Cập nhật `run.state = 'done'`, tạo `erp.knowledge.ai.proposal` ở trạng thái `proposed` chứa top-k bài/đoạn, giải thích khớp ý, `version_number` và đường dẫn mở đúng phiên bản.
* **Happy Case (Không đủ căn cứ):** Cập nhật `run.state = 'done'`, tạo proposal ở trạng thái `abstained` ghi rõ `"Không tìm thấy tri thức đủ độ tin cậy trong phạm vi được phép"`.
* **Unhappy Cases:**
  * *Model down / timeout / OOM (`C12`):* `run.state = 'failed'`, hiển thị thông báo kèm gợi ý dùng tìm kiếm từ khóa `KNW-MF-03`.
  * *Checksum checkpoint sai lệch:* Chặn chạy model, báo lỗi toàn vẹn artifact.
  * *Nguồn hoặc quyền thay đổi giữa lúc chạy (`C08`):* Đánh dấu `expired`, không công bố kết quả từ snapshot cũ.

---

### `KNW-FR-06.3` — Xem kết quả, kiểm tra quyền lần cuối & phản hồi người dùng
* **Actor:** Người dùng đã gửi câu hỏi (`actor_id`), Biên tập viên (`group_editor` — review feedback).
* **Precondition:** Có bản ghi `erp.knowledge.ai.proposal` ở trạng thái `proposed` hoặc `abstained`.

#### 1. Input
| Trường / Hành động | Kiểu dữ liệu | Bắt buộc | Mô tả |
| :--- | :--- | :---: | :--- |
| `proposal_id` | `fields.Many2one('erp.knowledge.ai.proposal')` | Có | Bản đề xuất kết quả tìm kiếm AI |
| `selected_version_id` | `fields.Many2one('erp.knowledge.article.version')` | Có *(khi chấp nhận)* | Phiên bản bài người dùng chọn mở/xác nhận hữu ích |
| `decision` | Action (`accept` / `reject`) | Có | Người dùng xác nhận kết quả phù hợp hay từ chối |
| `decision_reason` | `fields.Text` | Có *(khi reject)* | Lý do từ chối (vd: sai ngữ cảnh, thiếu ý, đã lỗi thời) |

#### 2. Constraints / Conditions
* **`C13` (Quyền xem Proposal — Owner-only):** Record Rule bảo đảm User B cùng nhóm không được đọc/export `erp.knowledge.ai.run` và `erp.knowledge.ai.proposal` do User A tạo (tránh rò rỉ câu hỏi/snippet của người khác).
* **`C14` (Kiểm tra lại quyền & phiên bản trước khi mở/chấp nhận):** Khi người dùng bấm mở bài hoặc bấm **Accept**, server kiểm tra lại quyền hiện hành của `env.user` và trạng thái của `selected_version_id`. Nếu bài đã chuyển `archived`, đã có phiên bản mới thay thế hoặc user vừa bị thu hồi quyền → chuyển proposal sang **`expired`** và chặn áp dụng.
* **`C15` (Chống bấm lặp / đồng thời):** Xử lý `accept`/`reject` có tính idempotent; proposal đã ở trạng thái `accepted`/`rejected`/`expired` không cho chuyển quyết định lần 2 (báo conflict).
* **`C16` (Tách biệt trạng thái đề xuất và bài gốc):** Chấp nhận/từ chối proposal chỉ ghi nhận quyết định tìm kiếm và mở đúng phiên bản bài — tuyệt đối không tự động sửa nội dung hay trạng thái của `erp.knowledge.article`.
* **`C17` (Kiểm soát vòng lặp Feedback):** Phản hồi `accept`/`reject` của người dùng chỉ lưu làm ứng viên đánh giá, **chỉ được đưa vào tập dữ liệu train phiên bản tiếp theo sau khi biên tập viên review** (không tự động retrain).

#### 3. Output / System Response
* **Happy Case (Accept):** Cập nhật `proposal.state = 'accepted'`, lưu `decision_by`, `decision_at`, mở đúng bài viết tại đúng `version_number` đã trích dẫn.
* **Happy Case (Reject):** Cập nhật `proposal.state = 'rejected'`, lưu `decision_reason` để phân tích lỗi model.
* **Unhappy Cases:**
  * *User B cố mở/gọi RPC đọc proposal của User A (`C13`):* Server ném `AccessError`.
  * *Bài nguồn vừa bị thu hồi hoặc user mất quyền trước khi Accept (`C14`):* Server chuyển proposal sang `expired`, chặn mở bài.
  * *Từ chối không nhập `decision_reason`:* Server ném `ValidationError`.

---

## 3. Yêu cầu kỹ thuật Model & Nghiệm thu định lượng (`KNW-AI-01-RQ-02, 03, 06, 07, 10`)

| Hạng mục | Yêu cầu bắt buộc theo đề bài |
| :--- | :--- |
| **Model tự huấn luyện** | Fine-tune **Dual Encoder** hoặc **Learned Sparse Retrieval** với **hard negatives** (trùng từ nhưng khác điều kiện); nộp train code, loss/objective, config, seed, artifact checksum và checkpoint. |
| **Quy mô dữ liệu & Split** | Sàn: **500 contexts**, **2.000 candidates**, **5.000 cặp có nhãn**, **100 contexts test**, **≥ 30% hard negatives**; group split chống leakage (không để cùng tài liệu/paraphrase xuất hiện ở cả train và test), có nhãn `no-answer`. |
| **So sánh công bằng** | Tối thiểu **2 baseline**: (1) **BM25** và (2) **Frozen dense retrieval** + tối thiểu **2 ablation** trên cùng split và candidate pool. |
| **Metric định lượng** | Nhóm **Ranking / Semantic Search** (MRR@k, Recall@k, nDCG@k, độ chính xác abstain/no-answer, CI/slices theo nhóm ca khó); vượt baseline mạnh nhất đã khóa ở G0. |
| **Bằng chứng tích hợp** | Tối thiểu **30 ca tích hợp** (chạy lại được từ checkout sạch), **≥ 20 lỗi model được phân tích**, bằng chứng chạy **offline / deny-egress**. |

---

## 4. Kịch bản kiểm thử tích hợp (`KNW-MF-06`)

| Mã Test | Liên kết FR / Constraint | Actor kiểm thử | Thao tác thực hiện | Kết quả kỳ vọng (Assertion) |
| :--- | :--- | :--- | :--- | :--- |
| `TC-MF06-01` | `KNW-FR-06.1` (`C03`) | Reader | Hỏi câu hỏi trùng khớp chính xác tiêu đề của 1 bài đang `draft` và 1 bài `archived` | Cả 2 bài bị loại trước retrieval; kết quả không lộ tiêu đề, snippet hay điểm số |
| `TC-MF06-02` | `KNW-FR-06.1` (`C04`) | Reader | Gửi 2 request liên tiếp cùng `idempotency_key` qua RPC | Chỉ tồn tại duy nhất 1 bản ghi `erp.knowledge.ai.run`, không tạo job trùng |
| `TC-MF06-03` | `KNW-FR-06.2` (`C09`) | Reader | Hỏi bằng **tiếng Việt không dấu + nhiều ý** đồng thời có 2 phiên bản `v1` (historical) và `v2` (current) | Trả về đúng đoạn của bản `v2` (`current`), giải thích khớp ý và dẫn link đúng `v2` |
| `TC-MF06-04` | `KNW-FR-06.2` (`C10`) | Reader | Hỏi câu hỏi hoàn toàn ngoài phạm vi kho tri thức (no-answer) | `proposal.state == 'abstained'`, không bịa câu trả lời |
| `TC-MF06-05` | `KNW-FR-06.2` (`C12`) | Reader | Tắt Local AI Service (mô phỏng model down/timeout) rồi gửi câu hỏi | `run.state == 'failed'` có mã lỗi; tìm kiếm thường `KNW-MF-03` vẫn chạy bình thường |
| `TC-MF06-06` | `KNW-FR-06.3` (`C13`, `C14`) | Reader A + Reader B + Editor | Thu hồi quyền Reader A khi job đang chạy; đồng thời Reader B thử đọc proposal của A qua RPC | Proposal của A chuyển `expired` không áp dụng được; Reader B nhận `AccessError` |
