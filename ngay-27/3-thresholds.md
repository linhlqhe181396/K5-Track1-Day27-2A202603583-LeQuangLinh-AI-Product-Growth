# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

Mỗi chỉ số trong `2-metrics.csv` một dòng, cùng `id`. Cột "Nguồn" mở đầu bằng một trong ba nhãn:

- `NGÀNH: <tên benchmark trong deck Day 27> · kiểm tra <dd/mm/yyyy>`. Không có số ngành cho chỉ số đó thì đừng bịa: chuyển sang TỰ ĐO.
- `TỰ TÍNH: xem phép tính <id>`: phép tính ghi ở mục dưới. **Ít nhất 2 ngưỡng TỰ TÍNH.**
- `TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ <dd/mm/yyyy>, dự kiến có mốc ngày <dd/mm/yyyy>`. Khi đó ô Xanh / Vàng / Đỏ ghi `chưa có mốc`. Đây là câu trả lời hợp lệ.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| A1 | Kích hoạt ngày đầu | ≥ 40% | 35-39,9% | < 35% | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 11/01/2027 | 34% trong Khối 2 là điểm xuất phát; mức xanh yêu cầu tăng gần 6 điểm phần trăm thay vì giả định 34% đã tốt |
| R1 | Retention W6 | ≥ 35% | 30-34,9% | < 30% | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 11/01/2027 | Đợt tốt 35%; đợt sau 32%; đợt quảng cáo chỉ 13%, nên 30% là ranh giới dừng suy thoái |
| H1 | Tỷ lệ người dùng nặng | ≥ 15% | 10-14,9% | < 10% | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 11/01/2027 | 10% là giả thuyết vận hành: nếu dưới 1/10 người trả tiền dùng nặng thì thói quen dùng thường xuyên có thể quá hẹp; cần kiểm chứng 2 chu kỳ, không phải benchmark ngành |
| P1 | Dùng thử → trả tiền | ≥ 5,1% | 4,5-5,09% | < 4,5% | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 11/01/2027 | Khối 2 ghi 5,1%; mức xanh giữ đúng điểm hiện tại, vàng cho phép sai lệch 0,6 điểm phần trăm |
| AIC | Chi phí AI bình quân mỗi người trả tiền | ≤ 28.000đ | 28.001-29.000đ | > 29.000đ | TỰ TÍNH: xem phép tính AIC | Chi phí bình quân hiện tại 28.000đ; trên 29.000đ lãi gộp tháng thấp hơn 70.000đ nên không còn hoàn vốn CAC trong 6 tháng |
| W1 | Retention W1 | ≥ 55% | 45-54,9% | < 45% | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 11/01/2027 | Khối 2 có đợt 58/55/49; 55% tách đợt tốt khỏi đợt sau chiến dịch chỉ đạt 49% |
| G1 | Người trả tiền cuối tháng | ≥ 650 | 610-649 | < 610 | TỰ TÍNH: xem phép tính G1 | Số hiện tại 610; xanh yêu cầu thêm 40 người, xấp xỉ 6,6% tăng trưởng |
| GM1 | Hoàn vốn CAC | ≤ 6 tháng | 6-8 tháng | > 8 tháng | TỰ TÍNH: xem phép tính GM1 | Mục tiêu Khối 1 yêu cầu hoàn vốn CAC tối đa 6 tháng |

## Phép tính TỰ TÍNH

Mỗi ngưỡng TỰ TÍNH một mục `### <id>`. Suy ngược từ Khối 1 của bài bạn chọn (bài D: file Day 24), ghi từng bước có số, có phép toán, có dấu `=` hoặc `≈`. Tự bấm máy tính lại mọi phép tính AI đưa ra.

### AIC

- Giá gói tháng = 99.000đ.
- Mục tiêu hoàn vốn CAC ≤ 6 tháng; CAC = 420.000đ.
- Lãi gộp tối thiểu mỗi tháng = 420.000đ ÷ 6 = 70.000đ.
- Chi phí AI tối đa = 99.000đ - 70.000đ = 29.000đ/người/tháng.
- Phép tính máy: 99000 - 70000 = 29000.
- Chi phí bình quân hiện tại 28.000đ là xanh; 28.001–29.000đ là vùng cảnh báo; trên 29.000đ vi phạm điều kiện hoàn vốn.
- Chi phí 85.000đ của nhóm dùng nặng là riêng nhóm đó, không được cộng trọng số với mức bình quân 28.000đ khi chưa biết chi phí của 90% còn lại.

### GM1

- Giá gói = 99.000đ/tháng.
- Chi phí AI bình quân = 28.000đ/tháng.
- Lãi gộp bình quân = 99.000đ - 28.000đ = 71.000đ/người/tháng.
- CAC = 420.000đ/người.
- Hoàn vốn CAC = 420.000đ ÷ 71.000đ ≈ 5,92 tháng.
- Cách tính máy: 420000 ÷ 71000 = 5,92 tháng.
- Mục tiêu Khối 1: hoàn vốn ≤ 6 tháng, nên xanh là ≤ 6 tháng.

### G1

- Hệ thống bắt đầu có 610 người trả tiền.
- Mốc vàng giữ 610-649 người; đỏ dưới 610.
- Mốc xanh 650 = 610 người + 40 người, tức ≈ 6,6% tăng so với 610 người.
- Đây là mục tiêu giai đoạn 90 ngày, không phải mục tiêu tự tính kinh tế; cách tính chỉ minh họa mức tăng 40 người.
