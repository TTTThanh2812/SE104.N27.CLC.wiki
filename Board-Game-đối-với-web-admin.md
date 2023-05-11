# Board game đăng ký giữ chỗ thuê:
* Là một danh sách các board game được khách hàng đăng ký giữ chỗ để thuê. 
  * Với khách hàng có một **MSHK** và **SĐT**
    * **MSKH**: là 1 dãy 8 số ngẫu nhiên
  * Với boardgame hiển thị ra **Tên boardgame**, **Phiên bản**, **MSBG** (giả sử mỗi boardgame chỉ thuộc 1 thể loại duy nhất)
    * **MSBG**: là 1 dãy 8 số (12345678) với
      * 2 chữ số đầu tiên (12): là mã thể loại của boardgame 
      * 2 chữ số tiếp theo (34): là mã tên của boardgame 
      * 2 chữ số tiếp theo (56): là mã phiên bản của boardgame 
      * 2 chữ số cuối cùng (78): là số thứ tự của boardgame 
    * Ví dụ: với boardgame Ma sói thuộc phiên bản mở rộng thuộc thể loại ẩn vai trò
      * thể loại ẩn vai trò có mã thể loại là 23
      * Boardgame Ma sói có mã tên là 12
      * phiên bản mở rộng của boardgame Ma sói có mã phiên bản là 59
      * số thứ tự của boardgame Ma sói thuộc phiên bản mở rộng là 19
      
    => **MSBG** của boardgame Ma sói thuộc phiên bản mở rộng thuộc thể loại ẩn vai trò là 23125919
  * Số ngày cần thuê boardgame 
  * Giá thuê và giá cọc được tính dựa trên số ngày thuê
    * Giá thuê: Là giá để thuê boardgame
    * Giá cọc: 50% giá thuê và được hoàn trả lại sau khi trả boardgame được trả lại
    * Tổng tiền thu = Giá thuê + Giá cọc
  * Giờ giữ chỗ tới hạn.

![image](https://github.com/TTTThanh2812/SE104.N27.CLC/assets/83121577/c49238ec-8cce-4fe3-891e-f6845fc014ff)

# Board game đã cho thuê:
* Là danh sách các board game được cho thuê theo ngày
  * Với khách hàng có một **MSHK** và **SĐT**
  * Với boardgame hiển thị ra **Tên boardgame**, **Phiên bản**, **MSBG** (giả sử mỗi boardgame chỉ thuộc 1 thể loại duy nhất)
  * Số ngày cần thuê boardgame 
  * Giá thuê và giá cọc được tính dựa trên số ngày thuê
  * Ngày tới hạn.
    * Là ngày phải trả lại bộ boardgame được tính dựa trên ngày thuê + số ngày cần thuê

![image](https://github.com/TTTThanh2812/SE104.N27.CLC/assets/83121577/895f4b6a-f181-429e-8123-f7135c332149)

# Board game tới hạn trả:
* Là danh sách các board game cần được trả theo ngày
  * Với khách hàng có một **MSHK** và **SĐT**
  * Với boardgame hiển thị ra **Tên boardgame**, **Phiên bản**, **MSBG** (giả sử mỗi boardgame chỉ thuộc 1 thể loại duy nhất)
  * Số ngày cần thuê boardgame 
  * Giá thuê và giá cọc được tính dựa trên số ngày thuê
  * Ngày cho thuê.
    * Là ngày cho thuê bộ boardgame được tính dựa trên ngày trả thuê - số ngày cần thuê

![image](https://github.com/TTTThanh2812/SE104.N27.CLC/assets/83121577/fb4daf7c-fde4-4f7d-85c3-62507b2c2432)


# Tất cả Board game: