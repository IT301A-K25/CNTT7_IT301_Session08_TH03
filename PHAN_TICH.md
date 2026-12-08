# Phân tích và thiết kế — Hệ thống danh sách đặt cọc trước của CellphoneS

## 1. Input / Output từng chức năng (thường và các bẫy)

### Chức năng 1 — Xem danh sách
- **1.1 Xem toàn bộ**
  - **Input:** Chọn `1` ở menu chính, chọn `1` ở menu phụ.
  - **Output (thường):** Chuỗi `to_text()` dạng `KH101 -> KH102 -> ... -> None` và dòng `Tổng: <n> khách`.
  - **Bẫy danh sách rỗng:** In `None` và `Tổng: 0 khách`.
- **1.2 Xem một trang 3 khách (`page`)**
  - **Input:** Chọn `1` -> `2`, nhập vị trí bắt đầu `start_text` (đếm từ 1).
  - **Output (thường):** Danh sách tối đa 3 cặp `(vị trí, mã)` in dạng `<vị trí>. <mã>`.
  - **Bẫy 3 (Trang cuối):** Nếu `start = n - 1`, chỉ trả về 2 khách (`n - 1` và `n`); nếu `start = n`, chỉ trả về 1 khách.
  - **Bẫy 4 (Vị trí sai):** `0`, `< 0`, `> n` -> `Lỗi: Vị trí phải từ 1 đến <n>`; không phải số nguyên -> `Lỗi: Vị trí phải là số nguyên`.
  - **Bẫy 5 (Danh sách rỗng):** `Lỗi: Danh sách đặt cọc đang trống`.
- **Bẫy 5 (Menu phụ sai):** Nhập khác `1`, `2` -> `Lựa chọn không hợp lệ.`.

### Chức năng 2 — Khách đặt cọc (`deposit`)
- **Input:** Mã khách `text` (chuỗi).
- **Output (thường):** Chuẩn hóa viết hoa, bỏ khoảng trắng hai đầu; thêm vào cuối (`add_last`); trả về `(mã, vị trí mới)` và in `Đã nhận cọc của <mã>, vị trí <vị trí>.`.
- **Bẫy 2 (Danh sách rỗng):** Node mới vừa là `head` vừa là `tail`, vị trí là `1`.
- **Bẫy 5 (Mã sai / trùng):**
  - Sai dạng (không phải `KH` + 3 chữ số) -> `Lỗi: Mã khách phải có dạng KH và 3 chữ số`.
  - Đã tồn tại trong danh sách -> `Lỗi: Khách <mã> đã có trong danh sách`.

### Chức năng 3 — Chèn khách ưu tiên (`prioritize`)
- **Input:** Mã khách `text`, vị trí `position_text` (từ `1` đến `n + 1`).
- **Output (thường):** Trả về `(mã, vị trí)` và in `Đã chèn <mã> vào vị trí <vị trí>.`.
- **Bẫy 1 (Chèn cuối `n + 1`):** Cập nhật `tail` trỏ tới node mới.
- **Bẫy 2 (Chèn đầu `1` / danh sách rỗng):** Cập nhật `head` trỏ tới node mới; nếu rỗng thì `tail` cũng trỏ tới node mới.
- **Bẫy 4 & 5 (Kiểm tra mã trước, vị trí sau):**
  - Kiểm tra mã hợp lệ và chưa trùng trước; nếu sai báo lỗi mã ngay, không kiểm tra vị trí.
  - Vị trí không phải số nguyên -> `Lỗi: Vị trí phải là số nguyên`.
  - Vị trí ngoài `1..n + 1` -> `Lỗi: Vị trí phải từ 1 đến <n + 1>`.

### Chức năng 4 — Hủy suất theo vị trí (`cancel_at`)
- **Input:** Vị trí `position_text` (từ `1` đến `n`).
- **Output (thường):** Xóa node ở vị trí đó, trả về `(mã, vị trí)` và in `Đã hủy suất của <mã> (vị trí <vị trí>).`.
- **Bẫy 1 (Hủy cuối `n`):** Cập nhật `tail` lùi về node trước đó (`prev`).
- **Bẫy 2 (Hủy đầu `1` / node duy nhất):** Cập nhật `head = head.next`; nếu danh sách chỉ có 1 node thì `head` thành `None` và `tail` cũng thành `None`.
- **Bẫy 4 & 5:**
  - Danh sách rỗng -> `Lỗi: Danh sách đặt cọc đang trống`.
  - Vị trí không phải số nguyên -> `Lỗi: Vị trí phải là số nguyên`.
  - Vị trí ngoài `1..n` -> `Lỗi: Vị trí phải từ 1 đến <n>`.

### Chức năng 5 & Menu chính sai
- Nhập `5`: In `Đã lưu danh sách đặt cọc. Tạm biệt!` và thoát vòng lặp.
- Nhập khác `1..5`: In `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`.

## 2. Luồng chương trình chính (`main.py`)
1. Khởi tạo `customers = make_list()` (gồm `KH101` đến `KH105`).
2. Lặp vô hạn:
   - Gọi `show_menu()` và đọc `choice`.
   - Nếu `choice == "1"`: in menu phụ, đọc `view_choice` (`1`: in `to_text()` và `Tổng: <n> khách`; `2`: đọc `Từ vị trí`, gọi `page()` trong `try/except ValueError`; khác: in `Lựa chọn không hợp lệ.`).
   - Nếu `choice == "2"`: đọc `Mã khách`, gọi `deposit()` trong `try/except ValueError`.
   - Nếu `choice == "3"`: đọc `Mã khách`, `Vị trí chèn`, gọi `prioritize()` trong `try/except ValueError`.
   - Nếu `choice == "4"`: đọc `Vị trí hủy`, gọi `cancel_at()` trong `try/except ValueError`.
   - Nếu `choice == "5"`: in lời chào tạm biệt và `break`.
   - Ngược lại: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`.

## 3. Sơ đồ con trỏ

### Chèn vào vị trí 1 (chỉ số 0)
- Đổi `next`: `new_node.next = head`
- Đổi `head`: `head = new_node`
- Đổi `tail`: chỉ đổi khi danh sách ban đầu rỗng (`tail = new_node`).

```text
Trước: head -> [A] -> [B] -> None (tail = B)
Chèn X: [X].next = head
        head = [X]
Sau:   head -> [X] -> [A] -> [B] -> None (tail = B)
```

### Chèn vào giữa (ví dụ vị trí `k`, đứng sau `prev` ở chỉ số `k - 2`)
- Đổi `next`: `new_node.next = prev.next`, sau đó `prev.next = new_node`.
- Đổi `head`, `tail`: không đổi.

```text
Trước: ... -> [prev] -> [curr] -> ...
Chèn X: [X].next = [curr]; [prev].next = [X]
Sau:   ... -> [prev] -> [X] -> [curr] -> ...
```

### Chèn vào vị trí `n + 1` (sau `tail`)
- Đổi `next`: `new_node.next = None`, `tail.next = new_node`.
- Đổi `tail`: `tail = new_node`.
- Đổi `head`: chỉ đổi khi danh sách rỗng (`head = new_node`).

```text
Trước: ... -> [tail] -> None
Chèn X: [tail].next = [X] -> None; tail = [X]
```

### Hủy vị trí `n` (xóa `tail`)
- Trường hợp `n = 1` (node duy nhất): `head = None`, `tail = None`.
- Trường hợp `n > 1`: duyệt tới `prev` (node thứ `n - 1`), đổi `prev.next = None`, đổi `tail = prev`. `head` không đổi.

```text
Trước: ... -> [prev] -> [tail] -> None
Hủy n: [prev].next = None; tail = [prev]
```

## 4. Số node đi qua, Big-O và so sánh với `list` Python

- **Số node phải đi qua khi chèn/hủy ở vị trí `k` (1-based):**
  - Chèn ở vị trí `1` (`index = 0`): đi qua `0` node (thao tác trực tiếp trên `head`).
  - Chèn ở vị trí `k` (`2 <= k <= n + 1`): đi qua `k - 1` node để tới `prev` ở chỉ số `k - 2`.
  - Hủy ở vị trí `1` (`index = 0`): đi qua `0` node.
  - Hủy ở vị trí `k` (`2 <= k <= n`): đi qua `k - 1` node để tới `prev` ở chỉ số `k - 2`.
- **Độ phức tạp Big-O (với `n` là số khách):**
  - `get(index)`: $O(n)$ (trung bình $O(n)$, tốt nhất $O(1)$ tại đầu).
  - `insert_at(index, value)`: $O(n)$ do phải duyệt tìm `prev` (tại đầu là $O(1)$).
  - `remove_at(index)`: $O(n)$ do phải duyệt tìm `prev` (tại đầu là $O(1)$).
  - `page(customers, start_text)`: $O(n)$ (gồm đếm `count()`, tìm vị trí và lấy tối đa 3 phần tử bằng `get()`).
- **So với `list` Python khi chèn ở vị trí 1:**
  - Danh sách liên kết đơn: $O(1)$ — chỉ tạo 1 node mới và đổi 1 con trỏ `head` (và `tail` nếu rỗng), không dịch chuyển phần tử nào.
  - `list` Python (mảng động): $O(n)$ — phải dịch chuyển toàn bộ `n` phần tử hiện có sang phải 1 ô nhớ để chừa chỗ ở chỉ số `0`.
