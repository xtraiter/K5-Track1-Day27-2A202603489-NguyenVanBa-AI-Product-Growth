# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Ngưỡng lấy từ [3-thresholds.md](3-thresholds.md).

## Luật 1 · L1 ⏹
- NẾU: L1 < 91,8%
- TRONG: 1 đợt đăng ký, đoạn W4 → W6
- VÀ: đợt có ≥ 500 người
- THÌ: dừng mọi quảng cáo đang chạy cùng kênh và cùng mẫu đã mang đợt đó về và gọi 15 người của đợt đã ngừng ghi biên bản
- KHÔNG THÌ: không đổ thêm quảng cáo để bù số người rơi

## Luật 2 · O2 ⏹
- NẾU: O2 > 52,2%
- TRONG: 30 ngày gần nhất
- VÀ: có ≥ 200 người trả tiền
- THÌ: cắt gói miễn phí từ 3 xuống 2 cuộc họp mỗi tháng cho một nửa tài khoản mới, so với nửa còn lại, đọc kết quả sau 35 ngày và nếu guardrail đạt thì áp cho mọi tài khoản miễn phí
- KHÔNG THÌ: không hạ chất lượng biên bản của người trả tiền và không tăng quảng cáo để doanh thu che tỷ lệ

## Luật 3 · L3
- NẾU: L3 > 99.000đ
- TRONG: 2 cửa sổ 30 ngày liên tiếp
- VÀ: nhóm top 10% có ≥ 50 người
- THÌ: giới hạn số phút trong gói 99.000đ và tách gói riêng cho người dùng nhiều, báo trước 30 ngày
- KHÔNG THÌ: không âm thầm khoá tính năng và không tăng giá cho toàn bộ người dùng

## Luật 4 · O1
- NẾU: O1 < 2,1%
- TRONG: 2 đợt đăng ký liên tiếp
- VÀ: mỗi đợt ≥ 1.000 người
- THÌ: đóng băng việc làm tính năng mới 2 tuần và đặt paywall ở cuộc họp thứ 2 cho một nửa người mới
- KHÔNG THÌ: không giảm giá gói để mua tỷ lệ chuyển đổi

## Luật 5 · G2 ⏹
- NẾU: G2 > 8,9 tháng
- TRONG: 30 ngày gần nhất
- VÀ: có ≥ 200 người trả tiền
- THÌ: dừng tăng ngân sách và tắt từng kênh quảng cáo có hoàn vốn trên 8,9 tháng
- KHÔNG THÌ: không làm đẹp CAC bằng cách tính người dùng miễn phí là khách đã mua

## Guardrail

- Khi cắt gói miễn phí hoặc đổi paywall (đẩy O2 xuống, O1 lên), tỷ lệ tài khoản mới còn ghi biên bản ở W4 của nhóm thử không được thấp hơn nhóm đối chứng quá 3 điểm %; giảm quá thì bỏ thay đổi đó, dù O1 hoặc O2 đẹp hơn.
