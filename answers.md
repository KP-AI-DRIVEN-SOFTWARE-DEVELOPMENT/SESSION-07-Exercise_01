# Báo cáo kiểm tra hai task đầu — Bài 08 (`equipment-request`)

| Task | Cách kiểm | Bạn đã làm gì | Thấy gì | Đạt? |
| :--- | :--- | :--- | :--- | :---: |
| **1 (Dữ liệu)** | Kiểm schema bảng `bookings` và dữ liệu cũ trong `server/data.db` | Chạy `node --check server/db.js` và kiểm `PRAGMA table_info(bookings)` + `SELECT COUNT(*) FROM bookings` | Có cột `equipment` (`DEFAULT '[]'`), 3 lịch cũ giữ nguyên bình thường | **Đạt** |
| **2 (API)** | Kiểm cú pháp và logic validate/preserve `equipment` trong `server/index.js` | Chạy `node --check server/index.js`; rà soát `normalizeEquipment`, `POST /api/bookings`, `GET /api/bookings`, `PATCH /api/bookings/:id/reschedule` | Từ chối `"Tivi"` (`400`), chuẩn hóa `["Micro", "Máy chiếu"]` → `["Máy chiếu", "Micro"]`, giữ nguyên `equipment` khi đổi giờ | **Đạt** |

## Kiểm tra dữ liệu cũ và ba màn cũ
- `server/db.js` chỉ thêm cột `equipment TEXT NOT NULL DEFAULT '[]'` nên các dòng lịch cũ tự nhận `'[]'`.
- Ba màn cũ (`Rooms`, `BookingForm`, `MyBookings`) chưa bị chỉnh sửa, hoạt động bình thường.
