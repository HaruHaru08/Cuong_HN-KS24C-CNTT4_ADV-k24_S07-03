# Nhật ký hỗ trợ AI

**Ngày:** 15/12/2026  
**Phạm vi:** Hoàn thiện yêu cầu lý do hủy lịch, kiểm tra hồi quy và lưu bằng chứng.

## Phân công và rà soát độc lập

- Giao agent Explore rà soát chỉ đọc spec, API hủy lịch, giao diện và luồng đổi giờ; yêu cầu xác định biên 5–200 ký tự, dữ liệu phải được trim khi lưu, và các ca hồi quy. Agent không sửa mã.
- Kết quả rà soát: máy chủ cần xác thực kiểu chuỗi và trim trước khi kiểm tra; giao diện cần gửi nội dung đã trim, giới hạn nhập 200 ký tự, xóa nháp khi bấm “Giữ lại”; giữ điều kiện `cancelled_at IS NULL`; không áp dụng kiểm tra lý do hủy sang API đổi giờ.
- Sau khi triển khai, kiểm tra lại độc lập bằng diagnostics, build sản xuất, yêu cầu API thật và thao tác trong trình duyệt. Kết quả chi tiết nằm trong [evidence/test-results.md](evidence/test-results.md).

## Thay đổi đã thực hiện

- Máy chủ từ chối lý do thiếu/sai kiểu, trim đầu-cuối, chấp nhận độ dài 5–200 và chỉ lưu giá trị đã trim.
- Giao diện kiểm tra cùng giới hạn, chặn nhập vượt 200 ký tự, xóa lý do nháp khi giữ lịch và hiển thị thông báo lỗi kết nối bằng tiếng Việt.
- Bổ sung trường hợp biên và tiêu chí nghiệm thu cho yêu cầu dài 201 ký tự trong [docs/specs/cancel-reason.md](docs/specs/cancel-reason.md).
- Viết phần giải thích cho người đọc tại [docs/implementation-explanation.md](docs/implementation-explanation.md).

## Ghi chú kiểm thử

- Lần chạy API đầu tiên bị sai ở harness: PowerShell làm hỏng dấu tiếng Việt trong chuỗi _mong đợi_; phản hồi API vẫn là tiếng Việt đúng. Chuyển phần mong đợi sang Unicode escape ASCII rồi chạy lại; toàn bộ kiểm tra đạt.
- Build production thành công. `npm install` báo 1 cảnh báo vulnerability mức high trong cây dependency; cảnh báo này không được xử lý trong phạm vi thay đổi chức năng.
- Kiểm thử tạo một số lịch QA trong cơ sở dữ liệu phát triển cục bộ và hủy mềm chúng theo quy ước dự án; không xóa cứng lịch đặt và không commit.
