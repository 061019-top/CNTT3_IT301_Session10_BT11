# Phân tích và thiết kế: hàng chờ ưu tiên khách TikiNOW

## 1. Input / Output

| Hàm / phương thức | Đầu vào | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `add` | `code` (`str`), `is_vip` (`bool`, mặc định `False`) | Thêm `code` vào cuối hàng `vip` (hoặc `normal`), trả về `True` | - **Bẫy 4 (mã trùng, kể cả đổi loại `VIP` $\leftrightarrow$ `Thường`):** trả về `False`, cả hai hàng giữ nguyên<br>- **Bẫy 5:** thêm lại sau khi hàng rỗng vẫn nhận `True` |
| `serve` | Không tham số (`self`) | Mã khách (`str`) được phục vụ tiếp theo theo quy tắc ưu tiên 3 VIP – 1 thường | - **Bẫy 1 (chỉ 1 loại):** phục vụ hết hàng còn lại không dừng sau 3 lượt<br>- **Bẫy 2 & 3:** sau 1 khách thường reset chuỗi VIP về `0`; đã đủ 3 VIP mà khách thường mới vào thì phục vụ khách thường ngay<br>- **Bẫy 5 (cả 2 hàng rỗng):** trả về `None` và đặt lại `_vip_streak = 0` |
| `waiting` | Không tham số (`self`) | Bộ `(v, t)` (`tuple[int, int]`) gồm số khách VIP và khách thường đang chờ | - **Bẫy 5 (rỗng):** trả về `(0, 0)` |
| `serve_all` | `desk` (`PriorityDesk`) | `list[str]` mã khách theo thứ tự phục vụ cho đến khi hết cả hai hàng | - **Bẫy 5 (rỗng):** trả về `[]`; với `8.000` khách chạy xong trong $< 1$ giây |

## 2. Thông tin lưu thêm; bảng điều kiện chọn hàng

Ngoài hai hàng `self.vip` và `self.normal`, lớp `PriorityDesk` lưu thêm hai thuộc tính:
- `self._vip_streak` (`int`, khởi đầu `0`): đếm số khách VIP đã phục vụ liên tiếp kể từ lần phục vụ khách thường gần nhất (hoặc từ lúc hàng rỗng).
- `self._waiting_codes` (`set[str]`, khởi đầu rỗng): lưu tập mã khách đang nằm trong một trong hai hàng để kiểm tra trùng lặp khi gọi `add()` trong thời gian $O(1)$.

**Bảng điều kiện chọn hàng trong `serve()`:**

| VIP đang chờ | Thường đang chờ | Số VIP liên tiếp (`_vip_streak`) | Phục vụ & cập nhật trạng thái |
|---|---|---|---|
| Rỗng | Rỗng | Bất kỳ | Trả về `None`, đặt `_vip_streak = 0` |
| Rỗng | Có khách | Bất kỳ | Lấy đầu `normal`, đặt `_vip_streak = 0` |
| Có khách | Rỗng | Bất kỳ | Lấy đầu `vip`, tăng `_vip_streak += 1` |
| Có khách | Có khách | `< 3` (`< VIP_STREAK`) | Lấy đầu `vip`, tăng `_vip_streak += 1` |
| Có khách | Có khách | `>= 3` (`>= VIP_STREAK`) | Lấy đầu `normal`, đặt `_vip_streak = 0` |

## 3. Chạy tay ví dụ và bẫy 3

### 3.1. Chạy tay ví dụ mục 2.4 (`Thường: T1, T2`; `VIP: V1, V2, V3, V4, V5`)

| Lượt | Hàng VIP (trước lượt) | Hàng thường (trước lượt) | Số VIP liên tiếp (trước $\to$ sau) | Phục vụ |
|---|---|---|---|---|
| 1 | `[V1, V2, V3, V4, V5]` | `[T1, T2]` | `0 -> 1` | `V1` |
| 2 | `[V2, V3, V4, V5]` | `[T1, T2]` | `1 -> 2` | `V2` |
| 3 | `[V3, V4, V5]` | `[T1, T2]` | `2 -> 3` | `V3` |
| 4 | `[V4, V5]` | `[T1, T2]` | `3 -> 0` *(đạt ngưỡng 3 & có thường)* | `T1` |
| 5 | `[V4, V5]` | `[T2]` | `0 -> 1` | `V4` |
| 6 | `[V5]` | `[T2]` | `1 -> 2` | `V5` |
| 7 | `[]` | `[T2]` | `2 -> 0` *(VIP rỗng)* | `T2` |

Kết quả `serve_all`: `['V1', 'V2', 'V3', 'T1', 'V4', 'V5', 'T2']`.

### 3.2. Chạy tay Bẫy 3 (3 VIP được phục vụ trước khi `T1` và `V4` đến muộn)

| Lượt / Sự kiện | Hàng VIP | Hàng thường | Số VIP liên tiếp | Phục vụ |
|---|---|---|---|---|
| Ban đầu | `[V1, V2, V3]` | `[]` | `0` | — |
| Lượt 1 | `[V2, V3]` | `[]` | `1` | `V1` |
| Lượt 2 | `[V3]` | `[]` | `2` | `V2` |
| Lượt 3 | `[]` | `[]` | `3` | `V3` |
| `T1` vào, rồi `V4` vào | `[V4]` | `[T1]` | `3` | — |
| Lượt 4 | `[V4]` | `[]` | `3 -> 0` *(`_vip_streak >= 3` & có `T1`)* | `T1` *(ngay lập tức)* |
| Lượt 5 | `[]` | `[]` | `0 -> 1` | `V4` |

## 4. Vì sao dùng deque; đổi quy tắc sang "5 VIP rồi 2 khách thường"

- **Vì sao dùng `deque` mà không dùng `list` cho hai hàng:**
  - Hàng đợi cần thêm vào cuối (`append`) và lấy ở đầu (`popleft`). `collections.deque` thực hiện cả hai thao tác trong **$O(1)$**.
  - Nếu dùng `list` và gọi `pop(0)`, Python phải dịch toàn bộ các phần tử còn lại sang trái 1 ô, tốn **$O(n)$** mỗi lần phục vụ; với $8.000$ khách sẽ thành $O(n^2)$ và không kịp giới hạn $1$ giây.
- **Nếu đổi quy tắc thành "5 VIP rồi 2 khách thường":**
  - Với thiết kế hiện tại chỉ có 1 hằng số `VIP_STREAK = 3` (ngầm hiểu số khách thường là `1`), cần sửa: đổi `VIP_STREAK = 5`, thêm hằng số `NORMAL_STREAK = 2` và thêm bộ đếm `_normal_streak` (hoặc biến trạng thái đang ở pha phục vụ khách thường còn lại bao nhiêu lượt) để phục vụ đủ 2 khách thường liên tiếp khi có sẵn trước khi trả lượt lại cho VIP.
  - **Cách viết để đổi con số mà không phải sửa logic:** Khai báo ngay hai hằng số `VIP_STREAK` và `NORMAL_STREAK` (hoặc truyền vào `__init__(self, vip_streak=3, normal_streak=1)`) cùng logic hai pha: khi `_vip_streak >= vip_streak` và còn khách thường thì chuyển sang pha phục vụ tối đa `normal_streak` khách thường (tăng `_normal_streak` đến khi đủ `normal_streak` hoặc hết khách thường rồi mới reset `_vip_streak = 0, _normal_streak = 0`). Khi đó đổi sang `5–2` chỉ cần sửa hai hằng số mà không đụng tới mã xử lý.

## 5. Bộ dữ liệu thử

| STT | Bẫy | Dữ liệu | Kết quả mong đợi (tính tay) | Kết quả chạy thật |
|---|---|---|---|---|
| 1 | Bẫy 1 — Chỉ có VIP | `V1, V2, V3, V4` (không có thường) | `['V1', 'V2', 'V3', 'V4']` | `['V1', 'V2', 'V3', 'V4']` |
| 2 | Bẫy 1 — Chỉ có thường | `T1, T2` (không có VIP) | `['T1', 'T2']` | `['T1', 'T2']` |
| 3 | Bẫy 2 — Đếm lại sau thường | `T1, T2` và `V1..V5`, gọi `serve_all` | `['V1', 'V2', 'V3', 'T1', 'V4', 'V5', 'T2']` | `['V1', 'V2', 'V3', 'T1', 'V4', 'V5', 'T2']` |
| 4 | Bẫy 3 — Thường đến muộn | Serve `V1..V3`, thêm `T1` và `V4`, gọi `serve()` 2 lần | `T1` rồi `V4` | `T1`, `V4` |
| 5 | Bẫy 4 — Mã trùng đổi loại | Thêm `T1` (thường), gọi `add('T1', is_vip=True)` | Trả `False`, `waiting() == (0, 1)` | `False`, `(0, 1)` |
| 6 | Bẫy 5 — Rỗng rồi thêm lại | Hàng rỗng gọi `serve()`, thêm `V1`, gọi `serve()` | `None` rồi `'V1'` | `None` rồi `'V1'` |
| 7 | Bẫy 5 — 8.000 khách `< 1s` | `2.000` thường + `6.000` VIP, gọi `serve_all` | `8.000` khách xong `< 1s` | Đạt trong `test_nhieu_khach` (`0.05s` cả 8 test) |

## 6. Độ phức tạp

Gọi $v$ là số khách VIP và $t$ là số khách thường đang chờ:

| Hàm / phương thức | Big-O thời gian | Giải thích |
|---|---|---|
| `add` | **$O(1)$** trung bình | Kiểm tra trùng bằng `code in self._waiting_codes` (`set`) và thêm vào cuối `deque` đều mất $O(1)$. *(Nếu không dùng `set` mà duyệt hai `deque` sẽ là $O(v + t)$).* |
| `serve` | **$O(1)$** | Kiểm tra rỗng, lấy đầu hàng bằng `deque.popleft()` và xóa khỏi `set` đều mất $O(1)$. |
| `waiting` | **$O(1)$** | Gọi `len(self.vip)` và `len(self.normal)` đọc kích thước lưu sẵn của `deque`. |
| `serve_all` | **$O(v + t)$** | Gọi `serve()` đúng $v + t + 1$ lần, mỗi lần $O(1)$. |
