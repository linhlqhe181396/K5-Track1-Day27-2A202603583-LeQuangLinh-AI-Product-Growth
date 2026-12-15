# Nhật ký hỗ trợ AI

Ghi việc nào AI làm, việc nào bạn làm, và bạn kiểm lại thế nào. Ghi cả gợi ý của AI mà bạn **từ chối** và vì sao. Không trừ điểm vì dùng AI nhiều; chỉ trừ khi khai thiếu, hoặc không kiểm lại. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-tram-5-cong-va-dashboard.md#ai-log).

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Chọn mô hình và soạn bản nháp metrics/rules/dashboard | AI soạn theo lựa chọn A · Keeply; người nộp cung cấp thông tin cá nhân và chọn bài | Đối chiếu các số đã dùng với docs/02 và docs/08; theo yêu cầu người nộp, không thực hiện đối chiếu thêm với slide Day 27 trên LMS |
| Tính ngưỡng chi phí AI, hoàn vốn CAC và số người trả tiền | AI tính; người nộp cần tự kiểm | Tính lại từ Khối 1: 420.000÷6=70.000đ lãi gộp/tháng; 99.000-70.000=29.000đ chi phí AI tối đa. Bỏ phép tính ban đầu 33.700đ vì giả định 28.000đ là mức của 90% còn lại không có căn cứ; G1=610 chỉ có một điểm, không tự suy ra ngưỡng 650. Đã ghi rõ việc sửa ngưỡng sau khi dashboard màu và cập nhật lại dashboard theo ngưỡng đúng; giữ lịch sử để coach kiểm tra |
| Gợi ý ban đầu về luật và màu dashboard | AI đề xuất; người nộp cần rà lại | Sửa “Luật 2 chạy ngay”: chỉ 1/3 cohort dưới 30%, chưa có hai cohort liên tiếp; cỡ mẫu từng cohort không được nêu nên chưa thể xác nhận điều kiện ≥300. Không tự suy ra mẫu số 100 từ tỷ lệ 13% và 49%. W1=49% là VÀNG theo ngưỡng 45-54,9%; AIC và GM1 để XÁM vì Khối 2 không có số tháng đầu |
| Kiểm tra hình thức | AI chạy scripts/kiem_nop_bai.py | Script báo các trường/cổng/luật đủ cấu trúc; người nộp vẫn cần xác nhận lập luận và tự kiểm số trước khi nộp |
