# Phân tích lỗi: bỏ món khỏi giỏ hàng

## 1. Chạy tay pop(0) trên ["A", "B", "C"]

Các bước còn thiếu:
- j = 0: _data[0] = _data[1] → ["B", "B", "C"], moves = 1
- j = 1: _data[1] = _data[2] → ["B", "C", "C"], moves = 2
- Thiếu: gán _data[_size - 1] = None
- Thiếu: _size -= 1

## 2. Vì sao "Chè" vẫn trong giỏ

pop() không giảm _size, nên items() vẫn đọc _size ô và vẫn trả về "Chè" dù món đã được lấy ra.

## 3. Chạy tay remove("Trà đá") (mã hiện tại)

| j | _size | _data sau vòng |
|---|---|---|
| 0 | 5 | ["Bánh mì", "Trà đá", "Chè", "Chè", "Chè"] |
| 1 | 5 | ["Bánh mì", "Chè", "Chè", "Chè", "Chè"] |
| 2 | 5 | không đổi |
| 3 | 5 | không đổi |
| 4 | 5 | không đổi |

## 4. Hai món trùng liền nhau

Sau pop(j), món liền sau dồn về vị trí j, nhưng vòng for chuyển sang j + 1 nên bỏ sót nó. Vòng lặp lại không dừng sau lần khớp đầu, nên remove xóa nhiều hơn một món. Sửa: return ngay sau pop(j).

## 5. checks, moves; Big-O

| Món ở | checks | moves |
|---|---|---|
| đầu | 1 | n − 1 |
| cuối | n | 0 |
| không có | n | 0 |

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| pop() trên ["A", "B", "C"] | trả "C", giỏ ["A", "B"], len = 2 | đạt |
| pop(0) trên ["A", "B", "C"] | trả "A", giỏ ["B", "C"], _data[2] là None | đạt |
| pop() trên giỏ rỗng | IndexError | đạt |
| remove("Trà") trên ["Phở", "Trà", "Trà", "Chè"] | ["Phở", "Trà", "Chè"], checks = 2 | đạt |
| remove("Cơm") trên ["Phở"] | ValueError "không tìm thấy món", giỏ giữ nguyên | đạt |
