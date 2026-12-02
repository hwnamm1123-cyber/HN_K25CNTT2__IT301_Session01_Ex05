phân tích lỗi: kiểm tra sản phẩm hết hàng

1. vì sao gian hàng đủ hàng vẫn bị báo sp01 và vì sao gian hàng rỗng gây lỗi
- dòng result = products[0]["code"] lấy mã của sản phẩm đầu tiên làm kết quả ngay từ đầu, dù chưa kiểm tra tồn kho của sản phẩm đó
- với gian hàng đủ hàng, vòng lặp không tìm thấy sản phẩm hết hàng nên result không được cập nhật và vẫn giữ mã sp01
- với gian hàng rỗng, products[0] truy cập phần tử đầu tiên của một list không có phần tử nên phát sinh lỗi indexerror
- cần khởi tạo kết quả bằng none thay vì lấy sẵn mã của một sản phẩm

2. bảng chạy tay trên gian hàng 6 sản phẩm
lượt	checked	p["code"]	p["stock"]	result
1	1	sp01	12	none
2	2	sp02	0	sp02


- ở lượt 1, sp01 còn 12 sản phẩm nên chưa hết hàng
- ở lượt 2, sp02 có tồn kho bằng 0 nên được xác định là sản phẩm hết hàng đầu tiên
- hàm trả về ngay tại lượt 2, không tiếp tục xét sp03, sp04, sp05 và sp06

3. điều kiện kiểm tra tồn kho
- điều kiện cũ p["stock"] == 0 chỉ phát hiện sản phẩm có tồn kho đúng bằng 0
- điều kiện này bỏ sót sản phẩm có tồn kho âm, tức trường hợp đã bán vượt tồn kho
- theo quy tắc nghiệp vụ, hết hàng là tồn kho từ 0 trở xuống
- điều kiện đúng là p["stock"] <= 0

4. cách dừng ngay khi gặp sản phẩm hết hàng đầu tiên
- tăng checked mỗi khi bắt đầu xét một sản phẩm
- nếu p["stock"] <= 0, trả về ngay (p["code"], checked) bằng lệnh return
- lệnh return kết thúc hàm ngay lập tức nên các sản phẩm phía sau không bị xét tiếp
- nếu vòng lặp chạy hết mà không gặp sản phẩm hết hàng, trả về (None, checked)

5. số sản phẩm đã xét và độ phức tạp
trường hợp	số sản phẩm đã xét	độ phức tạp thời gian
tốt nhất: sản phẩm đầu tiên hết hàng	1	o(1)
xấu nhất: sản phẩm cuối cùng hết hàng hoặc không có sản phẩm hết hàng	n	o(n)

- độ phức tạp thời gian tổng quát thường được mô tả theo trường hợp xấu nhất


6. số sản phẩm được xét trong 3.000 gian hàng
- mã hiện tại luôn duyệt hết n sản phẩm vì không có lệnh dừng ngay khi tìm thấy
-mã hiện tại xét:
3.000 	imes 1.000 = 3.000.000

- mã đã sửa chỉ xét khoảng 1 sản phẩm mỗi gian hàng:
3.000 	imes 1 = 3.000

7. bảng độ phức tạp sau khi sửa
hàm	thời gian tốt nhất	thời gian xấu nhất	bộ nhớ phụ
first_out_of_stock	o(1)	o(n)	o(1)


