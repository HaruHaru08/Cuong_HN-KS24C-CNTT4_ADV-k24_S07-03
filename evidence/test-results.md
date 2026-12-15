# Bằng chứng kiểm thử

**Ngày:** 15/12/2026  
**Ứng dụng:** Vite UI tại `http://127.0.0.1:5190/`, API tại `http://localhost:5191/`  
**Môi trường:** Node.js v22.18, SQLite cục bộ.

## Thao tác trực tiếp trên giao diện

1. Mở “Lịch của tôi” → “Hủy lịch” cho “Họp nhóm tuần” → nhập đúng 5 dấu cách → “Chắc chắn hủy”. Kết quả: báo “Lý do hủy cần ít nhất 5 ký tự”, lịch vẫn hiển thị. Ảnh: [cancel-whitespace-rejected.png](cancel-whitespace-rejected.png).
2. Bấm “Giữ lại”, sau đó mở lại xác nhận. Ô lý do rỗng; lịch vẫn nguyên.
3. Với lịch kiểm thử “QA manual UI cancellation”, nhập `  Đã đổi kế hoạch  ` và xác nhận. Kết quả: lịch biến mất khỏi danh sách. Ảnh xác nhận trước khi gửi: [cancel-confirm-valid.png](cancel-confirm-valid.png).
4. Với lịch “QA network failure”, chặn yêu cầu PATCH trong trình duyệt để mô phỏng lỗi mạng. Kết quả: hiển thị “Không thể kết nối máy chủ. Vui lòng thử lại.” và lịch vẫn còn. Ảnh: [cancel-network-failure.png](cancel-network-failure.png).

## Kiểm tra API và dữ liệu lưu

Tất cả assertion dưới đây đã đạt khi gọi API đang chạy và kiểm tra SQLite:

- Năm dấu cách sau trim và lý do 4 ký tự: HTTP 400; lịch vẫn đang đặt.
- Lý do 201 ký tự: HTTP 400; lịch vẫn đang đặt.
- Lý do `  Hủy 1  `: HTTP 200; cơ sở dữ liệu lưu chính xác `Hủy 1`.
- Hủy lại cùng ID: HTTP 404; `cancel_reason` cũ không bị ghi đè.
- Lý do đúng 200 ký tự: HTTP 200 và lưu đủ 200 ký tự.
- Đổi giờ: HTTP 200, dòng lịch mới có giờ bắt đầu đã chọn và dòng cũ được đánh dấu hủy mềm.

## Kiểm tra dự án

- `npm run build`: thành công.
- VS Code diagnostics cho `src/MyBookings.jsx` và `server/index.js`: không có lỗi.
- Agent Explore đã rà soát chỉ đọc trước khi kiểm tra; ghi nhận ở [ai-log.md](../ai-log.md).

**Lưu ý dữ liệu:** Các lịch kiểm thử được tạo trong database phát triển cục bộ và hủy mềm theo chính sách dự án; không xóa cứng lịch đặt. Các bước này không chạy trên database sản xuất.
