# IT Helpdesk — Bệnh viện Phổi Bắc Ninh số 1

Hệ thống đường dẫn ngắn (GitHub Pages) trỏ tới ứng dụng **IT Helpdesk** chạy trên Google Sheets & Google Apps Script của Bệnh viện Phổi Bắc Ninh số 1.

## Danh sách đường dẫn nhanh
- **Gửi yêu cầu hỗ trợ CNTT (dùng in mã QR):** `/` *(tự giữ nguyên tham số `?khoa=...` khi quét QR theo từng khoa/phòng)*
- **Báo cáo theo dõi Ban Giám đốc (Chỉ xem):** `/bgd/`
- **Trang Quản trị Tổ CNTT:** `/admin/`
- **Tra cứu tiến độ phiếu:** `/tracuu/`
- **Tạo & In mã QR Khoa/Phòng:** `/qr/`

## Cập nhật cấu hình
Nếu sau này thay đổi đường dẫn Google Apps Script hoặc mã truy cập Ban Giám đốc (`MaXemBGD`), chỉ cần sửa tệp **`config.js`** trong kho lưu trữ này — toàn bộ đường dẫn ngắn và mã QR đã in sẽ tự động cập nhật theo.
