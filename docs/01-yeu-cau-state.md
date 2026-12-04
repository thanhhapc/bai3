# Yêu cầu form đăng ký (Buổi 3)
 
## Mục tiêu
Form đăng ký tư vấn kiểm tra dữ liệu, báo trạng thái gửi và phản hồi rõ ràng.
Dữ liệu giả lập. "Gửi" là giả lập (chờ khoảng 1,5 giây), chưa có backend.
 
## Các ô và quy tắc
| Ô       | Quy tắc                                | Thông báo lỗi                      |
|---------|----------------------------------------|------------------------------------|
| Họ tên  | Bắt buộc, không chỉ khoảng trắng       | Vui lòng nhập họ tên của bạn.      |
| Email   | Bắt buộc, có dạng ten@ten-mien         | Email chưa đúng, ví dụ ten@example.com. |
| Nhu cầu | Bắt buộc, tối thiểu 10 ký tự (giả định)| Hãy mô tả nhu cầu ít nhất 10 ký tự.|
 
## Bốn trạng thái (mỗi lúc chỉ ở đúng một trạng thái)
| Trạng thái | Nút Gửi            | Thông báo                  | Nội dung form  |
|------------|--------------------|----------------------------|----------------|
| Chưa gửi   | Bật                | (không)                    | Đang nhập      |
| Đang gửi   | Khóa, "Đang gửi…"  | Đang gửi yêu cầu…          | Giữ nguyên     |
| Thành công | Bật                | Đã nhận yêu cầu (giả lập)  | Xóa            |
| Lỗi        | Bật                | Nêu các ô sai              | Giữ nguyên     |
 
## Luồng
Bấm Gửi (sự kiện) -> dữ liệu hợp lệ? (điều kiện)
  - Không: trạng thái Lỗi, báo cạnh ô sai.
  - Có: trạng thái Đang gửi -> sau 1,5 giây -> Thành công, thêm vào danh sách tạm.
 
## Danh sách tạm
Lưu trong state của trang. Mất khi tải lại. Không dùng nơi lưu nào khác.
 
## Giới hạn đã biết
- Chưa có backend; không có dữ liệu nào rời khỏi trình duyệt.
- Kiểm tra email chỉ xét định dạng, không biết hộp thư có thật không.
 
## Tiêu chí nghiệm thu
- Form có 3 ô; kiểm tra bắt buộc và email; báo lỗi cạnh ô sai.
- Đủ 4 trạng thái hiển thị đúng; không gửi lặp khi đang gửi.
- Chạy đủ 5 ca kiểm thử và ghi Đạt/Chưa đạt.
