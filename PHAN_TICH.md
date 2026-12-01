# Phân tích lỗi: báo cáo bảng giá

## 1. Dòng lệnh làm đổi thứ tự trong `top_prices`

`prices.sort(reverse=True)` sắp xếp trực tiếp list gốc nên làm đổi thứ tự niêm yết. Thay bằng:

```python
ranked = sorted(prices, reverse=True)
return ranked[:k]
```

Bản đã sắp xếp cần O(n) bộ nhớ phụ.

## 2. Nếu gán kết quả của `list.sort()`

`ranked = prices.sort(reverse=True)` vẫn sắp xếp list `prices`, nhưng `ranked` nhận `None` vì `list.sort()` không trả về list. Do đó `ranked[:k]` gây `TypeError`.

## 3. Bản sao trong `average_price`

`copy = prices[:]` tạo thêm 100.000 phần tử với gian hàng 100.000 sản phẩm. Hàm không cần bản sao này vì có thể tính tổng trực tiếp trên `prices`. Bộ nhớ phụ trước khi sửa là O(n), sau khi sửa là O(1).

## 4. `ZeroDivisionError` trong `average_price`

Với list rỗng, `len(prices)` bằng 0 nên phép chia gây `ZeroDivisionError`. Kiểm tra `if not prices: return None` trước khi tính trung bình.

## 5. `discounted = prices` và lệnh làm đổi giá

`discounted` và `prices` là hai tên cùng trỏ tới một list, không phải hai list riêng. Lệnh `discounted[i] = discounted[i] * (100 - percent) // 100` gán giá đã giảm vào list đó, nên làm đổi giá niêm yết.

## 6. Tính giá thấp nhất sau giảm mà không sửa list

```python
def cheapest_after_discount(prices, percent):
    return min(price * (100 - percent) // 100 for price in prices)
```

Generator expression tính lần lượt từng giá, còn `min()` chỉ cần giữ giá nhỏ nhất hiện tại. Vì vậy không cần tạo list giá sau giảm và bộ nhớ phụ là O(1).

## 7. Độ phức tạp sau khi sửa

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `top_prices` | O(n log n) | O(n) |
| `average_price` | O(n) | O(1) |
| `cheapest_after_discount` | O(n) | O(1) |
