# Phân tích lỗi: bộ đệm điểm GPS

## 1. _size và _capacity sau 6 lần append (mã hiện tại)

| Lần append | _size | _capacity | Số tham chiếu chép thêm |
|---|---|---|---|
| 1 | 1 | 1 | 0 |
| 2 | 2 | 3 | 1 |
| 3 | 3 | 3 | 0 |
| 4 | 4 | 5 | 3 |
| 5 | 5 | 5 | 0 |
| 6 | 6 | 7 | 5 |

Vì sao len ra 7: `__len__` trả về `self._capacity` (7) thay vì `self._size` (6), nên đếm luôn 1 ô dự phòng thành phần tử.

## 2. Chỉ số _normalize_index cho qua; chỉ số trỏ vào ô dự phòng

- Với 6 điểm (`_size = 6`, `_capacity = 7`), `_normalize_index` cộng thêm `_size` nếu `index < 0`, rồi kiểm tra `0 <= index < 7`.
- Các chỉ số được cho qua: từ `-6` đến `6` (`-6, -5, -4, -3, -2, -1, 0, 1, 2, 3, 4, 5, 6`).
- Chỉ số trỏ vào ô dự phòng: `6` (chỉ có `0` đến `5` là phần tử thật; ô `6` chứa `None`).

## 3. Tổng số lần chép khi mở rộng thêm 2 ô; Big-O

- Mở rộng xảy ra khi đầy ở các mốc sức chứa `1, 3, 5, ...` (dãy số lẻ). Sau `n` lần append có `k = n // 2` lần mở rộng.
- Tổng số tham chiếu đã chép: `1 + 3 + 5 + ... + (2k - 1) = k^2 = (n // 2)^2` (xấp xỉ `n^2 / 4`).
- Kiểm tra với `n = 10.000`: `k = 5.000`, tổng số lần chép = `5.000^2 = 25.000.000`.
- Big-O một lần append trung bình: `O(n^2) / n = O(n)`.

## 4. Các lần mở rộng khi gấp đôi; vì sao 16.383

- Khi ghi 10 điểm, các lần mở rộng:
  - Lần append thứ 2: 1 -> 2, chép 1 tham chiếu
  - Lần append thứ 3: 2 -> 4, chép 2 tham chiếu
  - Lần append thứ 5: 4 -> 8, chép 4 tham chiếu
  - Lần append thứ 9: 8 -> 16, chép 8 tham chiếu
  - Tổng số tham chiếu đã chép: `1 + 2 + 4 + 8 = 15`.
- Với 10.000 điểm: mở rộng ở các mốc sức chứa `1, 2, 4, 8, 16, 32, 64, 128, 256, 512, 1024, 2048, 4096, 8192` (tăng lên 16.384 ô). Tổng số tham chiếu đã chép = `1 + 2 + 4 + ... + 8192 = 2^14 - 1 = 16383`.

## 5. Bộ nhớ dự phòng lớn nhất; đánh đổi

- Bộ nhớ dự phòng lớn nhất: ngay sau khi mở rộng gấp đôi (từ `k` lên `2k`) và ghi thêm 1 phần tử (`_size = k + 1`), số ô dự phòng là `k - 1`, nhỏ hơn số phần tử hiện có (xấp xỉ bằng `_size`, chiếm dưới 50% `_capacity`). Khi mảng rỗng ban đầu có 1 ô dự phòng.
- Đánh đổi: chấp nhận tốn thêm tối đa gần gấp đôi bộ nhớ cho vùng đệm để giảm số lần mở rộng, đổi lấy thời gian `O(1)` khấu hao cho mỗi lần `append`.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Mảng rỗng (0 phần tử): `len(a)`, `a.copies`, đọc `a[0]` và `a[-1]` | `len == 0`, `copies == 0`, đọc `a[0]` và `a[-1]` báo `IndexError("Chỉ số ngoài phạm vi phần tử")` | Đạt |
| Đọc chỉ số `size`: mảng 6 phần tử, đọc `a[6]` | Báo `IndexError("Chỉ số ngoài phạm vi phần tử")` | Đạt |
| Đọc chỉ số `-size`: mảng 6 phần tử (`GPS1`..`GPS6`), đọc `a[-6]` | Trả về `"GPS1"` | Đạt |
| 8 lần append (đúng lúc đầy): `len(a)`, `a[0]`, `a[7]`, `a.copies`, đọc `a[8]` | `len == 8`, `a[0] == "GPS1"`, `a[7] == "GPS8"`, `copies == 7`, đọc `a[8]` báo `IndexError` | Đạt |
