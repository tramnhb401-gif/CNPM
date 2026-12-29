```bash
Draft
  ↓ Submit
Pending Review
  ├── Return → Draft
  └── Approve → Published
                  ↓
                Archived
```
| Tình huống | Kết quả cần thống nhất |
|---|---|
| Tạo bài | Draft |
| Gửi duyệt | Lưu phiên bản gửi duyệt |
| Reviewer từ chối | Trả Draft kèm lý do |
| Reviewer duyệt | Công bố đúng phiên bản đã xem |
| Author sửa sau khi gửi | Cần duyệt phiên bản mới |
| Sửa bài đã công bố | Tạo revision mới |
| Khôi phục bản cũ | Tạo revision mới, giữ lịch sử |
| AI tạo bài | Chỉ tạo đề xuất hoặc bản nháp |

