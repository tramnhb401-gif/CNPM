# KNW-FR-06: AI tìm tri thức theo câu hỏi có phiên bản và quyền (KNW-AI-01)

- **Jira:** PMP-45
- **Phân hệ:** Knowledge, add-on `erp_knowledge_student` (Odoo 19.0 Community, PostgreSQL 15)
- **Truy vết:** KNW-FR-06 → KNW-MF-06 → KNW-AI-01-RQ-01..10 → KNW-AC-06
- **Nguồn:** `REQUIREMENTS.md` (mục 3, 8, 13.1), `CUSTOMIZATION.md` (mục 4), bảng quy ước tên của nhóm
- **Trạng thái tài liệu:** bóc tách yêu cầu để thiết kế. Chưa train, chưa code, chưa kiểm chứng trên Odoo.

> **Quy ước đọc:** mục ghi **"Đề bài"** lấy từ tài liệu của thầy. Mục ghi **"Đề xuất"** là đề xuất để nhóm chốt, **không phải yêu cầu của thầy**.
> **Ngưỡng metric:** đề bài ghi ngưỡng nằm ở "mục 5 chuẩn AI" (`AI_REQUIREMENTS_STANDARD.md`), nhóm **chưa có file này** nên tài liệu này **không điền con số ngưỡng nào**.

## 1. Thông tin chung

| Mục | Nội dung |
|---|---|
| Yêu cầu | Tìm tri thức theo câu hỏi có phiên bản và quyền bằng model sinh viên **tự huấn luyện**, có nguồn, có đánh giá và kiểm tra quyền |
| Tác nhân | Người đọc có quyền, biên tập viên, người duyệt (đề bài nêu chung, quyền cụ thể theo từng thao tác); **Worker AI** chạy nền |
| Kích hoạt | Người dùng yêu cầu gợi ý ở MF-03; chạy hàng loạt chỉ theo lịch và phạm vi đã duyệt |
| Tiền điều kiện | G0/G1 đã chốt; model đạt kiểm tra nội bộ, có checkpoint; nguồn và người yêu cầu còn quyền; dữ liệu đúng schema và thời điểm cắt |
| Hậu điều kiện | Có kết quả `proposed` / `abstained` / `failed`, hoặc quyết định `accepted` / `rejected` có truy vết; không thay đổi chứng từ khi model lỗi hoặc người dùng chưa chấp nhận |

## 2. Luồng chính (Đề bài, 8 bước)

1. Chọn phạm vi; server xác minh quyền và **chụp snapshot** (câu hỏi, bài/đoạn đã công bố, taxonomy, phiên bản).
2. Kiểm tra schema và chất lượng dữ liệu; thiếu dữ kiện thì trả lý do, **không bịa**.
3. Tạo yêu cầu dự đoán kèm **khóa chống trùng**, ghi phiên bản nguồn và model; đưa vào hàng đợi, trả mã theo dõi.
4. Worker **kiểm tra lại nguồn và quyền**, rồi chạy checkpoint do sinh viên huấn luyện.
5. Kiểm tra kết quả theo ngưỡng đã khóa; không đủ chắc thì `abstained`.
6. Hiển thị dữ liệu gốc, gợi ý, bằng chứng, mức chắc chắn; người dùng so sánh, sửa hoặc từ chối kèm lý do.
7. Khi chấp nhận: kiểm tra lại quyền, phiên bản, validator; mở bài đúng phiên bản (MF-03).
8. Lưu quyết định và dấu vết nguồn; quyền bị thu hồi hoặc nguồn đổi thì kết quả cũ thành `expired`.

## 3. Nhánh ngoại lệ

| Tình huống | Xử lý (Đề bài) |
|---|---|
| Nguồn hoặc quyền đã thay | Dừng hoặc đánh dấu `expired`, không áp kết quả từ snapshot cũ |
| Model timeout, hết bộ nhớ, tắt | Job `failed` có mã theo dõi, thử lại chống trùng; luồng nghiệp vụ gốc vẫn dùng được |
| Hai người chấp nhận cùng lúc, hoặc gửi lại | Chỉ một hiệu ứng nghiệp vụ; người còn lại nhận xung đột hoặc kết quả đã áp |
| Không đủ căn cứ | `abstained`, kèm lý do |
| Ca khó nghiệp vụ | Xem mục 8 |

## 4. Quy tắc nghiệp vụ và bảo mật

| Mã | Quy tắc | Nguồn |
|---|---|---|
| BR-01 | Lọc quyền và hiệu lực **trước** khi tìm và xếp hạng, không chỉ ẩn kết quả trên giao diện | Đề bài (RQ-CORE-03) |
| BR-02 | Bài private không lộ qua đoạn trích, điểm số hay gợi ý tiêu đề | Đề bài |
| BR-03 | Bài bị thu hồi hoặc lưu trữ **không** được dùng như hướng dẫn hiện hành | AC-05 |
| BR-04 | Kết quả luôn kèm nguồn và phiên bản; áp dụng phải qua quyền, kiểm tra phiên bản, validator và xác nhận của người | Đề bài |
| BR-05 | Không gọi API bên thứ ba để thay phần phải tự huấn luyện | Đề bài |
| BR-06 | Không dùng `sudo()` để bỏ qua quyền | CUSTOMIZATION |

## 5. Dữ liệu và nhãn (RQ-01, RQ-03)

| Mục | Đề bài yêu cầu |
|---|---|
| **Input** | Câu hỏi, bài/đoạn tri thức đã công bố, taxonomy và phiên bản; nguồn cá nhân bị loại khi không có quyền |
| **Nhãn** | Độ liên quan câu hỏi–bài/đoạn do người dùng nghiệp vụ đánh giá, **có ca không có đáp án** |
| **Quy mô tối thiểu** | 500 context, 2.000 ứng viên (candidate), 5.000 cặp có nhãn, 100 context để test, **≥30% hard negative** |
| **Chia tập** | Theo nguồn truy vấn/ngữ cảnh và thực thể, không để cùng tài liệu hoặc bản diễn đạt lại ở hai tập |
| **Đánh giá thêm** | Ca khởi đầu lạnh (cold-start) và ca không khớp; công bố tập ứng viên |
| **Cấm** | Suy nhãn từ output của model |

Nếu chưa có đủ dữ liệu hợp lệ thì **dừng ở G0**, không dựng tập test ngẫu nhiên để cho đủ số lượng (Đề bài).

## 6. Model và cách học (RQ-02, RQ-06)

| Mục | Nội dung |
|---|---|
| **Đề bài** | Fine-tune **dual encoder** hoặc **learned sparse retrieval**, dùng hard negative (bài trùng từ khóa nhưng khác điều kiện) |
| **Phải nộp** | Code huấn luyện, hàm mục tiêu (loss), cấu hình, seed, checksum artifact, checkpoint/adapter thực sự thay đổi |
| **2 baseline (Đề bài)** | (1) BM25; (2) dense retrieval đóng băng (frozen) |
| **2 ablation (Đề bài)** | Cần đối chiếu quy tắc EXP-03 trong file chuẩn AI |
| **Chạy** | Nội bộ, không gọi API ngoài để thay phần học |

**Đề xuất ablation** (cần kiểm tra lại với EXP-03 khi có file chuẩn):
- A1: huấn luyện không dùng hard negative.
- A2: bỏ thông tin phiên bản/taxonomy khỏi đầu vào của model.

## 7. Đầu ra (RQ-04)

Đề bài: top-k bài/đoạn kèm phần giải thích khớp ý, nguồn và phiên bản, và trạng thái thiếu kết quả; có `input_snapshot`, thời điểm cắt, `model_version`, phiên bản nguồn/schema, độ chắc chắn, và trạng thái `abstained` khi không đủ căn cứ.

**Đề xuất cấu trúc kết quả:**

```json
{
  "run_id": "...",
  "state": "proposed",
  "results": [
    {
      "article_id": 12,
      "version_number": 3,
      "chunk_ref": "p2",
      "score": 0.81,
      "explanation": "Khớp ý: đặt lại mật khẩu VPN",
      "open_url": "/odoo/..."
    }
  ],
  "input_snapshot_hash": "...",
  "model_version": "...",
  "source_version": "...",
  "confidence": 0.78
}
```

Khi không đủ căn cứ: `"state": "abstained"`, có `abstain_reason`, `results` rỗng.

## 8. Năm ca khó (RQ-05)

| Ca khó | Xử lý mong đợi (Đề xuất, theo ý đề bài) |
|---|---|
| Bài bị thu hồi | Không xuất hiện trong kết quả như hướng dẫn hiện hành |
| Hai phiên bản mâu thuẫn | Ưu tiên phiên bản hiện hành, ghi rõ phiên bản; không trộn nội dung |
| Câu hỏi tiếng Việt không dấu | Vẫn tìm được bài đúng |
| Hỏi nhiều ý | Trả kết quả cho từng ý hoặc báo phần chưa đủ căn cứ |
| Quyền vừa đổi | Kiểm tra lại quyền trước khi hiển thị, kết quả cũ thành `expired` |

Đề bài yêu cầu xử lý **ít nhất hai điều kiện khó cùng xuất hiện**, không chỉ thử từng lỗi riêng lẻ.

## 9. Đo lường (RQ-07)

- Nhóm metric đề bài chỉ định: **Ranking / semantic search**. Phải nộp metric chính và phụ, khoảng tin cậy, kết quả theo từng nhóm ca (slice), cải thiện so với **baseline mạnh nhất**; **không hạ ngưỡng sau khi mở tập test**.
- **Đề xuất** metric cần báo (chuẩn cho xếp hạng, đối chiếu lại khi có file chuẩn): Recall@k, MRR, nDCG@k, tỷ lệ từ chối đúng ở ca không có đáp án.

## 10. Tích hợp nghiệp vụ và vận hành (RQ-08, RQ-09)

- **Gắn nghiệp vụ:** MF-03, trả đoạn có quyền và đường mở đúng phiên bản, không chỉ chọn theo từ khóa.
- **Job nền:** có khóa chống trùng, thử lại, timeout, trạng thái `failed`; model registry và checksum; nguồn hoặc quyền cũ làm kết quả hết hiệu lực.

**Dữ liệu Odoo (theo bảng model của nhóm):**

| Model | Field liên quan |
|---|---|
| `erp.knowledge.ai.run` | `task_type` (`knw_ai_01`), `idempotency_key` (UNIQUE), `input_snapshot_hash`, `source_version`, `model_version`, `actor_id`, `company_id`, `state` (`queued/running/done/failed`), `error_message` |
| `erp.knowledge.ai.proposal` | `run_id`, `state` (`proposed/abstained/accepted/rejected/expired`), `decision_by`, `decision_reason`, `confidence_score` |

**Lưu ý:** các field `draft_title`, `draft_body_html`, `citations_json` trong bảng nhóm được thiết kế cho **AI-02**. AI-01 cần nơi lưu danh sách top-k (đề xuất thêm `result_json`). Cần **thống nhất với người làm AI-02 và PMP-34** để hai task dùng chung hạ tầng, không tạo hai kiểu.

## 11. Bằng chứng nghiệm thu (RQ-10)

| Yêu cầu | Số lượng |
|---|---|
| Ca tích hợp | **≥30** |
| Lỗi model được phân tích | **≥20** |
| Demo | Chấp nhận, từ chối, model tắt |
| Chạy lại | Từ bản cài sạch (checkout sạch) |

**Đề xuất phân bổ 30 ca:** happy path 5; mỗi ca khó × 2 = 10; hai ca khó cùng lúc 4; quyền bị thu hồi giữa chừng 3; nguồn đổi phiên bản 2; trùng yêu cầu và đồng thời 3; model lỗi 3.

## 12. Điểm chưa chốt cần hỏi

| Câu hỏi | Ghi chú |
|---|---|
| Ngưỡng metric | Chờ `AI_REQUIREMENTS_STANDARD.md` của thầy |
| Ai tạo và gán nhãn 5.000 cặp, dữ liệu thật hay giả lập? | Ảnh hưởng chất lượng và thời gian |
| Bài/đoạn để tìm lấy từ đâu khi kho còn trống? | Cần dữ liệu bài mẫu đủ lớn |
| Tài nguyên huấn luyện (GPU, Colab, máy cá nhân)? | Cần chốt trước khi chọn model |
| Chọn model nền nào? | Cần model nhỏ, chạy được nội bộ |

## 13. Tiêu chí chấp nhận (AC-06, Đề bài)

Đáp ứng mười RQ của KNW-AI-01, ngưỡng nhóm "Ranking / semantic search" đã khóa từ G0, các ca khó có dữ liệu thật hoặc benchmark phù hợp, 30 ca tích hợp; có checkpoint học được và bằng chứng so sánh baseline, ablation. **Không nghiệm thu bằng prompt, ảnh chụp màn hình hay đầu ra ghi cứng.**
