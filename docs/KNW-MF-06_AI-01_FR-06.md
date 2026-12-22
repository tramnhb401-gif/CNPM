# ĐẶC TẢ FUNCTIONAL REQUIREMENTS — `KNW-MF-06` (`KNW-FR-06` / `KNW-AI-01`)
## Tìm tri thức theo câu hỏi có phiên bản và quyền (`erp_knowledge_student` — Odoo 19.0 Community)

* **Mã truy vết:** `KNW-FR-06` → `KNW-MF-06` → `KNW-AI-01` (`KNW-AI-01-RQ-01..10`) → `KNW-AC-06`
* **Căn cứ:** `README.md` (Baseline nhóm đã chốt — Mục 5.2, 5.3, 9, 10, 11, 17), `Knowledge/REQUIREMENTS.md` (Mục 13.1), `Knowledge/CUSTOMIZATION.md` và quy chuẩn Buổi 2 CNPM 122005 (*Input – Constraints `C01..CN` – Output / Happy & Unhappy Cases*).
* **Thư mục triển khai:** `custom_addons/erp_knowledge_student/` (`depends: ['base', 'mail']`, logic gọi AI đặt tại `services/`, tài liệu yêu cầu đặt tại `docs/01_requirements/`).
* **Hạ tầng AI đã chốt (`README.md` Mục 10):** Odoo gọi **HTTP nội bộ (local/LAN)** tới **AI Service nội bộ** chạy model do nhóm tự huấn luyện; **cấm tuyệt đối gọi API AI Cloud bên ngoài** (OpenAI, Gemini...).
* **Model dự kiến liên quan:** `erp.knowledge.article`, `erp.knowledge.version`, `erp.knowledge.topic`, `erp.knowledge.tag`, `erp.knowledge.ai.run`, `erp.knowledge.ai.proposal`.
* **Phạm vi phân quyền MVP:** **`Owner + Group`** (không đưa `Company` vào phạm vi MVP theo `README.md` Mục 2.2 & 9.1).

---

## 1. Chuỗi phân rã yêu cầu (Requirement Breakdown)
* **Business Requirement:** Doanh nghiệp cần công cụ tìm kiếm ngữ nghĩa nội bộ giúp nhân viên đặt câu hỏi bằng ngôn ngữ tự nhiên (kể cả tiếng Việt không dấu, hỏi nhiều ý) và nhận được đúng đoạn trích dẫn kèm phiên bản hiệu lực mà không rò rỉ bài nháp hoặc bài ngoài nhóm quyền.
* **User Requirement (`KNW-MF-06`):** Với vai trò **Reader / Author / Reviewer / Knowledge Admin có quyền**, tôi muốn đặt câu hỏi tại màn hình tìm kiếm (`KNW-MF-03`) và nhận top-k bài/đoạn tri thức khớp ý kèm giải thích, nguồn, phiên bản hiện hành và đường mở đúng phiên bản — hoặc trạng thái từ chối trả lời (`abstained`) khi không đủ căn cứ.
* **Scope đã chốt:** Tích hợp model retrieval do nhóm **tự fine-tune** (Dual Encoder hoặc Learned Sparse Retrieval với hard negatives), lọc quyền `Owner + Group` trước retrieval, gọi HTTP nội bộ (đồng bộ có timeout với tác vụ ngắn hoặc bất đồng bộ với tác vụ dài), trả kết quả ở dạng Proposal có con người xác nhận.

---

## 2. Danh sách Functional Requirements chi tiết

### `KNW-FR-06.1` — Tiếp nhận câu hỏi, lọc quyền `Owner + Group` tiền truy xuất & tạo AI Request/Job
* **Actor:** `Reader`, `Author`, `Reviewer`, `Knowledge Admin`.
* **Precondition:** Gate G0/G1 đã chốt, model `KNW-AI-01` qua G2 và đăng ký checkpoint nội bộ hợp lệ; user đã đăng nhập, có ít nhất quyền `Reader`.

#### 1. Input (Tham số đầu vào)
| Trường (`field` dự kiến) | Kiểu dữ liệu | Bắt buộc | Mô tả |
| :--- | :--- | :---: | :--- |
| `query_text` | `fields.Text` | Có | Câu hỏi ngôn ngữ tự nhiên (tiếng Việt có dấu/không dấu, đơn ý hoặc đa ý) |
| `topic_ids` | `fields.Many2many('erp.knowledge.topic')` | Không | Thu hẹp phạm vi tìm theo Topic (≤ 3 cấp) |
| `tag_ids` | `fields.Many2many('erp.knowledge.tag')` | Không | Thu hẹp phạm vi tìm theo Tag phẳng |
| `top_k` | `fields.Integer` | Có *(mặc định `5`)* | Số lượng kết quả tối đa (`1 <= top_k <= 20`) |
| `idempotency_key` | `fields.Char` | Có *(tự sinh)* | Khóa chống tạo trùng request (`UNIQUE` trong DB) |
| `requester_id` | `fields.Many2one('res.users')` | Tự gán | Người gửi câu hỏi (`env.user`) |

#### 2. Constraints / Conditions (Ràng buộc)
* **`C01` (Quyền truy vấn):** Chỉ user nội bộ có vai trò từ `Reader` trở lên mới được gửi yêu cầu; `base.group_portal` và user không có quyền bị chặn tại server (`AccessError`).
* **`C02` (Câu hỏi hợp lệ):** `query_text` không rỗng; độ dài `3 <= len(query_text.strip()) <= 1000`; `1 <= top_k <= 20`.
* **`C03` (Lọc quyền `Owner + Group` & hiệu lực TRƯỚC retrieval — `KNW-RQ-CORE-03`):** Server Odoo bắt buộc lọc tập ứng viên (`candidate pool`) bằng ACL/Record Rules của `requester_id` trước khi gọi AI Service: chỉ lấy bài có `state == 'published'`, `version.state == 'current'` và `requester_id` thuộc `audience_group_ids` của bài. **Tuyệt đối loại trừ bài `draft`, `pending_review`, `archived` và bài private ngoài Group.**
* **`C04` (Chống gửi trùng — Idempotency):** Ràng buộc `UNIQUE(idempotency_key)` qua `models.Constraint` trên `erp.knowledge.ai.run`; gửi lại cùng `idempotency_key` trả về bản ghi hiện có, không tạo request/job trùng.
* **`C05` (Snapshot bất biến & Theo dõi vận hành — `README.md` Mục 5.3):** Lưu cố định `source_snapshot` (`input_snapshot_hash`, `cutoff_time`, `source_version_map`), `model_version`, `attempt_count = 0`, `created_at` ngay khi tạo `erp.knowledge.ai.run`.
* **`C06` (Cơ chế đồng bộ / bất đồng bộ linh hoạt — `README.md` Mục 10.3 & 17):** Tác vụ ngắn có thể gọi HTTP nội bộ đồng bộ nếu kiểm soát `timeout` chặt chẽ; tác vụ dài dùng request/job bất đồng bộ để không giữ Odoo HTTP worker chờ inference lâu (không ép cứng 1 queue framework duy nhất; nếu dùng job phải lưu trong transaction ORM, không tự gọi `env.cr.commit()`).

#### 3. Output / System Response
* **Happy Case:** Tạo bản ghi `erp.knowledge.ai.run` (`task_type = 'knw_ai_01'`, `state = 'queued'` hoặc `'running'`), trả mã theo dõi `run_id`.
* **Unhappy Cases:**
  * *Vi phạm `C01`:* Server ném `AccessError`.
  * *Vi phạm `C02`:* Server ném `ValidationError("Câu hỏi phải dài từ 3 đến 1000 ký tự.")`.
  * *Tập ứng viên sau khi lọc `Owner + Group` rỗng (`0` bài được phép đọc):* Không gọi AI Service; trả ngay trạng thái `abstained` với lý do `"Không có tài liệu công bố nào trong phạm vi quyền của bạn"`.
  * *Gửi trùng `idempotency_key` (`C04`):* Trả về `run_id` đã tồn tại.

---

### `KNW-FR-06.2` — Gọi AI Service nội bộ (HTTP) & sinh Proposal có trích dẫn
* **Actor:** Odoo Adapter (`services/`) / Worker & **AI Service nội bộ (local/LAN)**.
* **Precondition:** Có bản ghi `erp.knowledge.ai.run` hợp lệ; checkpoint model đã xác minh checksum.

#### 1. Input
| Trường / Payload | Kiểu dữ liệu | Bắt buộc | Mô tả |
| :--- | :--- | :---: | :--- |
| `run_id` | `fields.Many2one('erp.knowledge.ai.run')` | Có | Bản ghi request/job đang chạy |
| `allowed_chunks` | JSON List | Có | Danh sách đoạn tri thức đã lọc `Owner + Group` (kèm `article_id`, `version_number`, `topic`, `tags`, `text`) |
| `model_version` | `fields.Char` | Có | Phiên bản checkpoint tự huấn luyện |
| `model_checksum` | `fields.Char` | Có | SHA-256 kiểm tra toàn vẹn checkpoint |
| `abstain_threshold` | `fields.Float` | Có | Ngưỡng độ tin cậy tối thiểu đã khóa tại G0 |

#### 2. Constraints / Conditions
* **`C07` (Chạy nội bộ 100% — `README.md` Mục 10.4):** Odoo chỉ gọi HTTP tới endpoint AI Service nội bộ đã allowlist (định nghĩa trong `docs/02_design/ai-infrastructure-design.md`); **cấm tuyệt đối** dùng API AI Cloud bên ngoài thay phần tự train. Phải vượt kiểm tra offline/deny-egress; không ghi log token/secret hay dữ liệu nhạy cảm.
* **`C08` (Kiểm tra lại quyền & nguồn trước khi thực thi — `README.md` Mục 9.2):** Trước khi chạy inference và trước khi công bố kết quả, hệ thống kiểm tra lại `requester_id` vẫn thuộc `audience_group_ids` và bài trong `source_version_map` chưa bị `archived` hoặc đổi phiên bản; nếu đã thay đổi → dừng và đánh dấu `expired`.
* **`C09` (Xử lý 5 nhóm ca khó bắt buộc — `KNW-AI-01-RQ-05`):**
  1. *Bài bị thu hồi (`archived`):* Loại hoàn toàn, không hiện trong top-k.
  2. *Hai phiên bản mâu thuẫn:* Chỉ lấy bản `current` mới nhất; nếu hai bài công bố khác nhau có nội dung mâu thuẫn → gắn cảnh báo kèm mã cả 2 bài.
  3. *Câu hỏi tiếng Việt không dấu:* Vẫn truy xuất được đoạn khớp nghĩa.
  4. *Câu hỏi nhiều ý:* Trả về đoạn chứng cứ phủ các ý chính hoặc chỉ rõ ý nào chưa tìm thấy.
  5. *Quyền vừa đổi:* Loại ngay bài mất quyền, không lộ title/snippet/score.
* **`C10` (Cơ chế từ chối trả lời — `abstained`):** Điểm tin cậy dưới `abstain_threshold` hoặc thiếu chứng cứ → bắt buộc đặt `proposal.state = 'abstained'` kèm lý do, không bịa đáp án.
* **`C11` (Đầy đủ truy vết đầu ra — `KNW-AI-01-RQ-04`):** Lưu trong `erp.knowledge.ai.proposal`: `top_k_results_json` (mã bài, tiêu đề, `version_number`, đoạn trích, giải thích khớp ý, điểm tin cậy), `source_snapshot`, `cutoff_time`, `model_version`, `source_version`.
* **`C12` (Chịu lỗi & Chính sách Retry chọn lọc — `README.md` Mục 10.3):** Cập nhật `attempt_count`, `started_at`, `finished_at`, `error_code`, `error_summary`. **Chỉ retry khi gặp lỗi tạm thời** (`timeout`, `network`, `service down/OOM`); **tuyệt đối KHÔNG retry lỗi nghiệp vụ** (mất quyền, thiếu nguồn, sai schema). Khi AI Service lỗi, `run.state = 'failed'` có mã theo dõi và **Knowledge core (`KNW-MF-03`) vẫn hoạt động bình thường**.

#### 3. Output / System Response
* **Happy Case (Có kết quả):** `run.state = 'done'`, tạo `erp.knowledge.ai.proposal` (`state = 'proposed'`) kèm top-k trích dẫn, giải thích và link mở đúng `version_number`.
* **Happy Case (Thiếu căn cứ):** `run.state = 'done'`, tạo proposal ở trạng thái `abstained`.
* **Unhappy Cases:**
  * *AI Service down / timeout / OOM (`C12`):* Tăng `attempt_count`, retry giới hạn nếu lỗi tạm thời; hết lượt thì chuyển `run.state = 'failed'`, gợi ý dùng tìm kiếm thường `KNW-MF-03`.
  * *Mất quyền / bài nguồn đổi phiên bản giữa lúc chạy (`C08`):* Dừng ngay (không retry), đánh dấu `expired`.

---

### `KNW-FR-06.3` — Xem kết quả, kiểm tra quyền lần cuối & ghi nhận quyết định
* **Actor:** `requester_id` (chủ yêu cầu tìm kiếm), `Reviewer` / `Knowledge Admin` (rà soát feedback trước khi đưa vào tập train mới).
* **Precondition:** Có bản ghi `erp.knowledge.ai.proposal` ở trạng thái `proposed` hoặc `abstained`.

#### 1. Input
| Trường / Hành động | Kiểu dữ liệu | Bắt buộc | Mô tả |
| :--- | :--- | :---: | :--- |
| `proposal_id` | `fields.Many2one('erp.knowledge.ai.proposal')` | Có | Bản đề xuất kết quả AI |
| `selected_version_id` | `fields.Many2one('erp.knowledge.version')` | Có *(khi accept)* | Phiên bản bài người dùng chọn mở/xác nhận |
| `decision` | Action (`accept` / `reject`) | Có | Chấp nhận kết quả phù hợp hay từ chối |
| `decision_reason` | `fields.Text` | Có *(khi reject)* | Lý do từ chối (sai ngữ cảnh, thiếu ý, lỗi thời...) |

#### 2. Constraints / Conditions
* **`C13` (Quyền xem Proposal — Owner-only):** User B cùng Group không được đọc/export `erp.knowledge.ai.run` và `erp.knowledge.ai.proposal` do User A tạo.
* **`C14` (Kiểm tra lại quyền & phiên bản trước khi mở/chấp nhận — `README.md` Mục 10.3):** Trước khi mở bài hoặc ghi nhận `accept`, server kiểm tra lại `env.user` còn thuộc `audience_group_ids` và `selected_version_id` chưa bị `archived`/thay thế. Nếu đã đổi → chuyển proposal sang **`expired`** và chặn mở bài.
* **`C15` (Chống bấm lặp / đồng thời):** Hành động `accept`/`reject` idempotent; proposal đã `accepted`/`rejected`/`expired` không cho quyết định lại lần 2.
* **`C16` (AI không tự thay đổi bài gốc):** Chấp nhận proposal chỉ mở đúng phiên bản bài và lưu quyết định; tuyệt đối không tự sửa hay tự công bố bài tri thức.
* **`C17` (Audit 6 trường & Kiểm soát Feedback — `README.md` Mục 11.3):** Lưu đủ audit (`actor`, `timestamp`, `record`, `action='accept/reject'`, `state trước–sau`, `reason`). Feedback người dùng chỉ vào tập dữ liệu train phiên bản sau khi đã qua biên tập viên review.

#### 3. Output / System Response
* **Happy Case (Accept):** Cập nhật `proposal.state = 'accepted'`, ghi audit 6 trường và mở đúng bài viết tại đúng `version_number`.
* **Happy Case (Reject):** Cập nhật `proposal.state = 'rejected'`, lưu `decision_reason` phục vụ phân tích lỗi model.
* **Unhappy Cases:**
  * *User B gọi RPC đọc proposal của User A (`C13`):* Server ném `AccessError`.
  * *Bài nguồn bị archive hoặc user bị rút khỏi Audience Group trước khi Accept (`C14`):* Proposal chuyển `expired`, chặn mở.
  * *Reject bỏ trống `decision_reason`:* Server ném `ValidationError`.

---

## 3. Yêu cầu kỹ thuật Model & Nghiệm thu định lượng (`KNW-AI-01-RQ-02, 03, 06, 07, 10`)

| Hạng mục | Yêu cầu bắt buộc theo đề bài |
| :--- | :--- |
| **Model tự huấn luyện** | Fine-tune **Dual Encoder** hoặc **Learned Sparse Retrieval** với **hard negatives** (trùng từ khác điều kiện); nộp train code, loss/objective, config, seed, checksum và checkpoint. |
| **Quy mô dữ liệu & Split** | Sàn: **500 contexts**, **2.000 candidates**, **5.000 cặp có nhãn**, **100 contexts test**, **≥ 30% hard negatives**; group split chống leakage, có nhãn `no-answer`. |
| **So sánh công bằng** | Tối thiểu **2 baseline**: (1) **BM25** và (2) **Frozen dense retrieval** + tối thiểu **2 ablation** trên cùng split và candidate pool. |
| **Metric định lượng** | Nhóm **Ranking / Semantic Search** (MRR@k, Recall@k, nDCG@k, độ chính xác abstain/no-answer, CI/slices theo ca khó); cải thiện so với baseline mạnh nhất đã khóa ở G0. |
| **Bằng chứng tích hợp** | Tối thiểu **30 ca tích hợp** chạy từ checkout sạch, **≥ 20 lỗi model được phân tích**, bằng chứng chạy **offline / deny-egress**; không dùng mock để báo cáo E2E. |

---

## 4. Kịch bản kiểm thử tích hợp (`KNW-MF-06`)

| Mã Test | Liên kết FR / Constraint | Actor kiểm thử | Thao tác thực hiện | Kết quả kỳ vọng (Assertion) |
| :--- | :--- | :--- | :--- | :--- |
| `TC-MF06-01` | `KNW-FR-06.1` (`C03`) | Reader (nhóm HR) | Hỏi câu trùng tiêu đề 1 bài `draft`, 1 bài `archived` và 1 bài `published` thuộc nhóm Accounting | Cả 3 bài bị loại trước retrieval; không lộ tiêu đề, snippet hay score |
| `TC-MF06-02` | `KNW-FR-06.1` (`C04`) | Reader | Gửi 2 request liên tiếp cùng `idempotency_key` qua RPC | Chỉ tồn tại duy nhất 1 `erp.knowledge.ai.run`, không tạo trùng |
| `TC-MF06-03` | `KNW-FR-06.2` (`C09`) | Reader (nhóm HR) | Hỏi bằng **tiếng Việt không dấu + nhiều ý** khi bài có cả `v1` (`historical`) và `v2` (`current`) | Trả về đúng đoạn của `v2` (`current`), giải thích khớp ý và link mở đúng `v2` |
| `TC-MF06-04` | `KNW-FR-06.2` (`C10`) | Reader | Hỏi câu hoàn toàn ngoài phạm vi kho tri thức (no-answer) | `proposal.state == 'abstained'`, không bịa đáp án |
| `TC-MF06-05` | `KNW-FR-06.2` (`C12`) | Reader | Tắt AI Service nội bộ (timeout/down) rồi gửi câu hỏi | Retry có giới hạn → `run.state == 'failed'` có `attempt_count` & `error_code`; tìm kiếm thường `KNW-MF-03` vẫn chạy |
| `TC-MF06-06` | `KNW-FR-06.3` (`C13`, `C14`) | Reader A + Reader B + Knowledge Admin | Rút Reader A khỏi Audience Group khi job đang chạy; Reader B thử đọc proposal của A qua RPC | Job/proposal của A chuyển `expired` (không retry); Reader B nhận `AccessError` |
