# Danh sách khách hàng 
* Danh sách khách hàng: Hiển thị danh sách khách hàng đã đăng ký trong một bảng hoặc danh sách. Mỗi khách hàng được liệt kê với thông tin cơ bản như MSKH, tên, số điện thoại, email.

  | STT | MSKH | Họ và Tên | SĐT | Email |
  |-----|------|-----------|-----|-------|
  | 1 | 12345678 | A | 0123456789 | 123@gmail.com |
  | 2 | 12346578 | B | 0124365789 | 536@gmail.com |
  | 3 | 21346578 | C | 0124365978 | 132@gmail.com |

  * Tìm kiếm và lọc khách hàng: Cung cấp chức năng tìm kiếm và lọc khách hàng dựa trên tiêu chí như tên, số điện thoại để thuận tiện cho việc quản lý.
  
  ![image](https://github.com/TTTThanh2812/SE104.N27.CLC/assets/83121577/3009929d-2db8-485a-a9d0-9f4f518274e7)
  
  * Thêm mới khách hàng: Cho phép admin thêm mới khách hàng vào danh sách. Yêu cầu nhập thông tin chi tiết về khách hàng như tên, số điện thoại, email và các thông tin liên quan khác (MSKH được tự động cấp 1 cách ngẫu nhiên).
  
    ![image](https://github.com/TTTThanh2812/SE104.N27.CLC/assets/83121577/5847e1d3-c99a-43e6-905a-431afe64f57d)

  * Xóa khách hàng: Cho phép xóa khách hàng không cần thiết hoặc không hoạt động khỏi danh sách.

    ![image](https://github.com/TTTThanh2812/SE104.N27.CLC/assets/83121577/e4438e85-72f9-4546-b8ad-b5a045fd28cd)

* Nếu click vào một khách hàng bất kỳ -> Xem thông tin chi tiết của khách hàng đó
  * Xem chi tiết khách hàng: Màn hình hiển thị thông tin chi tiết bao gồm tên, số điện thoại, địa chỉ, email và các thông tin khác về khách hàng.

    ```sh
    MSHK: 12345678
    Họ và tên: A
    Số điện thoại: 0123456789
    Email: 123@gmail.com
    Địa chỉ: 
    Điểm tích lũy: 123
    ```
  
  ![image](https://github.com/TTTThanh2812/SE104.N27.CLC/assets/83121577/0dff56b2-a0f6-47c9-a74a-5c006b510620)
 
  * Chỉnh sửa thông tin khách hàng: Cung cấp chức năng cập nhật thông tin chi tiết về khách hàng đã tồn tại trong danh sách. Cho phép chỉnh sửa tên, số điện thoại, email và các thông tin khác của khách hàng.

  ![image](https://github.com/TTTThanh2812/SE104.N27.CLC/assets/83121577/d34df55f-aa92-4927-a7fc-5aa08db933cb)

  * Boardgame đang đặt chỗ:

    ```sh
    MSBG:        Tên boardgame: 
    Thể loại:        Phiên bản: 
    Số ngày thuê:
    Tiền thuê:        Tiền cọc:
    Ngày đặt chỗ:        Giờ đặt chỗ:
    Ghi chú:
    ```

    ![image](https://github.com/TTTThanh2812/SE104.N27.CLC/assets/83121577/36149359-5c8f-4ff6-ac71-6198032ec2aa)

  * Boardgame đăng thuê:

    ```sh
    MSBG:        Tên boardgame: 
    Thể loại:        Phiên bản: 
    Số ngày thuê:
    Tiền thuê:        Tiền cọc:
    Ngày bắt đầu thuê:        Ngày hết hạn thuê:
    Số ngày thuê còn lại:        Tiền phạt:
    Ghi chú:
    ```

    ![image](https://github.com/TTTThanh2812/SE104.N27.CLC/assets/83121577/54518a9b-79c8-4742-9152-e2bbae8758c9)

  * Lịch sử thuê khách hàng: Hiển thị lịch sử đã thuê của khách hàng, bao gồm thông tin về thuê boardgame, tiền thuê, tiền cọc, tiền phạt số ngày, ngày thuê, ngày trả. Điều này giúp admin theo dõi và xem lại lịch sử thuê của khách hàng.

    | STT | MSBG | Board game | Phiên bản | Tiền thuê | Tiền cọc | Tiền phạt | Số ngày thuê | Ngày thuê | Ngày trả | Ghi chú |
    |-----|------|------------|-----------|-----------|----------|-----------|--------------|-----------|----------|---------|
    | 1 | 23125919 | Ma sói | Mở rộng | 100.000 VND| 50.000 VND | 0.000 VND |3 ngày | 11/05/2023 | 14/05/2023 | |
    | 2 | 12546723 | Uno | Mattel | 200.000 VND | 100.000 VND | 30.000 VND | 7 ngày | 15/05/2023 | 23/05/2023 | |
    | 3 | 23125045 | Ma sói | Cơ bản | 50.000 VND | 25.000 VND | 0.000 VND | 2 ngày | 25/05/2023 | 27/05/2023 | |

    ![image](https://github.com/TTTThanh2812/SE104.N27.CLC/assets/83121577/43a9f513-3656-434e-b3e4-2ce927215e20)

## Tổng quát với 1 khách hàng
![image](https://github.com/TTTThanh2812/SE104.N27.CLC/assets/83121577/e5d62ae7-ffe0-4085-94fd-c90278bc5b42)
