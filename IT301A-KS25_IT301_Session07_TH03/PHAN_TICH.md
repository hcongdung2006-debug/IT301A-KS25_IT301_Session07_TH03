# Phân tích và thiết kế: dọn đơn Pharmacity

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1. Xem danh sách đơn** | Không | Từng dòng `<i>. <mã> \| <trạng thái> \| <tiền>`, cuối cùng in `Tổng: <n> đơn` | Danh sách rỗng: `Chưa có đơn nào.` |
| **2. Nhận đơn** | `Mã đơn` (str), `Số tiền (đồng)` (str) | `Đã nhận đơn <MÃ> (<tiền>).` (thêm trạng thái `"MOI"` vào cuối) | - Mã sai dạng: `Lỗi: Mã đơn phải có dạng PC và 4 chữ số`<br>- Số tiền sai: `Lỗi: Số tiền phải là số nguyên dương` |
| **3. Hủy đơn** | `Mã đơn` (str) | `Đã hủy <k> đơn.` (chuyển mọi đơn `"MOI"` cùng mã sang `"HUY"`) | Mã không có hoặc đã hủy hết: `Lỗi: Không có đơn <MÃ> đang chờ` |
| **4. Dọn danh sách (menu phụ)** | Chọn thao tác `1/2/3` (str) | - `1`: `Đã bỏ <k> đơn hủy. Còn <n> đơn.`<br>- `2`: `Đã gộp <k> đơn trùng. Còn <n> đơn.`<br>- `3`: `Đã đảo thứ tự danh sách.` | - Thao tác ngoài `1–3`: `Lựa chọn không hợp lệ.`<br>- Danh sách rỗng / 1 phần tử: không lỗi, giữ nguyên. |
| **5. Thoát & Menu chính** | Lựa chọn `1-5` (str) | Chọn `5` in `Đã chốt danh sách đơn. Tạm biệt!` và thoát | Nhập ngoài `1–5`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. **Khởi tạo:** Gọi `make_orders()` tạo bản sao danh sách 9 đơn mẫu ban đầu.
2. **Vòng lặp menu (`while True`):**
   * Gọi `show_menu()` in tiêu đề và 5 lựa chọn.
   * Đọc lựa chọn `choice = input("Chọn chức năng (1-5): ").strip()`.
   * **Chọn 1:** Gọi `show_orders(orders)` in danh sách các đơn kèm STT và tổng số đơn.
   * **Chọn 2:** Nhập mã đơn và số tiền, gọi `add_order(orders, code, amount_text)`. Bắt `ValueError` và in `Lỗi: <thông báo>` nếu sai.
   * **Chọn 3:** Nhập mã đơn, gọi `cancel_order(orders, code)`. Bắt `ValueError` và in `Lỗi: <thông báo>` nếu không có đơn `"MOI"` nào khớp.
   * **Chọn 4:** Gọi `clean_menu(orders)`:
     * In menu phụ (1. Bỏ đơn hủy, 2. Gộp đơn trùng liền nhau, 3. Đảo thứ tự).
     * Thực hiện `drop_cancelled`, `merge_duplicates`, hoặc `reverse_in_place` tại chỗ và in kết quả tương ứng. Nếu chọn sai in `Lựa chọn không hợp lệ.`.
   * **Chọn 5:** In `Đã chốt danh sách đơn. Tạm biệt!` và thoát (`break`).
   * **Lựa chọn khác:** In `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và lặp lại.

## 3. Chạy tay compact

Với 9 đơn mẫu (`["PC1001"(MOI), "PC1002"(HUY), "PC1003"(MOI), "PC1003"(MOI), "PC1004"(HUY), "PC1005"(MOI), "PC1005"(MOI), "PC1005"(MOI), "PC1006"(MOI)]`) dùng thuật toán hai con trỏ hoán đổi tại chỗ:

| Chỉ số đọc (`read`) | Chỉ số ghi (`write` sau bước) | Danh sách mã sau bước (gạch dưới là phần `"MOI"` ở đầu) | Số lần gán cộng dồn |
|---|---|---|---|
| `0` (`PC1001`, MOI) | `1` (`read == write`, không đổi) | `[PC1001, PC1002, PC1003, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006]` | `0` |
| `1` (`PC1002`, HUY) | `1` (bỏ qua) | `[PC1001, PC1002, PC1003, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006]` | `0` |
| `2` (`PC1003`, MOI) | `2` (đổi chỗ `1` và `2`) | `[PC1001, PC1003, PC1002, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006]` | `2` |
| `3` (`PC1003`, MOI) | `3` (đổi chỗ `2` và `3`) | `[PC1001, PC1003, PC1003, PC1002, PC1004, PC1005, PC1005, PC1005, PC1006]` | `4` |
| `4` (`PC1004`, HUY) | `3` (bỏ qua) | `[PC1001, PC1003, PC1003, PC1002, PC1004, PC1005, PC1005, PC1005, PC1006]` | `4` |
| `5` (`PC1005`, MOI) | `4` (đổi chỗ `3` và `5`) | `[PC1001, PC1003, PC1003, PC1005, PC1004, PC1002, PC1005, PC1005, PC1006]` | `6` |
| `6` (`PC1005`, MOI) | `5` (đổi chỗ `4` và `6`) | `[PC1001, PC1003, PC1003, PC1005, PC1005, PC1002, PC1004, PC1005, PC1006]` | `8` |
| `7` (`PC1005`, MOI) | `6` (đổi chỗ `5` và `7`) | `[PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1004, PC1002, PC1006]` | `10` |
| `8` (`PC1006`, MOI) | `7` (đổi chỗ `6` và `8`) | `[PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1006, PC1002, PC1004]` | `12` |

* **Kết quả trả về:** `(7, 12)` — 7 đơn `"MOI"` ở đầu đúng thứ tự nhận (`PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1006`), 2 đơn `"HUY"` (`PC1002, PC1004`) dồn xuống cuối.

## 4. remove trong vòng lặp và dồn tại chỗ

| Cách | Số phần tử bị dịch / gán | Big-O |
|---|---|---|
| **`remove` trong vòng lặp** | Với $n = 200.000$ đơn có $100.000$ đơn hủy, mỗi lần `remove` ở vị trí giữa dịch trung bình $\approx n/2$ phần tử sang trái $\Rightarrow$ tổng cộng $\approx 10^{10}$ (hàng tỷ) lượt dịch phần tử | $O(n^2)$ |
| **Dồn tại chỗ (`compact` + `del`)** | Chỉ duyệt một lượt với 2 con trỏ `read` và `write`, mỗi đơn `"MOI"` hoán đổi tối đa 1 lần ($2$ phép gán) $\Rightarrow$ tối đa $2n$ phép gán ($\le 400.000$ thao tác) | $O(n)$ |

* **Vì sao `del orders[k:]` ở cuối chỉ chạy một lần là chấp nhận được?**
  Vì toàn bộ các đơn `"HUY"` đã được gom gọn về phần đuôi kể từ chỉ số `k` trở đi. Khi cắt đoạn cuối `del orders[k:]` một lần duy nhất sau vòng lặp, không có bất kỳ phần tử nào phía sau phải dịch chuyển sang trái; Python chỉ việc giải phóng các tham chiếu ở đuôi và cập nhật lại kích thước mảng, nên toàn bộ hàm `drop_cancelled` vẫn giữ nguyên độ phức tạp tuyến tính **$O(n)$** và hoàn thành 200.000 đơn trong tích tắc.
