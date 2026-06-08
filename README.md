# bai4sessions1microservice

CÁC MODULE CHÍNH CỦA SHOPEE
1. User & Account Management
Trách nhiệm:
-Quản lý thông tin người dùng (khách hàng, người bán, shipper, đối tác).
-Xác thực, phân quyền (đăng nhập, đăng ký, OTP, SSO).
-Quản lý hồ sơ, địa chỉ, danh sách yêu thích (wishlist), đánh giá.
-Xử lý điểm thưởng (Shopee Coins) và hạng thành viên (Shopee Rewards).
Tại sao tách riêng: Tất cả các hoạt động khác (mua hàng, bán hàng, thanh toán) đều cần xác thực danh tính người dùng. Module này là "cửa ngõ" duy nhất để quản lý danh tính xuyên suốt Shopee.

2. Product & Catalog Management
Trách nhiệm:
-Quản lý danh mục sản phẩm (category, brand, attribute: màu sắc, kích thước, chất liệu).
-Cho phép người bán đăng tin, cập nhật giá, tồn kho, hình ảnh, video.
-Hiển thị sản phẩm cho người mua: tìm kiếm, lọc, sắp xếp, gợi ý sản phẩm.
-Quản lý đánh giá (rating, review) hiển thị cùng sản phẩm.
Tại sao tách riêng: Đây là lõi của thương mại điện tử – không có sản phẩm thì không có mua bán. Module này tương tác với Search, Recommendation, nhưng không được gộp chung vì nghiệp vụ riêng biệt.

3. Order Management (Đơn hàng)
Trách nhiệm:
-Tạo đơn hàng từ giỏ hàng (cart).
-Quản lý trạng thái đơn hàng: chờ thanh toán → đã thanh toán → đang xử lý → đang giao → đã giao → hoàn thành/hủy.
-Xử lý các thay đổi: thay đổi địa chỉ giao hàng, hủy đơn, gộp đơn từ cùng người bán.
-Đồng bộ trạng thái đơn hàng với các module khác (kho, thanh toán, vận chuyển).
Tại sao tách riêng: Order là "tài liệu hợp đồng" giữa người mua, Shopee, người bán và shipper. Mọi thay đổi trạng thái đều cần log và đồng bộ. Không thể gộp vào Product hay Payment.

4. Cart & Checkout
Trách nhiệm:
-Quản lý giỏ hàng tạm thời của người dùng (thêm, xóa, cập nhật số lượng).
-Tính tổng tiền, phí vận chuyển, giảm giá, mã voucher.
-Quy trình checkout: chọn sản phẩm, chọn địa chỉ nhận, chọn phương thức thanh toán, xác nhận đơn hàng.
-Đảm bảo tồn kho thực tế khi checkout (có thể giữ hàng tạm thời).
Tại sao tách riêng: Giỏ hàng và thanh toán là bước chuyển tiếp nhạy cảm nhất, liên quan đến giá, khuyến mãi và ràng buộc tồn kho. Nếu tách khỏi Order sẽ giảm độ phức tạp của Order, và giỏ hàng có thể cache riêng để tăng hiệu năng.

5. Payment (Thanh toán)
Trách nhiệm:
-Xử lý thanh toán qua nhiều phương thức: thẻ tín dụng, ví điện tử (ShopeePay), chuyển khoản, tiền mặt khi nhận hàng (COD).
-Tích hợp với các cổng thanh toán bên ngoài (VNPay, Momo (cạnh tranh? thực tế Shopee có ShopeePay), ngân hàng).
-Quản lý giao dịch: tách biệt giữa "giữ tiền tạm thời" và "giải ngân cho người bán".
-Xử lý hoàn tiền (refund) khi hủy đơn hoặc trả hàng.
Tại sao tách riêng: Thanh toán tuân thủ quy định nghiêm ngặt về tài chính (bảo mật PCI DSS, chống gian lận, v.v.). Module này có thể được chia nhỏ hơn nữa (Payment Gateway Integration, Fraud Detection, Escrow), nhưng ở mức business capability, "Payment" là một khối trách nhiệm riêng.

6. Shipping & Logistics (Vận chuyển)
Trách nhiệm:
-Quản lý đơn vị vận chuyển (Shopee Express, đối tác bên ngoài).
-Tạo lệnh lấy hàng, in vận đơn, theo dõi lộ trình (tracking).
-Tính phí vận chuyển dựa trên trọng lượng, kích thước, khoảng cách, thời gian.
-Quản lý kho trung gian (fulfillment center) nếu có.
-Xử lý các vấn đề liên quan: giao thất bại, hoàn hàng, trả hàng.
Tại sao tách riêng: Vận chuyển không chỉ đơn thuần là gọi API của bưu điện, nó còn liên quan đến tối ưu tuyến đường, quản lý tài xế (nếu dùng đội xe riêng), và là một lợi thế cạnh tranh của Shopee. Tách riêng giúp thay đổi nhà vận chuyển dễ dàng mà không ảnh hưởng đến Order.

7. Seller Management (Quản lý người bán)
Trách nhiệm:
-Cho phép người bán quản lý shop: thông tin shop, chính sách bán hàng, giờ hoạt động.
-Dashboard cho người bán: doanh thu, đơn hàng, sản phẩm bán chạy.
-Quản lý khuyến mãi do người bán tạo (voucher riêng shop).
-Xử lý đăng ký shop, xác thực giấy tờ, xử phạt nếu vi phạm.
Tại sao tách riêng: Người bán là khách hàng quan trọng thứ hai (sau người mua). Nghiệp vụ của họ khác hoàn toàn so với người mua. Nếu gộp vào User Management sẽ làm module đó quá to và khó bảo trì.

8. Promotion & Voucher (Khuyến mãi)
Trách nhiệm:
-Tạo các chương trình khuyến mãi: flash sale, giảm giá theo sản phẩm, theo danh mục, theo shop.
-Phát hành voucher: voucher Shopee, voucher shop, voucher thanh toán, voucher vận chuyển.
-Kiểm tra tính hợp lệ của voucher (điều kiện, hạn dùng, số lượng, người dùng).
-Tính toán lại giá khi áp dụng voucher trong giỏ hàng và checkout.
Tại sao tách riêng: Khuyến mãi là một "khả năng kinh doanh" chiến lược, liên tục thay đổi (ngày này khác ngày kia), có logic phức tạp (chồng voucher được không? voucher nào áp dụng trước?). Tách riêng giúp team khuyến mãi phát triển độc lập, không làm ảnh hưởng đến core checkout.

9. Review & Rating (Đánh giá)
Trách nhiệm:
-Cho phép người mua đánh giá sản phẩm và shop sau khi giao hàng thành công.
-Xử lý nội dung (ảnh, video, văn bản) kiểm duyệt chống spam, chống đánh giá fake.
-Tính toán điểm đánh giá trung bình của sản phẩm và shop.
-Hiển thị đánh giá trên trang sản phẩm (có sắp xếp, lọc).
Tại sao tách riêng: Đánh giá là yếu tố ảnh hưởng lớn đến quyết định mua hàng, nhưng nó không phải là quy trình chính của đơn hàng. Tách riêng giúp tránh phụ thuộc khi Order đang ở trạng thái nhạy cảm. Ngoài ra, module này có thể xử lý ảnh video nặng về băng thông.

10. Customer Support (Chăm sóc khách hàng)
Trách nhiệm:
-Quản lý ticket hỗ trợ từ người mua và người bán (khiếu nại, hoàn tiền, trả hàng).
-Chat realtime giữa người mua – người bán, và giữa người dùng – Shopee support.
-Xử lý tranh chấp (dispute resolution): nếu người mua và người bán không tự giải quyết được.
-Tích hợp với Order, Payment, Shipping để lấy thông tin giải quyết khiếu nại.
Tại sao tách riêng: Support là "vùng đệm" giữa người dùng và hệ thống, thường không theo quy trình cứng nhắc. Tách riêng cho phép team support tự do thay đổi quy trình xử lý mà không ảnh hưởng đến các module cốt lõi.

6 module chính của Shopee dựa trên khả năng kinh doanh, trình bày dạng dòng:
1. User & Account Management – Quản lý thông tin người dùng (khách hàng, người bán, shipper), xác thực đăng nhập, phân quyền, quản lý điểm thưởng Shopee Coins và hạng thành viên.
2. Product & Catalog Management – Quản lý danh mục sản phẩm, cho phép người bán đăng tin, cập nhật giá, tồn kho, hình ảnh; hiển thị sản phẩm và đánh giá cho người mua.
3. Cart & Checkout – Quản lý giỏ hàng tạm thời, tính tổng tiền, phí vận chuyển, áp dụng mã giảm giá, thực hiện quy trình checkout và xác nhận đơn hàng.
4. Order Management – Tạo đơn hàng từ giỏ hàng, quản lý trạng thái đơn hàng (chờ thanh toán → đã thanh toán → đang giao → hoàn thành/hủy), đồng bộ với các module khác.
5. Payment – Xử lý thanh toán qua nhiều phương thức (thẻ tín dụng, ShopeePay, chuyển khoản, COD), tích hợp cổng thanh toán, quản lý giao dịch và hoàn tiền.
6. Shipping & Logistics – Quản lý đơn vị vận chuyển (Shopee Express, đối tác), tạo lệnh lấy hàng, in vận đơn, theo dõi lộ trình, tính phí giao hàng và xử lý hoàn hàng.
