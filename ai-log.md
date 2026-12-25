# Nhật ký giao việc (Bài 08)

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Lập `docs/plans/equipment-request.md` từ `docs/specs/equipment-request.md` theo thứ tự dữ liệu → API → màn hình. | Tạo plan 3 task có cách kiểm cụ thể. | Duyệt và bổ sung bước chuẩn hóa thứ tự `['Máy chiếu', 'Micro', 'Bảng trắng']` ở Task 2. |
| 2 | Thực hiện Task 1 (cột `equipment` trong `server/db.js`) và Task 2 (API validate, lưu, giữ nguyên `equipment` trong `server/index.js`). | Cập nhật `server/db.js` và `server/index.js`, không đụng spec và không sửa 3 màn cũ. | Chạy `node --check server/db.js` và `node --check server/index.js`, kiểm schema SQLite. |

## 2. Quyết định đã chốt

| Tình huống | Bạn chọn | Lý do |
|---|---|---|
| Thứ tự hiển thị thiết bị | Sắp theo `['Máy chiếu', 'Micro', 'Bảng trắng']` ngay ở API | Đảm bảo đúng tiêu chí nghiệm thu 1 dù client gửi ngược thứ tự |
| Thiết bị lạ (`"Tivi"`) | Trả HTTP `400` và không chèn DB | Đúng hành vi mục 4 của spec |

## 3. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

- Lệch gì: Bản plan đầu chưa ghi rõ bước chuẩn hóa thứ tự thiết bị khi lưu.
- Phát hiện bằng cách nào: Đối chiếu plan với tiêu chí nghiệm thu 1 trong `docs/specs/equipment-request.md`.
- Đã xử lý và kiểm lại ra sao: Bổ sung `ALLOWED_EQUIPMENT.filter((item) => input.includes(item))` vào Task 2 trước khi viết code.
