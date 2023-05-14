# 1. Board game đăng ký đặt chỗ thuê
Là một danh sách các board game được khách hàng đã đặt chỗ để thuê được trình bày danh sách có thể cuộn và click MSKH để kiểm tra từng đăng ký đặt chỗ:
* Thông tin khách hàng: Bao gồm MSKH, tên khách hàng, địa chỉ email, số điện thoại, v.v.
* Ngày và giờ đặt chỗ: Hiển thị ngày và giờ khách hàng đã đặt chỗ.
* Boardgame được đặt chỗ: Tên boardgame mà khách hàng đã đặt chỗ.
* Số ngày thuê: Số ngày khách hàng cần thuê boardgame
* Giá thuê và giá cọc được tính dựa trên số ngày thuê
  * Giá thuê: Là giá để thuê boardgame
  * Giá cọc: 50% giá thuê và được hoàn trả lại sau khi trả boardgame được trả lại
  * Tổng tiền thu = Giá thuê + Giá cọc
* Trạng thái đặt chỗ: Cho biết trạng thái hiện tại của đặt chỗ (ví dụ: chưa xác nhận, đã xác nhận, hủy bỏ, hoàn thành, v.v.).
* Các ghi chú: Cho phép khách hàng hoặc admin để lại các ghi chú hoặc yêu cầu đặc biệt liên quan đến đặt chỗ.
* Công cụ tìm kiếm và lọc: Cung cấp các công cụ để tìm kiếm và lọc đặt chỗ dễ dàng, ví dụ: theo ngày, trạng thái, tên khách hàng, v.v.
* Các thao tác: Cung cấp các tùy chọn cho admin như xem chi tiết, chỉnh sửa, xác nhận, hủy, gửi thông báo, v.v.

  | STT | MSKH | SĐT | Email | Boardgame | Phiên bản | MSBG | Số ngày thuê | Giá thuê | Giá cọc | Ngày | Giờ | Ghi chú | Trạng thái |
  |-----|------|-----|-------|-----------|-----------|------|--------------|----------|---------|------|-----|---------|------------|
  | 1 |12345678 | 0123456789 | 123@gmail.com | Ma sói | Mở rộng | 23125919 | 3 ngày | 100.000 VND | 50.000 VND | 00/00/0000 |10:30 AM| | Hủy bỏ |
  | 2|12345679 | 0123456798 | 124@gmail.com | Ma sói | Cơ bản | 23125045 | 2 ngày | 50.000 VND | 25.000 VND | 00/00/0000 | 12:45 PM| |Đang đặt chỗ |
  | 3|12345698 | 0123546789 | 178@gmail.com | Uno | Mattel | 12546723 | 7 ngày | 200.000 VND | 100.000 VND | 00/00/0000|4:15 PM| | Đã thuê thành công|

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

   ![image](https://github.com/TTTThanh2812/SE104.N27.CLC/assets/83121577/7bead6d7-a616-4525-b542-becd311ea7f0)

# 2. Board game đang cho thuê:
Là danh sách các board game đang được cho thuê
 * Thông tin boardgame: Hiển thị các thông tin về boardgame, bao gồm MSBG, tên boardgame, phiên bản
 * Thông tin khách hàng: Liệt kê thông tin về khách hàng thuê boardgame, bao gồm MSHK, tên khách hàng, địa chỉ email, số điện thoại, v.v.
 * Ngày bắt đầu thuê: Hiển thị ngày bắt đầu cho thuê boardgame.
 * Ngày kết thúc thuê: Hiển thị ngày kết thúc cho thuê boardgame.
 * Giá thuê
 * Giá cọc: để biết được số tiền cần trả lại cho khách hàng khi họ tới trả boardgame 
 * Trạng thái: Cho biết trạng thái hiện tại của boardgame đang được cho thuê (Còn hạn, hết hạn, đã trả)
  
  | STT | MSKH | SĐT | Email | Boardgame | Phiên bản | MSBG | Số ngày thuê | Giá thuê | Giá cọc | Ngày bắt đầu | Ngày kết thúc | Ghi chú | Trạng thái |
  |-----|------|-----|-------|-----------|-----------|------|--------------|----------|---------|--------------|---------------|---------|------------|
  | 1 | 12345678 | 0123456789 | Ma sói | Mở rộng | 23125919 | 3 ngày | 100.000 VND | 50.000 VND | 14/05/2023 | 
  | 2| 12345679 | 0123456798 | Ma sói | Cơ bản | 23125045 | 2 ngày | 50.000 VND | 25.000 VND | 13/05/2023 | 
  | 3| 12345698 | 0123546789 | Uno | Mattel | 12546723 | 7 ngày | 200.000 VND | 100.000 VND | 18/05/2023 | 
* Sau khi click vào từng khách hàng -> xem chi tiết thông tin 
  * Có thể thực hiện các thao tác: Cung cấp các tùy chọn cho admin như xem chi tiết, chỉnh sửa, xác nhận trả, v.v.
  * Nếu boardgame đã hết hạn cho thuê -> Các thông báo và hành động: Cung cấp các tùy chọn để gửi thông báo hoặc thực hiện hành động liên quan đến việc hết thời gian thuê, chẳng hạn như gửi thông báo cho khách hàng về việc trả boardgame, tính phí phạt nếu có, v.v.

![image](https://github.com/TTTThanh2812/SE104.N27.CLC/assets/83121577/4585a7f7-a5c9-442c-bdab-a979662683f5)

# 3. Tất cả Board game:
**Giả sử mỗi boardgame chỉ thuộc duy nhất một thể loại**
* Với trang board game chung
 *Hiển thị danh sách số lượng các thể loại đã cho thuê/ còn lại

  | STT | Thể loại | Đã cho thuê| Còn lại|
  |-----|----------|------------|--------|
  | 1 | Xúc sắc | 12 | 9 | 
  | 2| Ẩn vai trò | 2 | 10 | 
  | 3| Thẻ bài | 10 | 6 | 

  ![image](https://github.com/TTTThanh2812/SE104.N27.CLC/assets/83121577/f98bcd12-57b0-4cdf-9cdc-f4912045234e)

 * Có tùy chọn thêm boardgame mới 
   * Sau khi click vào tùy chọn thêm boardgame mới -> Trang cho phép nhập thông tin boardgame mới cần thuê
      ```sh
      Tên board game:
      Thể loại:
      Phiên bản:
      Số người chơi:      Mức độ:      Thời gian:
      Mô tả:
      Luật chơi:
      Hình ảnh:
      ```
  ![image](https://github.com/TTTThanh2812/SE104.N27.CLC/assets/83121577/409de712-4862-4c67-a5c3-3696c08133e3)

* Sau khi click vào từng thể loại 
  * Thông tin thể loại boardgame 
  * danh sách số lượng các boardgame theo thể loại đã cho thuê/ còn lại

  | STT | Thể loại | Board game| Đã cho thuê| Còn lại |
  |-----|----------|-----------|------------|---------|
  | 1 | Thẻ bài | Uno | 7 | 2 |
  | 2| Thẻ bài | Mèo nổ | 2 | 1 |
  | 3| Thẻ bài | Bài tây | 1 | 3 | 
  
  ![image](https://github.com/TTTThanh2812/SE104.N27.CLC/assets/83121577/b5c1748b-c206-40b4-8d55-af20cecd70d6)

* Sau khi click vào từng Board game 
  * Thông tin boardgame: Hiển thị các thông tin về boardgame như tên, liệt kê các phiên bản
  * Danh sách số lượng các boardgame / phiên bản theo thể loại đã cho thuê/ còn lại

  | STT | Thể loại | Board game| Phiên bản | Đã cho thuê| Còn lại |
  |-----|----------|-----------|-----------|------------|---------|
  | 1 | Thẻ bài | Uno | Mattel | 3 | 0 |
  | 2| Thẻ bài | Uno | Battle | 2 | 1 |
  | 3| Thẻ bài | Uno | Storm | 2 | 1 | 

  ![image](https://github.com/TTTThanh2812/SE104.N27.CLC/assets/83121577/f69605a3-aa6a-453c-a90b-409adcc5bbd7)

* Sau khi click vào từng Phiên bản -> ta có danh sách số lượng các boardgame / phiên bản theo thể loại đã cho thuê/ còn lại
  * Thông tin boardgame: Hiển thị các thông tin về boardgame như MSBG, tên, nội dung cụ thể đối với phiên bản, mô tả
  * danh sách số lượng các boardgame / phiên bản theo thể loại đã cho thuê/ còn lại và tình trạng của các boardgame (Đang cho thuê / kho), ghi chú đối với từng boardgame (hư hỏng?)

  | STT | Thể loại | Board game| Phiên bản | MSBG | Tình trạng | Ghi chú |
  |-----|----------|-----------|-----------|------|------------|---------|
  | 1 | Thẻ bài | Uno | Mattel | 12546723 | Đang cho thuê | Không |
  | 2 | Thẻ bài | Uno | Mattel | 12546734 | Đang trong kho | Không |
  | 3 | Thẻ bài | Uno | Mattel | 12546712 | Đang trong kho | Thiếu bài | 

  ![image](https://github.com/TTTThanh2812/SE104.N27.CLC/assets/83121577/7c316ae4-be0b-40a0-af6b-ad3ca229f430)
  
  * Xóa boardgame: Cho phép admin có thể xóa 1 hoặc nhiều bộ boardgame 
    * Khi click vào xóa boardgame -> Trang cho chọn những boardgame cần được xóa, có thể tìm kiếm và lọc để tìm kiếm dễ dàng hơn
    
    ![image](https://github.com/TTTThanh2812/SE104.N27.CLC/assets/83121577/eae522d4-f808-4a0e-8994-7350105a4dab)

*  Sau khi click vào từng boardgame 
   * Mô tả boardgame: Cung cấp mô tả ngắn về boardgame để admin và khách hàng có thể hiểu về nó.
   * Thông tin boardgame: Nếu tình trạng là đang cho thuê, có thêm MSKH, tên khách hàng 
   ```sh
   
   Tên:       Thể loại:       Hình ảnh:
   Phiên bản:       MSBG:
   Số lượng người chơi:       Mức độ:       Thời gian:
   Tác giả:       NXB:       Năm sản xuất:
   Mô tả:
   Luật chơi:
   Tình trạng:
     MSKH:
     Tên khách hàng:
     Ghi chú: 
   ```
   * Xóa boardgame đang xem: Cho phép admin xóa boardgame đang được xem trên trang hiện tại

  ![image](https://github.com/TTTThanh2812/SE104.N27.CLC/assets/83121577/b2eb29f6-5d3b-4eec-bade-2879ceb82db9)
