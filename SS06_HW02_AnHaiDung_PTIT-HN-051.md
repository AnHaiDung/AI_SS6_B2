1. PHẦN GIẢI THÍCH VỀ TẦM QUAN TRỌNG CỦA THỨ TỰ ƯU TIÊN TÍNH TOÁN

Trong nghiệp vụ kế toán và tài chính, thứ tự ưu tiên tính toán quyết định tính đúng đắn pháp lý và bảo toàn doanh thu:

Tránh thất thoát tài chính: Nếu áp dụng chiết khấu thành viên trước khi trừ mã giảm giá (coupon), số tiền được giảm sẽ bị phóng đại, gây thiệt hại cho doanh nghiệp.

Tính toán chính xác nghĩa vụ Thuế (VAT): Thuế luôn phải tính dựa trên số tiền phải trả cuối cùng của khách hàng sau khi đã trừ đi toàn bộ chính sách ưu đãi. Tính thuế sai thứ tự dẫn đến việc khai báo hóa đơn sai quy định pháp luật.

Logic kinh doanh nhất quán: Đảm bảo các mốc điều kiện (như miễn phí vận chuyển) được xét duyệt dựa trên giá trị đơn hàng thực tế tại đúng thời điểm nghiệp vụ quy định.

2. NỘI DUNG PROMPT CoT (ĐÚNG 5 THÀNH PHẦN)

1. Vai trò (Role): Bạn là một Senior Java Developer kiêm Chuyên gia Tài chính Hệ thống E-commerce.

2. Mục tiêu (Goal / Task): Hãy áp dụng kỹ thuật Chain-of-thought (CoT) để phân tích thứ tự, liệt kê công thức, chạy thử bằng tay (Dry-run) và sinh class Java OrderCalculator xử lý các quy tắc tính tổng tiền đơn hàng của SpeedyCart.

3. Ngữ cảnh (Context): Quy trình tính tiền cần đi qua các bước: Tính tổng tiền gốc -> Giảm giá sản phẩm -> Áp dụng Mã giảm giá (Coupon - giảm 10% tối đa 100k, điều kiện đơn sau giảm giá sản phẩm đạt tối thiểu 500k) -> Chiết khấu thành viên (Gold giảm 5%, Platinum giảm 10% trên tổng đã trừ coupon) -> Cộng thuế VAT (10% trên tổng sau chiết khấu) -> Cộng phí vận chuyển (Mặc định 30k cho <10km, mỗi km tiếp theo +5k. Miễn phí ship nếu tổng sau chiết khấu và trước thuế lớn hơn 1M).

4. Ràng buộc (Constraint): Bắt buộc sử dụng kiểu dữ liệu BigDecimal để đảm bảo độ chính xác tuyệt đối của tiền tệ. Các phép tính phải tuân thủ đúng thứ tự logic nghiệp vụ để tránh tính sai thuế hoặc thất thoát tài chính.

5. Định dạng (Format): Trả lời ngắn gọn, phân mục rõ ràng. Mã nguồn Java chuẩn hóa viết trong khối code block.

3. MINH CHỨNG CHẠY THỰC TẾ (AI LOG RESPONSE)

3.1. Phân tích thứ tự và Công thức tính toán

Bước 1: Tổng tiền gốc sau giảm giá sản phẩm ($SubTotal$)

$$SubTotal = \sum (\text{Giá gốc} \times (1 - \text{\% Giảm giá sản phẩm})) \times \text{Số lượng}$$

Bước 2: Áp dụng Coupon ($AfterCoupon$)

Nếu $SubTotal \ge 500,000$, áp dụng coupon: $AfterCoupon = SubTotal - \text{CouponAmount}$.

Bước 3: Chiết khấu thành viên ($AfterLoyalty$)

$AfterLoyalty = AfterCoupon \times (1 - \text{\% Giảm hạng thành viên})$.

Bước 4: Tính phí vận chuyển ($ShippingFee$)

Nếu $AfterLoyalty > 1,000,000 \rightarrow ShippingFee = 0$.

Ngược lại: Nếu $\text{Distance} \le 10\text{km} \rightarrow 30,000$. Nếu $> 10\text{km} \rightarrow 30,000 + (\text{Distance} - 10) \times 5,000$.

Bước 5: Tính Thuế VAT ($VAT$)

$$VAT = AfterLoyalty \times 10\%$$

Bước 6: Tổng tiền cuối cùng ($FinalTotal$)

$$FinalTotal = AfterLoyalty + VAT + ShippingFee$$

3.2. Chạy thử bằng tay (Dry-run với Ca kiểm thử)

Bước 1: $SubTotal = (400,000 \times 0.9 \times 2) + (300,000 \times 1 \times 1) = 720,000 + 300,000 = 1,020,000$ VND.

Bước 2: Do $1,020,000 \ge 500,000 \rightarrow AfterCoupon = 1,020,000 - 50,000 = 970,000$ VND.

Bước 3: Khách hạng Gold (giảm 5%): $AfterLoyalty = 970,000 \times 0.95 = 921,500$ VND.

Bước 4: Do $AfterLoyalty = 921,500 \le 1,000,000$ (Không được freeship). Khoảng cách 12km: $ShippingFee = 30,000 + (12 - 10) \times 5,000 = 40,000$ VND.

Bước 5: $VAT = 921,500 \times 10\% = 92,150$ VND.

Bước 6: $FinalTotal = 921,500 + 92,150 + 40,000 = 1,053,650$ VND.

3.3. Mã nguồn Java OrderCalculator

Java



package com.speedycart.service;import java.math.BigDecimal;import java.math.RoundingMode;public class OrderCalculator {



    public BigDecimal calculateTotal(Order order) {

        // 1. Tính tổng tiền sau giảm giá trực tiếp trên sản phẩm

        BigDecimal subTotal = order.getItems().stream()

                .map(item -> item.getOriginalPrice()

                        .multiply(BigDecimal.ONE.subtract(item.getProductDiscountPercent()))

                        .multiply(BigDecimal.valueOf(item.getQuantity())))

                .reduce(BigDecimal.ZERO, BigDecimal::add);



        // 2. Áp dụng mã Coupon giảm giá đơn hàng

        BigDecimal afterCoupon = subTotal;

        if (subTotal.compareTo(new BigDecimal("500000")) >= 0 && order.getCouponAmount() != null) {

            afterCoupon = subTotal.subtract(order.getCouponAmount());

        }



        // 3. Chiết khấu hạng thành viên (Loyalty)

        BigDecimal loyaltyDiscountPercent = order.getLoyaltyDiscountPercent(); 

        BigDecimal afterLoyalty = afterCoupon.multiply(BigDecimal.ONE.subtract(loyaltyDiscountPercent));



        // 4. Tính phí vận chuyển (Shipping Fee)

        BigDecimal shippingFee = BigDecimal.ZERO;

        if (afterLoyalty.compareTo(new BigDecimal("1000000")) <= 0) {

            double distance = order.getShippingDistance();

            if (distance <= 10) {

                shippingFee = new BigDecimal("30000");

            } else {

                double extraKm = Math.ceil(distance - 10);

                shippingFee = new BigDecimal("30000").add(BigDecimal.valueOf(extraKm).multiply(new BigDecimal("5000")));

            }

        }



        // 5. Tính thuế VAT (10%)

        BigDecimal vat = afterLoyalty.multiply(new BigDecimal("0.10"));



        // 6. Tổng tiền thanh toán cuối cùng

        return afterLoyalty.add(vat).add(shippingFee).setScale(0, RoundingMode.HALF_UP);

    }

}