# Trạm 5 · Operating Dashboard

- Sản phẩm: Keeply
- Loại: B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: R1 · Retention W6 · hiện 13% · ĐỎ

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | A1 | Kích hoạt ngày đầu | 4.080 ÷ 12.000 = 34% | ≥40 / 35-39,9 / <35 | TỰ ĐO | R1 · trễ 4-6 tuần | ĐỎ |
| BÁO SỚM | R1 | Retention W6 | 13% theo Khối 2 (cỡ mẫu không nêu) | ≥35 / 30-34,9 / <30 | TỰ ĐO | G1 · trễ 4-8 tuần | ĐỎ |
| BÁO SỚM | H1 | Tỷ lệ người dùng nặng | Chưa có số Khối 2 | ≥15 / 10-14,9 / <10 | TỰ ĐO | R1 · trễ 2-4 tuần | XÁM |
| VẬN HÀNH | P1 | Dùng thử → trả tiền | 5,1% theo Khối 2 | ≥5,1 / 4,5-5,09 / <4,5 | TỰ ĐO | G1 · trễ 4-8 tuần | XANH |
| VẬN HÀNH | AIC | Chi phí AI bình quân | Không có số tháng đầu trong Khối 2 | ≤28.000 / 28.001-29.000 / >29.000 | TỰ TÍNH | GM1 · trễ 0-1 tháng | XÁM |
| VẬN HÀNH | W1 | Retention W1 | 49% theo Khối 2 (cỡ mẫu không nêu) | ≥55 / 45-54,9 / <45 | TỰ ĐO | R1 · trễ 5-6 tuần | VÀNG |
| KẾT QUẢ | G1 | Người trả tiền cuối tháng | 610 người | Chưa có mốc / Chưa có mốc / Chưa có mốc | TỰ ĐO | — | XÁM |
| KẾT QUẢ | GM1 | Hoàn vốn CAC | Không tính được nếu thiếu chi phí AI tháng đầu | ≤6 / 6-8 / >8 | TỰ TÍNH | — | XÁM |

## 5 luật (⏹ = luật ngừng)

1. NẾU A1 < 35% TRONG 2 tuần liên tiếp VÀ mỗi tuần ≥500 tài khoản mới THÌ Dừng mở creative mới và tái thiết kế luồng kích hoạt tệ nhất KHÔNG THÌ không đổ thêm ngân sách quảng cáo chỉ để giữ đăng ký. ⏹
2. NẾU R1 < 30% TRONG 2 đợt liên tiếp VÀ mỗi đợt ≥300 tài khoản bắt đầu THÌ Dừng chiến dịch re-onboarding đã dùng hơn 2 tuần và gọi phỏng vấn 10 người rời sau W6 KHÔNG THÌ không mở rộng chương trình thưởng giới thiệu. ⏹
3. NẾU H1 < 10% TRONG 2 tuần liên tiếp VÀ mẫu ≥300 người trả tiền THÌ Gửi thử flow ghi 4 biên bản trong 7 ngày tới 100 người có hành vi gần ngưỡng KHÔNG THÌ không gom người dùng nặng vào chiến dịch chung.
4. NẾU P1 < 4,5% TRONG 2 tuần liên tiếp VÀ mỗi tuần ≥500 tài khoản dùng thử THÌ Rút hai bước chặn thanh toán khỏi luồng dùng thử và phỏng vấn 10 người bỏ giữa KHÔNG THÌ không hạ giá gói trước khi biết bẫy chuyển đổi.
5. NẾU AIC > 29.000đ/người/tháng TRONG 2 tháng liên tiếp VÀ tổng ≥610 người trả tiền THÌ Tắt tính năng AI đắt nhất không mang lại kích hoạt và chuyển sang mô hình nhỏ hơn KHÔNG THÌ không giữ tính năng đắt chỉ để quảng cáo giá trị thêm. ⏹

- GUARDRAIL: Khi đẩy P1 lên trên 5,1%, AIC không được vượt 29.000đ/người/tháng; nếu vượt thì đợt tăng chuyển đổi không tính là thắng.
- LƯU Ý CỠ MẪU: Khối 2 chỉ cho tỷ lệ retention theo cohort, không cho số tài khoản mỗi cohort; không thể xác nhận điều kiện mẫu ≥300 của Luật 2 từ dữ liệu này.
- LUẬT CHẠY ĐẦU TIÊN: Chưa có luật nào đủ điều kiện chạy ngay. Trong 3 cohort ở Khối 2, chỉ cohort sau chiến dịch dưới 30% (13%); chưa có 2 cohort liên tiếp dưới ngưỡng, và cỡ mẫu chưa được cung cấp. Luật 2 là luật kế tiếp cần theo dõi nếu có thêm cohort đủ cỡ mẫu.

## Cổng 90 ngày

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 | A1 kích hoạt ngày đầu | ≥40% trên mẫu ≥500 đăng ký | Export event log của cohort mới, có số đăng ký, số hoàn tất biên bản và thời điểm tạo | FIX luồng onboarding; chỉ dùng FIX một lần cho A1 |
| Ngày 60 | R1 retention W6 | ≥35% trên 2 đợt, mỗi đợt ≥300 tài khoản | Cohort report có tử số, mẫu số và biên bản phỏng vấn 10 người rời | PIVOT từ onboarding sang workflow ghi chép nhanh |
| Ngày 90 | G1 người trả tiền cuối tháng | ≥650 người | Báo cáo thanh toán và số tài khoản có gói trả tiền còn hiệu lực ngày cuối tháng | PIVOT kênh tăng trưởng nếu G1 <650; nếu đồng thời G1 <610, R1 <30% và GM1 >6 tháng thì áp dụng KILL criteria |

- KILL CRITERIA: Dừng Keeply vào 14/03/2027 nếu G1 < 610 người, R1 < 30% và GM1 > 6 tháng cùng lúc.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| H1 · Tỷ lệ người dùng nặng | Gắn sự kiện >=4 biên bản/tuần và xuất nhóm người trả tiền | 11/01/2027 |
| AIC · Chi phí AI bình quân | Xuất hóa đơn API theo tháng và ghép với số người trả tiền hoạt động bình quân | 31/01/2027 |
| GM1 · Hoàn vốn CAC | Cần AIC theo tháng và chi phí thu hút khách mới theo cùng cohort | 31/01/2027 |
| G1 · Người trả tiền cuối tháng | Đo thêm 2 chu kỳ tháng; 610 hiện tại chỉ là một điểm dữ liệu, chưa đủ phân biệt dao động với xu hướng | 14/02/2027 |
