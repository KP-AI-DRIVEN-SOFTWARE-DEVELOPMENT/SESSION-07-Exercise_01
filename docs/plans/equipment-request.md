# Kế hoạch triển khai: Ghi thiết bị cần chuẩn bị (`equipment-request`)

Spec tham chiếu: `docs/specs/equipment-request.md` (không sửa spec trong lúc làm).

## Thứ tự thực hiện (Dữ liệu → API → Màn hình)

### Task 1 (Dữ liệu) — Thêm cột `equipment` vào bảng `bookings`
- **Tệp sửa:** `server/db.js`.
- **Việc làm:** thêm cột `equipment TEXT NOT NULL DEFAULT '[]'` vào lệnh `CREATE TABLE IF NOT EXISTS bookings` và thêm migration `ALTER TABLE` nếu CSDL cũ chưa có cột này.
- **Cách kiểm:** chạy `node -e "import('./server/db.js').then(({db}) => console.log(db.prepare('PRAGMA table_info(bookings)').all().map(c => c.name)))"` — thấy cột `equipment`, và dữ liệu 3 lịch cũ trong `server/data.db` vẫn nguyên.

### Task 2 (API) — Xác thực, lưu và giữ nguyên `equipment`
- **Tệp sửa:** `server/index.js`.
- **Việc làm:**
  - Định nghĩa `ALLOWED_EQUIPMENT = ['Máy chiếu', 'Micro', 'Bảng trắng']`.
  - Chuẩn hóa và sắp xếp đúng thứ tự spec (loại trùng). Từ chối thiết bị ngoài danh sách (ví dụ `"Tivi"`) với HTTP `400`.
  - `GET /api/bookings` trả thêm mảng `equipment`.
  - `PATCH /api/bookings/:id/reschedule` chép nguyên `equipment` sang dòng lịch mới.
- **Cách kiểm:**
  - `POST /api/bookings` với `["Micro", "Máy chiếu"]` → `201`, `GET /api/bookings` trả `["Máy chiếu", "Micro"]`.
  - `POST /api/bookings` với `["Tivi"]` → `400`, không thêm dòng mới.
  - `PATCH /api/bookings/:id/reschedule` → lịch mới giữ nguyên `equipment`.

### Task 3 (Màn hình — chưa làm ở bài này)
- Thêm 3 checkbox `Máy chiếu`, `Micro`, `Bảng trắng` vào `src/BookingForm.jsx` (mặc định không chọn).
- Hiện dòng `Cần: ...` ở `src/MyBookings.jsx` khi mảng `equipment` khác rỗng.

## Chỗ đã duyệt và sửa trong plan trước khi viết code
- **Đã sửa ở Task 2:** bản nháp đầu chỉ định kiểm tra `ALLOWED_EQUIPMENT.includes(item)` mà quên bước **sắp xếp lại đúng thứ tự** (`Máy chiếu`, `Micro`, `Bảng trắng`) theo tiêu chí nghiệm thu 1 (*"chọn Micro và Máy chiếu: thẻ hiện `Cần: Máy chiếu, Micro`"*). Đã bổ sung bước chuẩn hóa `ALLOWED_EQUIPMENT.filter((item) => input.includes(item))` trước khi lưu.
