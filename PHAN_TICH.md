# Phân tích lỗi: báo giá kỳ lưu trú theo giá từng đêm

## 1. Mảng cộng dồn hiện tại và mảng đúng

Với `nightly = [800, 800, 950, 1200, 1200, 800, 750]`, `build_prefix` hiện tại trả về:

```python
[800, 1600, 2550, 3750, 4950, 5750, 6500]
```

Mảng đúng phải là:

```python
[0, 800, 1600, 2550, 3750, 4950, 5750, 6500]
```

Mảng hiện tại thiếu phần tử 0 ở đầu và chỉ có 7 phần tử thay vì 8. Theo định nghĩa, `prefix[k]` phải là tổng của k đêm đầu, vì vậy `prefix[0] = 0`. Thiếu số 0 làm các chỉ số cộng dồn bị lệch một vị trí.

## 2. stay_total(prefix, 2, 5) đang cộng những đêm nào?

Với mảng hiện tại:

- `prefix[5] = 5750`
- `prefix[2] = 2550`
- Hiệu là `5750 - 2550 = 3200`.

Hai giá trị này tương ứng với tổng 6 đêm đầu và tổng 3 đêm đầu. Phép trừ thực chất lấy giá của các đêm có chỉ số 3, 4, 5 theo cách đánh chỉ số của dữ liệu gốc: `1200 + 1200 + 800 = 3200`. Nó bị lệch một đêm so với đoạn cần lấy là đêm 2, 3, 4.

## 3. IndexError khi đặt cả tuần; ví dụ đúng do may mắn

Mảng cộng dồn hiện tại chỉ có 7 phần tử, có chỉ số từ 0 đến 6. Khi gọi `stay_total(prefix, 0, 7)`, chương trình truy cập `prefix[7]`, gây `IndexError`.

Trường hợp nhận 0 trả 1 vẫn truy cập được các chỉ số 1 và 0, nên chưa phát sinh lỗi chỉ số. Với giá ban đầu hai đêm đều là 800, phép tính bị lệch vẫn cho hiệu 800, tình cờ trùng với giá đúng của đêm 0.

Nếu giá đêm 1 đổi thành 950, mảng hiện tại bắt đầu bằng `[800, 1750, ...]`. Khi đó `stay_total(prefix, 0, 1) = 1750 - 800 = 950`; hàm `report` hiện tại còn tính 2 đêm, nên in: `Nhận 0, trả 1: 2 đêm, 950 nghìn đồng`. Kết quả đúng phải là 1 đêm, 800 nghìn đồng.

## 4. Lỗi số đêm

Dòng gây thừa một đêm là:

```python
nights = checkout - checkin + 1
```

Phải sửa thành `nights = checkout - checkin`, vì các đêm được tính từ `checkin` đến trước `checkout`.

Khách nhận 2 trả 5 ở các đêm 2, 3, 4, có giá lần lượt 950, 1200, 1200. Tổng là `950 + 1200 + 1200 = 3350` nghìn đồng, trong 3 đêm.

## 5. Chạy tay sau khi sửa

Mảng cộng dồn đúng là:

```python
[0, 800, 1600, 2550, 3750, 4950, 5750, 6500]
```

- `stay_total(prefix, 5, 6) = prefix[6] - prefix[5] = 5750 - 4950 = 800` nghìn đồng.
- `stay_total(prefix, 0, 7) = prefix[7] - prefix[0] = 6500 - 0 = 6500` nghìn đồng.

## 6. 10.000 lượt báo giá trên 365 đêm

Nếu mỗi lượt cộng trực tiếp từ đầu, trường hợp xấu nhất mỗi lượt phải cộng 365 giá. Với 10.000 lượt cần khoảng `365 × 10.000 = 3.650.000` phép cộng.

Dùng mảng cộng dồn, chỉ cần dựng mảng một lần với 365 phép cộng, sau đó 10.000 lượt báo giá chỉ cần 10.000 phép trừ. Tổng cộng khoảng 365 phép cộng để tiền xử lý và 10.000 phép trừ để truy vấn.

## 7. Độ phức tạp

- `build_prefix(nightly)`: thời gian `O(n)`, vì duyệt qua n giá một lần; bộ nhớ phụ `O(n)`, vì tạo mảng cộng dồn dài n + 1.
- `stay_total(prefix, checkin, checkout)`: thời gian `O(1)`, vì chỉ thực hiện một phép trừ; bộ nhớ phụ `O(1)`.

## 8. Bộ dữ liệu thử

Dùng tuần giá `[800, 800, 950, 1200, 1200, 800, 750]`. Kết quả chạy thật sau khi sửa khớp với kết quả cộng tay:

| Trường hợp | Nhận, trả | Cộng tay | Kết quả chạy thật |
|---|---:|---:|---|
| Một đêm đầu tuần | (0, 1) | 1 đêm, 800 nghìn đồng | 1 đêm, 800 nghìn đồng |
| Một đêm cuối tuần | (3, 4) | 1 đêm, 1200 nghìn đồng | 1 đêm, 1200 nghìn đồng |
| Cả tuần | (0, 7) | 7 đêm, 6500 nghìn đồng | 7 đêm, 6500 nghìn đồng |
| Đêm cuối cùng | (6, 7) | 1 đêm, 750 nghìn đồng | 1 đêm, 750 nghìn đồng |
| Hai đêm khác giá | (1, 3) | 2 đêm, 1750 nghìn đồng | 2 đêm, 1750 nghìn đồng |

