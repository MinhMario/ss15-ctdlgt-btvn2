# Phân tích và thiết kế: lượt dùng mã khuyến mãi

## 1. Input / Output

| Hàm / phương thức | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `normalize(text)` | `text` (`str`) | Chuỗi đã bỏ khoảng trắng hai đầu và đổi sang chữ in hoa (`str`) | Bẫy 3: `" xanh50"` -> `"XANH50"`, `"kh001 "` -> `"KH001"` |
| `add_code(code, max_uses)` | `code` (`str`), `max_uses` (`int`, $\ge 1$) | `"Đã thêm mã <MÃ> (<max_uses> lượt)"` và lưu vào `self._remaining` | Bẫy 3 & 4 (trùng mã kể cả khác hoa thường/khoảng trắng): `"Mã đã tồn tại: <MÃ>"` (không ghi đè số lượt).<br>Bẫy 4 (`max_uses < 1` hoặc không phải `int`): `"Số lượt không hợp lệ: <max_uses>"` (không thêm). |
| `use(customer, code)` | `customer` (`str`), `code` (`str`) | Trừ 1 lượt, lưu `(khách, mã)` vào `self._used`, trả `"Áp dụng <MÃ> cho <KHÁCH> (còn <còn_lại> lượt)"` | Mã chưa có: `"Mã không tồn tại: <MÃ>"`.<br>Bẫy 1 & 3 (cùng khách dùng lại cùng mã, kể cả khác hoa thường): `"<KHÁCH> đã dùng mã <MÃ>"` (không trừ lượt; dùng **mã khác** vẫn hợp lệ).<br>Bẫy 2 (hết lượt): `"Mã <MÃ> đã hết lượt"` (số lượt giữ `0`, không âm).<br>Bẫy 5 (100.000 yêu cầu / 60.000 lượt): xong < 2 giây, đúng 60.000 lần áp dụng. |
| `remaining(code)` | `code` (`str`) | Số nguyên `>= 0` là số lượt còn lại của mã (sau khi `normalize(code)`) | Mã không tồn tại: trả `-1`. |

## 2. Chạy tay use của kịch bản

Ban đầu sau 3 lệnh `add_code`: `self._remaining = {"XANH50": 2}`, `self._used = set()`.

| Lệnh | Lượt còn lại `XANH50` | Các cặp `(khách, mã)` đã dùng | Thông báo |
|---|---|---|---|
| `use("KH001", "XANH50")` | `1` | `{("KH001", "XANH50")}` | `Áp dụng XANH50 cho KH001 (còn 1 lượt)` |
| `use("kh001", " xanh50")` | `1` (không đổi) | `{("KH001", "XANH50")}` | `KH001 đã dùng mã XANH50` |
| `use("KH002", "XANH50")` | `0` | `{("KH001", "XANH50"), ("KH002", "XANH50")}` | `Áp dụng XANH50 cho KH002 (còn 0 lượt)` |
| `use("KH003", "XANH50")` | `0` | `{("KH001", "XANH50"), ("KH002", "XANH50")}` | `Mã XANH50 đã hết lượt` |
| `use("KH003", "TET2026")` | `0` | `{("KH001", "XANH50"), ("KH002", "XANH50")}` | `Mã không tồn tại: TET2026` |
| `remaining("XANH50")`, `remaining("TET2026")` | `0` (và `-1` cho `TET2026`) | Không đổi | `Còn lại: 0 -1` |

*(Ghi chú: kịch bản có 5 lệnh `use` + 1 dòng in `remaining`, tất cả đều khớp 100% với kết quả chạy thật.)*

### Kịch bản tự thiết kế (3 khách dùng mã 2 lượt, xen kẽ khách dùng lại)

Thêm mã `TET50` có `2` lượt; lần lượt gọi:
1. `use("KH10", "TET50")` -> Dự đoán: `Áp dụng TET50 cho KH10 (còn 1 lượt)` | Chạy thật: khớp.
2. `use(" kh10 ", "tet50")` -> Dự đoán: `KH10 đã dùng mã TET50` (còn 1 lượt) | Chạy thật: khớp.
3. `use("KH20", "TET50")` -> Dự đoán: `Áp dụng TET50 cho KH20 (còn 0 lượt)` | Chạy thật: khớp.
4. `use("KH10", "TET50")` -> Dự đoán: `KH10 đã dùng mã TET50` (kiểm tra "đã dùng" trước "hết lượt") | Chạy thật: khớp.
5. `use("KH30", "TET50")` -> Dự đoán: `Mã TET50 đã hết lượt` | Chạy thật: khớp.

## 3. Thiết kế dữ liệu, khóa tuple

Để cả hai truy vấn **"mã còn mấy lượt"** và **"khách đã dùng mã này chưa"** đều chạy trong **$O(1)$ trung bình**, ta dùng hai bảng băm:
- `self._remaining` (`dict`): ánh xạ `code_norm -> số lượt còn lại`. Kiểm tra tồn tại, đọc và trừ lượt đều là $O(1)$ trung bình.
- `self._used` (`set`): lưu các cặp `(customer_norm, code_norm)` đã áp dụng thành công. Kiểm tra `(customer_norm, code_norm) in self._used` và `add(...)` đều là $O(1)$ trung bình.

**Vì sao cặp `(khách, mã)` phải là `tuple` (không phải `list`)?**
- Phần tử của `set` (hoặc khóa của `dict`) trong Python bắt buộc phải **hashable** (băm được và bất biến — immutable) để giá trị `hash()` không đổi trong suốt thời gian nằm trong bảng băm.
- `tuple` gồm hai chuỗi `(str, str)` là bất biến nên tính được `hash()`, còn `list` là khả biến (mutable) nên không hashable (đưa `list` vào `set` sẽ báo `TypeError: unhashable type: 'list'`).

## 4. Thứ tự kiểm tra

Trong `use(customer, code)`, thứ tự kiểm tra bắt buộc là:
1. **Mã có tồn tại không** (`code_norm not in self._remaining`)
2. **Khách đã dùng mã này chưa** (`(customer_norm, code_norm) in self._used`)
3. **Mã còn lượt không** (`self._remaining[code_norm] == 0`)

**Ảnh hưởng nếu đổi thứ tự giữa (2) "đã dùng" và (3) "hết lượt":**
- **Ví dụ:** Mã `A` có `1` lượt. `KH1` dùng mã `A` thành công -> `A` còn `0` lượt và `("KH1", "A")` đã có trong `self._used`. Sau đó `KH1` tiếp tục gọi `use("KH1", "A")`:
  - **Đúng thứ tự (2 trước 3):** báo `"KH1 đã dùng mã A"` (đúng nguyên nhân khách đang cố dùng lại mã của mình, giúp màn hình thống kê lý do từ chối chính xác).
  - **Đổi ngược (3 trước 2):** báo sai thành `"Mã A đã hết lượt"`, làm sai lệch số liệu thống kê lý do từ chối và không đạt test `test_khach_da_dung_bao_truoc_het_luot` (cũng như lượt cuối của `test_100000_luot`).

## 5. Chi phí nếu dùng list

Nếu lưu danh sách khách đã dùng của mỗi mã bằng `list` thay vì `set`:
- Trong kịch bản Bẫy 5 (100.000 yêu cầu của 80.000 khách cho mã `TET` có 60.000 lượt):
  - 60.000 lượt đầu đều là khách mới (phải duyệt hết danh sách hiện tại để khẳng định chưa có): số phép so sánh là $0 + 1 + 2 + \dots + 59.999 = \frac{60.000 \times 59.999}{2} \approx \mathbf{1,8 \times 10^9}$ phép so sánh.
  - 20.000 lượt tiếp theo (khách 60.000..79.999, chưa có trong `list` 60.000 phần tử): mỗi lượt quét đủ 60.000 phần tử -> $20.000 \times 60.000 = \mathbf{1,2 \times 10^9}$ phép so sánh.
  - 20.000 lượt cuối (khách 0..19.999, nằm ở phần đầu `list`): trung bình ~10.000 phép so sánh mỗi lượt -> $\approx \mathbf{2 \times 10^8}$ phép so sánh.
- **Tổng cộng khoảng $3,2 \times 10^9$ (hơn 3 tỉ) phép so sánh** ($O(n^2)$), mất hàng phút trong Python — vượt xa giới hạn 2 giây. Dùng `set` giảm xuống $O(1)$ mỗi lượt -> chỉ khoảng $100.000$ thao tác băm (chạy xong trong ~0,13 giây).

## 6. Bộ dữ liệu thử

| Đầu vào | Bẫy phủ | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|---|
| `add_code("XANH50", 5)`, `use("KH001", "XANH50")`, `use("kh001 ", "xanh50")` | Bẫy 1 & 3 (dùng lại mã, khác hoa thường) | Lần 1: `"Áp dụng XANH50 cho KH001 (còn 4 lượt)"`; lần 2: `"KH001 đã dùng mã XANH50"`; `remaining == 4` | Khớp (Đạt) |
| `add_code("A", 3)`, `add_code("B", 3)`, `use("KH1", "A")`, `use("KH1", "B")` | Bẫy 1 (cùng khách dùng mã khác) | Cả hai đều `"Áp dụng ..."` thành công | Khớp (Đạt) |
| `add_code("XANH50", 1)`, `use("KH001", "XANH50")`, `use("KH002", "XANH50")` | Bẫy 2 (hết lượt, không âm) | Lần 2: `"Mã XANH50 đã hết lượt"`; `remaining("XANH50") == 0` | Khớp (Đạt) |
| `add_code("A", 1)`, `use("KH1", "A")`, `use("KH1", "A")` | Thứ tự kiểm tra (đã dùng trước hết lượt) | Lần 2: `"KH1 đã dùng mã A"` | Khớp (Đạt) |
| `add_code("XANH50", 2)`, `add_code(" xanh50", 9)`, `add_code("SANBAY", 0)` | Bẫy 4 (thêm mã trùng & lượt < 1) | `"Mã đã tồn tại: XANH50"`, `"Số lượt không hợp lệ: 0"`; `remaining("XANH50") == 2`, `remaining("SANBAY") == -1` | Khớp (Đạt) |
| `add_code("TET", 60000)` + 100.000 lượt `use("KH%06d" % (i % 80000), "TET")` | Bẫy 5 (tải đợt Tết) | Xong < 2s; đúng 60.000 lần áp dụng; `remaining == 0`; lượt cuối `"KH019999 đã dùng mã TET"` | Xong trong 0.13s, khớp hoàn toàn (Đạt) |

## 7. Độ phức tạp

Gọi $C$ là số mã khuyến mãi đã thêm vào hệ thống và $U$ là số lượt áp dụng thành công (số cặp `(khách, mã)` trong `self._used`):

| Hàm / phương thức | Thời gian (trung bình) | Bộ nhớ phụ | Lý do |
|---|---|---|---|
| `normalize(text)` | $O(L)$ ($L$ là độ dài chuỗi, thực tế rất nhỏ nên $O(1)$) | $O(L)$ | Tạo chuỗi mới sau `strip()` và `upper()`. |
| `add_code(code, max_uses)` | $O(1)$ | $O(1)$ cho mỗi mã (tổng `self._remaining` là $O(C)$) | Kiểm tra và gán 1 khóa trong `dict`. |
| `use(customer, code)` | $O(1)$ | $O(1)$ cho mỗi lần thành công (tổng `self._used` là $O(U)$) | Tra cứu `dict`, kiểm tra và thêm `tuple` vào `set` đều $O(1)$ trung bình. |
| `remaining(code)` | $O(1)$ | $O(1)$ | Gọi `dict.get()` trực tiếp theo mã đã chuẩn hóa. |
| **Tổng bộ nhớ của `PromoBook`** | — | **$O(C + U)$** | Lưu $C$ mục trong `self._remaining` và $U$ cặp trong `self._used`. |
