# Nhật ký cập nhật

## v1.1 · 30/11/2026 — Xếp rủi ro theo số ngày đệm, tách cảnh báo nội bộ
Góp ý: đơn MH Sunset couple đi SGB, đơn lỗi và kẹt SX nhưng còn 12 ngày đệm bị xếp ưu tiên 2 là không hợp lý. Nay ra Đúng tiến độ · ưu tiên 4, kèm cảnh báo nội bộ để push xưởng.

**Logic**
- Ngày đệm = ngày khách cần − ngày dự kiến tới tay (đã cộng đơn lỗi, sửa design, khâu kẹt).
- Rủi ro khi đệm ≤ 5 ngày ở khâu tư vấn/design, ≤ 3 ở SX/QC, ≤ 2 khi đã giao hãng/bay.
- Tín hiệu xấu chỉ nâng thành rủi ro khi đệm ≤ 5 ngày; đệm dày thì là cảnh báo nội bộ.
- Vẫn xếp Chậm khi ngày bay sau chuyến cuối của tuyến.
- Khách Đỏ × Đúng tiến độ giữ ưu tiên 4.
- Đơn đi SGB dùng giá bán SGB (MH, Shadow box theo cột giá SGB; Golf giữ bằng GKE).

**Giao diện**
- Thêm khung Cảnh báo nội bộ.
- Đơn đúng tiến độ có cảnh báo: thêm phương án Push xưởng/OP gỡ điểm kẹt.
- Khách Đỏ đúng tiến độ, đệm dày: phương án C là Báo ETA.
- Tab Dữ liệu & quy tắc hiện giá GKE / SGB từng mẫu.

## v1.0 · 30/11/2026 — Bản final đầu tiên
- Phần nhập dàn ngang 4 cột, kịch bản hiện bên dưới, 3 phương án A · B · C song song.
- Ô nhận xét cho từng kịch bản, góp ý chung, nhật ký cập nhật.
- Ngày tính tự lấy ngày hôm nay; dòng đếm ngược cập nhật theo ngày.
- Lịch sử và nhận xét lưu trên Claude, dùng chung cho người được chia sẻ trang.
- Đơn thất lạc có phương án làm lại + thiệp; nâng SGB ở khâu giao hãng nhắc OP xác nhận rút được hàng.
