# Tính Cước & Thời Gian Giao Hàng (34 Tỉnh/Thành)

Ứng dụng web độc lập (HTML/CSS/JS thuần, không phụ thuộc thư viện ngoài) giúp tính cước, so sánh SLA giao hàng và quản lý chành xe trên cả **34 tỉnh/thành Việt Nam**.

- **Điểm gửi linh hoạt:** Thêm/sửa/xóa nhiều địa chỉ người gửi (`localStorage`).
- **Đa chế độ:** Gửi thường, Hỏa tốc hoặc so sánh cả hai cùng lúc.
- **Tự lưu Chành xe (Tab 4):** Có sẵn Tô Châu, Phương Trang, Gia Phước, Ngọc Linh.
- **Bảng 34 tỉnh & Xuất CSV:** Mở trực tiếp bằng Excel tiếng Việt.
- **Chạy 100% offline & GitHub Pages:** Có sẵn `index.html` và `.nojekyll` ở thư mục gốc.

## Khôi phục dữ liệu (nếu có thư mục `backup/`)
1. Vào **Quản lý người gửi → Nhập JSON** và chọn `backup/dia-chi-nguoi-gui-backup.json`.
2. Vào **Tab 4 (Chành xe) → Nhập JSON** và chọn `backup/chanh-xe-backup.json`.
3. (Tùy chọn) Vào **Tab 3 → Gắn `./backup/tariff-latest.json`** để tự đọc biểu giá trực tiếp trên repo.

*Đóng gói lúc: 20:48:10 2/1/2027*