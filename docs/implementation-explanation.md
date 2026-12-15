# Giải thích thay đổi: lý do hủy lịch

Khi người dùng xác nhận hủy, nội dung nhập được bỏ khoảng trắng ở hai đầu trước khi gửi. Như vậy năm dấu cách không còn được tính là lý do, còn một lý do có nội dung thật nhưng vô tình có khoảng trắng bao quanh sẽ được lưu gọn gàng.

Máy chủ vẫn tự kiểm tra độc lập vì không thể tin dữ liệu từ trình duyệt: lý do phải là chuỗi, có ít nhất 5 và nhiều nhất 200 ký tự sau khi trim. Lý do sai bị từ chối trước câu lệnh cập nhật nên lịch vẫn đang đặt. Giá trị đưa vào `cancel_reason` là giá trị đã trim. Giao diện đồng thời giới hạn ô nhập ở 200 ký tự và báo lỗi tiếng Việt nếu yêu cầu không tới được máy chủ.

Khi bấm “Giữ lại”, hộp xác nhận đóng và bản nháp lý do bị xóa; dữ liệu lịch không đổi. Khi hủy thành công, lịch chỉ được đánh dấu bằng `cancelled_at`, giữ nguyên lịch sử. Điều kiện cập nhật chỉ nhận lịch chưa hủy, nên yêu cầu lặp lại trả “Không tìm thấy” và không ghi đè lý do cũ. API đổi giờ không cần lý do hủy: luồng đó vẫn đánh dấu dòng cũ đã hủy rồi thêm dòng mới.

Đã kiểm tra thực tế: nhập năm dấu cách trong giao diện hiện lỗi tối thiểu 5 ký tự và lịch vẫn còn; giữ lại làm trống bản nháp; xác nhận hủy hợp lệ loại lịch khỏi danh sách; mô phỏng lỗi mạng cho thấy thông báo tiếng Việt và lịch còn lại. Kiểm tra API bao gồm biên 4/5/200/201 ký tự, trim khi lưu, không ghi đè lịch đã hủy và hồi quy đổi giờ. Ảnh chụp và kết quả có trong [evidence/test-results.md](../evidence/test-results.md).
