Trước vấn đề các ứng dụng viết ra bị cracker, unpacker lạm dụng như thế đã phát sinh ra một số biện pháp hạn chế vấn đề này:

- Làm rối code => đây là biện pháp làm cho code của bạn trở lên khó đọc hiểu hơn, tuy nhiên lại phát sinh một trường phái khác là đảo ngược lại quá trình này, từ đó phát sinh một cuộc chiến không hồi kết giữa bên làm công cụ làm rối code và bên làm công cụ để đảo ngược quá trình trên

- Chạy ứng dụng trong máy ảo được bảo vệ

- Phát hiện xâm nhập/debug

- Chia ứng dụng thành nhiều module phụ trợ và khi cần module nào thì sẽ gọi lên server để nạp vào ứng dụng quan memory. Các module này cũng được ứng dụng các biện pháp trên. Tuy nhiên vẫn có thể can thiệp vào ứng dụng.

Có thể không thể unpack được ứng dụng, nhưng không có một ứng dụng nào không thể crack nếu tất cả được đặt tại phía người dùng.

Nên nhớ tất cả các nền tảng lớn như Window, Android, iOS,... đều không thoát khỏi kiếp nạn này mặc dù đã được áp dụng các công nghệ tiên tiến mới nhất, bảo mật nhất.