# Phân tích và thiết kế: hàng chờ đơn ở bếp trung tâm

## 1. Input / Output

| Thao tác | Đầu vào | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `KitchenQueue(capacity)` | `capacity`: số nguyên dương (`int`) | Khởi tạo hàng đợi có đúng `capacity` ô nhớ | Nếu capacity không phải số nguyên dương hoặc là `bool`: báo `ValueError("Sức chứa phải là số nguyên dương")` |
| `enqueue(code)` | `code`: mã đơn, thường là chuỗi (`str`) | `True` nếu thêm thành công | Hàng đầy: trả `False`, không thay đổi dữ liệu |
| `dequeue()` | Không có | Trả về mã đơn ở đầu hàng và xóa đơn đó | Hàng rỗng: trả `None`; sau khi lấy hết, tất cả ô `_data` đều là `None` |
| `peek()` | Không có | Trả về mã đơn đầu hàng, không xóa | Hàng rỗng: trả `None` |
| `size()` | Không có | Trả về số nguyên biểu thị số đơn đang chờ | Hàng rỗng: trả `0` |
| `is_full()` | Không có | Trả về `True` nếu hàng đầy | Hàng chưa đầy hoặc rỗng: trả `False` |
| `to_list()` | Không có | Trả về list các mã đơn theo thứ tự từ đầu đến cuối | Hàng rỗng: trả về `[]` |

## 2. Thông tin cần lưu thêm; vùng lưu trữ qua từng bước của bẫy 2

Sử dụng cấu trúc dữ liệu Circular Queue (hàng đợi vòng).

Ngoài vùng lưu trữ `_data = [None] * capacity`, cần thêm ba thuộc tính:

- `_front`: chỉ số ô chứa đơn đầu hàng.
- `_rear`: chỉ số ô tiếp theo sẽ ghi đơn mới.
- `_size`: số lượng đơn hiện đang chờ.

Khởi tạo:

- `_front = 0`
- `_rear = 0`
- `_size = 0`

### Mô phỏng bẫy 2 với capacity = 3

| Bước | `_data` | Đầu hàng (`_front`) | Vị trí ghi (`_rear`) | Số đơn |
|---|---|---:|---:|---:|
| Khởi tạo | `[None, None, None]` | 0 | 0 | 0 |
| Thêm GF1 | `[GF1, None, None]` | 0 | 1 | 1 |
| Thêm GF2 | `[GF1, GF2, None]` | 0 | 2 | 2 |
| Thêm GF3 | `[GF1, GF2, GF3]` | 0 | 0 | 3 |
| Lấy GF1 | `[None, GF2, GF3]` | 1 | 0 | 2 |
| Lấy GF2 | `[None, None, GF3]` | 2 | 0 | 1 |
| Thêm GF4 | `[GF4, None, GF3]` | 2 | 1 | 2 |
| Thêm GF5 | `[GF4, GF5, GF3]` | 2 | 2 | 3 |

Thứ tự logic của hàng đợi cuối cùng là:

`GF3 → GF4 → GF5`

Mặc dù dữ liệu vật lý trong `_data` là `[GF4, GF5, GF3]`, hàng đợi vẫn đảm bảo đúng thứ tự FIFO (First In, First Out).

## 3. Công thức ô ghi và ô đầu hàng

Gọi:

- `capacity`: sức chứa tối đa.
- `front`: vị trí đầu hàng.
- `rear`: vị trí ghi tiếp theo.
- `size`: số đơn đang chờ.

### Công thức vị trí ghi đơn mới

`rear = (front + size) % capacity`

Sau khi thêm thành công:

`rear = (rear + 1) % capacity`

Đồng thời tăng `size` lên 1.

### Công thức cập nhật đầu hàng khi lấy đơn

`front = (front + 1) % capacity`

Đồng thời giảm `size` đi 1.

### Cách quay về đầu vùng

Toán tử `%` (chia lấy dư) giúp chỉ số luôn nằm trong khoảng từ `0` đến `capacity - 1`.

Ví dụ với `capacity = 3`:

- `(0 + 1) % 3 = 1`
- `(1 + 1) % 3 = 2`
- `(2 + 1) % 3 = 0`

Khi chạm ô cuối cùng, chỉ số tự quay về ô đầu tiên mà không cần dịch chuyển dữ liệu.

## 4. So với list và pop(0)

### Cách cũ sử dụng list

Khi gọi `pop(0)`, Python phải dịch chuyển các phần tử còn lại sang trái để lấp vị trí trống đầu tiên.

Nếu hàng có 50 đơn, một lần lấy có thể phải dịch chuyển 49 tham chiếu.

Nếu thực hiện 200.000 lượt lấy đơn với hàng thường xuyên đầy 50 chỗ, số tham chiếu phải dịch chuyển xấp xỉ:

`200.000 × 49 = 9.800.000 tham chiếu`

Độ phức tạp mỗi lần lấy là O(n).

### Cách mới sử dụng Circular Queue

Chỉ cập nhật `_front`, `_rear` và `_size`, không dịch chuyển phần tử.

- Thêm đơn: O(1).
- Lấy đơn: O(1).
- Bộ nhớ vùng lưu trữ luôn cố định theo `capacity`.

### Nếu muốn mở rộng bộ nhớ trong tương lai

Khi hàng đầy và cần tăng sức chứa, phải tạo vùng nhớ mới rồi sao chép các đơn theo thứ tự logic từ đầu hàng đến cuối hàng.

Công thức xác định vị trí cũ:

`old_index = (front + i) % old_capacity`

Trong đó `i` chạy từ `0` đến `size - 1`.

Mỗi đơn được sao chép vào `new_data[i]`.

Sau khi sao chép:

- Gán `_data = new_data`.
- Đặt `_front = 0`.
- Đặt `_rear = size`.
- Cập nhật capacity mới.

Như vậy, thứ tự FIFO vẫn được bảo toàn ngay cả khi đơn đầu hàng không nằm ở ô 0.

## 5. Bộ dữ liệu thử

| Dữ liệu kiểm thử | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| Capacity = 0 hoặc -1 | Báo `ValueError("Sức chứa phải là số nguyên dương")` | Chưa chạy |
| Capacity = 2, thêm GF1, GF2, GF3 | `[True, True, False]`; hàng vẫn là `[GF1, GF2]` | Chưa chạy |
| Capacity = 3, thêm GF1, GF2, GF3, lấy 2 đơn, thêm GF4, GF5 | Lấy GF1, GF2; hàng cuối có thứ tự `[GF3, GF4, GF5]` | Chưa chạy |
| Capacity = 1, thêm và lấy xen kẽ nhiều lần | Mỗi lần thêm thành công khi rỗng; mỗi lần lấy trả đúng mã đơn | Chưa chạy |
| Capacity = 2, thêm GF1, GF2 rồi lấy hết | Trả GF1, GF2; `_data = [None, None]`; size = 0 | Chưa chạy |
| Capacity = 50, thực hiện 200.000 lượt thêm và lấy | Hoàn thành trong 1 giây theo yêu cầu môi trường; không tăng kích thước `_data` | Chưa chạy |
| Hàng rỗng, gọi dequeue(), peek(), to_list() | `None`, `None`, `[]` | Chưa chạy |

Lưu ý: Cột kết quả chạy thật cần được cập nhật sau khi chạy chương trình và bộ kiểm thử `pytest -q`. Không sử dụng kết quả dự kiến thay cho kết quả thực tế.

## 6. Độ phức tạp

Gọi `n` là số đơn hiện có trong hàng và `capacity` là sức chứa tối đa.

| Thao tác | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `__init__(capacity)` | O(capacity) | O(capacity) cho vùng `_data` |
| `enqueue(code)` | O(1) | O(1) |
| `dequeue()` | O(1) | O(1) |
| `peek()` | O(1) | O(1) |
| `size()` | O(1) | O(1) |
| `is_full()` | O(1) | O(1) |
| `to_list()` | O(n) | O(n) cho list kết quả |

Tổng kết:

- Vùng lưu trữ chính `_data` có đúng `capacity` ô, chiếm O(capacity) bộ nhớ.
- Ba thuộc tính `_front`, `_rear`, `_size` chỉ chiếm O(1) bộ nhớ.
- Các thao tác thêm, lấy, xem đầu hàng, đếm số đơn và kiểm tra đầy đều có thời gian O(1).
- Không sử dụng `pop()`, `insert()`, `append()`, `remove()` hoặc `del` để thay đổi kích thước vùng lưu trữ `_data`.
- Circular Queue đảm bảo hàng đợi hoạt động ổn định, không phải dịch chuyển phần tử và không cấp phát thêm bộ nhớ trong quá trình thêm, lấy đơn.