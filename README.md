# Handreamy · Trợ lý xử lý đơn delay mùa Giáng sinh 2026

Công cụ nội bộ cho CS Handreamy: nhập một đơn hàng, công cụ trả về **luồng ưu tiên đỏ / vàng / xanh** và **2–3 phương án xử lý A · B · C** kèm phân tích cost–benefit.

- **Web trên GitHub Pages:** https://anhhoang546.github.io/handreamy-delay-tool/
- Bản trên Claude (lưu lịch sử + nhận xét dùng chung, Claude đọc để cải thiện): https://claude.ai/artifact/4QEy7SPVDuVgukzCF2QA4B
- Repo này giữ mã nguồn và lịch sử các phiên bản. Mỗi lần Claude rà soát nhận xét và cập nhật web (3 ngày một lần), bản mới được commit lên đây.

## Cách dùng

Mở `index.html` bằng trình duyệt. Khi mở ngoài Claude (file trên máy, GitHub Pages…), lịch sử và nhận xét chỉ lưu trong trình duyệt đang dùng; nút **Xuất CSV / Sao lưu JSON** tải file về máy.

### Đầu vào
| Nhóm | Trường |
|---|---|
| Đơn hàng | Mã đơn, dòng sản phẩm (GCM, HIO, Shadow box, MH, Veteran), mẫu cụ thể hoặc trung bình cả dòng, tuyến GKE / SGB, ngày đặt |
| Trạng thái | Khâu hiện tại (1–6), ngày vào khâu, tín hiệu xấu (sửa design lần 3+, đơn lỗi, tracking đứng yên), nguyên nhân trễ (khách / shop / vận chuyển / chưa rõ) |
| Kỳ vọng khách | Ngày cần nhận, không gấp, có nhận phương án thay thế không, tín hiệu nâng mức (hỏi ETA ≥ 2 lần, nhắc case/review) |

### Logic chính (v1.1)
- **Tiến độ** tính theo lead time thực tế (ngày lịch): GB design + file ~8 ngày, SC ~1.5; SX 4 / 3; QC & FF 2 (+2 nếu đơn lỗi); bay sau FF 1 ngày; GKE ~14, SGB ~7 ngày tới tay.
- **Ngày đệm** = ngày khách cần − ngày dự kiến tới tay.
- **Chậm**: đệm âm, hoặc ngày bay sau chuyến cuối (GKE 10/12, SGB 14/12).
- **Rủi ro**: đệm ≤ 5 ngày (tư vấn/design), ≤ 3 (SX/QC), ≤ 2 (đã giao hãng/bay); hoặc có tín hiệu xấu khi đệm ≤ 5. Đệm dày hơn thì tín hiệu xấu chỉ là **cảnh báo nội bộ** (push xưởng/OP).
- **Luồng khách**: có ngày cố định + không nhận thay thế → Đỏ; nhận thay thế → Vàng; không gấp → Xanh; chưa hỏi → tạm Vàng. Tín hiệu nâng mức đẩy lên một mức.
- **Ma trận ưu tiên** Luồng khách × Trạng thái → ưu tiên 1–5.
- **Cost–benefit**: lãi gộp = giá bán × 26.000 − 10% phí sàn − 18% ads − COGS. Express SGB: khách làm trễ thu $70, shop làm trễ shop trả chênh COGS. Thiệp 100k (+$5 nếu khách làm trễ). Refund gợi ý 15–20%, tối đa 30%.

Chi tiết đầy đủ ở tab **Dữ liệu & quy tắc** trong trang và trong [CHANGELOG.md](CHANGELOG.md).

## Nguồn dữ liệu
- Giá Golf: bảng "Xưởng NTH – PA 100% gỗ Plywood + Giá mới" (+ flag, table stand).
- MH & Shadow box: bảng "Xưởng NTH", trung bình các kiểu đóng gói; đơn SGB dùng giá bán SGB.
- Veteran và một số mẫu chưa có dữ liệu chi phí: công cụ chỉ đưa phương án, không tính tiền.
