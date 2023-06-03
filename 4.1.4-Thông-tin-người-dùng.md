* Khi người dùng chọn tab Tài khoản thì màn hình Thông tin người dùng sẽ hiện ra.
* Màn hình sẽ hiển thị:
    * Header.
    * Thanh tìm kiếm.
    * Thông tin người dùng.
    * Boardgame đang được đặt chỗ.
    * Boardgame đang thuê.
    * Danh sách các đơn hàng.
    * Đề cử Boardgame hot.

![image](https://github.com/TTTThanh2812/SE104.N27.CLC/assets/115644900/5ee2615b-289d-4ba6-90a3-289c2aa8492c)

# a./ Content: 

## Thông tin người dùng

   +) Giao diện:

![image](https://github.com/TTTThanh2812/SE104.N27.CLC/assets/115644900/11f50135-e375-4e9c-876c-8d4c7a7772bc)

   +) Mô tả: Hiển thị thông tin do người dùng nhập vào.
| STT | Tên | Kiểu | Ràng buộc | Chức năng |
|--------------|-------|------|-------|------|
| 1 | Tên đăng nhập | Label |  | Hiển thị tên đăng nhập của khách hàng |
| 2 | MSKH | Label |  | Hiển thị mã số của khách hàng |
| 3 | Họ tên | Label |  | Hiển thị họ và tên của khách hàng |
| 4 | Số điện thoại | Label |  | Hiển thị số điện thoại của khách hàng |
| 5 | Email | Label |  | Hiển thị địa chỉ Email của khách hàng |
| 6 | Điểm tích lũy | Label |  | Hiển thị điểm tích lũy của khách hàng |
| 6 | Địa chỉ | Label |  | Hiển thị địa chỉ của khách hàng |
| 7 | Đổi mật khẩu | Button |  | Chuyển đến màn hình [Đổi mật khẩu](https://github.com/TTTThanh2812/SE104.N27.CLC/wiki/%C4%90%E1%BB%95i-m%E1%BA%ADt-kh%E1%BA%A9u) để thay đổi mật khẩu |
| 8 | Đăng xuất | Button |  | Đăng xuất khỏi tài khoản hiện tại |
| 8 | Chỉnh sửa thông tin | Button |  | Chuyển đến trang [Chỉnh sửa thông tin](https://github.com/TTTThanh2812/SE104.N27.CLC/wiki/Ch%E1%BB%89nh-s%E1%BB%ADa-th%C3%B4ng-tin) |


## Boardgame đang đặt chỗ

 +) Giao diện:

![image](https://github.com/TTTThanh2812/SE104.N27.CLC/assets/115644900/380077e1-cc7d-4e94-bf23-8150ebe4ba1f)

 +) Mô tả:
| STT | Tên | Kiểu | Ràng buộc | Chức năng |
|--------------|-------|------|-------|------|
| 1 | Mã số Boardgame | Label |  | Hiển thị mã số của Boardgame đang được đặt chỗ|
| 2 | Tên Boardgame | Label |  | Hiển thị tên của Boardgame |
| 3 | Thể loại | Label |  | Hiển thị thể loại của Boardgame đang được đặt chỗ|
| 4 | Phiên bản | Label |  | Hiển thị phiên bản của Boardgame |
| 5 | Số ngày thuê | Label |  | Hiển thị số ngày thuê (tối đã 60 ngày) |
| 6 | Tiền thuê | Label |  | Hiển thị tiền thuê Boardgame |
| 6 | Tiền cọc | Label |  | Hiển thị tiền cọc Boadgame |
| 7 | Ngày đặt chỗ | Label |  | Hiển thị ngày đặt chỗ |
| 8 | Giờ đặt chỗ | Label |  | Hiển thị giờ đặt chỗ |

## Boardgame đang thuê

 +) Giao diện:

![image](https://github.com/TTTThanh2812/SE104.N27.CLC/assets/115644900/71fc2408-c25d-4f51-adcc-c9b047a9d93a)

 +) Mô tả:
| STT | Tên | Kiểu | Ràng buộc | Chức năng |
|--------------|-------|------|-------|------|
| 1 | Mã số Boardgame | Label |  | Hiển thị mã số của Boardgame đang được thuê|
| 2 | Tên Boardgame | Label |  | Hiển thị tên của Boardgame |
| 3 | Thể loại | Label |  | Hiển thị thể loại của Boardgame đang được thuê |
| 4 | Phiên bản | Label |  | Hiển thị phiên bản của Boardgame |
| 5 | Số ngày thuê | Label |  | Hiển thị số ngày thuê (tối đã 60 ngày) |
| 6 | Tiền thuê | Label |  | Hiển thị tiền thuê Boardgame |
| 6 | Tiền cọc | Label |  | Hiển thị tiền cọc Boadgame |
| 7 | Ngày bắt đầu | Label |  | Hiển thị ngày bắt đầu thuê Boardgame |
| 8 | Ngày kết thúc | Label |  | Hiển thị ngày kết thúc thuê Boardgame |
| 5 | Số ngày thuê còn lại| Label |  | Hiển thị số ngày thuê còn lại (> 0)|
| 6 | Tiền phạt | Label |  | Hiển thị tiền tiền phạt (khi quá hạn thuê Boardgame) |

## Danh sách đơn hàng

   +) Giao diện:

![image](https://github.com/TTTThanh2812/SE104.N27.CLC/assets/115644900/85b47867-1086-48ac-9ffe-7f0cd06693e8)
   
   +) Mô tả:
| STT | Tên | Kiểu | Ràng buộc | Chức năng |
|--------------|-------|------|-------|------|
| 1 | Danh sách đơn hàng | Listview |  | Hiển thị tên, số ngày, ngày thuê, ngày trả (lớn hơn ngày thuê), giá của các Boardgame đã thuê |

# b./ Footer

   +) Giao diện:

![image](https://github.com/TTTThanh2812/SE104.N27.CLC/assets/115644900/a88c2ba0-8bef-4dbe-b9a8-2dd96d2d6e5d)

   +) Mô tả:
 Đề cử boardgame hot, boardgame được khách hàng tìm kiếm nhiều:   
   * Hiển thị 3 Boardgame hot, được khách hàng tìm kiếm nhiều nhất.
   * Mỗi Boardgame hiển thị:
       | STT | Tên | Kiểu | Ràng buộc | Chức năng |
       |--------------|-------|------|-------|------|
       | 1 | Tên Boardgame | Label |  | Hiển thị tên của Boardgame |
       | 2 | Ảnh | Label |  | Hiển thị ảnh của Boardgame |
       | 3 | Số lượng người chơi | Label |  | Hiển thị số lượng người |
       | 4 | Thời gian | Label |  | Hiển thị thời gian chơi Boardgame |
       | 5 | Đánh giá | Label |  | Hiển thị số sao đánh giá (tối đa 5 sao) |
       | 6 | Số lượng đánh giá | Label |  | Hiển thị số lượng đánh giá của Boardgame đó |
       | 7 | Mũi tên | Button |  | Chuyển sang trang [Thông tin Boardgame](https://github.com/TTTThanh2812/SE104.N27.CLC/wiki/Th%C3%B4ng-tin-t%E1%BB%ABng-Boardgame) của Boardgame đó |
   * Kiểu của Boardgame: Button.
   * Có thể xem thêm thông tin của Boardgame bằng cách nhấn vào Boardgame đó.


