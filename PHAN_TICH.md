# Phân tích và thiết kế: tra cứu giao dịch theo mã

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `find_transaction` | `codes` (`list[str]`), `target` (`str`), `index` (`int`, mặc định `0`) | `int`: chỉ số đầu tiên (`0..len(codes)-1`) có `normalize(codes[i]) == normalize(target)`; trả về `-1` nếu không tìm thấy. | - **Bẫy 1 (thường/khoảng trắng):** Chuẩn hóa cả `codes[i]` và `target`, trả về đúng chỉ số.<br>- **Bẫy 2 (trùng mã):** Dừng ngay ở lần gặp đầu tiên nên trả về chỉ số nhỏ nhất.<br>- **Bẫy 3 (list rỗng `[]`):** `0 >= len([])` nên trả về `-1`.<br>- **Bẫy 4 (`target` trống/toàn dấu cách):** Trả về `-1`.<br>- **Bẫy 5 (600 giao dịch, mã ở cuối):** Đệ quy theo `index` tới `599` và trả về `599`. |
| `count_matches` | `codes` (`list[str]`), `target` (`str`), `index` (`int`, mặc định `0`) | `int`: tổng số phần tử từ `index` đến cuối danh sách có `normalize(codes[i]) == normalize(target)`. | - **Bẫy 1 (thường/khoảng trắng):** Đếm đủ mọi bản ghi khớp sau chuẩn hóa.<br>- **Bẫy 2 (trùng mã):** Trả về số lần xuất hiện $\ge 2$.<br>- **Bẫy 3 (list rỗng `[]`):** Trả về `0`.<br>- **Bẫy 4 (`target` trống/toàn dấu cách):** Trả về `0`.<br>- **Bẫy 5 (600 giao dịch):** Duyệt đủ 600 phần tử mà không sao chép list. |
| `search_message` | `codes` (`list[str]`), `target` (`str`) | `str`:<br>- Khớp 1 lần: `"Tìm thấy <MÃ> ở dòng <index+1>."`<br>- Không có: `"Không tìm thấy giao dịch <MÃ>."` | - **Bẫy 1:** In `<MÃ>` đã chuẩn hóa in hoa, bỏ khoảng trắng.<br>- **Bẫy 2 (trùng mã `k > 1`):** `"Tìm thấy <MÃ> ở dòng <index+1> (mã xuất hiện <k> lần, cần kiểm tra trùng)."`<br>- **Bẫy 3 (list rỗng):** `"Không tìm thấy giao dịch <MÃ>."`<br>- **Bẫy 4 (`target` rỗng/khoảng trắng):** `"Mã giao dịch trống, vui lòng nhập lại."`<br>- **Bẫy 5 (600 giao dịch):** Trả về thông báo dòng `600` bình thường, không `RecursionError`. |

## 2. Ba câu hỏi kiểm tra

| Câu hỏi | find_transaction | count_matches |
|---|---|---|
| Cơ sở | Có 2 điểm dừng:<br>1. `index >= len(codes)` (đã duyệt hết danh sách hoặc `codes` rỗng): trả về `-1`.<br>2. `normalize(codes[index]) == clean_target`: tìm thấy phần tử đầu tiên khớp nên trả về `index` ngay. | `index >= len(codes)` (đã vượt quá phần tử cuối cùng hoặc `codes` rỗng): không còn giao dịch nào để đếm nên trả về `0`. |
| Phần ghép | Không biến đổi kết quả con: trả về nguyên vẹn giá trị `find_transaction(codes, clean_target, index + 1)` từ phần danh sách phía sau. | Cộng `matched` (`1` nếu `normalize(codes[index]) == clean_target`, ngược lại `0`) với kết quả đệ quy của phần còn lại `count_matches(codes, clean_target, index + 1)`. |
| Tiến về cơ sở | Mỗi lời gọi đệ quy tăng `index` lên `1` (`index + 1`), khoảng cách `len(codes) - index` giảm đúng `1` đơn vị sau mỗi bước và chắc chắn chạm `index >= len(codes)` sau tối đa `n` bước. | Mỗi lời gọi đệ quy tăng `index` lên `1` (`index + 1`), tiến thẳng về mốc `index >= len(codes)` sau đúng `n` bước. |

## 3. Cắt list và truyền vị trí

| Cách | Số phần tử bị sao chép với n giao dịch |
|---|---|
| `codes[1:]` | Ở lần gọi đầu sao chép `n - 1` phần tử, lần tiếp theo `n - 2` phần tử, ..., đến `1` phần tử. Tổng số phần tử bị sao chép là $(n - 1) + (n - 2) + \dots + 1 = \frac{n(n - 1)}{2} \approx \frac{n^2}{2}$ phần tử ($O(n^2)$ thời gian và bộ nhớ sao chép). |
| `index` | **`0` phần tử** bị sao chép: mọi lời gọi đều truyền tham chiếu tới cùng một danh sách `codes` gốc trong bộ nhớ và chỉ tăng biến số nguyên `index` thêm `1` ($O(1)$ cho mỗi lần chuyển bước). |

## 4. Chạy tay find_transaction(["A", "B", "C"], "C")

* **Chiều gọi xuống (tiến về trường hợp cơ sở):**
  1. `find_transaction(["A", "B", "C"], "C", index=0)`: `0 < 3`, `normalize("A") != "C"` $\rightarrow$ gọi `find_transaction(..., index=1)`.
  2. `find_transaction(["A", "B", "C"], "C", index=1)`: `1 < 3`, `normalize("B") != "C"` $\rightarrow$ gọi `find_transaction(..., index=2)`.
  3. `find_transaction(["A", "B", "C"], "C", index=2)`: `2 < 3`, `normalize("C") == "C"` $\rightarrow$ chạm trường hợp cơ sở, **trả về `2`**.
* **Chiều quay lên (trả kết quả về lời gọi ban đầu):**
  1. Khung `index=2` trả về **`2`** cho khung `index=1`.
  2. Khung `index=1` nhận `2` và trả tiếp **`2`** cho khung `index=0`.
  3. Khung `index=0` nhận `2` và trả kết quả cuối cùng là **`2`**.

## 5. Call stack khi tìm ở dòng 600; trường hợp 5.000 giao dịch

* **Call stack lúc sâu nhất khi tìm mã ở dòng 600 (`index = 599`, từ đáy $\rightarrow$ đỉnh):**
  * Ở `find_transaction`, hàm dừng ngay khi gặp `index = 599` nên có **600 khung** trên stack:
    `[Đáy] find_transaction(codes, target, 0)` $\rightarrow$ `find_transaction(..., 1)` $\rightarrow$ $\dots$ $\rightarrow$ `find_transaction(..., 598)` $\rightarrow$ `[Đỉnh] find_transaction(..., 599)` (trả về `599`).
  * Ngay sau đó `search_message` gọi `count_matches` để đếm toàn bộ danh sách để kiểm tra trùng; hàm này đi tới `index = 600` mới dừng nên đạt độ sâu **601 khung**:
    `[Đáy] count_matches(..., 0)` $\rightarrow$ $\dots$ $\rightarrow$ `count_matches(..., 599)` $\rightarrow$ `[Đỉnh] count_matches(..., 600)` (trả về `0`).
  * Cả hai đều nằm dưới ngưỡng giới hạn mặc định `1.000` khung của CPython (`sys.getrecursionlimit() == 1000`) nên chạy an toàn.
* **Trường hợp khách có 5.000 giao dịch:**
  * Để tìm ở cuối danh sách hoặc đếm toàn bộ 5.000 giao dịch, đệ quy cần tạo **5.000–5.001 khung** đồng thời trên call stack, vượt quá giới hạn mặc định `1.000` của CPython nên chương trình sẽ dừng đột ngột và báo lỗi **`RecursionError: maximum recursion depth exceeded`**.
* **Đề xuất cách xử lý:**
  * Chuyển sang dùng **vòng lặp `for` kết hợp `enumerate(codes)`** để duyệt một lượt từ đầu đến cuối danh sách (vừa ghi nhận vị trí đầu tiên `first_index`, vừa đếm tổng số lần xuất hiện `total_matches` trong cùng 1 vòng lặp): giữ nguyên danh sách `codes` gốc, không sao chép lát cắt, thời gian $O(n)$ và bộ nhớ phụ giảm xuống **$O(1)$**, không bao giờ bị tràn call stack với dữ liệu lớn.

## 6. Độ phức tạp

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `find_transaction` | $O(n)$ (tốt nhất $O(1)$ nếu khớp ở đầu, xấu nhất $O(n)$ nếu ở cuối hoặc không có) | $O(n)$ (do tối đa $n + 1$ khung hàm trên call stack; không tạo bản sao list) |
| `count_matches` | $O(n)$ (luôn duyệt đủ $n$ phần tử để đếm hết số lần trùng) | $O(n)$ (do $n + 1$ khung hàm trên call stack) |
| `search_message` | $O(n)$ (gọi tuần tự `find_transaction` rồi `count_matches`, không lồng nhau) | $O(n)$ (hai hàm chạy nối tiếp nhau nên độ sâu call stack cực đại vẫn là $n + 1$ khung) |

* **Tổng số lời gọi đệ quy trong `search_message`:**
  * Nếu `target` rỗng/toàn dấu cách: **`0` lời gọi**.
  * Nếu không tìm thấy mã trong $n$ giao dịch: `find_transaction` gọi $n + 1$ lần (`index = 0..n`), `count_matches` không được gọi $\rightarrow$ tổng **`n + 1` lời gọi**.
  * Nếu tìm thấy mã đầu tiên ở chỉ số $k$ ($0 \le k < n$): `find_transaction` gọi $k + 1$ lần (`index = 0..k`) và `count_matches` gọi $n + 1$ lần (`index = 0..n`) $\rightarrow$ tổng cộng **`(k + 1) + (n + 1) = n + k + 2` lời gọi** (tối đa $2n + 1$ lời gọi khi mã nằm ở cuối danh sách).

## 7. Bộ dữ liệu thử (6 trường hợp phủ đủ 5 bẫy)

| STT | Bẫy kiểm tra | Đầu vào `(codes, target)` | Kết quả mong đợi (tính tay) | Kết quả chạy thật | Đánh giá |
|---|---|---|---|---|---|
| 1 | Trường hợp thường | `(["MM2401", " mm2402", "MM2403 ", "MM2402", "MM2405"], "MM2403")` | `"Tìm thấy MM2403 ở dòng 3."` | `"Tìm thấy MM2403 ở dòng 3."` | Khớp |
| 2 | Bẫy 1 — Chữ thường, thừa dấu cách | `(["MM2401", " mm2402", "MM2403 ", "MM2402", "MM2405"], "mm2405 ")` | `"Tìm thấy MM2405 ở dòng 5."` | `"Tìm thấy MM2405 ở dòng 5."` | Khớp |
| 3 | Bẫy 2 — Mã bị trùng | `(["MM2401", " mm2402", "MM2403 ", "MM2402", "MM2405"], "MM2402")` | `"Tìm thấy MM2402 ở dòng 2 (mã xuất hiện 2 lần, cần kiểm tra trùng)."` | `"Tìm thấy MM2402 ở dòng 2 (mã xuất hiện 2 lần, cần kiểm tra trùng)."` | Khớp |
| 4 | Không tồn tại mã | `(["MM2401", " mm2402", "MM2403 ", "MM2402", "MM2405"], "MM9999")` | `"Không tìm thấy giao dịch MM9999."` | `"Không tìm thấy giao dịch MM9999."` | Khớp |
| 5 | Bẫy 3 — Danh sách rỗng | `([], "MM2401")` | `"Không tìm thấy giao dịch MM2401."` | `"Không tìm thấy giao dịch MM2401."` | Khớp |
| 6 | Bẫy 4 — Mã cần tìm trống | `(["MM2401", " mm2402", "MM2403 ", "MM2402", "MM2405"], "   ")` | `"Mã giao dịch trống, vui lòng nhập lại."` | `"Mã giao dịch trống, vui lòng nhập lại."` | Khớp |
| 7 | Bẫy 5 — 600 giao dịch, mã ở cuối | `([f"MM{k:05d}" for k in range(600)], "MM00599")` | `"Tìm thấy MM00599 ở dòng 600."` | `"Tìm thấy MM00599 ở dòng 600."` | Khớp |