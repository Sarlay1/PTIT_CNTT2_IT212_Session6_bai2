# BÀI 2: THỰC HÀNH XÂY DỰNG THUẬT TOÁN KHUYẾN MÃI PHỨC TẠP (CHAIN-OF-THOUGHT - CoT)

## 1. Phân tích bối cảnh và tầm quan trọng của thứ tự tính toán

Trong các hệ thống thương mại điện tử, kế toán và tài chính, thứ tự áp dụng các quy tắc giảm giá, thuế và phí vận chuyển là yếu tố cực kỳ quan trọng.

Nếu áp dụng sai thứ tự:

* Doanh nghiệp có thể giảm giá nhiều hơn quy định dẫn đến thất thoát doanh thu.
* Khách hàng có thể bị tính thuế sai.
* Giá trị hóa đơn không tuân thủ quy định kế toán và thuế.
* Dữ liệu giữa hệ thống bán hàng và hệ thống kế toán không khớp.

Ví dụ:

Nếu tính VAT trước rồi mới giảm giá thành viên thì khách hàng sẽ phải trả thuế trên phần tiền đáng lẽ đã được giảm, điều này không hợp lý về mặt nghiệp vụ.

Do đó cần xác định rõ:

1. Tổng tiền gốc.
2. Giảm giá sản phẩm.
3. Coupon.
4. Chiết khấu thành viên.
5. Phí vận chuyển.
6. Thuế VAT.
7. Tổng thanh toán cuối cùng.

Việc sử dụng kỹ thuật Chain-of-Thought (CoT) giúp AI suy luận từng bước theo đúng quy trình nghiệp vụ thay vì nhảy thẳng tới kết quả.

---

# 2. Prompt CoT được thiết kế

## Vai trò (Role)

Bạn là Senior Financial Software Architect và E-Commerce Solution Expert với hơn 15 năm kinh nghiệm thiết kế hệ thống tính giá và thanh toán cho các sàn thương mại điện tử lớn.

## Bối cảnh (Context)

Hệ thống SpeedyCart cần xây dựng thuật toán tính tổng tiền đơn hàng.

Các quy tắc nghiệp vụ:

1. Tính tổng tiền gốc của các sản phẩm.
2. Áp dụng Product Discount.
3. Áp dụng Coupon Discount:

    * Giảm 10% tổng đơn hàng.
    * Tối đa 100.000 VND.
    * Chỉ áp dụng nếu tổng đơn hàng sau Product Discount >= 500.000 VND.
4. Áp dụng Loyalty Discount:

    * Gold: giảm 5%.
    * Platinum: giảm 10%.
5. Tính VAT 10%.
6. Tính Shipping Fee:

    * Dưới hoặc bằng 10km: 30.000 VND.
    * Mỗi km vượt quá 10km cộng thêm 5.000 VND.
    * Miễn phí vận chuyển nếu tổng tiền sau tất cả chiết khấu và trước VAT > 1.000.000 VND.

## Nhiệm vụ (Task)

Hãy suy luận theo từng bước (Chain-of-Thought) để:

### Bước 1

Xác định thứ tự tính toán đúng.

Giải thích lý do tại sao mỗi bước phải đứng trước hoặc sau bước khác.

### Bước 2

Liệt kê công thức chi tiết cho từng bước.

### Bước 3

Thực hiện Dry-run bằng tay với dữ liệu:

* 2 sản phẩm A:

    * Giá gốc: 400.000 VND/sản phẩm
    * Giảm giá trực tiếp: 10%

* 1 sản phẩm B:

    * Giá gốc: 300.000 VND
    * Không giảm giá

* Coupon:

    * Giảm cố định 50.000 VND
    * Điều kiện đơn tối thiểu 500.000 VND

* Thành viên Gold:

    * Giảm 5%

* Khoảng cách giao hàng:

    * 12km

Yêu cầu hiển thị đầy đủ từng phép tính.

### Bước 4

Sinh mã nguồn Java:

```java
public BigDecimal calculateTotal(Order order)
```

Yêu cầu:

* Sử dụng BigDecimal.
* Không dùng double hoặc float.
* Tuân thủ nguyên tắc Clean Code.
* Có comment giải thích từng bước.

## Định dạng đầu ra

1. Phân tích thứ tự tính toán.
2. Công thức.
3. Dry-run chi tiết.
4. Kết quả cuối cùng.
5. Class Java hoàn chỉnh.

---

# 3. Minh chứng chạy thực tế

## 3.1 Phân tích thứ tự tính toán

### Bước 1: Tính tổng tiền gốc

Công thức:

```text
Tổng tiền gốc = Σ (Đơn giá × Số lượng)
```

Lý do:

Đây là giá trị ban đầu của đơn hàng.

---

### Bước 2: Áp dụng Product Discount

Lý do:

Giảm giá sản phẩm là thuộc tính của từng sản phẩm nên phải xử lý trước.

Công thức:

```text
Giá sau giảm sản phẩm
=
Giá gốc - Giảm giá sản phẩm
```

---

### Bước 3: Áp dụng Coupon

Lý do:

Coupon thường áp dụng trên giá trị đơn hàng sau khi các chương trình giảm giá sản phẩm đã được tính.

---

### Bước 4: Áp dụng Loyalty Discount

Lý do:

Khách hàng thân thiết được hưởng ưu đãi trên số tiền thực tế còn lại sau khi sử dụng coupon.

---

### Bước 5: Tính phí vận chuyển

Lý do:

Điều kiện miễn phí vận chuyển phụ thuộc tổng tiền sau giảm giá.

---

### Bước 6: Tính VAT

Lý do:

VAT được tính trên số tiền khách hàng thực sự phải thanh toán sau giảm giá.

---

### Bước 7: Tổng thanh toán cuối cùng

```text
Final Total
=
Subtotal
+ Shipping Fee
+ VAT
```

---

# 3.2 Dry-run chi tiết

## Dữ liệu đầu vào

### Sản phẩm A

```text
400.000 × 2
=
800.000
```

Giảm giá 10%

```text
800.000 × 10%
=
80.000
```

Giá sau giảm:

```text
800.000 - 80.000
=
720.000
```

---

### Sản phẩm B

```text
300.000
```

Không giảm giá.

---

## Tổng tiền sau Product Discount

```text
720.000 + 300.000
=
1.020.000
```

---

## Áp dụng Coupon

Điều kiện:

```text
1.020.000 > 500.000
```

=> Được áp dụng.

Coupon:

```text
50.000
```

Sau Coupon:

```text
1.020.000 - 50.000
=
970.000
```

---

## Áp dụng Loyalty Discount

Khách hàng Gold:

```text
970.000 × 5%
=
48.500
```

Sau Loyalty:

```text
970.000 - 48.500
=
921.500
```

---

## Tính Shipping Fee

Khoảng cách:

```text
12km
```

Phí cơ bản:

```text
30.000
```

Khoảng cách vượt:

```text
12 - 10
=
2km
```

Phụ phí:

```text
2 × 5.000
=
10.000
```

Tổng phí ship:

```text
30.000 + 10.000
=
40.000
```

Điều kiện miễn phí ship:

```text
921.500 > 1.000.000
```

Sai.

=> Không được miễn phí.

---

## Tính VAT

Giá trị chịu thuế:

```text
921.500 + 40.000
=
961.500
```

VAT:

```text
961.500 × 10%
=
96.150
```

---

## Tổng thanh toán cuối cùng

```text
921.500
+ 40.000
+ 96.150
=
1.057.650 VND
```

---

# 3.3 Kết quả cuối cùng

```text
Tổng tiền gốc:                 1.100.000
Sau Product Discount:          1.020.000
Sau Coupon:                      970.000
Sau Loyalty Discount:            921.500
Phí vận chuyển:                   40.000
VAT:                              96.150
-----------------------------------------
THANH TOÁN CUỐI:              1.057.650 VND
```

---

# 3.4 Class Java OrderCalculator

```java
import java.math.BigDecimal;
import java.math.RoundingMode;

public class OrderCalculator {

    private static final BigDecimal VAT_RATE =
            new BigDecimal("0.10");

    private static final BigDecimal GOLD_DISCOUNT =
            new BigDecimal("0.05");

    public BigDecimal calculateTotal(Order order) {

        BigDecimal subtotal =
                order.calculateAfterProductDiscount();

        if (subtotal.compareTo(new BigDecimal("500000")) >= 0) {

            subtotal = subtotal.subtract(
                    new BigDecimal("50000"));
        }

        if ("GOLD".equals(order.getMemberLevel())) {

            BigDecimal loyaltyDiscount =
                    subtotal.multiply(GOLD_DISCOUNT);

            subtotal = subtotal.subtract(loyaltyDiscount);
        }

        BigDecimal shippingFee =
                calculateShippingFee(
                        order.getDistanceKm(),
                        subtotal);

        BigDecimal taxableAmount =
                subtotal.add(shippingFee);

        BigDecimal vat =
                taxableAmount.multiply(VAT_RATE)
                        .setScale(
                                0,
                                RoundingMode.HALF_UP);

        return taxableAmount.add(vat);
    }

    private BigDecimal calculateShippingFee(
            int distanceKm,
            BigDecimal subtotal) {

        if (subtotal.compareTo(
                new BigDecimal("1000000")) > 0) {

            return BigDecimal.ZERO;
        }

        BigDecimal fee =
                new BigDecimal("30000");

        if (distanceKm > 10) {

            int extraKm = distanceKm - 10;

            fee = fee.add(
                    new BigDecimal(extraKm)
                            .multiply(
                                    new BigDecimal("5000")));
        }

        return fee;
    }
}
```

---

