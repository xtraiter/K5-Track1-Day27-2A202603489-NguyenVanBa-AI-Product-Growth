# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). Số đầu vào lấy từ Khối 1 bài A: giá 99.000đ · chi phí AI 28.000đ/người trả tiền/tháng · top 10% 85.000đ · miễn phí 2.500đ · CAC 420.000đ · mục tiêu LTV/CAC ≥ 3, hoàn vốn ≤ 6 tháng.

Nguồn NGÀNH là báo cáo RevenueCat State of Subscription Apps 2026 (https://www.revenuecat.com/state-of-subscription-apps) và bài nghiên cứu giữ chân app AI (https://www.revenuecat.com/blog/growth/ai-app-retention-study), tra trực tiếp trên web, không lấy từ deck Day 27.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Độ phẳng W6/W4 | ≥ 97,4% | 91,8 – <97,4% | < 91,8% | TỰ TÍNH: xem phép tính L1 | Xanh giữ được LTV/CAC ≥ 3, còn dưới mức đỏ thì khách ở lại quá ngắn để LTV bằng CAC. |
| L2 | Kích hoạt ngày đầu | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 15/12/2026, dự kiến có mốc ngày 15/02/2027 | Không tìm được benchmark đúng định nghĩa này và Khối 1 không đủ số để suy ra. |
| L3 | Chi phí AI top 10% | ≤ 51.700đ | >51.700 – 99.000đ | > 99.000đ | TỰ TÍNH: xem phép tính L3 | Trên giá gói thì mỗi người dùng nặng làm lỗ tiền mặt ngay trong tháng. |
| O1 | Chuyển đổi D35 | ≥ 5,6% | 2,1 – <5,6% | < 2,1% | NGÀNH: RevenueCat 2026 (freemium median D35 2,1%; top quartile Bắc Mỹ 5,6%) · kiểm tra 14/12/2026 | Thấp hơn trung vị freemium là tụt lại phía sau, còn đích xanh cố ý đặt căng ở mốc top quartile Bắc Mỹ (không phải số riêng của freemium); benchmark đo từ lượt tải, chỉ số này đo từ đăng ký. |
| O2 | Chi phí AI / doanh thu | ≤ 29,3% | >29,3 – 52,2% | > 52,2% | TỰ TÍNH: xem phép tính O2 | Xanh đủ hoàn vốn trong 6 tháng, đỏ là LTV/CAC dưới 2 ngay cả khi rời bỏ đạt mục tiêu. |
| O3 | Gia hạn lần đầu | ≥ 57,9% | 30,2 – <57,9% | < 30,2% | NGÀNH: RevenueCat 2026, app AI nhóm giữ chân cao 57,9% và thấp 30,2% · kiểm tra 14/12/2026 | Hai mốc này tách nhóm app AI giữ được khách khỏi nhóm rò rỉ. |
| G1 | Rời bỏ hằng tháng | ≤ 5,6% | >5,6 – 8,5% | > 8,5% | TỰ TÍNH: xem phép tính G1 | Đây là tỷ lệ rời bỏ tối đa để LTV/CAC đạt 3 (xanh) hoặc ít nhất 2 (vàng). |
| G2 | Hoàn vốn CAC | ≤ 6 tháng | >6 – 8,9 tháng | > 8,9 tháng | TỰ TÍNH: xem phép tính G2 | Xanh là mục tiêu công ty, đỏ là mức mà LTV/CAC không còn đạt nổi 2. |

## Phép tính TỰ TÍNH

Giả định chung: phí cửa hàng ứng dụng và phí thanh toán tính bằng 0 vì Khối 1 không cho số.

Cách hai nhóm đèn khớp nhau: G1 và L1 tính trên lãi gộp của người trả tiền (71.000đ), còn chi phí người dùng miễn phí do O2 và G2 canh riêng, mỗi đèn chỉ canh một nguyên nhân. Hai nhóm khớp nhau khi O2 xanh: tổng chi phí AI ≤ 29.000đ cho mỗi người trả tiền → lãi gộp ≥ 70.000đ → rời bỏ tối đa để LTV/CAC ≥ 3 là 70.000 ÷ 1.260.000 ≈ 5,6%, đúng bằng ngưỡng xanh của G1. Vì vậy G1 và L1 chỉ được đọc là an toàn khi O2 xanh; O2 đỏ thì xử lý theo Luật 2 trước, dù G1 còn xanh.

### G1

- Lãi gộp mỗi người trả tiền mỗi tháng = 99.000 − 28.000 = 71.000đ
- LTV/CAC ≥ 3 → LTV ≥ 3 × 420.000 = 1.260.000đ
- Số tháng ở lại tối thiểu = 1.260.000 ÷ 71.000 ≈ 17,75
- Rời bỏ tối đa = 1 ÷ 17,75 ≈ 5,6%/tháng
- Mức LTV/CAC = 2: rời bỏ = 71.000 ÷ 840.000 ≈ 8,5%/tháng

### L1

- Quy đổi 2 tuần (W4 → W6) sang tháng = 14 ÷ 30,4 ≈ 0,46
- Xanh: (1 − 0,056)^0,46 ≈ 97,4%
- Đỏ: LTV = CAC khi số tháng ở lại = 420.000 ÷ 71.000 ≈ 5,92 → rời bỏ = 1 ÷ 5,92 ≈ 16,9% → (1 − 0,169)^0,46 ≈ 91,8%
- Giả định: đường giữ chân của mọi người đăng ký được dùng làm số thay thế sớm cho người trả tiền. Vì là số thay thế nên mức đỏ đặt ở điểm hoà vốn (LTV = CAC), không đặt ở mức LTV/CAC = 2.

### L3

- Giữ LTV/CAC = 2 ở rời bỏ 5,63% cần lãi gộp = 2 × 420.000 × 0,0563 ≈ 47.300đ
- Xanh: chi phí AI ≤ 99.000 − 47.300 = 51.700đ
- Đỏ: lãi gộp âm khi chi phí AI > 99.000 − 0 = 99.000đ

### O2

- Xanh: hoàn vốn ≤ 6 tháng cần lãi gộp ≥ 420.000 ÷ 6 = 70.000đ → chi phí AI ≤ 99.000 − 70.000 = 29.000đ → 29.000 ÷ 99.000 ≈ 29,3%
- Vàng / đỏ: lãi gộp ≥ 47.300đ (xem L3) → chi phí AI ≤ 51.700đ → 51.700 ÷ 99.000 ≈ 52,2%

### G2

- Xanh: mục tiêu Khối 1, 420.000 ÷ 70.000 = 6 tháng
- Đỏ: lãi gộp 47.300đ → 420.000 ÷ 47.300 ≈ 8,9 tháng
