# Dịch vụ cho thuê Board game
* Không thể thuê trên web, chỉ có thể xem và giữ chỗ trước.
* Có thể thuê trực tiếp tại của hàng mà không cần đặt chỗ trước.

## Yêu cầu phần mềm: 
### Web khách hàng:
#### Với tư cách người thuê tôi muốn biết một số thông tin đối với boardgame:
* Đề cử game hot (boardgame được thuê): Người dùng có thể coi được danh sách các boardgame đang hot hiện nay.
* Xem được các loại boardgame hiện có (vẫn còn) để cho thuê: Với mỗi loại boardgame người dùng có thể coi số lượng, phiên bản của những loại vẫn còn để cho thuê.
* Các boardgame được chia vào nhiều thể loại khác nhau:
  * Chiến thuật trừu tượng: Cờ vua, Cờ tướng, Cờ vây, …
  
    ![image](https://user-images.githubusercontent.com/83121577/236672083-9d0c4ff7-4540-4026-9f32-4926b6907412.png)
    ![image](https://user-images.githubusercontent.com/83121577/236672140-0bef400b-77d2-4a4b-a0e7-fd0f921a2b2a.png)
    ![image](https://user-images.githubusercontent.com/83121577/236672108-08398644-57d5-426f-82ac-37538a4c1974.png)

  *  Xúc xắc: Cờ cá ngựa

     ![image](https://user-images.githubusercontent.com/83121577/236672066-427f7cf3-d099-48b9-aa30-94d8658dccbe.png)
  *  Thẻ bài: Uno, bài tây, mèo nổ 
  
     ![image](https://user-images.githubusercontent.com/83121577/236672012-8c997318-8a1e-4fc7-8d5e-fbe03827eb57.png)
     ![image](https://user-images.githubusercontent.com/83121577/236672170-576195c2-1727-4e82-b6ca-f85d53927e3d.png)
     ![image](https://user-images.githubusercontent.com/83121577/236672194-6f75fe9c-f0b5-4e60-9f1a-1f3be042c89a.png)
  *  Ẩn vai trò: Ma sói

     ![image](https://user-images.githubusercontent.com/83121577/236671961-b4f61137-85fa-4a33-ad38-113e27ffb2b1.png)
  *  Đồng đội: Pandemic
     
     ![image](https://user-images.githubusercontent.com/83121577/236672240-097e3a49-e788-4ba4-9082-6990aa9a442f.png)
  *  Nhanh nhẹn: Jungle Speed

     ![image](https://user-images.githubusercontent.com/83121577/236693696-66753f6d-9900-49c3-895a-43be2d601dac.png)
  *  Nhập vai: Arkadia quest

     ![image](https://user-images.githubusercontent.com/83121577/236693715-e1d630c6-e2e3-4bd9-95e2-0827f97c566a.png)
  *  Kinh tế: Cờ tỷ phú

     ![image](https://user-images.githubusercontent.com/83121577/236693666-e63aab69-21ff-4d01-a37f-153feb001aef.png)
  *  Đặt thẻ: Conan hồi kết

     ![image](https://user-images.githubusercontent.com/83121577/236693645-5929b735-11df-4199-a534-eb14cd8a3b0c.png)
  *  …

* Số lượng người chơi: Người dùng có thể xem được số lượng người tối đa và tối thiểu đối với mỗi bộ boardgame.
* Mức độ: Người dùng có thể xem mức độ khó dễ của mỗi bộ boardgame.
* Thời gian: Cho người dùng biết thời gian trung bình khi chơi 1 ván boardgame là bao lâu.
* Độ tuổi: Độ tuổi thích hợp để có thể chơi boardgame, tránh trường hợp chơi những boardgame chưa đủ độ tuổi.
* Nhà phát hành: nhà phát hành boardgame (nổi tiếng, uy tín hay không)
* Nội dung
* Luật chơi 
* Các loại phí:
  *  Tiền thuê game: Số tiền phải trả để thuê bộ game đã được chọn. 
  *  Tiền cọc: Bạn sẽ nhận lại tiền cọc sau khi hoàn trả lại boardgame.
  *  Giá tiền cọc: tùy vào giá của mỗi loại boardgame và tình trạng của chúng (mới, cũ, rách, …)
  *  Giá thuê được tính theo ngày, khi thuê nhiều ngày sẽ có giá ưu đãi hơn
* Giới thiệu một số boardgame có thể thuê bằng điểm tích lũy.
* Thông báo boardgame mới: Thông báo với những khách hàng đã đăng ký, đã thuê về những boardgame mới mà cửa hàng mới nhập về.
* Review về boardgame: Người dùng có thể xem những review về boardgame từ những người thuê trước, để có thể tìm thuê được một số thông tin về boardgame đó.
* Xếp hạng boardgame: Bảng xếp hạng boardgame nào chơi hay (nên thử) dựa vào kết quả xếp hạng của những người dùng đã thuê trước (Đánh giá trên thang 5) 
* Đặt chỗ thuê:
  *  Cho phép người dùng lựa chọn số ngày thuê boardgame
  *  Cho phép người dùng được lựa chọn phiên bản 
  *  Cho phép người dùng được lựa chọn tình trạng của bộ boardgame (mới/ cũ)
  *  Cho người dùng biết giá tiền thuê boardgame dựa trên số ngày, phiên bản và tình trạng mà người dùng đã chọn (Ghi rõ số tiền thuê và tiền cọc)
  *  Thông báo đã đặt chỗ thành công/thất bại:
     *  Thất bại: người dùng đang thuê 1 boardgame khác nên không thể đặt chỗ boardgame mới được (thời gian còn lại của boardgame cũ > 12 tiếng)	

#### Với tư cách người thuê tôi muốn biết thông tin cá nhân của chính mình
* Đăng nhập: đăng nhập thông tin khách hàng
* Đăng ký: cho phép người dùng đăng ký khách hàng mới
* Quản lý:
  *  Cho phép khách hàng xem được mã số khách hàng
  *  Xem được các đơn hàng đã thuê
  *  Xem được thời gian giữ tối đa (thời gian còn lại) của đơn hàng đã đăng ký giữ chỗ để thuê
  *  Xem được số điểm tích lũy
  *  Xem được thời gian còn lại của bộ boardgame hiện đang thuê.
  *  Có thể đăng ký tháng (? k/tháng thuê không giới hạn số lượng với mỗi lần thuê chỉ được thuê 1 bộ và sau 3 tháng tiền cọc mỗi lần thuê được giảm 50%)

#### Với tư cách người thuê tôi muốn biết một sô quy định mà tôi phải tuân thủ:
* Mỗi lần thuê chỉ thuê duy nhất được 1 boardgame. 
* Thời gian giữ chỗ tối đa là 12 tiếng tính từ khi đặt chỗ thành công.
* Tiền thuê game sẽ bằng tổng tiền thuê và tiền cọc của các bộ game được chọn.
* Số ngày có thể thuê tối đa là 60 ngày.
* Phải trả lại boardgame theo đúng thời hạn (nếu trễ nộp thêm ?k /ngày).
* Phải trả lại nguyên vẹn như khi được giao (nếu hư, mất nộp thêm ?k/chi tiết).

#### Với tư cách người thuê tôi muốn biết địa chỉ và giờ hoạt động của cửa hàng: (Xét trường hợp chỉ có một của hàng duy nhất)
* Địa chỉ cửa hàng.
* Giờ mở cửa – đóng cửa.

### Web admin
#### Với tư cách người quản lý tôi muốn biết một số thông tin đối với boardgame:
* Có bao nhiêu khách hàng đăng ký thuê boardgame trong ngày
* Mỗi bộ boardgame sẽ có một mã số tương ứng với nó – giá thuê, cọc của chúng dựa trên
(số ngày, phiên bản, tình trạng) và (?% /giá tiền của bộ boardgame tương ứng và tùy vào tình trạng của nó).
* Số lượng còn lại của mỗi bộ boardgame.
* Với mỗi bộ boardgame xem được số lượng còn lại của mỗi phiên bản.
* Cập nhập số lượng của mỗi boardgame hiện đang có (thêm/bớt)
* Cập nhập lại trình trạng của boardgame sau khi được trả lại
* Thống kê số lượng boardgame được thuê trong 1 tháng
* Thống kê số lượng thuê mỗi phiên bản đối với từng boardgame.
* Thống kê lời lỗ đối với mỗi boardgame (tiền mua boardgame – tổng tiền thuê của boardgame đó)
* Xóa các boardgame không còn cho thuê:
* Thêm các boardgame mới được nhập về:
#### Với tư cách người quản lý tôi muốn biết một số thông tin của khách hàng:
* Với mỗi khách hàng 
  * Xem được một số thông tin cá nhân của khách hàng (Họ tên, mã số khách hàng, số điện thoại, điểm tích lũy)
  * Xem được lịch sử thuê boardgame với mã của boardgame tương ứng đi kèm.
  * Xem được mã số khách hàng – mã boardgame đang được thuê, thời gian tới hạn của boardgame đó.
  * Boardgame đăng ký thuê (phiên bản đăng ký [mã], số ngày cần thuê, giá thuê, thời gian đặt chỗ tối đa).
  * Giá thuê của mỗi bộ boardgame đã được đăng ký (khách hàng đã chọn luôn số ngày cần thuê).


