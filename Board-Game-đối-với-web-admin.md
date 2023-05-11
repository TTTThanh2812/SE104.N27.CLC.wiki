# Board game đăng ký giữ chỗ thuê:
* Là một danh sách các board game được khách hàng đăng ký giữ chỗ để thuê. 
  
  | STT | MSKH | SĐT | Boardgame | Phiên bản | MSBG | Số ngày thuê | Giá thuê | Giá cọc | Giờ tới hạn |
  |-----|------|-----|-----------|-----------|------|--------------|----------|---------|-------------|
  | 1 | 12345678 | 0123456789 | Ma sói | Mở rộng | 23125919 | 3 ngày | 100.000 VND | 50.000 VND | 10:30 AM| 
  | 2| 12345679 | 0123456798 | Ma sói | Cơ bản | 23125045 | 2 ngày | 50.000 VND | 25.000 VND | 12:45 PM| 
  | 3| 12345698 | 0123546789 | Uno | Mattel | 12546723 | 7 ngày | 200.000 VND | 100.000 VND | 4:15 PM| 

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

  | STT | MSKH | SĐT | Boardgame | Phiên bản | MSBG | Số ngày thuê | Giá thuê | Giá cọc | Ngày tới hạn |
  |-----|------|-----|-----------|-----------|------|--------------|----------|---------|--------------|
  | 1 | 12345678 | 0123456789 | Ma sói | Mở rộng | 23125919 | 3 ngày | 100.000 VND | 50.000 VND | 14/05/2023 | 
  | 2| 12345679 | 0123456798 | Ma sói | Cơ bản | 23125045 | 2 ngày | 50.000 VND | 25.000 VND | 13/05/2023 | 
  | 3| 12345698 | 0123546789 | Uno | Mattel | 12546723 | 7 ngày | 200.000 VND | 100.000 VND | 18/05/2023 | 

  * Với khách hàng có một **MSHK** và **SĐT**
  * Với boardgame hiển thị ra **Tên boardgame**, **Phiên bản**, **MSBG** (giả sử mỗi boardgame chỉ thuộc 1 thể loại duy nhất)
  * Số ngày cần thuê boardgame 
  * Giá thuê và giá cọc được tính dựa trên số ngày thuê
  * Ngày tới hạn.
    * Là ngày phải trả lại bộ boardgame được tính dựa trên ngày thuê + số ngày cần thuê

![image](https://github.com/TTTThanh2812/SE104.N27.CLC/assets/83121577/895f4b6a-f181-429e-8123-f7135c332149)

# Board game tới hạn trả:
* Là danh sách các board game cần được trả theo ngày

  | STT | MSKH | SĐT | Boardgame | Phiên bản | MSBG | Số ngày thuê | Giá thuê | Giá cọc | Ngày cho thuê |
  |-----|------|-----|-----------|-----------|------|--------------|----------|---------|--------------|
  | 1 | 12345678 | 0123456789 | Ma sói | Mở rộng | 23125919 | 3 ngày | 100.000 VND | 50.000 VND | 14/05/2023 | 
  | 2| 12345679 | 0123456798 | Ma sói | Cơ bản | 23125045 | 2 ngày | 50.000 VND | 25.000 VND | 13/05/2023 | 
  | 3| 12345698 | 0123546789 | Uno | Mattel | 12546723 | 7 ngày | 200.000 VND | 100.000 VND | 18/05/2023 | 

  * Với khách hàng có một **MSHK** và **SĐT**
  * Với boardgame hiển thị ra **Tên boardgame**, **Phiên bản**, **MSBG** (giả sử mỗi boardgame chỉ thuộc 1 thể loại duy nhất)
  * Số ngày cần thuê boardgame 
  * Giá thuê và giá cọc được tính dựa trên số ngày thuê
  * Ngày cho thuê.
    * Là ngày cho thuê bộ boardgame được tính dựa trên ngày trả thuê - số ngày cần thuê

![image](https://github.com/TTTThanh2812/SE104.N27.CLC/assets/83121577/fb4daf7c-fde4-4f7d-85c3-62507b2c2432)


# Tất cả Board game:
* Là danh sách số lượng các thể loại đã cho thuê/ còn lại

  | STT | Thể loại | Đã cho thuê| Còn lại|
  |-----|----------|------------|--------|
  | 1 | Xúc sắc | 12 | 9 | 
  | 2| Ẩn vai trò | 2 | 10 | 
  | 3| Thẻ bài | 10 | 6 | 

* Sau khi click vào từng thể loại -> ta có danh sách số lượng các boardgame theo thể loại đã cho thuê/ còn lại

  | STT | Thể loại | Board game| Đã cho thuê| Còn lại |
  |-----|----------|-----------|------------|---------|
  | 1 | Thẻ bài | Uno | 7 | 2 |
  | 2| Thẻ bài | Mèo nổ | 2 | 1 |
  | 3| Thẻ bài | Bài tây | 1 | 3 | 

* Sau khi click vào từng Board game -> ta có danh sách số lượng các boardgame / phiên bản theo thể loại đã cho thuê/ còn lại

  | STT | Thể loại | Board game| Phiên bản | Đã cho thuê| Còn lại |
  |-----|----------|-----------|-----------|------------|---------|
  | 1 | Thẻ bài | Uno | Mattel | 3 | 0 |
  | 2| Thẻ bài | Uno | Battle | 2 | 1 |
  | 3| Thẻ bài | Uno | Storm | 2 | 1 | 

* Sau khi click vào từng Phiên bản -> ta có danh sách số lượng các boardgame / phiên bản theo thể loại đã cho thuê/ còn lại

  | STT | Thể loại | Board game| Phiên bản | MSBG | Tình trạng | Ghi chú |
  |-----|----------|-----------|-----------|------|------------|---------|
  | 1 | Thẻ bài | Uno | Mattel | 12546723 | Đang cho thuê | Không |
  | 2 | Thẻ bài | Uno | Mattel | 12546734 | Đang trong kho | Không |
  | 3 | Thẻ bài | Uno | Mattel | 12546712 | Đang trong kho | Thiếu bài | 