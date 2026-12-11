# Nhật ký giao việc — CNTT1_AIDD_Session05_Ex02

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|-----|---------------------------|-----------------|------------------|
| 1 | Đọc AGENTS.md, ghi vào bảng những dòng không kiểm được hoặc còn thiếu (STT / Điều cần kiểm / Đang thấy / Phải là / Bằng chứng) | Bảng 4 dòng: hủy xóa dòng, không có API PATCH, GET trả cả lịch hủy, conflict check không lọc cancelled | Đọc lại AGENTS.md gốc và server/index.js, xác nhận đúng |
| 2 | Cùng agent viết lại AGENTS.md (không nhắc lại quy tắc trong lời giao — chỉ bảo "viết lại") | AGENTS.md mới: bảng API, bảng 4 quy tắc R1–R4 kèm cột Cách kiểm + Kết quả mong đợi, schema DB | Mở file, đọc 4 quy tắc, xác nhận mỗi quy tắc có cách kiểm cụ thể |
| 3 | Mở hội thoại mới, giao sửa chức năng hủy dựa trên AGENTS.md mới (không nhắc lại quy tắc) | Sửa db.js (thêm cancelled_at), index.js (PATCH /cancel, lọc GET, conflict), MyBookings.jsx (gọi PATCH) | Chạy show:bookings, curl PATCH, GET, POST để kiểm R1–R4 |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- **Lệch gì**: AGENTS.md ban đầu chỉ ghi "Dữ liệu phải an toàn" — quá chung chung, không nêu được rằng hủy là soft-delete hay hard-delete, không có endpoint cụ thể. Agent trước đó dựng chức năng hủy dùng `DELETE` xóa dòng thẳng.
- **Phát hiện bằng cách nào**: Chạy `npm run show:bookings` sau khi hủy — dòng biến mất hoàn toàn khỏi bảng. Kế toán không tra lại được.
- **Đã xử lý và kiểm lại ra sao**:
  1. Viết lại AGENTS.md với 4 quy tắc R1–R4, mỗi quy tắc có cột *Cách kiểm* và *Kết quả mong đợi*.
  2. Sửa code (db.js, server/index.js, MyBookings.jsx) theo đúng AGENTS.md mới.
  3. Kiểm lại từng quy tắc:
     - **R1**: `show:bookings` → dòng id=1 còn, `cancelled_at = '2026-12-11 02:41:07'` ✅
     - **R2**: `PATCH /api/bookings/1/cancel` → HTTP 200 `{"ok":true}` ✅
     - **R3**: `GET /api/bookings?owner=Nam` → chỉ trả id=2, không có id=1 ✅
     - **R4**: `POST` đặt lại Phòng Sen 09:00–10:00 → HTTP 201, id=4 tạo thành công ✅

## 3. Bảng gap — AGENTS.md cũ vs quy tắc nghiệp vụ

| STT | Điều cần kiểm | Đang thấy (trước) | Phải là | Bằng chứng |
|-----|--------------|-------------------|---------|------------|
| 1 | Hủy lịch giữ dòng dữ liệu | Dòng biến mất (DELETE) | Còn dòng, `cancelled_at` không NULL | `npm run show:bookings` |
| 2 | API hủy dùng PATCH | Không đề cập endpoint | `PATCH /api/bookings/:id/cancel` → 200 | DevTools / curl |
| 3 | Lịch đã hủy không hiện trong danh sách | Không lọc, hiện tất cả | GET trả `cancelled_at IS NULL` | Response JSON |
| 4 | Khung giờ đã hủy đặt lại được | Conflict check không lọc cancelled → báo xung đột | POST cùng giờ → 201 | Đặt lại thành công |
