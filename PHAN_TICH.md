# Phân tích và thiết kế: lộ trình Ahamove

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (Xem lộ trình) | Không cần nhập thêm | In một dòng dạng `1. <Tên 1> -> 2. <Tên 2> -> ...` | Lộ trình rỗng in `Lộ trình trống.` |
| 2 (Chèn điểm dừng) | `pos` (`str` số nguyên `1..n+1`), `name` (`str`, `1..40` ký tự) | Chèn đúng vị trí và in `Đã chèn vào vị trí <i> (dịch <k> điểm).` | Sai kiểu: `Lỗi: Vị trí phải là số nguyên`; ngoài khoảng: `Lỗi: Vị trí phải từ 1 đến <n+1>`; tên rỗng/quá 40 ký tự: `Lỗi: Tên điểm dừng phải có từ 1 đến 40 ký tự` (dữ liệu giữ nguyên) |
| 3 (Xóa điểm dừng) | `pos` (`str` số nguyên `1..n`) | Xóa điểm dừng và in `Đã xóa <Tên> (dịch <k> điểm).` | Sai kiểu: `Lỗi: Vị trí phải là số nguyên`; ngoài khoảng hoặc lộ trình rỗng: `Lỗi: Vị trí phải từ 1 đến <n>` (khi rỗng là `1 đến 0`) |
| 4 (Sắp lại lộ trình) | `choice` (`str`: `1` đảo ngược, `2` xoay); nếu `2` nhập thêm `k` (`str` `1..n`) | `1`: `Đã đảo ngược (<số> lần đổi chỗ).`; `2`: `Đã xoay (<số> lần đổi chỗ).` | `k = 1` giữ nguyên lộ trình (`0` lần đổi chỗ); `k = n` đưa điểm cuối lên đầu; sai `k` báo `Lỗi: Vị trí phải từ 1 đến <n>` |
| Menu chính, menu phụ | `choice` (`str`) | Chạy chức năng tương ứng; chọn `5` in `Chúc tài xế giao hàng thuận lợi!` và thoát | Menu phụ sai: `Lựa chọn không hợp lệ.`; Menu chính sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

```text
Khởi tạo route = make_route() (5 điểm dừng mẫu)
Lặp vô hạn:
    In menu chính (1..5) và đọc lựa chọn
    Nếu chọn 1 (Xem lộ trình):
        In các điểm đánh số từ 1 cách nhau bởi " -> "
    Nếu chọn 2 (Chèn điểm dừng):
        Đọc vị trí (kiểm tra số nguyên) và tên điểm dừng
        Kiểm tra vị trí trong [1, len + 1] -> kiểm tra tên 1..40 ký tự
        Thêm None ở cuối -> dịch ngược từ cuối về pos - 1 -> gán điểm mới -> in số điểm đã dịch
    Nếu chọn 3 (Xóa điểm dừng):
        Đọc vị trí -> kiểm tra trong [1, len]
        Lưu tên bị xóa -> dịch xuôi từ pos - 1 tới cuối -> pop() ô cuối -> in tên và số điểm đã dịch
    Nếu chọn 4 (Sắp lại lộ trình):
        Đọc lựa chọn (1: đảo cả list bằng hai chỉ số, 2: đọc k và xoay tại chỗ bằng 3 lần đảo đoạn)
        Nếu khác 1 và 2: in "Lựa chọn không hợp lệ."
    Nếu chọn 5 (Thoát):
        In lời chúc và dừng vòng lặp
    Khác:
        In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
```

## 3. Số điểm phải dịch

Với lộ trình có $n$ điểm dừng (vị trí giữa giả sử ở chỉ số `mid = n // 2` tính từ `0`, tức `pos = mid + 1`):

| Thao tác | Vị trí 1 | Giữa | Cuối | Big-O |
|---|---|---|---|---|
| Chèn | `n` | `n - mid` (cỡ $n/2$) | `0` (ở vị trí `n + 1`) | $O(n)$ (tốt nhất $O(1)$ ở cuối) |
| Xóa | `n - 1` | `n - 1 - mid` (cỡ $n/2$) | `0` (ở vị trí `n`) | $O(n)$ (tốt nhất $O(1)$ ở cuối) |

## 4. Xoay bằng ba lần đảo

Chạy tay `rotate_route(route, 3)` trên 5 điểm mẫu `['Kho Quận 1', 'Chợ Bến Thành', 'Nhà thờ Đức Bà', 'Landmark 81', 'Thảo Điền']` (`split = 3 - 1 = 2`):

| Bước | Lộ trình sau bước |
|---|---|
| Đảo đoạn đầu (`0..1`) | `['Chợ Bến Thành', 'Kho Quận 1', 'Nhà thờ Đức Bà', 'Landmark 81', 'Thảo Điền']` (1 lần đổi chỗ) |
| Đảo đoạn sau (`2..4`) | `['Chợ Bến Thành', 'Kho Quận 1', 'Thảo Điền', 'Landmark 81', 'Nhà thờ Đức Bà']` (1 lần đổi chỗ) |
| Đảo cả list (`0..4`) | `['Nhà thờ Đức Bà', 'Landmark 81', 'Thảo Điền', 'Kho Quận 1', 'Chợ Bến Thành']` (2 lần đổi chỗ) |

- **Vì sao ba lần đảo cho đúng kết quả?** Gọi đoạn đầu là $A$ (`k - 1` phần tử đầu) và đoạn sau là $B$ (`n - k + 1` phần tử cuối). Đảo riêng từng đoạn cho $A^R B^R$, rồi đảo toàn bộ $(A^R B^R)^R$ sẽ lật thứ tự $B^R$ lên trước và lật lại thành $B$ đồng thời lật $A^R$ thành $A$, thu được đúng $B A$.
- **Số lần đổi chỗ theo $n$:** Với $k > 1$, ba lần đảo có tổng số lần đổi chỗ bằng $\lfloor\frac{k-1}{2}\rfloor + \lfloor\frac{n-k+1}{2}\rfloor + \lfloor\frac{n}{2}\rfloor \le n$ (khi $n$ lớn thì xấp xỉ $n$ lần đổi chỗ; với `200.000` điểm chỉ mất dưới 2 giây).
- **Bộ nhớ phụ so với cách cắt lát:** Cách ba lần đảo chỉ dùng vài biến chỉ số nguyên nên bộ nhớ phụ là **$O(1)$**, còn cách cắt lát `route[k-1:] + route[:k-1]` tạo danh sách mới phải cấp phát thêm **$O(n)$** bộ nhớ phụ.
