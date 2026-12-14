# Phân tích và thiết kế: lộ trình Ahamove

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem lộ trình | Chọn `1` (`str`) | `1. <điểm 1> -> 2. <điểm 2> -> ...` | Lộ trình rỗng: `Lộ trình trống.` |
| 2. Chèn điểm dừng | `pos` (`int`, 1..n+1), `name` (`str`, 1..40 ký tự sau `strip`) | `Đã chèn vào vị trí <i> (dịch <k> điểm).` (chèn cuối `k = 0`, chèn đầu `k = n`) | `pos` không phải số nguyên: `Lỗi: Vị trí phải là số nguyên`; `pos` ngoài `[1, n+1]`: `Lỗi: Vị trí phải từ 1 đến <n+1>`; `name` rỗng/quá 40 ký tự: `Lỗi: Tên điểm dừng phải có từ 1 đến 40 ký tự` |
| 3. Xóa điểm dừng | `pos` (`int`, 1..n) | `Đã xóa <tên> (dịch <k> điểm).` (xóa cuối `k = 0`, xóa đầu `k = n - 1`) | `pos` không phải số nguyên: `Lỗi: Vị trí phải là số nguyên`; lộ trình rỗng hoặc `pos` ngoài `[1, n]`: `Lỗi: Vị trí phải từ 1 đến <n>` (khi rỗng: `... 1 đến 0`) |
| 4. Sắp lại — Đảo ngược | Chọn menu phụ `1` (`str`) | `Đã đảo ngược (<swaps> lần đổi chỗ).` | Menu phụ khác `1`/`2`: `Lựa chọn không hợp lệ.` |
| 4. Sắp lại — Bắt đầu từ điểm thứ k | Chọn menu phụ `2` (`str`), `k` (`int`, 1..n) | `Đã xoay (<swaps> lần đổi chỗ).` (`k = 1` giữ nguyên, `k = n` đưa điểm cuối lên đầu) | `k` không phải số nguyên: `Lỗi: Vị trí phải là số nguyên`; lộ trình rỗng hoặc `k` ngoài `[1, n]`: `Lỗi: Vị trí phải từ 1 đến <n>` |
| 5. Thoát / Nhập sai menu chính | Chọn `5` hoặc chuỗi khác (`str`) | `Chúc tài xế giao hàng thuận lợi!` và dừng vòng lặp | Khác `1`–`5`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Khởi tạo `route = make_route()` gồm 5 điểm dừng mẫu.
2. Lặp vô hạn (`while True`):
   - In menu chính (`show_menu()`), đọc lựa chọn `choice`.
   - Bọc khối xử lý trong `try ... except ValueError` để mọi lỗi nhập liệu chỉ in `Lỗi: <thông báo>` rồi quay lại menu, không làm dừng chương trình.
   - `choice == "1"`: duyệt `route` kèm chỉ số bắt đầu từ 1, nối bằng `" -> "` và in (hoặc báo trống nếu rỗng).
   - `choice == "2"`: đọc `pos` qua `read_pos` và `name` qua `input`; gọi `insert_stop(route, pos, name)` rồi in số điểm đã dịch.
   - `choice == "3"`: đọc `pos` qua `read_pos`; gọi `remove_stop(route, pos)` rồi in tên điểm đã xóa và số điểm đã dịch.
   - `choice == "4"`: in menu phụ; nếu `1` gọi `reverse_route(route)`, nếu `2` đọc `k` qua `read_pos` và gọi `rotate_route(route, k)`, khác thì báo `Lựa chọn không hợp lệ.`.
   - `choice == "5"`: in lời chúc và `break` kết thúc chương trình.
   - Ngược lại: báo lựa chọn không hợp lệ từ 1 đến 5.

## 3. Số điểm phải dịch

| Thao tác | Vị trí 1 | Giữa | Cuối | Big-O |
|---|---|---|---|---|
| Chèn | `n` | `n - pos + 1` (khoảng `n / 2`) | `0` | O(n) |
| Xóa | `n - 1` | `n - pos` (khoảng `n / 2`) | `0` | O(n) |

- Khi chèn, phải dịch **từ cuối về** `pos - 1` (`for i in range(len(route) - 1, idx, -1)`) để không ghi đè mất các phần tử phía sau.
- Khi xóa, phải dịch **từ trước ra sau** (`for i in range(idx, len(route) - 1)`) để lấp vị trí bị xóa rồi mới `pop()` ô cuối.

## 4. Xoay bằng ba lần đảo

Chạy tay `rotate_route(route, 3)` với `route = ["Kho Quận 1", "Chợ Bến Thành", "Nhà thờ Đức Bà", "Landmark 81", "Thảo Điền"]` (`n = 5`, đoạn đầu `0..1`, đoạn sau `2..4`):

| Bước | Lộ trình sau bước |
|---|---|
| Đảo đoạn đầu (`0..1`) | `["Chợ Bến Thành", "Kho Quận 1", "Nhà thờ Đức Bà", "Landmark 81", "Thảo Điền"]` (1 lần đổi chỗ) |
| Đảo đoạn sau (`2..4`) | `["Chợ Bến Thành", "Kho Quận 1", "Thảo Điền", "Landmark 81", "Nhà thờ Đức Bà"]` (1 lần đổi chỗ) |
| Đảo cả list (`0..4`) | `["Nhà thờ Đức Bà", "Landmark 81", "Thảo Điền", "Kho Quận 1", "Chợ Bến Thành"]` (2 lần đổi chỗ) |

**Vì sao ba lần đảo cho đúng kết quả:** Coi lộ trình gồm hai khối `A` (các phần tử `0..k-2`, tức `k - 1` điểm đầu) và `B` (các phần tử `k-1..n-1`, phần cần đưa lên đầu). Ta cần biến `AB` thành `BA`. Thực hiện đảo riêng từng đoạn cho `A^r B^r`, sau đó đảo ngược toàn bộ sẽ đổi thứ tự hai khối và đảo ngược lại bên trong mỗi khối: `(A^r B^r)^r = (B^r)^r (A^r)^r = BA`, giữ nguyên thứ tự nội bộ của cả hai đoạn.

**Số lần đổi chỗ, bộ nhớ phụ:**
- Với `k = 1`: `0` lần đổi chỗ. Với `1 < k <= n`: tổng số lần đổi chỗ là `floor((k - 1) / 2) + floor((n - k + 1) / 2) + floor(n / 2)` ≈ `n` lần (cụ thể với `n = 5, k = 3` là `1 + 1 + 2 = 4`; với `n = 200.000, k = 100.001` là `50.000 + 50.000 + 100.000 = 200.000`), độ phức tạp thời gian `O(n)`.
- Bộ nhớ phụ: thuật toán tại chỗ chỉ dùng vài biến chỉ số và hoán đổi nên tốn **O(1)** bộ nhớ phụ, tránh phải cấp phát list mới **O(n)** như cách cắt lát `route[k-1:] + route[:k-1]` (rất quan trọng khi lộ trình có hàng trăm nghìn điểm).
