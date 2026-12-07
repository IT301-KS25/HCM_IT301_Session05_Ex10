# Phân tích và thiết kế: hàng chờ đơn ở bếp trung tâm

## 1. Input / Output

| Thao tác | Đầu vào | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| KitchenQueue(capacity) | capacity: int | đối tượng hàng rỗng, size = 0 | capacity <= 0, không phải int (kể cả bool, "5", 2.5): ValueError("Sức chứa phải là số nguyên dương") |
| enqueue(code) | code: str (mã đơn) | True | Bẫy 1: hàng đầy trả False, hàng giữ nguyên. Bẫy 2: ô trống ở đầu vùng vẫn dùng được, trả True. Bẫy 3: capacity 1, hàng đầy sau 1 đơn nên đơn thứ hai trả False |
| dequeue() | không có | mã đơn (str) đứng đầu | Bẫy 1: rỗng trả None. Bẫy 4: sau khi lấy, ô đó được gán None |
| peek(), size(), is_full(), to_list() | không có | peek: đơn đầu hàng; size: int; is_full: bool; to_list: list từ đầu tới cuối hàng | Hàng rỗng: peek None, size 0, is_full False, to_list [] |

## 2. Thông tin cần lưu thêm; vùng lưu trữ qua từng bước của bẫy 2

Cần lưu thêm hai số:
- _head: ô của đơn đứng đầu hàng (để dequeue và peek biết lấy ở đâu).
- _size: số đơn đang chờ (để biết ô ghi đơn mới, và biết hàng rỗng hay đầy).

Bẫy 2: hàng 3 chỗ, thêm A, B, C (đầy), lấy 2 đơn, thêm D, E.

| Bước | _data | Đầu hàng (_head) | Số đơn (_size) |
|---|---|---|---|
| Ban đầu | [None, None, None] | 0 | 0 |
| enqueue A | [A, None, None] | 0 | 1 |
| enqueue B | [A, B, None] | 0 | 2 |
| enqueue C | [A, B, C] | 0 | 3 (đầy) |
| dequeue -> A | [None, B, C] | 1 | 2 |
| dequeue -> B | [None, None, C] | 2 | 1 |
| enqueue D (ghi vào ô 0) | [D, None, C] | 2 | 2 |
| enqueue E (ghi vào ô 1) | [D, E, C] | 2 | 3 (đầy) |

Đọc từ đầu hàng: ô 2, ô 0, ô 1 nên được C, D, E. Đơn cũ (C) vẫn đứng trước đơn mới (D, E).

## 3. Công thức

- Ô ghi đơn mới: tail = (head + size) % capacity
- Ô đầu hàng sau khi lấy: head = (head + 1) % capacity

Giải thích "quay về đầu vùng": nếu head + size bằng capacity thì phép % cho ra 0, tức là ô cuối đã dùng rồi thì đi tiếp sang ô 0.
Ví dụ ở bước enqueue D: (2 + 1) % 3 = 0. Ở bước enqueue E: (2 + 2) % 3 = 1.
Vì hàng chưa đầy (size < capacity) nên ô tính ra luôn là ô trống, không đè lên đơn đang chờ.

## 4. So với list và pop(0)

- Bản cũ: mỗi pop(0) dồn mọi đơn còn lại lên một ô. Trong kịch bản chạy thử, lúc lấy hàng có 41 đơn nên dịch 40 tham chiếu. Có 199.960 lần lấy nên tổng khoảng 199.960 x 40 = 7.998.400 tham chiếu bị dịch (tối đa với hàng 50 chỗ là 49 x 200.000 = 9.800.000).
- Bản mới: mỗi lần lấy chỉ gán None và cộng head, số tham chiếu dịch là 0. Thời gian một lần lấy không phụ thuộc hàng dài hay ngắn nên không chậm dần.

Nếu sau này cho hàng tự mở rộng khi đầy: không được chép nguyên mảng cũ sang đầu mảng mới, vì đơn đầu hàng không ở ô 0 nên thứ tự sẽ sai.
Phải chép theo thứ tự hàng: new_data[i] = data[(head + i) % old_capacity] với i từ 0 tới size - 1, rồi đặt head = 0.
Ví dụ [D, E, C] với head = 2 chép thành [C, D, E, None, None, None], head = 0.

## 5. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| KitchenQueue(0), (-3), ("5"), (True) | ValueError("Sức chứa phải là số nguyên dương") | ValueError, đúng thông báo |
| Bẫy 1: capacity 2, enqueue A, B, C | True, True, False; hàng [A, B] | [True, True, False], hàng [A, B] |
| Bẫy 1: hàng rỗng, dequeue, peek, size | None, None, 0 | None, None, 0 |
| Bẫy 2: capacity 3, thêm A, B, C, lấy 2, thêm D, E | lấy được A, B; to_list [C, D, E]; đầy True | [C, D, E], đầy True |
| Bẫy 3: capacity 1, lặp 5 lần: enqueue X, enqueue Y, dequeue | mỗi vòng: True, False, X; cuối cùng dequeue trả None | đúng cả 5 vòng |
| Bẫy 4: capacity 3, thêm A, B, C rồi lấy hết | lấy A, B, C; mọi ô của _data là None | _data = [None, None, None] |
| Bẫy 5: 200.000 lượt thêm và lấy, capacity 50 | đã nấu 199960, đang chờ 40, đầu hàng GF199960, dưới 1 giây | 199960, 40, GF199960 |

## 6. Độ phức tạp

| Thao tác | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Khởi tạo KitchenQueue(capacity) | O(capacity) (tạo vùng lưu trữ một lần) | O(capacity) cho vùng lưu trữ |
| enqueue | O(1) | O(1) |
| dequeue | O(1) | O(1) |
| peek | O(1) | O(1) |
| size, is_full | O(1) | O(1) |
| to_list | O(n), n là số đơn đang chờ (n <= capacity) | O(n) cho list kết quả |

Tổng bộ nhớ của cấu trúc là O(capacity), cố định, không bao giờ cấp thêm.