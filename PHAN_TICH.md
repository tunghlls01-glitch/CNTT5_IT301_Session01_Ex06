# Phân tích lỗi: chia lô đơn hàng cho kho

## 1. Kiểu dữ liệu của batch / 2; biểu thức chia đôi làm tròn lên
kiểu dữ liệu số thực, biểu thức làm tròn lên là (batch // 2) + (batch % 2)
với 625 đơn: 625 // 2 + 625 % 2 = 312 + 1 = 313.
## 2. Chạy tay 1.000 đơn, sức chứa 500

| Lượt | batch trước | Điều kiện batch >= capacity | batch sau |
|---|---|---|---|
| 1 | 1000|1000 >= 500 |1000/2 =  500|
| 2 | 500|500 >= 500 |500/2 =  250|
| 3 | 250|250 >= 500 |ngưng return kết quả|

Cách sửa điều kiện:batch > capacity

## 3. Vì sao capacity = 0 làm vòng lặp không dừng

| Lượt | batch |
|---|---|
| 1 |100/ 2 = 50 |
| 2 |50/ 2 = 25 |
| 3 |25/ 2 = 12,5 |
....
không dừng vì capacity = 0, điều kiện gốc là batch >= 0. Chia đôi bằng / vẫn giữ batch không âm. Ngay cả khi batch về 0, điều kiện 0 >= 0 vẫn đúng.

Kiểm tra cần thêm trước vòng lặp: thêm điều kiện capacity <= 0 trả vè None trước khi lặp

## 4. Số lần chia đôi theo n

| n | Số lần chia |
|---|---|
| 1.000 | 1|
| 10.000 | 5|
| 100.000 | 8 |
| 1.000.000 | 11 |

## 5. Vì sao là O(log n)
vì có vòng lặp và chia đôi giảm đi một nửa mỗi lượt làm vài phép tính nên là O log n
## 6. Ước lượng với 8.000.000 đơn
Với sức chứa 500 đơn, ước lượng cần 14 lượt chia. Ba lượt đầu giảm lô từ 8.000.000 xuống 1.000.000 đơn. Theo bảng ở mục 4, từ 1.000.000 đơn cần thêm 11 lượt, nên tổng cộng là 3 + 11 = 14 lượt.
