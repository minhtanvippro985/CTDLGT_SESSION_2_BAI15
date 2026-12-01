# Phản biện mã do AI viết: báo cáo khách hàng thân thiết

## 1. Các bộ dữ liệu thử

| Bộ | Dữ liệu (buyers, min_orders) | Kết quả đúng | Kết quả của mã AI | Đúng / Sai | Sau khi sửa (hàm 1 / hàm 2) |
|---|---|---|---|---|---|
| 1 | ["KH01", "KH02", "KH01", "KH03"], min_orders = | ["KH01"]| []| Sai| Lỗi ngưỡng (> thay vì >=)|
| 2 | ["KH03", "kh03 ", "KH01"], min_orders = 2| ["KH03"]| []| Sai| Không chuẩn hóa chữ hoa|
| 3 | ["KH09", "KH09", "KH02", "KH02"], min_orders = 2| ["KH02", "KH09"]| ["KH09", "KH02"]| Sai| Không sắp xếp tăng dần|
| 4 | [" kh01 ", "KH01"], min_orders = 2| ["KH01"]| [], " kh01 " sẽ ra [" kh01 "] chưa chuẩn| Sai| Không chuẩn hóa|
| 5 | ["KH02", "KH01"], min_orders = 2| []| []| Dung| |
| 6 | 50.000 đơn của 25.000 khách, min_orders = 2| 25.000 mã xếp tăng dần| []| Sai| hiệu năng kém trên dữ liệu lớn|

## 2. Các lỗi tìm được

| Lỗi | Bộ dữ liệu làm lộ lỗi | Dòng lệnh gây lỗi | Nguyên nhân |
|---|---|---|---|
| 1 | ["KH01", "KH01"], min_orders = 2| if buyers.count(b) > min_orders and b not in result:| mã AI viết > nên khách có đúng 2|
| 2 | ["KH03", "kh03 "], min_orders = 2| if buyers.count(b) > min_orders and b not in result:<br>    result.append(b)| không gọi .strip().upper() trên b trước khi đếm và thêm vào kết quả. "KH03" và "kh03 " bị đếm tách rờ|
| 3 | ["KH09", "KH09", "KH02", "KH02"], min_orders = 2| return result| chỉ nối khách vào result theo thứ tự xuất hiện đầu tiên trong buyers chứ không sắp xếp tăng dần theo mã trước khi trả về|

### Chạy tay lỗi 1

### Chạy tay lỗi 2

### Chạy tay lỗi 3

## 3. Độ phức tạp thật của mã AI

Số lần so sánh của count() với n đơn của n khách khác nhau


Số lần so sánh của `in result`:

Big-O thời gian: ... ; bộ nhớ phụ: ...
O(n^2) , O(n)

Thời gian đo với 50.000 đơn: ... giây (Python ..., máy ...)

## 4. Nhật ký giữ – sửa – loại bỏ

| Phần trong mã của AI | Quyết định (giữ / sửa / loại bỏ) | Lý do |
|---|---|---|
| Vòng lặp `for b in buyers` |Sửa | duyệt qua danh sách đơn nhưng cần chuẩn hóa mã khách , không làm thay đổi danh sách gốc. |
| `buyers.count(b) > min_orders` | Sửa|Đổi > thành >= để tính cả khách có đúng min_orders đơn |
| `b not in result` và `append` | Sửa| Chỉ thêm mã đã chuẩn hóa nếu chưa có trong result
| Giá trị trả về `result` |Sửa | Vẫn trả về list , sắp xếp tăng dần theo mã trước khi trả về.|
| Lời giải thích "O(n), bộ nhớ phụ O(1)" |Loại bỏ |Đánh giá sai độ phức tạp not in lồng trong vòng lặp làm thời gian là O(n^2), và result lưu tối đa $n$ khách nên bộ nhớ phụ là O(n)|

## 5. Giải pháp thứ hai

Ý tưởng:

Mã giả:

| Tiêu chí | Mã AI đã sửa | Giải pháp thứ hai |
|---|---|---|
| Thời gian (Big-O) | | |
| Bộ nhớ phụ (Big-O) | | |
| Thời gian đo với 50.000 đơn | | |
| Dễ đọc | | |
| Phù hợp với 100 đơn / 50.000 đơn | | |

Giải pháp chọn cho báo cáo quý và lý do: