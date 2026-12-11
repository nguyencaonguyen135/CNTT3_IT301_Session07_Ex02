# Phân tích và thiết kế: sơ đồ ghế CGV

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 — Xem sơ đồ | — | Sơ đồ các hàng và tổng ghế trống trên tổng số ghế. | Không có. |
| 2 — Đặt ghế | string | `Đã đặt ghế C5.` | Sai cú pháp: `Ghế không hợp lệ`; ngoài phòng: `Ghế ngoài phòng chiếu`; đã đặt: `Ghế <GHẾ> đã có người đặt`|
| 3 — Hủy ghế | string | `Đã hủy ghế C5.` | Sai cú pháp phòng như chức năng đặt; ghế trống: `Ghế <GHẾ> chưa được đặt`|
| 4 — Tìm chỗ ngồi cùng nhau | int | Khối ghế liền nhau đầu tiên theo thứ tự hàng rồi ghế | Số người ngoài khoảng hoặc không phải số nguyên: `Số người phải là số nguyên từ 1 đến 10`; không tìm được khối: `Không còn đủ ghế liền nhau.` |
| 5 — Thoát | — | In lời chào và kết thúc vòng lặp| Lựa chọn ngoài 1–5: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình
1. Tạo phòng 5 × 10; mỗi hàng là một list riêng. Đặt sáu ghế mẫu.
2. In menu và đọc lựa chọn; lựa chọn không hợp lệ chỉ báo lỗi rồi quay lại menu.
3. Với mỗi thao tác, gọi hàm nghiệp vụ. Tên ghế được chuẩn hóa chữ hoa; nếu có lỗi thì in thông báo và tiếp tục.
4. Khi tìm khối, quét mỗi hàng từ trái sang phải và trả về khối đầu tiên có đủ ghế liền nhau.
5. Chọn 5 để kết thúc.

## 3. Sơ đồ tham chiếu; kiểm chứng bằng is


## 4. Công thức chỉ số và Big-O

| Thao tác | Big-O theo R, C | Lý do |
|---|---|---|
| make_hall | O(R × C) | Khởi tạo `R` hàng, mỗi hàng có `C` ô. |
| parse_seat | O(1) | Tên ghế có độ dài giới hạn bởi cú pháp một chữ cái và số ghế. |
| book / cancel | O(1) | Chuyển tọa độ và đọc/ghi đúng một ô. |
| free_count | O(R × C) | Kiểm tra từng ghế một lần. |
| find_block | O(R × C) | Trong trường hợp xấu nhất quét mỗi hàng và mỗi ghế đúng một lần; bộ nhớ phụ `O(1)`|
