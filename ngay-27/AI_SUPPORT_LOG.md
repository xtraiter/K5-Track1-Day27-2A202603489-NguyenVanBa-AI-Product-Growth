# Nhật ký hỗ trợ AI

Công cụ: Claude Code (model Claude Sonnet 5.5). AI soạn toàn bộ bài theo yêu cầu "hoàn thành bài lab"; tôi không tự viết bản nháp trước. Phần của tôi là giao việc, duyệt bài và yêu cầu chỉnh sửa.

## Ai làm gì, kiểm lại thế nào

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Chọn bài A, chốt B2C, bảng bộ chỉ số | AI | Đối chiếu Khối 1 và đề bài A. Chưa đối chiếu được với deck Day 27 vì không có deck |
| 8 chỉ số, thẻ đèn, phân tầng | AI | Script kiem_nop_bai.py; agent AI thứ hai soi định nghĩa, sửa L1 (chốt tuần lịch) và O2 (chốt cửa sổ 30 ngày) |
| Tra benchmark NGÀNH | AI | Đọc trang RevenueCat State of Subscription Apps 2026 và bài giữ chân app AI, ngày 14/12/2026 |
| Tính ngưỡng TỰ TÍNH (L1, L3, O2, G1, G2) | AI | Chạy lại toàn bộ bằng Python: 5,63% · 8,45% · 97,4% · 91,8% · 51.667đ · 29,3% · 52,2% · 8,87 tháng, khớp bài |
| Tính số tháng đầu và tô màu | AI | Chạy lại bằng Python: 65% · 34% · 5,1% · 65,5% · 12,3 tháng |
| 5 luật, guardrail, 3 cổng, kill criteria | AI | Script kiểm đủ vế; agent AI thứ hai red-team theo docs/06 và chấm thử theo RUBRIC |
| Đọc và duyệt cả bài | Tôi | Tôi đã đọc và duyệt trước khi nộp |
| Không để bài chỉ tự nhận hạn chế về chi phí người miễn phí | Tôi yêu cầu, AI sửa | Thay bằng phép tính: O2 xanh → lãi gộp ≥ 70.000đ → rời bỏ tối đa ≈ 5,6%, khớp G1 |
| Sửa cổng ngày 60, ghi giả định O1 | Tôi yêu cầu, AI sửa | Đợt tuần 28/12 chưa đủ W6 trước 12/02 nên đổi sang tuần 21/12; 610 ÷ 12.000 ≈ 5,1% |

## Gợi ý của AI bị từ chối hoặc bị sửa, và vì sao

| Gợi ý | Ai quyết | Vì sao |
|---|---|---|
| Ghi thêm một câu "hạn chế" dưới ngưỡng G1, L1 | Tôi từ chối | Tôi muốn bài giải thích được cách các đèn khớp nhau, không chỉ nêu chỗ yếu |
| Dùng trung vị D35 toàn ngành 2,0% | AI từ chối | Chỉ thấy trong bản tóm tắt, không đọc được nguyên văn trên trang |
| Dùng 8,5% làm benchmark dùng thử sang trả tiền của app AI | AI từ chối | Trang ghi đó là tỷ lệ bắt đầu dùng thử, một chỉ số khác |
| Đưa top quartile freemium 4,5% vào lý do O1 (agent chấm thử gợi ý) | AI từ chối | Lần tra trước không đọc được nguyên văn số này |

## Sửa sau vòng chấm thử của agent AI thứ hai

| Sửa | Vì sao |
|---|---|
| L3 từ VÀNG sang XÁM, thêm vào "Chưa đo được" | 85.000đ là số Khối 1, không phải số tháng đầu |
| Luật chạy đầu tiên từ Luật 1 sang Luật 2 | Đề không cho cỡ đợt 3 nên Luật 1 chưa chắc đủ mẫu; Luật 2 đủ (610 người trả tiền) |
| Kill criteria bỏ điều kiện L1 | Lệch với cổng ngày 90 |
| Guardrail đổi sang giữ chân W4 so với nhóm đối chứng | Kích hoạt 24 giờ không đổi khi chỉ đổi gói miễn phí hoặc paywall |

Ngưỡng xanh / vàng / đỏ không đổi sau commit ngưỡng. Giới hạn cần khai: AI đã đọc số tháng đầu (docs/08) trước khi đặt ngưỡng, nên đây không phải đặt ngưỡng mù.
