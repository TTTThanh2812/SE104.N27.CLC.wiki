![Group 181](https://github.com/TTTThanh2812/SE104.N27.CLC/assets/115882420/d88195dd-c4a3-47ef-9bb9-567a9f1d29ef)
## Nhập thông tin thuê
 - Chọn phiên bản
 - Chọn ngày thuê trên lịch
![Calendar](https://github.com/TTTThanh2812/SE104.N27.CLC/assets/115882420/bb59fa54-ba1f-4044-96b3-3d8e2a98e54a)
 - Chọn số ngày thuê ( ngày thuê không vượt quá 60 ngày)

## Hiển thị thông tin khách hàng cần trả
(Sau khi người dùng nhập thông tin thuê, màn hình hiển thị ngày trả, tiền thuê, tiền cọc, tổng cộng)
(Nếu thông tinn nhập không đầy đủ yêu cầu nhập lại)
 - Ngày trả: dựa trên số ngày thuê, ngày thuê, hiển thị ngày trả
 - Tiền thuê game: Số tiền phải trả để thuê bộ game đã được chọn.
 - Tiền cọc: Bạn sẽ nhận lại tiền cọc sau khi hoàn trả lại boardgame.
 - Giá tiền cọc: tùy vào giá của mỗi loại boardgame và tình trạng của chúng (mới, cũ, rách, …)
 - Giá thuê được tính theo ngày, khi thuê nhiều ngày sẽ có giá ưu đãi hơn

## Xác nhận thông tin và điều khoản thuê boardgame
 - Mỗi lần thuê chỉ thuê duy nhất được 1 boardgame.
 - Thời gian giữ chỗ tối đa là 12 tiếng tính từ khi đặt chỗ thành công.
 - Tiền thuê game sẽ bằng tổng tiền thuê và tiền cọc của các bộ game được chọn.
 - Số ngày có thể thuê tối đa là 60 ngày.
 - Phải trả lại boardgame theo đúng thời hạn (nếu trễ nộp thêm ?k /ngày).
 - Phải trả lại nguyên vẹn như khi được giao (nếu hư, mất nộp thêm ?k/chi tiết).
(Tiền phạt sẽ tuỳ vào từng board game)
(Khách hàng đánh dấu tick xác nhận "Tôi đã đọc và đồng ý với thông tin và điều khoản trên")
(Nếu khách hàng không xác nhận thông tin sẽ không được thuê board game)

## Button "Huỷ"
 - Cho phép khách hàng huỷ quy trình thuê, trở lại trang thông tin từng boardgame

## Button "Xong"
 - Nếu thông tin đầy đủ và không vi phạm quy tắc "Bạn đang thuê 1 boardgame khác nên không thể đặt chỗ boardgame mới được (thời gian còn lại của boardgame cũ > 12 tiếng)", hiển thị thuê thành công.
![Group 173](https://github.com/TTTThanh2812/SE104.N27.CLC/assets/115882420/4b01208a-0777-4480-b88f-a256e62b482a)
 - Nếu vi phạm quy tắc "Bạn đang thuê 1 boardgame khác nên không thể đặt chỗ boardgame mới được (thời gian còn lại của boardgame cũ > 12 tiếng)", hiển thị thuê không thành công.
![Group 174](https://github.com/TTTThanh2812/SE104.N27.CLC/assets/115882420/99a96469-6645-4291-9d18-a3950f298911)


