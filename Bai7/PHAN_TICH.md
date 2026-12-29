
# Phân tích lỗi: ô "Chuyến rẻ nhất"

## 1. Cây chia và các lần trộn của mã hiện tại

Dữ liệu ban đầu (6 chuyến, viết tắt theo dạng `Mã(giá)`):
`[FT101(250), FT108(290), FT102(310), FT103(250), FT110(275), FT105(290)]`

**Cây chia (`mid = len(a) // 2`):**

```text
[FT101(250), FT108(290), FT102(310), FT103(250), FT110(275), FT105(290)]
├── left:  [FT101(250), FT108(290), FT102(310)]          (mid = 3)
│   ├── left:  [FT101(250)]                              (độ dài 1 -> dừng)
│   └── right: [FT108(290), FT102(310)]                  (mid = 1)
│       ├── left:  [FT108(290)]
│       └── right: [FT102(310)]
└── right: [FT103(250), FT110(275), FT105(290)]          (mid = 3)
    ├── left:  [FT103(250)]                              (độ dài 1 -> dừng)
    └── right: [FT110(275), FT105(290)]                  (mid = 1)
        ├── left:  [FT110(275)]
        └── right: [FT105(290)]
```

**Các lần trộn của mã hiện tại (dùng dấu `<`):**

1. Trộn `[FT108(290)]` và `[FT102(310)]`: `290 < 310` đúng -> lấy `FT108`, còn lại `FT102`.
   Kết quả: `[FT108(290), FT102(310)]`
2. Trộn `[FT101(250)]` và `[FT108(290), FT102(310)]`: `250 < 290` đúng -> lấy `FT101`, nối phần còn lại.
   Kết quả: `[FT101(250), FT108(290), FT102(310)]`
3. Trộn `[FT110(275)]` và `[FT105(290)]`: `275 < 290` đúng -> lấy `FT110`, còn lại `FT105`.
   Kết quả: `[FT110(275), FT105(290)]`
4. Trộn `[FT103(250)]` và `[FT110(275), FT105(290)]`: `250 < 275` đúng -> lấy `FT103`, nối phần còn lại.
   Kết quả: `[FT103(250), FT110(275), FT105(290)]`
5. Trộn cuối `[FT101(250), FT108(290), FT102(310)]` và `[FT103(250), FT110(275), FT105(290)]`:
   - `250 < 250` **sai** -> nhảy vào `else`, lấy `FT103(250)` trước.
   - `250 < 275` đúng -> lấy `FT101(250)`.
   - `290 < 275` sai -> lấy `FT110(275)`.
   - `290 < 290` **sai** -> nhảy vào `else`, lấy `FT105(290)` trước.
   - Nối phần còn lại của nhánh trái: `FT108(290)`, `FT102(310)`.
     Kết quả cuối: `[FT103(250), FT101(250), FT110(275), FT105(290), FT108(290), FT102(310)]`

## 2. Lần trộn đưa FT103 lên trước

- `FT103` bị đưa lên trước `FT101` ở **lần trộn thứ 5 (lần trộn cuối cùng)** khi ghép nhánh trái `[FT101(250), FT108(290), FT102(310)]` với nhánh phải `[FT103(250), FT110(275), FT105(290)]`.
- Phép so sánh quyết định là `if key(left[i]) < key(right[j]):` với `left[0] = FT101` (giá `250`) và `right[0] = FT103` (giá `250`). Do `250 < 250` trả về `False`, chương trình đi vào nhánh `else` và đưa `right[0]` (`FT103`) vào `result` trước. (Tương tự, `FT105(290)` cũng bị đưa lên trước `FT108(290)` vì `290 < 290` sai.)

## 3. Tính ổn định và dấu so sánh

- **Phát biểu tính ổn định:** Một thuật toán sắp xếp được gọi là ổn định nếu hai phần tử có cùng khóa so sánh (`key`) sẽ giữ nguyên thứ tự tương đối ban đầu của chúng trong kết quả sau khi sắp xếp.
- **Cần ở bước nào trong vòng trộn:** Trong vòng lặp `while` trộn hai mảng con `left` và `right` (mà mọi phần tử ở `left` luôn đứng trước mọi phần tử ở `right` trong mảng gốc), khi `key(left[i]) == key(right[j])`, thuật toán **bắt buộc phải ưu tiên lấy `left[i]` trước**.
- **Vì sao dấu `<` làm mất tính ổn định:** Với `if key(left[i]) < key(right[j]):`, trường hợp bằng nhau (`==`) sẽ bị đẩy sang nhánh `else`, tức là lấy phần tử bên phải (`right[j]`) trước phần tử bên trái (`left[i]`). Do đó, phần tử đến sau trong mảng gốc lại đứng trước trong kết quả. Đổi `<` thành `<=` sẽ khôi phục tính ổn định.

## 4. Vì sao lỗi không lộ khi giá khác nhau

Khi mọi chuyến trong danh sách đều có giá khác nhau, trường hợp `key(left[i]) == key(right[j])` không bao giờ xảy ra. Với mọi cặp phần tử, kết quả của `<` và `<=` hoàn toàn giống nhau (chỉ có `<` hoặc `>`), nên thứ tự trả về luôn đúng.

## 5. Lát cắt với k âm và cách sửa

- Với `k = -1`: trong Python, `ranked[:-1]` nghĩa là lấy từ đầu đến phần tử áp chót (bỏ đi 1 phần tử cuối cùng). Do `ranked` có 6 chuyến, `ranked[:-1]` trả về **5 chuyến đầu**: `['FT103', 'FT101', 'FT110', 'FT105', 'FT108']` (hoặc `['FT101', 'FT103', 'FT110', 'FT108', 'FT105']` sau khi đã sửa Merge sort).
- Với `k = 0`: `ranked[:0]` trả về list rỗng `[]`.
- **Cách sửa:** Ngay đầu hàm `cheapest(trips, k)`, thêm điều kiện kiểm tra:
  ```python
  if k <= 0:
      return []
  ```

  Vừa trả về `[]` đúng đặc tả cho mọi `k <= 0`, vừa tránh tốn công sắp xếp `trips` khi không cần lấy chuyến nào.

## 6. Dùng sorted thay thế

Nếu dùng `sorted(trips, key=lambda t: t[1])` thay cho `merge_sort_by`, kết quả **vẫn giữ đúng** quy định cùng giá thì chuyến sớm trước.
**Lý do:** Hàm `sorted()` của Python sử dụng thuật toán **Timsort**, vốn được đảm bảo là **thuật toán sắp xếp ổn định**. Vì danh sách `trips` ban đầu đã xếp theo thứ tự giờ trong ngày nên các chuyến cùng giá sẽ giữ nguyên thứ tự giờ.

## 7. Độ phức tạp và ý tưởng khi k nhỏ

- **Độ phức tạp thời gian của `cheapest(trips, k)`:** $O(n \log n)$ do phải sắp xếp toàn bộ $n$ chuyến bằng Merge sort (trường hợp `k <= 0` là $O(1)$ sau khi sửa).
- **Độ phức tạp bộ nhớ phụ:** $O(n)$ cho các mảng con cắt lát, mảng `result` khi trộn và mảng `ranked` trả về.
- **Ý tưởng tối ưu khi `k` rất nhỏ (ví dụ `k = 3`) và `n` lớn:** Thay vì sắp xếp toàn bộ `n` chuyến, có thể dùng một **max-heap kích thước `k`** (duy trì `k` chuyến rẻ nhất hiện thấy, nếu gặp chuyến mới rẻ hơn đỉnh heap thì thay thế) — độ phức tạp giảm xuống $O(n \log k)$ thời gian và $O(k)$ bộ nhớ (hoặc nếu dùng `key` có thêm chỉ số ban đầu `(giá, index)` để giữ ổn định). Một cách khác là dùng `Selection` chỉ chạy `k` lượt ngoài với chi phí $O(n \cdot k)$.

## 8. Bộ dữ liệu thử

| Dữ liệu                                                                                             | Kết quả mong đợi                                                   | Kết quả sau khi sửa                                                 |
| ----------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `trips` gốc, `k = 0`                                                                             | `[]`                                                                 | `[]`                                                                 |
| `trips` gốc, `k = 10` (`k > len(trips)`)                                                       | `['FT101', 'FT103', 'FT110', 'FT108', 'FT105', 'FT102']` (6 chuyến) | `['FT101', 'FT103', 'FT110', 'FT108', 'FT105', 'FT102']` (6 chuyến) |
| `trips = []`, `k = 3` (list rỗng)                                                                | `[]`                                                                 | `[]`                                                                 |
| `[("05:00", 200, "A"), ("06:00", 200, "B"), ("07:00", 200, "C")]`, `k = 3` (3 chuyến cùng giá) | `['A', 'B', 'C']`                                                    | `['A', 'B', 'C']`                                                    |
