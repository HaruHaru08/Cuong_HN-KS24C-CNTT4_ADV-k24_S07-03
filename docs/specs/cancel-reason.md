# Spec: Ghi lý do khi hủy lịch

## Vấn đề

Lễ tân không biết vì sao một lịch bị hủy.

## Phạm vi

- Làm: nhập lý do khi hủy lịch ở màn "Lịch của tôi"; lưu cùng lịch đã hủy.
- Không làm: sửa lý do sau khi hủy; màn xem lịch đã hủy; gửi thông báo.

## Hành vi

Bấm "Hủy lịch", nhập lý do, bấm "Chắc chắn hủy".

## Trường hợp biên

- **Bỏ trống hoặc thiếu ký tự:** Cho trước lịch đang đặt; Khi bấm "Hủy lịch", để trống ô "Lý do hủy" hoặc nhập ít hơn 5 ký tự rồi bấm "Chắc chắn hủy"; Thì hệ thống chặn hủy, giữ nguyên lịch và hiển thị lỗi "Lý do hủy cần ít nhất 5 ký tự".
- **Chỉ nhập khoảng trắng:** Cho trước lịch đang đặt; Khi nhập toàn khoảng trắng (kể cả từ 5 dấu cách trở lên) vào ô "Lý do hủy" rồi bấm "Chắc chắn hủy"; Thì hệ thống coi là không hợp lệ (sau khi cắt khoảng trắng đầu/cuối), giữ nguyên lịch và báo lỗi.
- **Vượt quá độ dài:** Cho trước lịch đang đặt; Khi nhập lý do dài hơn 200 ký tự rồi bấm "Chắc chắn hủy"; Thì hệ thống chặn hủy, giữ nguyên lịch và hiển thị lỗi "Lý do hủy không được vượt quá 200 ký tự".
- **Đổi ý khi đang xác nhận:** Cho trước đã bấm "Hủy lịch" và đang mở ô nhập lý do; Khi bấm "Giữ lại"; Thì đóng ô xác nhận, xóa nháp lý do đang nhập và giữ nguyên lịch.
- **Lịch đã bị hủy trước đó hoặc không tồn tại:** Cho trước lịch đã được hủy ở phiên/tab khác; Khi bấm "Chắc chắn hủy" với lý do hợp lệ; Thì máy chủ trả về lỗi "Không tìm thấy" và không ghi đè `cancelled_at` / `cancel_reason` cũ.
- **Lỗi mạng hoặc lỗi máy chủ:** Cho trước người dùng nhập lý do hợp lệ và bấm "Chắc chắn hủy"; Khi yêu cầu API thất bại; Thì hiển thị thông báo lỗi trên màn hình, lịch vẫn còn trong danh sách để người dùng thử lại.

## Tiêu chí nghiệm thu

| STT | Cho trước                                          | Khi                                                                     | Thì                                                                                                                        | Kết quả thử |
| --- | -------------------------------------------------- | ----------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- | ----------- |
| 1   | Lịch "Họp nhóm tuần" đang đặt                      | Bấm "Hủy lịch" rồi bấm "Giữ lại"                                        | Đóng khung xác nhận, lịch "Họp nhóm tuần" còn nguyên trong "Lịch của tôi"                                                  |             |
| 2   | Lịch "Họp nhóm tuần" đang đặt                      | Bấm "Hủy lịch", nhập lý do "Hoãn sang tuần sau" rồi bấm "Chắc chắn hủy" | Lịch biến mất khỏi "Lịch của tôi", lưu `cancelled_at` và `cancel_reason` vào cơ sở dữ liệu, khung giờ phòng được trả trống |             |
| 3   | Lịch "Họp nhóm tuần" đang đặt                      | Bấm "Hủy lịch", để trống lý do rồi bấm "Chắc chắn hủy"                  | Hiển thị lỗi "Lý do hủy cần ít nhất 5 ký tự", lịch còn nguyên                                                              |             |
| 4   | Lịch "Họp nhóm tuần" đang đặt                      | Bấm "Hủy lịch", nhập "bận" (3 ký tự) rồi bấm "Chắc chắn hủy"            | Hiển thị lỗi "Lý do hủy cần ít nhất 5 ký tự", lịch còn nguyên                                                              |             |
| 5   | Lịch "Họp nhóm tuần" đang đặt                      | Bấm "Hủy lịch", nhập 5 dấu cách (`"     "`) rồi bấm "Chắc chắn hủy"     | Hiển thị lỗi yêu cầu nhập lý do hợp lệ, lịch còn nguyên                                                                    |             |
| 6   | Lịch "Họp nhóm tuần" đang đặt                      | Bấm "Hủy lịch", nhập đúng 5 ký tự ("Hủy 1") rồi bấm "Chắc chắn hủy"     | Hủy lịch thành công, lưu `cancel_reason` là "Hủy 1"                                                                        |             |
| 7   | Lịch "Họp nhóm tuần" đã bị hủy trước đó ở tab khác | Bấm "Hủy lịch", nhập lý do hợp lệ rồi bấm "Chắc chắn hủy"               | Hiển thị lỗi "Không tìm thấy", dữ liệu hủy trước đó không bị ghi đè                                                        |             |
| 8   | Mất kết nối API khi đang mở màn "Lịch của tôi"     | Bấm "Hủy lịch", nhập lý do hợp lệ rồi bấm "Chắc chắn hủy"               | Hiển thị thông báo lỗi, lịch "Họp nhóm tuần" vẫn còn trên màn hình                                                         |             |
| 9   | Lịch "Họp nhóm tuần" đang đặt                      | Gửi yêu cầu hủy qua API với lý do dài 201 ký tự                         | API trả lỗi "Lý do hủy không được vượt quá 200 ký tự", lịch còn nguyên                                                     |             |
