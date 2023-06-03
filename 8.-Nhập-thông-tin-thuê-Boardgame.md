 - Khi người dùng nhấn nút ![Group 172](https://github.com/TTTThanh2812/SE104.N27.CLC/assets/115882420/930c5e3a-2268-4c66-a04c-f7a5de04f2af) thông tin thuê [Nhập thông tin thuê](https://github.com/TTTThanh2812/SE104.N27.CLC/wiki/Nh%E1%BA%ADp-th%C3%B4ng-tin-thu%C3%AA-Boardgame)

## Nhập thông tin thuê
![z4357180305081_e276167a9273c5876df2406fe286f91a](https://github.com/TTTThanh2812/SE104.N27.CLC/assets/83121577/e5ef3053-ecc1-4f3f-87a2-16cc3ff55c9b)

 - Chọn ngày thuê trên lịch
![Calendar](https://github.com/TTTThanh2812/SE104.N27.CLC/assets/115882420/bb59fa54-ba1f-4044-96b3-3d8e2a98e54a)
Ngày thuê không thể là ngày ở quá khứ. Ngày thuê có thể chọn từ thời gian thực đến khi hết hạn đặt chỗ.
 - Chọn số ngày thuê ( ngày thuê không vượt quá 60 ngày) - chỉ được nhập số nguyên dương lớn hơn 0

## Hiển thị thông tin khách hàng cần trả
![z4357180305010_c06fc52f213fead0ae0e1eaf772cc191](https://github.com/TTTThanh2812/SE104.N27.CLC/assets/115882420/dc3e9b46-a78c-4c43-8569-f82205772787)

(Sau khi người dùng nhập thông tin thuê, màn hình hiển thị ngày trả, tiền thuê, tiền cọc, tổng cộng)
(Nếu thông tin nhập không đầy đủ yêu cầu nhập lại)
 - Ngày trả: dựa trên số ngày thuê, ngày thuê, hiển thị ngày trả
 - Tiền thuê game: Số tiền phải trả để thuê bộ game đã được chọn.
 - Tiền cọc: Khách hàng sẽ nhận lại tiền cọc sau khi hoàn trả lại boardgame.
 - Giá tiền cọc: tùy vào giá của mỗi loại boardgame và tình trạng của chúng (mới, cũ, rách, …)
 - Giá thuê được tính theo ngày, khi thuê nhiều ngày sẽ có giá ưu đãi hơn

## Xác nhận thông tin và điều khoản thuê boardgame
![z4357180301530_88815670a871cba8c1017d779a6fc6b1](https://github.com/TTTThanh2812/SE104.N27.CLC/assets/115882420/5730e2ab-d2e4-4bd1-951b-3b75cbf2bdae)

 - Mỗi lần thuê chỉ thuê duy nhất được 1 boardgame.
 - Thời gian giữ chỗ tối đa là 12 tiếng tính từ khi đặt chỗ thành công.
 - Tiền thuê game sẽ bằng tổng tiền thuê và tiền cọc của các bộ game được chọn.
 - Số ngày có thể thuê tối đa là 60 ngày.
 - Phải trả lại boardgame theo đúng thời hạn (nếu trễ nộp thêm ?k /ngày).
 - Phải trả lại nguyên vẹn như khi được giao (nếu hư, mất nộp thêm ?k/chi tiết).
(Tiền phạt sẽ tuỳ vào từng board game)
(Khách hàng đánh dấu tick ![z4357181200576_24a6a2fa71938261522829baec12dab0](https://github.com/TTTThanh2812/SE104.N27.CLC/assets/115882420/18ca29fb-4a76-4e27-b9d7-8c47cfe1b41a) xác nhận "Tôi đã đọc và đồng ý với thông tin và điều khoản trên")
(Nếu khách hàng không xác nhận thông tin sẽ không được thuê board game)


## Button "Huỷ"  
![Group 128](https://github.com/TTTThanh2812/SE104.N27.CLC/assets/115882420/f2cc5d43-3202-4fa7-92a7-a3e0e2133215)

 - Cho phép khách hàng huỷ quy trình thuê, trở lại trang [Thông tin từng Boardgame](https://github.com/TTTThanh2812/SE104.N27.CLC/wiki/Th%C3%B4ng-tin-t%E1%BB%ABng-Boardgame)

## Button "Xong" 
![Group 127](https://github.com/TTTThanh2812/SE104.N27.CLC/assets/115882420/74756ef0-b1f4-4739-8975-a7050529113e)

 - Nếu thông tin đầy đủ và không vi phạm quy tắc "Bạn đang thuê 1 boardgame khác nên không thể đặt chỗ boardgame mới được (thời gian còn lại của boardgame cũ > 12 tiếng)", hiển thị thuê thành công. Sau đó, trở lại trang [Thông tin từng Boardgame](https://github.com/TTTThanh2812/SE104.N27.CLC/wiki/Th%C3%B4ng-tin-t%E1%BB%ABng-Boardgame)

![Group 173](https://github.com/TTTThanh2812/SE104.N27.CLC/assets/115882420/4b01208a-0777-4480-b88f-a256e62b482a)

 - Nếu vi phạm quy tắc "Bạn đang thuê 1 boardgame khác nên không thể đặt chỗ boardgame mới được (thời gian còn lại của boardgame cũ > 12 tiếng)", hiển thị thuê không thành công. Sau đó, trở lại [Nhập thông tin thuê Boardgame](https://github.com/TTTThanh2812/SE104.N27.CLC/wiki/Nh%E1%BA%ADp-th%C3%B4ng-tin-thu%C3%AA-Boardgame)
 - Nếu chưa nhập đầy đủ thông tin cá nhân, hiển thị thuê không thành công. Sau đó, trở lại [Thông tin khách hàng](https://github.com/TTTThanh2812/SE104.N27.CLC/wiki/Th%C3%B4ng-tin-ng%C6%B0%E1%BB%9Di-d%C3%B9ng)

![Group 174](https://github.com/TTTThanh2812/SE104.N27.CLC/assets/115882420/99a96469-6645-4291-9d18-a3950f298911)


![Group 181](https://github.com/TTTThanh2812/SE104.N27.CLC/assets/83121577/ce718f96-b965-4cf7-8e58-92dd7f963bb8)

