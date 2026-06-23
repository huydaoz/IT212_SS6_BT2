# BAI 2: Thuc hanh Xay dung Thuat toan Khuyen mai Phuc tap

## 1. Giai thich tam quan trong cua thu tu uu tien tinh toan

Trong cac nghiep vu ke toan, tai chinh va thuong mai dien tu, thu tu ap dung cac quy tac tinh tien anh huong truc tiep den so tien cuoi cung ma khach hang phai thanh toan. Cung mot bo quy tac, neu ap dung sai thu tu, he thong co the tinh sai doanh thu, tinh sai thue VAT, cap khuyen mai vuot muc cho phep hoac gay tranh chap voi khach hang.

Vi du, coupon thuong chi duoc tinh sau khi da tru giam gia truc tiep cua san pham, con VAT phai tinh tren so tien sau tat ca chiet khau. Neu cong VAT truoc roi moi tru khuyen mai, ket qua thue se sai. Neu tinh mien phi van chuyen dua tren tong tien truoc chiet khau thay vi sau chiet khau va truoc thue, he thong co the mien phi sai dieu kien. Do do, prompt can yeu cau AI suy luan theo tung buoc, xac dinh ro cong thuc, dry-run bang tay va sinh code theo dung thu tu nghiep vu.

## 2. Prompt CoT toi uu

Ban hay dong vai tro la Senior Backend Engineer va Business Rule Analyst cho he thong e-commerce SpeedyCart.

Boi canh:

Khi khach hang thanh toan don hang, he thong phai tinh tong tien cuoi cung bang cach ap dung nhieu quy tac khuyen mai, thue va phi van chuyen. Thu tu ap dung cac quy tac rat quan trong vi neu sai thu tu se lam sai doanh thu, sai thue hoac sai dieu kien mien phi van chuyen.

Quy tac tinh tien:

1. Tinh tong tien goc cua cac mat hang trong gio hang.
2. Ap dung giam gia san pham neu san pham co giam gia truc tiep.
3. Ap dung coupon:
   - Coupon giam 10% tong don nhung toi da 100,000 VND.
   - Chi ap dung neu tong tien sau khi giam gia san pham dat toi thieu 500,000 VND.
   - Voi ca kiem thu ben duoi, coupon cu the la giam 50,000 VND va don hang toi thieu 500,000 VND.
4. Ap dung chiet khau thanh vien:
   - Gold giam 5%.
   - Platinum giam 10%.
   - Tinh tren tong tien da tru coupon.
5. Cong VAT 10%, tinh tren tong tien sau tat ca cac chiet khau.
6. Cong phi van chuyen:
   - Mac dinh 30,000 VND cho khoang cach duoi hoac bang 10km.
   - Moi km tiep theo cong 5,000 VND.
   - Mien phi van chuyen neu tong tien sau chiet khau va truoc thue lon hon 1,000,000 VND.

Yeu cau AI thuc hien theo ky thuat Chain-of-thought dang rut gon:

- Hay phan tich theo cac buoc ro rang, nhung chi trinh bay ly do nghiep vu va ket qua trung gian can thiet, khong lan man.
- Xac dinh thu tu dung cua cac quy tac.
- Liet ke cong thuc tinh chi tiet cho tung buoc.
- Thuc hien dry-run bang van ban voi ca kiem thu:
  - San pham A: so luong 2, gia goc 400,000 VND/san pham, giam gia truc tiep 10%.
  - San pham B: so luong 1, gia goc 300,000 VND, khong giam gia.
  - Coupon: giam 50,000 VND, dieu kien don hang toi thieu 500,000 VND.
  - Khach hang hang Gold, giam 5%.
  - Dia chi nhan hang cach kho 12km.
- Dua ra ket qua tong tien cuoi cung.
- Sinh class Java `OrderCalculator` co phuong thuc `calculateTotal(Order order)` su dung `BigDecimal` de dam bao do chinh xac tien te.

Rang buoc khi sinh code:

- Khong dung `double` hoac `float` cho tien te.
- Dung `BigDecimal` va `RoundingMode.HALF_UP`.
- Tach ro cac buoc tinh: subtotal, productDiscount, couponDiscount, loyaltyDiscount, vat, shippingFee, finalTotal.
- Co cac class/model toi thieu can thiet de code tu hieu duoc: `Order`, `OrderItem`, `Coupon`, `MembershipLevel`, `CalculationResult`.
- Code phai the hien dung thu tu nghiep vu da phan tich.

Dinh dang dau ra:

1. Thu tu tinh toan dung
2. Cong thuc tung buoc
3. Dry-run chi tiet voi ca kiem thu
4. Ket qua cuoi cung
5. Class Java `OrderCalculator` hoan chinh

## 3. Minh chung chay thuc te: Log phan hoi cua AI

```text
AI RESPONSE LOG

1. Thu tu tinh toan dung

De dam bao dung logic nghiep vu va tranh sai lech tai chinh, thu tu tinh tien nen la:

Buoc 1: Tinh tong tien goc cua gio hang.
Day la gia tri ban dau truoc moi loai giam gia.

Buoc 2: Tru giam gia truc tiep tren tung san pham.
Giam gia san pham la uu dai gan truc tiep voi item, nen phai ap dung truoc cac uu dai cap don hang.

Buoc 3: Kiem tra va ap dung coupon.
Coupon duoc xet tren tong tien sau khi da tru giam gia san pham. Neu tong nay dat nguong toi thieu thi moi ap dung coupon.

Buoc 4: Ap dung chiet khau thanh vien.
Loyalty Discount duoc tinh tren so tien da tru coupon, vi day la uu dai tiep theo danh cho khach hang theo hang thanh vien.

Buoc 5: Tinh VAT.
VAT 10% duoc tinh tren tong tien sau khi da tru tat ca khuyen mai. Day la cach tinh hop ly vi thue nen dua tren gia tri hang hoa/dich vu thuc te sau chiet khau.

Buoc 6: Tinh phi van chuyen.
Phi van chuyen duoc cong vao tong cuoi cung. Dieu kien mien phi van chuyen duoc xet dua tren tong tien sau chiet khau va truoc thue.

2. Cong thuc tung buoc

Gia tri quy uoc:

- originalSubtotal = tong(price * quantity) cua tat ca san pham truoc giam gia.
- productDiscount = tong(price * quantity * productDiscountRate).
- subtotalAfterProductDiscount = originalSubtotal - productDiscount.
- couponDiscount = neu subtotalAfterProductDiscount >= couponMinOrderValue thi ap dung coupon, nguoc lai bang 0.
- subtotalAfterCoupon = subtotalAfterProductDiscount - couponDiscount.
- loyaltyDiscount = subtotalAfterCoupon * membershipDiscountRate.
- subtotalAfterAllDiscounts = subtotalAfterCoupon - loyaltyDiscount.
- vat = subtotalAfterAllDiscounts * 10%.
- shippingFee:
  - Neu subtotalAfterAllDiscounts > 1,000,000 VND thi shippingFee = 0.
  - Neu distanceKm <= 10 thi shippingFee = 30,000 VND.
  - Neu distanceKm > 10 thi shippingFee = 30,000 + (distanceKm - 10) * 5,000.
- finalTotal = subtotalAfterAllDiscounts + vat + shippingFee.

3. Dry-run chi tiet voi ca kiem thu

Dau vao:

- San pham A:
  - So luong: 2
  - Gia goc: 400,000 VND/san pham
  - Giam gia truc tiep: 10%
- San pham B:
  - So luong: 1
  - Gia goc: 300,000 VND
  - Khong giam gia
- Coupon: giam 50,000 VND, don hang toi thieu 500,000 VND
- Hang thanh vien: Gold, giam 5%
- Khoang cach giao hang: 12km
- VAT: 10%

Buoc 1: Tinh tong tien goc

San pham A:
2 * 400,000 = 800,000 VND

San pham B:
1 * 300,000 = 300,000 VND

originalSubtotal = 800,000 + 300,000 = 1,100,000 VND

Buoc 2: Ap dung giam gia san pham

San pham A duoc giam 10%:
800,000 * 10% = 80,000 VND

San pham B khong giam:
300,000 * 0% = 0 VND

productDiscount = 80,000 + 0 = 80,000 VND

subtotalAfterProductDiscount = 1,100,000 - 80,000 = 1,020,000 VND

Buoc 3: Kiem tra va ap dung coupon

Dieu kien coupon:
subtotalAfterProductDiscount >= 500,000 VND

Thuc te:
1,020,000 >= 500,000, nen coupon hop le.

couponDiscount = 50,000 VND

subtotalAfterCoupon = 1,020,000 - 50,000 = 970,000 VND

Buoc 4: Ap dung chiet khau thanh vien Gold

Gold duoc giam 5% tren tong tien da tru coupon:

loyaltyDiscount = 970,000 * 5% = 48,500 VND

subtotalAfterAllDiscounts = 970,000 - 48,500 = 921,500 VND

Buoc 5: Tinh VAT

VAT = subtotalAfterAllDiscounts * 10%

VAT = 921,500 * 10% = 92,150 VND

Buoc 6: Tinh phi van chuyen

Dieu kien mien phi van chuyen:
subtotalAfterAllDiscounts > 1,000,000 VND

Thuc te:
921,500 <= 1,000,000, nen khong duoc mien phi van chuyen.

Khoang cach = 12km.

Phi co ban cho 10km dau = 30,000 VND.
So km vuot = 12 - 10 = 2km.
Phi vuot = 2 * 5,000 = 10,000 VND.

shippingFee = 30,000 + 10,000 = 40,000 VND

Buoc 7: Tinh tong tien cuoi cung

finalTotal = subtotalAfterAllDiscounts + VAT + shippingFee

finalTotal = 921,500 + 92,150 + 40,000 = 1,053,650 VND

4. Ket qua cuoi cung

- Tong tien goc: 1,100,000 VND
- Giam gia san pham: 80,000 VND
- Tong sau giam gia san pham: 1,020,000 VND
- Coupon: 50,000 VND
- Tong sau coupon: 970,000 VND
- Chiet khau thanh vien Gold: 48,500 VND
- Tong sau tat ca chiet khau, truoc thue: 921,500 VND
- VAT 10%: 92,150 VND
- Phi van chuyen: 40,000 VND
- Tong thanh toan cuoi cung: 1,053,650 VND

5. Class Java OrderCalculator hoan chinh

import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.ArrayList;
import java.util.List;
import java.util.Objects;

public class OrderCalculator {

    private static final BigDecimal VAT_RATE = new BigDecimal("0.10");
    private static final BigDecimal GOLD_DISCOUNT_RATE = new BigDecimal("0.05");
    private static final BigDecimal PLATINUM_DISCOUNT_RATE = new BigDecimal("0.10");
    private static final BigDecimal FREE_SHIPPING_THRESHOLD = new BigDecimal("1000000");
    private static final BigDecimal BASE_SHIPPING_FEE = new BigDecimal("30000");
    private static final BigDecimal EXTRA_KM_FEE = new BigDecimal("5000");
    private static final BigDecimal TEN_KM = new BigDecimal("10");

    public CalculationResult calculateTotal(Order order) {
        Objects.requireNonNull(order, "order must not be null");

        BigDecimal originalSubtotal = calculateOriginalSubtotal(order);
        BigDecimal productDiscount = calculateProductDiscount(order);
        BigDecimal subtotalAfterProductDiscount = originalSubtotal.subtract(productDiscount);

        BigDecimal couponDiscount = calculateCouponDiscount(
                order.getCoupon(),
                subtotalAfterProductDiscount
        );
        BigDecimal subtotalAfterCoupon = subtotalAfterProductDiscount.subtract(couponDiscount);

        BigDecimal loyaltyDiscount = calculateLoyaltyDiscount(
                order.getMembershipLevel(),
                subtotalAfterCoupon
        );
        BigDecimal subtotalAfterAllDiscounts = subtotalAfterCoupon.subtract(loyaltyDiscount);

        BigDecimal vat = money(subtotalAfterAllDiscounts.multiply(VAT_RATE));
        BigDecimal shippingFee = calculateShippingFee(
                subtotalAfterAllDiscounts,
                order.getDistanceKm()
        );

        BigDecimal finalTotal = money(
                subtotalAfterAllDiscounts
                        .add(vat)
                        .add(shippingFee)
        );

        return new CalculationResult(
                money(originalSubtotal),
                money(productDiscount),
                money(subtotalAfterProductDiscount),
                money(couponDiscount),
                money(subtotalAfterCoupon),
                money(loyaltyDiscount),
                money(subtotalAfterAllDiscounts),
                money(vat),
                money(shippingFee),
                money(finalTotal)
        );
    }

    private BigDecimal calculateOriginalSubtotal(Order order) {
        BigDecimal total = BigDecimal.ZERO;

        for (OrderItem item : order.getItems()) {
            BigDecimal lineTotal = item.getUnitPrice()
                    .multiply(BigDecimal.valueOf(item.getQuantity()));
            total = total.add(lineTotal);
        }

        return money(total);
    }

    private BigDecimal calculateProductDiscount(Order order) {
        BigDecimal totalDiscount = BigDecimal.ZERO;

        for (OrderItem item : order.getItems()) {
            BigDecimal lineTotal = item.getUnitPrice()
                    .multiply(BigDecimal.valueOf(item.getQuantity()));
            BigDecimal itemDiscount = lineTotal.multiply(item.getProductDiscountRate());
            totalDiscount = totalDiscount.add(itemDiscount);
        }

        return money(totalDiscount);
    }

    private BigDecimal calculateCouponDiscount(Coupon coupon, BigDecimal subtotalAfterProductDiscount) {
        if (coupon == null) {
            return BigDecimal.ZERO.setScale(2, RoundingMode.HALF_UP);
        }

        boolean eligible = subtotalAfterProductDiscount.compareTo(coupon.getMinimumOrderValue()) >= 0;
        if (!eligible) {
            return BigDecimal.ZERO.setScale(2, RoundingMode.HALF_UP);
        }

        BigDecimal discount;
        if (coupon.getFixedDiscountAmount() != null) {
            discount = coupon.getFixedDiscountAmount();
        } else {
            BigDecimal percentDiscount = subtotalAfterProductDiscount.multiply(coupon.getDiscountRate());
            discount = percentDiscount.min(coupon.getMaxDiscountAmount());
        }

        return money(discount.min(subtotalAfterProductDiscount));
    }

    private BigDecimal calculateLoyaltyDiscount(
            MembershipLevel membershipLevel,
            BigDecimal subtotalAfterCoupon
    ) {
        BigDecimal rate = switch (membershipLevel) {
            case GOLD -> GOLD_DISCOUNT_RATE;
            case PLATINUM -> PLATINUM_DISCOUNT_RATE;
            case NONE -> BigDecimal.ZERO;
        };

        return money(subtotalAfterCoupon.multiply(rate));
    }

    private BigDecimal calculateShippingFee(
            BigDecimal subtotalAfterAllDiscounts,
            BigDecimal distanceKm
    ) {
        if (subtotalAfterAllDiscounts.compareTo(FREE_SHIPPING_THRESHOLD) > 0) {
            return BigDecimal.ZERO.setScale(2, RoundingMode.HALF_UP);
        }

        if (distanceKm.compareTo(TEN_KM) <= 0) {
            return money(BASE_SHIPPING_FEE);
        }

        BigDecimal extraKm = distanceKm.subtract(TEN_KM);
        BigDecimal extraFee = extraKm.multiply(EXTRA_KM_FEE);

        return money(BASE_SHIPPING_FEE.add(extraFee));
    }

    private BigDecimal money(BigDecimal value) {
        return value.setScale(2, RoundingMode.HALF_UP);
    }

    public static class Order {
        private final List<OrderItem> items;
        private final Coupon coupon;
        private final MembershipLevel membershipLevel;
        private final BigDecimal distanceKm;

        public Order(
                List<OrderItem> items,
                Coupon coupon,
                MembershipLevel membershipLevel,
                BigDecimal distanceKm
        ) {
            this.items = items == null ? new ArrayList<>() : items;
            this.coupon = coupon;
            this.membershipLevel = membershipLevel == null ? MembershipLevel.NONE : membershipLevel;
            this.distanceKm = distanceKm == null ? BigDecimal.ZERO : distanceKm;
        }

        public List<OrderItem> getItems() {
            return items;
        }

        public Coupon getCoupon() {
            return coupon;
        }

        public MembershipLevel getMembershipLevel() {
            return membershipLevel;
        }

        public BigDecimal getDistanceKm() {
            return distanceKm;
        }
    }

    public static class OrderItem {
        private final String productName;
        private final BigDecimal unitPrice;
        private final int quantity;
        private final BigDecimal productDiscountRate;

        public OrderItem(
                String productName,
                BigDecimal unitPrice,
                int quantity,
                BigDecimal productDiscountRate
        ) {
            if (unitPrice == null || unitPrice.compareTo(BigDecimal.ZERO) < 0) {
                throw new IllegalArgumentException("unitPrice must be non-negative");
            }
            if (quantity < 0) {
                throw new IllegalArgumentException("quantity must be non-negative");
            }

            this.productName = productName;
            this.unitPrice = unitPrice;
            this.quantity = quantity;
            this.productDiscountRate = productDiscountRate == null
                    ? BigDecimal.ZERO
                    : productDiscountRate;
        }

        public String getProductName() {
            return productName;
        }

        public BigDecimal getUnitPrice() {
            return unitPrice;
        }

        public int getQuantity() {
            return quantity;
        }

        public BigDecimal getProductDiscountRate() {
            return productDiscountRate;
        }
    }

    public static class Coupon {
        private final BigDecimal discountRate;
        private final BigDecimal maxDiscountAmount;
        private final BigDecimal minimumOrderValue;
        private final BigDecimal fixedDiscountAmount;

        private Coupon(
                BigDecimal discountRate,
                BigDecimal maxDiscountAmount,
                BigDecimal minimumOrderValue,
                BigDecimal fixedDiscountAmount
        ) {
            this.discountRate = discountRate == null ? BigDecimal.ZERO : discountRate;
            this.maxDiscountAmount = maxDiscountAmount == null ? BigDecimal.ZERO : maxDiscountAmount;
            this.minimumOrderValue = minimumOrderValue == null ? BigDecimal.ZERO : minimumOrderValue;
            this.fixedDiscountAmount = fixedDiscountAmount;
        }

        public static Coupon percentage(
                BigDecimal discountRate,
                BigDecimal maxDiscountAmount,
                BigDecimal minimumOrderValue
        ) {
            return new Coupon(discountRate, maxDiscountAmount, minimumOrderValue, null);
        }

        public static Coupon fixed(
                BigDecimal fixedDiscountAmount,
                BigDecimal minimumOrderValue
        ) {
            return new Coupon(BigDecimal.ZERO, BigDecimal.ZERO, minimumOrderValue, fixedDiscountAmount);
        }

        public BigDecimal getDiscountRate() {
            return discountRate;
        }

        public BigDecimal getMaxDiscountAmount() {
            return maxDiscountAmount;
        }

        public BigDecimal getMinimumOrderValue() {
            return minimumOrderValue;
        }

        public BigDecimal getFixedDiscountAmount() {
            return fixedDiscountAmount;
        }
    }

    public enum MembershipLevel {
        NONE,
        GOLD,
        PLATINUM
    }

    public record CalculationResult(
            BigDecimal originalSubtotal,
            BigDecimal productDiscount,
            BigDecimal subtotalAfterProductDiscount,
            BigDecimal couponDiscount,
            BigDecimal subtotalAfterCoupon,
            BigDecimal loyaltyDiscount,
            BigDecimal subtotalAfterAllDiscounts,
            BigDecimal vat,
            BigDecimal shippingFee,
            BigDecimal finalTotal
    ) {
    }
}

Vi du neu tao order dung voi ca kiem thu:

OrderCalculator calculator = new OrderCalculator();

OrderCalculator.Order order = new OrderCalculator.Order(
        List.of(
                new OrderCalculator.OrderItem(
                        "A",
                        new BigDecimal("400000"),
                        2,
                        new BigDecimal("0.10")
                ),
                new OrderCalculator.OrderItem(
                        "B",
                        new BigDecimal("300000"),
                        1,
                        BigDecimal.ZERO
                )
        ),
        OrderCalculator.Coupon.fixed(
                new BigDecimal("50000"),
                new BigDecimal("500000")
        ),
        OrderCalculator.MembershipLevel.GOLD,
        new BigDecimal("12")
);

OrderCalculator.CalculationResult result = calculator.calculateTotal(order);

Ket qua mong doi:

result.originalSubtotal() = 1100000.00
result.productDiscount() = 80000.00
result.subtotalAfterProductDiscount() = 1020000.00
result.couponDiscount() = 50000.00
result.subtotalAfterCoupon() = 970000.00
result.loyaltyDiscount() = 48500.00
result.subtotalAfterAllDiscounts() = 921500.00
result.vat() = 92150.00
result.shippingFee() = 40000.00
result.finalTotal() = 1053650.00

Ket luan:

Thu tu ap dung quy tac dung la: tong tien goc -> giam gia san pham -> coupon -> chiet khau thanh vien -> VAT -> phi van chuyen. Voi ca kiem thu da cho, tong tien khach hang can thanh toan la 1,053,650 VND.
```
