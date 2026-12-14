# Nhật ký hỗ trợ AI

Công cụ: Claude Code. AI soạn toàn bộ bản nháp 5 trạm theo yêu cầu "hoàn thành bài lab"; người nộp không tự viết trước. Cột thứ ba chỉ ghi những kiểm tra đã thực sự làm.

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Chọn bài A, chốt B2C, viết bảng bộ chỉ số | AI | Đối chiếu đề bài A. Không có deck Day 27 nên bảng không phải bản chép từ deck |
| Chọn 8 chỉ số, viết thẻ đèn | AI | Script kiem_nop_bai.py kiểm hình thức. AI loại NPS vì không viết được predicts, loại MRR vì là chỉ số kết quả không lái được |
| Tra benchmark NGÀNH | AI | Chỉ nhận số đọc được nguyên văn trên trang RevenueCat. Từ chối trung vị D35 toàn ngành 2,0% (chỉ có trong bản tóm tắt) và con số 8,5% (là tỷ lệ bắt đầu dùng thử, không phải dùng thử sang trả tiền) |
| Tính ngưỡng TỰ TÍNH | AI | AI suy từ Khối 1, sau đó chạy lại toàn bộ bằng Python, các số khớp. Phí cửa hàng ứng dụng tính bằng 0 vì Khối 1 không cho |
| Thứ tự ngưỡng trước số tháng đầu | AI | Giới hạn cần khai: AI đã đọc Khối 2 (docs/08) cùng lúc với toàn bộ tài liệu trước khi đặt ngưỡng. Commit ngưỡng nằm trước commit tô màu, nhưng đây không phải đặt ngưỡng mù. Ngưỡng suy từ Khối 1 và benchmark, có phép tính để kiểm lại |
| Viết 5 luật, cổng, dashboard | AI | Script kiểm đủ vế. Chưa chạy vòng phản biện độc lập |
| Duyệt toàn bộ bài | Tôi | Tôi đã đọc và duyệt cả bài trước khi nộp |
| Chỉnh sau khi duyệt: cổng ngày 60, giả định của O1, cách O2 khớp với G1 và L1 | Tôi yêu cầu, AI sửa | Script kiem_nop_bai.py chạy lại; các mức xanh / vàng / đỏ giữ nguyên |
