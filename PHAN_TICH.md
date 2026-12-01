# Phân tích lỗi: tra cứu đơn hàng theo mã

## 1. Các giá trị của i với danh sách 4 đơn; đơn không bao giờ được xét
Với len(orders) = 4, điều kiện trở thành i < 3, nên biến i chỉ chạy các giá trị: 0, 1, 2.

Đơn ở vị trí cuối cùng (i = 3, mã DH1004) không bao giờ được xét.
## 2. Bảng chạy tay lần tra DH0903

| Lượt | i | checked        | Đơn đang xét| Ghi chú |
|------|------|-------------|-------------|---------|
| 1 ---|i = 1 | checked = 1 |DH0901       |đã giao  |
| 2 ---|i = 1 | checked = 1 |DH0902       |Đã hủy   |
| 3 ---|i = 1 | checked = 1 |DH0902       |Đã hủy   |

Vì sao vòng lặp không dừng:

## 3. Dòng lệnh bỏ qua i += 1 và cách viết lại thân vòng lặp
Dòng lệnh gây bỏ qua i += 1 là continue bên trong khối if orders[i]["status"] == "Đã hủy":.

Viết lại thân vòng lặp để mọi lượt lặp i đều tăng :

while i < len(orders):
    checked += 1
    if orders[i]["status"] != "Đã hủy" and orders[i]["code"] == code:
        return i, checked
    i += 1
## 4. Đơn đã hủy có được cộng vào checked không
không
## 5. Tra mã DH0902 phải trả về gì
Phải trả về (None, 3)
## 6. Số đơn đã xét trong trường hợp tốt nhất và xấu nhất
Trường hợp tốt nhất: 1 đơn (khi đơn cần tìm nằm ngay ở vị trí đầu tiên i = 0 và không bị hủy).Trường hợp xấu nhất: $n$ đơn.
## 7. Ba bộ dữ liệu thử

| Bộ | Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|---|
| Mã có | orders = week, code = "DH0903" (đơn cuối, có đơn "Đã hủy" phía trước) | (2, 3) | (2, 3) |
| Mã không có | orders = today, code = "DH9999" | (None, 4) | (None, 4) |
| Danh sách rỗng | orders = [], code = "DH1001" | (None, 0) | (None, 0) |
