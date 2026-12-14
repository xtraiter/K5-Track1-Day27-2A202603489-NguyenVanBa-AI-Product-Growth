# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Bài A · Keeply.

## Ba câu hỏi

- Ai trả tiền: cá nhân tự bấm thanh toán gói tháng 99.000đ; không có công ty hay đối tác ký thay.
- Ai dùng: chính cá nhân đó cài app và ghi biên bản cuộc họp của mình; người dùng miễn phí (3 cuộc họp mỗi tháng) cũng là cá nhân tự cài.
- Chạm người dùng cuối: Không có trung gian, vì Keeply tiếp xúc thẳng người dùng qua app, giữ dữ liệu sử dụng và thương hiệu của mình.

## Câu chốt loại

- Loại: B2C
- Câu chốt: Chúng tôi là B2C vì tiền đến từ chính cá nhân cài app, người trả tiền cũng là người dùng, và chúng tôi chạm họ trực tiếp qua app Keeply không qua trung gian.

## Bộ chỉ số của mô hình: đo được hay chưa

Lưu ý: tôi không có slide "Bộ chỉ số B2C / B2B / B2B2C" trong deck Day 27 khi làm bài. Bảng dưới là bộ B2C tự tổng hợp từ tài liệu lab và Khối 1, không phải bản chép từ deck.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Kích hoạt ngày đầu (ghi xong một biên bản) | Đo được hôm nay | Bảng sự kiện app: đăng ký và hoàn tất biên bản |
| Đường giữ chân theo đợt tuần | Đo được hôm nay | Bảng sự kiện app, nhóm theo tuần đăng ký |
| Chuyển đổi sang trả tiền | Đo được hôm nay | Cổng thanh toán ghép với bảng tài khoản |
| Chi phí AI mỗi người trả tiền và nhóm 10% dùng nặng | Đo được hôm nay | Khối 1; hoá đơn nhà cung cấp mô hình ghép log theo tài khoản |
| Chi phí AI người dùng miễn phí | Đo được hôm nay | Khối 1: 2.500đ/người/tháng |
| CAC trả tiền | Đo được hôm nay | Khối 1: 420.000đ; hệ thống quảng cáo |
| Gia hạn lần đầu của gói tháng | Chưa đo được, làm được trong 2 tuần | Dựng báo cáo gia hạn từ cổng thanh toán; số đầu tiên khoảng 31/01/2027 khi đợt đầu đến kỳ |
| Rời bỏ hằng tháng của người trả tiền | Chưa đo được, làm được trong 2 tuần | Gắn sự kiện huỷ / không gia hạn; số đầu tiên khoảng 28/02/2027 sau 2 kỳ thanh toán |
| Chi phí AI toàn bộ trên doanh thu | Đo được hôm nay | Hoá đơn nhà cung cấp mô hình và cổng thanh toán |
| Hoàn vốn CAC | Đo được hôm nay | CAC từ Khối 1 và lãi gộp sau chi phí AI |
| LTV thực tế | Chưa đo được, làm được trong 2 tuần | Báo cáo dựng được ngay nhưng giá trị chỉ đáng tin sau nhiều kỳ rời bỏ |
| Lý do người dùng rời bỏ | Chưa biết cách đo | Người bỏ app hiếm khi trả lời khảo sát; chưa biết cách lấy mẫu không lệch |
