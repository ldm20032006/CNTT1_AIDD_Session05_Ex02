# Evidence

Thư mục này chứa ảnh chụp màn hình kiểm tra 4 quy tắc:

| File | Nội dung |
|------|----------|
| `r1-show-bookings.png` | `show:bookings` sau hủy — dòng id=1 còn, `cancelled_at` có giá trị |
| `r2-patch-cancel.png` | DevTools hoặc terminal gọi `PATCH /api/bookings/1/cancel` → 200 |
| `r3-get-bookings.png` | Response `GET /api/bookings?owner=Nam` không có id=1 |
| `r4-rebook.png` | `POST /api/bookings` cùng phòng + giờ → 201 thành công |
