![image](https://github.com/TTTThanh2812/SE104.N27.CLC/assets/83121577/ddd7e7b4-a790-418f-8f71-35061ba58282)

Ô văn bản (text field)[có khả năng nhập liệu] cho để người dùng nhập từ khóa tìm kiếm. Từ khi bắt đầu nhập ký tự đầu tiên quá trình tìm kiếm sẽ kích hoạt. Khi nhập từ khóa cần tìm kiếm sẽ có gợi ý tìm kiếm hiển thị trên cùng trang (dưới thanh tìm kiếm) hiện ra gợi ý các boardgame tìm kiếm có liên quan đến từ khóa.

![image](https://github.com/TTTThanh2812/SE104.N27.CLC/assets/83121577/e73eeeef-0508-44f0-9c75-c644158b208a)

Tương tác người dùng: Khi người dùng nhập từ khóa, công việc tìm kiếm sẽ được kích hoạt. Người dùng cũng có thể xoá hoặc chỉnh sửa từ khóa tìm kiếm trong ô nhập liệu.

Xử lý tìm kiếm: Khi người dùng kích hoạt tìm kiếm, một hàm hoặc phương thức xử lý tìm kiếm sẽ được gọi. Trong quá trình này, từ khóa tìm kiếm sẽ được truyền vào hàm hoặc phương thức để tìm kiếm thông tin liên quan dựa như từ khóa có trong tên boardgame, phiên bản, nội dung của boardgame trên database được đưa vào.

Nút tìm kiếm:  Người dùng có thể nhấn nút này hoặc nhấn Enter trong ô nhập liệu để hiển thị ra trang kết quả tìm kiếm.

Hiển thị kết quả: Sau khi tìm kiếm, kết quả sẽ được hiển thị. Các kết quả được hiển thị trên một trang riêng.

