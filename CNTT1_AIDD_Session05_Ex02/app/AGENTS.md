# Quy ước dự án — Meeting Room Booking

## 1. Giao diện
- UI nhất quán, responsive, dễ dùng.
- Thông báo lỗi hiển thị rõ ràng cho người dùng.

## 2. API

| Method | Path | Mô tả |
|--------|------|--------|
| GET | `/api/rooms` | Danh sách phòng |
| GET | `/api/bookings?owner=` | Lịch đặt còn hiệu lực (`cancelled_at IS NULL`) |
| POST | `/api/bookings` | Tạo lịch mới |
| PATCH | `/api/bookings/:id/cancel` | Hủy lịch (soft-delete) |

> **Không dùng DELETE để hủy lịch.** DELETE bị cấm cho endpoint bookings.

## 3. Quy tắc hủy lịch (quan trọng — phải kiểm được)

| STT | Quy tắc | Cách kiểm | Kết quả mong đợi |
|-----|---------|-----------|-----------------|
| R1 | Hủy lịch **không xóa dòng**, chỉ ghi `cancelled_at = ISO timestamp` | `npm run show:bookings` sau khi hủy | Dòng vẫn còn, cột `cancelled_at` không NULL |
| R2 | API hủy là `PATCH /api/bookings/:id/cancel` | DevTools Network hoặc `curl -X PATCH` | HTTP 200 `{"ok":true}` |
| R3 | Lịch đã hủy **không hiện** trong danh sách `GET /api/bookings` | Xem response JSON sau khi hủy | Mảng trả về không chứa id vừa hủy |
| R4 | Khung giờ đã hủy **đặt lại được** | Đặt cùng phòng + cùng giờ sau khi hủy | HTTP 201, không báo conflict |

## 4. Schema DB

```sql
CREATE TABLE bookings (
  id          INTEGER PRIMARY KEY,
  room_id     INTEGER NOT NULL REFERENCES rooms(id),
  owner       TEXT NOT NULL,
  title       TEXT NOT NULL,
  date        TEXT NOT NULL,       -- YYYY-MM-DD
  start_time  TEXT NOT NULL,       -- HH:MM
  end_time    TEXT NOT NULL,       -- HH:MM
  cancelled_at TEXT DEFAULT NULL   -- ISO 8601, NULL = còn hiệu lực
);
```

## 5. Code

- Viết ES Modules (`import`/`export`), không dùng CommonJS.
- Không dùng thư viện ORM; dùng `node:sqlite` trực tiếp.
- Mỗi route xử lý lỗi và trả JSON với `Content-Type: application/json`.
