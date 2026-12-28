# Phân tích và thiết kế: tra cứu hàng loạt mã vận đơn

## 1. Input / Output

Các hàm nhận list mã dạng `list[str]`. Mỗi mã là chuỗi; khi tra cứu, `lookup_report` gọi `normalize` để bỏ khoảng trắng ở hai đầu và chuyển chữ thường thành chữ hoa. `normalize` là hàm có sẵn và được giữ nguyên.

| Hàm | Đầu vào (kiểu dữ liệu) | Giá trị trả về khi bình thường | Xử lý các trường hợp biên / bẫy |
|---|---|---|---|
| `is_strictly_sorted(codes)` | `codes: list[str]` | `bool`. Trả `True` khi mọi phần tử đứng trước nhỏ hơn hẳn phần tử đứng sau. | List rỗng `[]` và list một mã đều trả `True`. Nếu có một cặp giảm (`codes[i] > codes[i+1]`) hoặc trùng (`codes[i] == codes[i+1]`) thì trả `False`. Do đó list bị đảo thứ tự hoặc có mã trùng đều bị từ chối. Thời gian kiểm tra là một lượt duyệt các cặp liền kề. |
| `find_code(codes, code)` | `codes: list[str]` đã tăng ngặt; `code: str` là mã cần tìm | `tuple[int \| None, int]`: phần tử đầu là vị trí nếu tìm thấy, nếu không là `None`; phần tử sau là số lần xét `codes[mid]`. | List rỗng trả `(None, 0)` vì vòng lặp không chạy. List một mã tìm thấy trả `(0, 1)`; không tìm thấy trả `(None, 1)`. Mã đầu/cuối và mã nằm ngoài hai đầu đều được xử lý bằng cách thu hẹp khoảng tìm kiếm. Hàm này có tiền điều kiện `codes` đã tăng ngặt; việc kiểm tra tiền điều kiện được `lookup_report` thực hiện trước. |
| `lookup_report(codes, queries)` | `codes: list[str]` là danh sách mã giao trong ngày; `queries: list[str]` là danh sách mã nhân viên dán vào | `list[str]`: một dòng cho mỗi mã hợp lệ sau chuẩn hóa, một dòng bỏ qua cho mã rỗng (nếu có), cuối cùng là dòng tổng. | Nếu `codes` không tăng ngặt hoặc có mã trùng, trả **duy nhất** `['Danh sách mã chưa xếp tăng dần hoặc có mã trùng']`, không tra bất kỳ truy vấn nào. Mỗi truy vấn được chuẩn hóa trước khi tìm; chuỗi rỗng trả `(trống): bỏ qua` và không tăng số lượt/bước. Nếu `codes=[]`, mã không rỗng trả `không có, 0 bước`; bước tuần tự cũng bằng 0. Nếu `queries=[]`, kết quả chỉ có dòng tổng 0 lượt. Với mã đầu/cuối/ngoài phạm vi, hàm ghi đúng vị trí hoặc `không có` cùng số bước nhị phân. |

**Quy ước đếm bước:** một bước nhị phân là một lần tính `mid` và xét `codes[mid]`, kể cả khi so sánh đó tìm thấy mã. Bước tuần tự được tính theo yêu cầu, không chạy tìm tuần tự thật: tìm thấy ở vị trí `p` thì tính `p + 1`; không tìm thấy thì tính `len(codes)`. Mã rỗng không phải một lượt tra.

## 2. Giải thuật `find_code` và lưu đồ

Dùng hai biên `left` và `right` để giữ đoạn còn có thể chứa mã cần tìm. Mỗi vòng lặp xét phần tử ở chính giữa đoạn.

1. **B1:** Gán `left = 0`, `right = len(codes) - 1`, `steps = 0`.
2. **B2:** Nếu `left > right`, đoạn tìm kiếm đã rỗng; trả `(None, steps)`.
3. **B3:** Tính `mid = (left + right) // 2`.
4. **B4:** Tăng `steps` lên 1 vì chuẩn bị xét `codes[mid]`.
5. **B5:** Nếu `codes[mid] == code`, trả `(mid, steps)`.
6. **B6:** Nếu `codes[mid] < code`, mã cần tìm chỉ có thể nằm bên phải; cập nhật `left = mid + 1`.
7. **B7:** Ngược lại, mã cần tìm chỉ có thể nằm bên trái; cập nhật `right = mid - 1`.
8. **B8:** Quay lại B2 và tiếp tục cho đến khi tìm thấy hoặc đoạn tìm kiếm rỗng.

### Lưu đồ

```mermaid
flowchart TD
    A([Bắt đầu]) --> B[left = 0; right = len(codes) - 1; steps = 0]
    B --> C{left <= right?}
    C -- Không --> D[Trả về None, steps]
    C -- Có --> E[mid = (left + right) // 2]
    E --> F[steps = steps + 1; xét codes[mid]]
    F --> G{codes[mid] == code?}
    G -- Có --> H[Trả về mid, steps]
    G -- Không --> I{codes[mid] < code?}
    I -- Có --> J[left = mid + 1]
    I -- Không --> K[right = mid - 1]
    J --> C
    K --> C
    D --> L([Kết thúc])
    H --> L
```

## 3. Chạy tay tra `GH10230`

Danh sách đã tăng ngặt:

| Vị trí | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---:|---|---|---|---|---|---|---|---|
| Mã | GH10021 | GH10047 | GH10052 | GH10088 | GH10113 | GH10160 | GH10194 | GH10230 |

Mã cần tìm là `GH10230`.

| Lần | `left` | `right` | `mid` | `codes[mid]` | So sánh và cập nhật |
|---:|---:|---:|---:|---|---|
| 1 | 0 | 7 | 3 | `GH10088` | `GH10088 < GH10230`, cập nhật `left = 4`. Đã xét 1 bước. |
| 2 | 4 | 7 | 5 | `GH10160` | `GH10160 < GH10230`, cập nhật `left = 6`. Đã xét 2 bước. |
| 3 | 6 | 7 | 6 | `GH10194` | `GH10194 < GH10230`, cập nhật `left = 7`. Đã xét 3 bước. |
| 4 | 7 | 7 | 7 | `GH10230` | Bằng mã cần tìm, dừng và trả vị trí 7. Đã xét 4 bước. |

Kết quả: **`(7, 4)`**. Báo cáo ghi `GH10230: vị trí 7, 4 bước`. Nếu tìm tuần tự từ đầu, phải xét 8 mã nên số bước tuần tự được cộng là `7 + 1 = 8`.

## 4. Kiểm tra thứ tự một lần hay từng lượt

Gọi `n` là số mã trong danh sách giao trong ngày và `q` là số lượt tra hợp lệ (không tính mã rỗng).

- **Kiểm tra một lần khi nạp:** `is_strictly_sorted` duyệt tối đa `n - 1` cặp liền kề, chi phí `O(n)`. Sau đó mỗi truy vấn chỉ chạy tìm kiếm nhị phân `O(log n)`. Tổng chi phí cho một danh sách được nạp và một đợt đối soát là **`O(n + q log n)`**.
- **Kiểm tra lại ở mọi lượt tra:** phải duyệt tối đa `n - 1` cặp trước mỗi truy vấn, chi phí phần kiểm tra là `O(qn)`, rồi vẫn phải tìm nhị phân `O(q log n)`. Tổng là **`O(qn + q log n)`**.

Với `n = 100.000`, `q = 10.000`, kiểm tra một lần cần khoảng 99.999 phép so sánh liền kề. Nếu kiểm tra lại cho mọi lượt thì riêng phần kiểm tra cần `999.990.000` phép so sánh liền kề. Vì danh sách không thay đổi trong một đợt đối soát, kiểm tra một lần khi nạp vừa đủ bảo vệ điều kiện đúng của tìm kiếm nhị phân, vừa tránh lặp lại công việc không cần thiết. Nếu danh sách bị thay đổi sau khi kiểm tra thì phải kiểm tra lại trước khi tiếp tục tra cứu.

## 5. Bộ dữ liệu thử

Các kết quả mong đợi dưới đây được tính theo quy tắc đếm bước trước khi chạy. Cột cuối ghi lại kết quả thực tế từ `lookup_report`; các trường hợp đều khớp.

| STT | Đầu vào | Kết quả mong đợi (tính tay) | Kết quả chạy thật |
|---:|---|---|---|
| 1 | `codes` là 8 mã trong kịch bản; `queries = [" gh10021 "]` | `['GH10021: vị trí 0, 3 bước', 'Tổng: 1 lượt, 3 bước nhị phân, 1 bước tuần tự']` | Khớp: `['GH10021: vị trí 0, 3 bước', 'Tổng: 1 lượt, 3 bước nhị phân, 1 bước tuần tự']` |
| 2 | `codes = ["GH10047", "GH10021"]`; `queries = ["GH10021"]` | `['Danh sách mã chưa xếp tăng dần hoặc có mã trùng']` | Khớp: `['Danh sách mã chưa xếp tăng dần hoặc có mã trùng']` |
| 3 | `codes = ["GH10021", "GH10021"]`; `queries = ["GH10021"]` | `['Danh sách mã chưa xếp tăng dần hoặc có mã trùng']` | Khớp: `['Danh sách mã chưa xếp tăng dần hoặc có mã trùng']` |
| 4 | `codes = []`; `queries = ["GH10021"]` | `['GH10021: không có, 0 bước', 'Tổng: 1 lượt, 0 bước nhị phân, 0 bước tuần tự']` | Khớp: `['GH10021: không có, 0 bước', 'Tổng: 1 lượt, 0 bước nhị phân, 0 bước tuần tự']` |
| 5 | `codes` là 8 mã trong kịch bản; `queries = []` | `['Tổng: 0 lượt, 0 bước nhị phân, 0 bước tuần tự']` | Khớp: `['Tổng: 0 lượt, 0 bước nhị phân, 0 bước tuần tự']` |
| 6 | `codes` là 8 mã trong kịch bản; `queries = ["GH10021", "GH10230", "GH10000", "GH10300"]` | Đầu: vị trí 0/3 bước; cuối: vị trí 7/4 bước; nhỏ hơn đầu: không có/3 bước; lớn hơn cuối: không có/4 bước. Tổng 4 lượt, 14 bước nhị phân, 25 bước tuần tự. | Khớp: `['GH10021: vị trí 0, 3 bước', 'GH10230: vị trí 7, 4 bước', 'GH10000: không có, 3 bước', 'GH10300: không có, 4 bước', 'Tổng: 4 lượt, 14 bước nhị phân, 25 bước tuần tự']` |
| 7 | `codes = ["GH10021"]`; `queries = ["GH10021", "GH10000", "GH10099", "  "]` | Mã duy nhất tìm thấy/1 bước; mã nhỏ hơn và lớn hơn đều không có/1 bước; mã trắng bị bỏ qua. Tổng 3 lượt, 3 bước nhị phân, 3 bước tuần tự. | Khớp: `['GH10021: vị trí 0, 1 bước', 'GH10000: không có, 1 bước', 'GH10099: không có, 1 bước', '(trống): bỏ qua', 'Tổng: 3 lượt, 3 bước nhị phân, 3 bước tuần tự']` |
| 8 | 100.000 mã sinh bằng `random.Random(19)` và 10.000 truy vấn theo đúng cách sinh trong test hiệu năng | Có 10.001 dòng báo cáo; mỗi lượt không quá 17 bước nhị phân; thời gian dưới 2 giây. | Khớp trong lần chạy này: 10.001 dòng, tối đa 17 bước/lượt, `0,043` giây. Tổng đo được: `159.565` bước nhị phân và `637.790.088` bước tuần tự. |

Ngoài bảng trên, đã chạy nguyên kịch bản trong `if __name__ == "__main__"` và toàn bộ test được cung cấp: **`5 passed`**.

## 6. Độ phức tạp

Gọi `n = len(codes)`, `q = len(queries)`; số truy vấn thực sự được tính là lượt không vượt quá `q`.

- `is_strictly_sorted`: thời gian `O(n)`, bộ nhớ phụ `O(1)`.
- `find_code`: mỗi vòng lặp loại bỏ khoảng một nửa đoạn tìm kiếm, thời gian `O(log n)`; tốt nhất `O(1)` nếu phần tử giữa đã là mã cần tìm. Bộ nhớ phụ `O(1)`.
- `lookup_report`: kiểm tra thứ tự `O(n)` một lần và tối đa `q` lần tìm nhị phân, mỗi lần `O(log n)`. Tổng thời gian **`O(n + q log n)`**. Bộ nhớ phụ của thuật toán là `O(1)` ngoài danh sách kết quả; danh sách kết quả cần `O(q)` chuỗi nên tổng bộ nhớ tính cả đầu ra là `O(q)`.

Với `n = 100.000`, tìm kiếm nhị phân cần tối đa **17 bước/lượt** theo vòng lặp hiện tại, do đó tối đa khoảng `10.000 × 17 = 170.000` bước nhị phân. Nếu tìm tuần tự, một lượt xấu nhất cần `100.000` bước, tương ứng tối đa **1.000.000.000 bước** cho 10.000 lượt. Nếu ước lượng 70% lượt tìm thấy ở vị trí phân bố đều và 30% lượt không có như cách sinh dữ liệu test, số bước tuần tự kỳ vọng xấp xỉ `650.003.500` bước. Trong lần chạy dữ liệu cố định ở bảng kiểm thử, tổng đếm thực tế là `637.790.088` bước tuần tự so với `159.565` bước nhị phân. Thời gian chạy đo được là `0,043` giây trong môi trường thực hiện; thời gian thực tế có thể khác tùy máy, nhưng số bước nhị phân vẫn bị chặn ở mức 17 cho mỗi lượt với 100.000 mã.
