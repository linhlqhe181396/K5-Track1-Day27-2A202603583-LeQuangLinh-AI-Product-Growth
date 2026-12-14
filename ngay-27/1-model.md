# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Cá nhân tải Keeply và tự thanh toán gói 99.000đ/tháng.
- Ai dùng: Chính người trả tiền mở app, ghi cuộc họp và xem biên bản hằng tuần.
- Chạm người dùng cuối: Không có bên trung gian; Keeply chạm trực tiếp người dùng qua ứng dụng trên thiết bị của họ.

## Câu chốt loại

- Loại: B2C
- Câu chốt: Chúng tôi là B2C vì cá nhân tự trả gói và chính họ dùng Keeply hằng tuần, không có nhà trung gian chặn dữ liệu hoặc thương hiệu.

## Bộ chỉ số của mô hình: đo được hay chưa

Chép **mọi** chỉ số trong slide "Bộ chỉ số B2C / B2B / B2B2C" của deck Day 27 (trên LMS), đúng bộ của loại bạn vừa chốt. Thêm dòng nếu cần. Cột "Trạng thái" chỉ dùng một trong ba cụm:

- `Đo được hôm nay`: cột 3 ghi số nằm ở đâu (bảng nào, báo cáo nào, Khối 1 hay Khối 2);
- `Chưa đo được, làm được trong 2 tuần`: cột 3 ghi cần gì;
- `Chưa biết cách đo`: cột 3 ghi vì sao. Ô này ghi thật, không giấu.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Activation tuần đầu | Đo được hôm nay | Khối 2: 4.080 người có biên bản ngay ngày đầu / 12.000 đăng ký |
| Retention tuần 6 | Đo được hôm nay | Khối 2: bảng cohort, tỷ lệ còn dùng của mỗi đợt ở W6 |
| Tỷ lệ dùng thử → trả tiền | Đo được hôm nay | Khối 2: 5,1% |
| Nhóm dùng nặng | Chưa đo được, làm được trong 2 tuần | Cần gắn sự kiện ghi ít nhất 4 biên bản/tuần và báo cáo theo tài khoản |
| Người dùng hoạt động hàng tuần | Chưa đo được, làm được trong 2 tuần | Cần dữ liệu 7 ngày và sự kiện giữ chuỗi dùng |
| CAC | Đo được hôm nay | Khối 1: 420.000đ/người trả tiền |
| LTV/CAC | Chưa đo được, làm được trong 2 tuần | Cần cohort theo tháng để tính thời gian giữ chân; có thể suy ngược từ Khối 1 |
| Hoàn vốn CAC | Chưa đo được, làm được trong 2 tuần | Cần số lãi gộp tháng và báo cáo CAC theo đợt |
| Chi phí AI mỗi người trả tiền | Đo được hôm nay | Khối 1: 28.000đ/tháng trung bình; 85.000đ cho 10% dùng nặng |
