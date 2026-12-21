**1. Chạy tay 4 lần hỏi giá với mã cũ**

- Lần 1: Bike 5.2 km, khóa 5, gọi dịch vụ, lưu giá 35400.
- Lần 2: Car 5.2 km, khóa 5, không gọi dịch vụ, lấy nhầm giá Bike.
- Lần 3: Bike 5.8 km, khóa 5, trả giá cũ 35400.
- Lần 4: Bike 5.24 km, khóa 5, trả giá cũ 35400.

**2. Vì sao Car lấy nhầm giá Bike? Vì sao không dùng list làm khóa?**

Khóa chỉ có `int(distance_km)` nên không phân biệt loại xe. List không dùng làm khóa dict được vì không hashable, phải dùng tuple như `(5.2, "Car")`.

**3. So sánh int() và round()**

- `int()`: 5.2, 5.24, 5.8 đều thành 5.
- `round(..., 1)`: 5.2 và 5.24 thành 5.2; 5.8 thành 5.8; 5.25 thành 5.2 do Python làm tròn về số chẵn.

**4. Nếu dùng quãng đường gốc để gọi dịch vụ**

Giá cache phụ thuộc vào lần hỏi đầu tiên. Hỏi 5.2 trước thì lưu 35400, hỏi 5.24 trước thì lưu 35500. Các lần sau cùng khóa sẽ lấy giá đã lưu.

**5. Vì sao self._cache.clear không xóa cache?**

Thiếu `()` nên hàm không chạy. Sửa thành `self._cache.clear()`.

**6. Số lần gọi dịch vụ và thời gian tiết kiệm**

Có cache gọi 4 lần, không cache gọi 1.005 lần. Tiết kiệm 1.001 lần gọi, tương đương 300,3 giây, khoảng 5 phút.

**7. Năm bộ dữ liệu thử**

1. Bike và Car cùng 5.2 km: giá 35400 và 90700, gọi 2 lần.
2. Bike 5.24 và 5.2 km: cùng giá 35400, gọi 1 lần.
3. Sau reset(), hỏi Car 5.2 km với surge 1.5: giá 136100, cache có 1 giá.
4. Đổi surge nhưng không reset(): vẫn trả giá cũ 90700.
5. Hỏi 1.000 lần Car 5.2 km: giá 90700, gọi 1 lần.

**8. Cache có lớn mãi không?**

Với quãng đường 0.1–50 km, mỗi 0.1 km và 2 loại xe thì tối đa 1.000 khóa.

Không nên dùng khi ít truy vấn lặp lại, khóa ít trùng hoặc hàm tính giá vốn đã nhanh.
