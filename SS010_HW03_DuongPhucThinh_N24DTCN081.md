# Bài 3: Đọc Hiểu Code và Cập Nhật Đặc Tả Hệ Thống

## 1. Prompt thiết kế cho Antigravity

```text
[VAI TRÒ]

Bạn là Senior System Analyst kiêm Software Security Reviewer, có kinh nghiệm phân tích hệ thống thương mại điện tử sử dụng Java Spring Boot.

Bạn đang làm việc trong workspace Antigravity đã index toàn bộ mã nguồn dự án Guai-api. Hãy đọc và đối chiếu các thành phần liên quan đến chức năng thêm sản phẩm vào giỏ hàng, bao gồm CartService, CartController, CartRepository, ProductRepository, Product Entity, CartItem Entity, Inventory hoặc Stock Service, DTO, Exception Handler và các lớp Validation liên quan.

[MỤC TIÊU]

Phân tích phương thức addToCart(Long userId, Long productId, int quantity) trong CartService.java và thực hiện đồng thời hai nhiệm vụ:

1. Phát hiện các lỗ hổng logic, lỗi dữ liệu biên và rủi ro nghiệp vụ trong mã nguồn hiện tại.
2. Chuyển các kết quả phân tích thành danh sách Business Rules theo chuẩn SRS để đội phát triển có căn cứ sửa lỗi và kiểm thử.

[ĐOẠN CODE TRỌNG TÂM]

public void addToCart(Long userId, Long productId, int quantity) {
    Product product = productRepository.findById(productId)
        .orElseThrow(() -> new ResourceNotFoundException("Product not found"));

    CartItem item = cartRepository.findByUserIdAndProductId(userId, productId);

    if (item != null) {
        item.setQuantity(item.getQuantity() + quantity);
    } else {
        item = new CartItem(userId, productId, quantity);
    }

    cartRepository.save(item);
}

[NGỮ CẢNH NGHIỆP VỤ]

Chức năng addToCart cho phép người dùng thêm một số lượng sản phẩm vào giỏ hàng.

Hệ thống phải bảo đảm:

- Sản phẩm tồn tại.
- Người dùng tồn tại và có quyền thao tác trên giỏ hàng của chính mình.
- Số lượng thêm vào phải hợp lệ.
- Tổng số lượng sản phẩm trong giỏ không được vượt quá số lượng tồn kho khả dụng.
- Không được tạo CartItem có số lượng bằng 0 hoặc số âm.
- Không được làm giảm số lượng hiện tại trong giỏ thông qua chức năng addToCart.
- Không được lưu dữ liệu giỏ hàng ở trạng thái không hợp lệ.
- Việc kiểm tra và cập nhật phải an toàn khi có nhiều request đồng thời.

[RÀNG BUỘC PHÂN TÍCH]

Bắt buộc kiểm tra các trường hợp sau:

1. quantity nhỏ hơn 0.
2. quantity bằng 0.
3. quantity lớn hơn tồn kho hiện tại.
4. CartItem đã tồn tại và item.getQuantity() + quantity vượt tồn kho.
5. productId không tồn tại.
6. userId null, không tồn tại hoặc không hợp lệ.
7. Sản phẩm ở trạng thái Inactive, Deleted, Out of Stock hoặc không được phép bán.
8. Tồn kho bằng 0.
9. quantity quá lớn gây tràn số nguyên khi cộng với số lượng hiện tại.
10. Hai request addToCart được gửi đồng thời cho cùng một sản phẩm.
11. Tồn kho thay đổi giữa thời điểm kiểm tra và thời điểm lưu giỏ hàng.
12. CartItem hiện tại đã có số lượng âm hoặc dữ liệu lỗi trong cơ sở dữ liệu.
13. Repository trả về lỗi hoặc thao tác save thất bại.
14. Người dùng cố tình thêm sản phẩm vào giỏ hàng của người dùng khác.
15. Hệ thống có giới hạn số lượng tối đa trên mỗi sản phẩm hoặc mỗi giỏ hàng nhưng code chưa kiểm tra.

Không chỉ mô tả lỗi kỹ thuật. Hãy giải thích tác động nghiệp vụ của từng lỗi, ví dụ:

- Có thể tạo số lượng âm trong giỏ hàng.
- Có thể vượt tồn kho.
- Có thể dẫn đến bán vượt số lượng thực tế.
- Có thể làm sai tổng tiền.
- Có thể gây lỗi tại bước checkout.
- Có thể tạo race condition hoặc lost update.
- Có thể bị lợi dụng để sửa giỏ hàng của người khác.

Không tự suy diễn rằng một cơ chế đã tồn tại. Nếu không tìm thấy trong mã nguồn, ghi rõ “Chưa được triển khai” hoặc “Không xác định được từ mã nguồn hiện tại”.

[YÊU CẦU ĐỐI VỚI BUSINESS RULES]

Mỗi Business Rule phải:

- Có mã định danh duy nhất theo dạng BR-CART-XX.
- Bắt đầu bằng cụm từ “Hệ thống phải”.
- Mô tả một quy tắc nghiệp vụ duy nhất.
- Có điều kiện áp dụng.
- Có hành vi xử lý.
- Có kết quả khi vi phạm.
- Có mã lỗi nghiệp vụ đề xuất.
- Có HTTP Status đề xuất nếu quy tắc bị vi phạm tại API.
- Có tiêu chí chấp nhận có thể kiểm thử.
- Phân biệt rõ quy tắc đã có trong code và quy tắc cần bổ sung.
- Không sử dụng các mô tả mơ hồ như “xử lý phù hợp”, “kiểm tra hợp lệ” hoặc “báo lỗi tương ứng”.

[ĐỊNH DẠNG ĐẦU RA]

Xuất kết quả bằng Markdown theo cấu trúc:

# Phân tích lỗi logic CartService.addToCart

## 1. Các lỗ hổng logic phát hiện được

Trình bày dưới dạng bảng:

| ID | Lỗ hổng | Nguyên nhân trong code | Tác động nghiệp vụ | Mức độ | Trạng thái hiện tại |

## 2. Business Rules cần cập nhật vào SRS

Với mỗi quy tắc, trình bày:

### BR-CART-XX: Tên quy tắc

- Quy tắc:
- Điều kiện áp dụng:
- Cách xử lý:
- Kết quả khi vi phạm:
- HTTP Status:
- Mã lỗi nghiệp vụ:
- Trạng thái triển khai:
- Tiêu chí chấp nhận:

## 3. Ma trận trường hợp biên

| Trường hợp đầu vào | Kết quả mong đợi | HTTP Status | Mã lỗi |

## 4. Khuyến nghị cho đội phát triển

Chỉ mô tả hướng vá lỗi ở mức nghiệp vụ và thiết kế. Không cần viết lại toàn bộ code trừ khi được yêu cầu riêng.
```

## 2. Phân tích các lỗ hổng logic trong code hiện tại

| ID    | Lỗ hổng                                   | Nguyên nhân trong code                                                                               | Tác động nghiệp vụ                                                                | Mức độ       | Trạng thái hiện tại         |
| ----- | ----------------------------------------- | ---------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | ------------ | --------------------------- |
| LG-01 | Cho phép quantity âm                      | Không kiểm tra `quantity < 0` trước khi cộng hoặc tạo CartItem                                       | Có thể làm giảm số lượng trong giỏ, tạo số lượng âm, làm sai tổng tiền            | Nghiêm trọng | Chưa được kiểm tra          |
| LG-02 | Cho phép quantity bằng 0                  | Không kiểm tra `quantity == 0`                                                                       | Có thể tạo CartItem không có ý nghĩa, gây dữ liệu rác                             | Trung bình   | Chưa được kiểm tra          |
| LG-03 | Không kiểm tra tồn kho                    | Chỉ tìm Product nhưng không đọc hoặc so sánh số lượng Inventory                                      | Có thể thêm số lượng lớn hơn hàng thực tế và bán vượt tồn kho                     | Nghiêm trọng | Chưa được triển khai        |
| LG-04 | Không kiểm tra tổng số lượng sau khi cộng | Code cộng trực tiếp `item.getQuantity() + quantity`                                                  | Số thêm mới có thể nhỏ hơn tồn kho nhưng tổng số lượng trong giỏ lại vượt tồn kho | Nghiêm trọng | Chưa được kiểm tra          |
| LG-05 | Không kiểm tra trạng thái sản phẩm        | Chỉ kiểm tra Product có tồn tại                                                                      | Có thể thêm sản phẩm Inactive, Deleted hoặc ngừng kinh doanh                      | Cao          | Không xác định từ đoạn code |
| LG-06 | Không kiểm tra userId                     | Không tìm kiếm hoặc xác thực người dùng                                                              | Có thể tạo giỏ hàng cho người dùng không tồn tại                                  | Cao          | Chưa được kiểm tra          |
| LG-07 | Rủi ro truy cập giỏ hàng người khác       | `userId` được truyền trực tiếp vào Service mà không thể hiện việc đối chiếu với người dùng trong JWT | Người dùng có thể sửa giỏ hàng của tài khoản khác                                 | Nghiêm trọng | Không xác định từ đoạn code |
| LG-08 | Rủi ro tràn số nguyên                     | Phép cộng hai giá trị int không có kiểm tra giới hạn                                                 | Có thể chuyển số lượng lớn thành số âm hoặc sai dữ liệu                           | Cao          | Chưa được kiểm tra          |
| LG-09 | Race condition khi cập nhật đồng thời     | Quy trình đọc, cộng và lưu không có khóa hoặc kiểm soát phiên bản                                    | Có thể xảy ra lost update hoặc vượt tồn kho                                       | Nghiêm trọng | Không xác định từ đoạn code |
| LG-10 | Không bảo đảm tính nguyên tử              | Không thể hiện transaction cho toàn bộ quá trình kiểm tra và lưu                                     | Dữ liệu có thể thay đổi giữa lúc kiểm tra và cập nhật                             | Cao          | Không xác định từ đoạn code |
| LG-11 | Không kiểm tra dữ liệu CartItem hiện tại  | Code giả định `item.getQuantity()` luôn hợp lệ                                                       | Dữ liệu lỗi từ cơ sở dữ liệu tiếp tục được cộng và lưu                            | Trung bình   | Chưa được kiểm tra          |
| LG-12 | Không giới hạn số lượng tối đa            | Không kiểm tra giới hạn mỗi sản phẩm hoặc mỗi giỏ                                                    | Người dùng có thể thêm số lượng bất thường để gây tải hệ thống                    | Trung bình   | Chưa được triển khai        |
| LG-13 | Không xử lý rõ lỗi Repository             | Chỉ gọi `save()` mà không thể hiện quy tắc lỗi                                                       | Client có thể nhận lỗi không nhất quán hoặc lộ thông tin hệ thống                 | Trung bình   | Phụ thuộc Exception Handler |
| LG-14 | Không kiểm tra tồn kho tại thời điểm lưu  | Inventory có thể thay đổi sau khi được đọc                                                           | Có thể vẫn vượt tồn kho dù kiểm tra trước đó thành công                           | Nghiêm trọng | Chưa được thể hiện          |

## 3. Business Rules cần cập nhật vào SRS

### BR-CART-01: Sản phẩm phải tồn tại

* Quy tắc: Hệ thống phải xác minh sản phẩm tồn tại trước khi thêm vào giỏ hàng.
* Điều kiện áp dụng: Người dùng gửi yêu cầu addToCart với một productId.
* Cách xử lý: Hệ thống truy vấn sản phẩm theo productId trước khi tạo hoặc cập nhật CartItem.
* Kết quả khi vi phạm: Không thay đổi giỏ hàng và trả về lỗi không tìm thấy sản phẩm.
* HTTP Status: 404 Not Found.
* Mã lỗi nghiệp vụ: CART_PRODUCT_NOT_FOUND.
* Trạng thái triển khai: Đã được triển khai trong code hiện tại.
* Tiêu chí chấp nhận:

  * productId hợp lệ cho phép tiếp tục xử lý.
  * productId không tồn tại không tạo CartItem.
  * Repository save không được gọi khi sản phẩm không tồn tại.

### BR-CART-02: Số lượng thêm vào phải lớn hơn 0

* Quy tắc: Hệ thống phải chỉ chấp nhận quantity là số nguyên lớn hơn 0.
* Điều kiện áp dụng: Mọi yêu cầu thêm sản phẩm vào giỏ hàng.
* Cách xử lý: Hệ thống kiểm tra quantity trước khi truy vấn và cập nhật giỏ hàng.
* Kết quả khi vi phạm: Từ chối yêu cầu và không thay đổi dữ liệu giỏ hàng.
* HTTP Status: 400 Bad Request.
* Mã lỗi nghiệp vụ: CART_INVALID_QUANTITY.
* Trạng thái triển khai: Chưa được triển khai.
* Tiêu chí chấp nhận:

  * quantity = 1 được chấp nhận nếu các điều kiện khác hợp lệ.
  * quantity = 0 bị từ chối.
  * quantity = -1 bị từ chối.
  * Không có CartItem nào được tạo hoặc cập nhật khi quantity không hợp lệ.

### BR-CART-03: Không sử dụng addToCart để giảm số lượng

* Quy tắc: Hệ thống phải không cho phép giá trị quantity âm được sử dụng để giảm số lượng sản phẩm đang có trong giỏ.
* Điều kiện áp dụng: CartItem đã tồn tại và request addToCart chứa quantity âm.
* Cách xử lý: Hệ thống từ chối request; việc giảm số lượng phải được thực hiện qua chức năng cập nhật hoặc xóa giỏ hàng riêng.
* Kết quả khi vi phạm: Số lượng CartItem giữ nguyên.
* HTTP Status: 400 Bad Request.
* Mã lỗi nghiệp vụ: CART_NEGATIVE_QUANTITY_NOT_ALLOWED.
* Trạng thái triển khai: Chưa được triển khai.
* Tiêu chí chấp nhận:

  * CartItem có quantity = 5, request quantity = -2 không làm quantity giảm xuống 3.
  * Response trả về mã lỗi CART_NEGATIVE_QUANTITY_NOT_ALLOWED.

### BR-CART-04: Sản phẩm phải đang được phép bán

* Quy tắc: Hệ thống phải chỉ cho phép thêm sản phẩm có trạng thái Active và được phép kinh doanh.
* Điều kiện áp dụng: Sản phẩm đã được tìm thấy.
* Cách xử lý: Hệ thống kiểm tra trạng thái Product trước khi kiểm tra tồn kho.
* Kết quả khi vi phạm: Không tạo hoặc cập nhật CartItem.
* HTTP Status: 409 Conflict hoặc 400 Bad Request.
* Mã lỗi nghiệp vụ: CART_PRODUCT_NOT_AVAILABLE.
* Trạng thái triển khai: Không xác định được từ code hiện tại.
* Tiêu chí chấp nhận:

  * Product Active được tiếp tục xử lý.
  * Product Inactive, Deleted hoặc Discontinued bị từ chối.
  * Giỏ hàng không thay đổi khi sản phẩm không còn được bán.

### BR-CART-05: Sản phẩm phải còn tồn kho

* Quy tắc: Hệ thống phải xác minh sản phẩm có số lượng tồn kho khả dụng lớn hơn 0 trước khi thêm vào giỏ.
* Điều kiện áp dụng: Sản phẩm tồn tại và đang được phép bán.
* Cách xử lý: Hệ thống truy vấn số lượng tồn kho khả dụng từ Product hoặc Inventory Service.
* Kết quả khi vi phạm: Từ chối thêm sản phẩm vào giỏ.
* HTTP Status: 409 Conflict.
* Mã lỗi nghiệp vụ: CART_PRODUCT_OUT_OF_STOCK.
* Trạng thái triển khai: Chưa được triển khai.
* Tiêu chí chấp nhận:

  * Inventory = 0 thì không tạo CartItem.
  * Response trả về CART_PRODUCT_OUT_OF_STOCK.
  * CartItem cũ không bị thay đổi.

### BR-CART-06: Số lượng thêm mới không được vượt tồn kho

* Quy tắc: Hệ thống phải không cho phép tạo CartItem mới có quantity lớn hơn số lượng tồn kho khả dụng.
* Điều kiện áp dụng: Chưa có CartItem của userId và productId.
* Cách xử lý: So sánh quantity yêu cầu với availableStock.
* Kết quả khi vi phạm: Không lưu CartItem.
* HTTP Status: 409 Conflict.
* Mã lỗi nghiệp vụ: CART_QUANTITY_EXCEEDS_STOCK.
* Trạng thái triển khai: Chưa được triển khai.
* Tiêu chí chấp nhận:

  * Tồn kho 10, quantity 10 được chấp nhận.
  * Tồn kho 10, quantity 11 bị từ chối.
  * Tồn kho 10, quantity 0 bị xử lý theo BR-CART-02.

### BR-CART-07: Tổng số lượng trong giỏ không được vượt tồn kho

* Quy tắc: Hệ thống phải bảo đảm tổng số lượng sau khi cộng không vượt quá số lượng tồn kho khả dụng.
* Điều kiện áp dụng: CartItem đã tồn tại.
* Cách xử lý: Tính `newQuantity = currentQuantity + requestedQuantity`, sau đó so sánh với availableStock.
* Kết quả khi vi phạm: Giữ nguyên số lượng hiện tại và trả về lỗi.
* HTTP Status: 409 Conflict.
* Mã lỗi nghiệp vụ: CART_TOTAL_QUANTITY_EXCEEDS_STOCK.
* Trạng thái triển khai: Chưa được triển khai.
* Tiêu chí chấp nhận:

  * currentQuantity = 3, requestedQuantity = 2, stock = 5 thì newQuantity = 5 được chấp nhận.
  * currentQuantity = 3, requestedQuantity = 3, stock = 5 thì request bị từ chối.
  * Khi bị từ chối, quantity hiện tại vẫn bằng 3.

### BR-CART-08: Số lượng sau khi cộng phải nằm trong giới hạn kiểu dữ liệu

* Quy tắc: Hệ thống phải kiểm tra phép cộng số lượng không gây tràn số nguyên.
* Điều kiện áp dụng: CartItem đã tồn tại.
* Cách xử lý: Thực hiện phép tính bằng kiểu dữ liệu an toàn hoặc kiểm tra giới hạn trước khi cộng.
* Kết quả khi vi phạm: Không cập nhật CartItem.
* HTTP Status: 400 Bad Request.
* Mã lỗi nghiệp vụ: CART_QUANTITY_OVERFLOW.
* Trạng thái triển khai: Chưa được triển khai.
* Tiêu chí chấp nhận:

  * Tổng số lượng không bao giờ trở thành số âm do tràn số.
  * Request có giá trị vượt giới hạn hệ thống bị từ chối.
  * Dữ liệu hiện tại không bị thay đổi.

### BR-CART-09: Người dùng phải tồn tại

* Quy tắc: Hệ thống phải xác minh userId thuộc về một tài khoản tồn tại trong hệ thống.
* Điều kiện áp dụng: Mọi request addToCart.
* Cách xử lý: Đối chiếu userId với User Repository hoặc thông tin xác thực.
* Kết quả khi vi phạm: Không tạo hoặc cập nhật giỏ hàng.
* HTTP Status: 404 Not Found hoặc 401 Unauthorized tùy kiến trúc API.
* Mã lỗi nghiệp vụ: CART_USER_NOT_FOUND.
* Trạng thái triển khai: Chưa được thể hiện trong code.
* Tiêu chí chấp nhận:

  * userId hợp lệ được tiếp tục xử lý.
  * userId không tồn tại không tạo CartItem.
  * userId null bị từ chối trước khi truy cập Repository.

### BR-CART-10: Người dùng chỉ được sửa giỏ hàng của chính mình

* Quy tắc: Hệ thống phải lấy định danh người dùng từ JWT hoặc Security Context và không tin cậy trực tiếp userId do client cung cấp.
* Điều kiện áp dụng: API addToCart yêu cầu xác thực.
* Cách xử lý: So sánh userId trong request với người dùng đã xác thực hoặc loại bỏ userId khỏi request và sử dụng identity từ token.
* Kết quả khi vi phạm: Từ chối truy cập và không thay đổi giỏ hàng.
* HTTP Status: 403 Forbidden.
* Mã lỗi nghiệp vụ: CART_ACCESS_DENIED.
* Trạng thái triển khai: Không xác định được từ đoạn code.
* Tiêu chí chấp nhận:

  * Người dùng A không thể thêm sản phẩm vào giỏ của người dùng B.
  * Việc thay đổi userId trong request không làm thay đổi giỏ hàng người khác.
  * UserId được sử dụng phải khớp với Security Context.

### BR-CART-11: Số lượng CartItem hiện tại phải hợp lệ

* Quy tắc: Hệ thống phải không tiếp tục cập nhật nếu CartItem hiện tại có quantity null, bằng 0 hoặc âm.
* Điều kiện áp dụng: Repository trả về CartItem đã tồn tại.
* Cách xử lý: Hệ thống phát hiện dữ liệu bất thường, từ chối cập nhật và ghi log phục vụ xử lý dữ liệu.
* Kết quả khi vi phạm: Không lưu thêm thay đổi.
* HTTP Status: 500 Internal Server Error hoặc 409 Conflict.
* Mã lỗi nghiệp vụ: CART_INVALID_EXISTING_DATA.
* Trạng thái triển khai: Chưa được triển khai.
* Tiêu chí chấp nhận:

  * CartItem quantity âm không được cộng thêm.
  * Hệ thống ghi nhận lỗi dữ liệu.
  * Dữ liệu lỗi không bị ghi đè âm thầm.

### BR-CART-12: Giới hạn số lượng tối đa trên mỗi sản phẩm

* Quy tắc: Hệ thống phải giới hạn số lượng tối đa của một sản phẩm trong giỏ theo chính sách kinh doanh.
* Điều kiện áp dụng: Mọi yêu cầu tạo mới hoặc tăng số lượng CartItem.
* Cách xử lý: So sánh newQuantity với maxQuantityPerProduct.
* Kết quả khi vi phạm: Từ chối cập nhật.
* HTTP Status: 400 Bad Request hoặc 409 Conflict.
* Mã lỗi nghiệp vụ: CART_MAX_QUANTITY_EXCEEDED.
* Trạng thái triển khai: Chưa được triển khai nếu không có cấu hình tương ứng.
* Tiêu chí chấp nhận:

  * newQuantity bằng giới hạn tối đa được chấp nhận.
  * newQuantity vượt giới hạn bị từ chối.
  * Giới hạn phải có thể cấu hình hoặc xác định rõ trong SRS.

### BR-CART-13: Quá trình kiểm tra và cập nhật phải có tính nguyên tử

* Quy tắc: Hệ thống phải thực hiện quá trình đọc CartItem, kiểm tra tồn kho, tính số lượng mới và lưu dữ liệu trong một transaction nhất quán.
* Điều kiện áp dụng: Mọi request addToCart.
* Cách xử lý: Nếu bất kỳ bước nào thất bại, toàn bộ thay đổi phải được rollback.
* Kết quả khi vi phạm: Không được lưu trạng thái giỏ hàng một phần.
* HTTP Status: 500 Internal Server Error hoặc 409 Conflict tùy lỗi.
* Mã lỗi nghiệp vụ: CART_UPDATE_FAILED.
* Trạng thái triển khai: Không xác định được từ đoạn code.
* Tiêu chí chấp nhận:

  * Save thất bại không làm thay đổi CartItem.
  * Lỗi Inventory không tạo CartItem mới.
  * Không tồn tại trạng thái cập nhật một phần.

### BR-CART-14: Xử lý an toàn các request đồng thời

* Quy tắc: Hệ thống phải ngăn lost update và vượt tồn kho khi nhiều request thêm cùng một sản phẩm đồng thời.
* Điều kiện áp dụng: Hai hoặc nhiều request thao tác trên cùng userId và productId hoặc cùng một vùng tồn kho.
* Cách xử lý: Sử dụng optimistic locking, pessimistic locking, atomic update hoặc cơ chế kiểm soát đồng thời tương đương.
* Kết quả khi vi phạm: Một request phải được thử lại hoặc bị từ chối thay vì ghi đè dữ liệu.
* HTTP Status: 409 Conflict.
* Mã lỗi nghiệp vụ: CART_CONCURRENT_UPDATE_CONFLICT.
* Trạng thái triển khai: Không xác định được từ code hiện tại.
* Tiêu chí chấp nhận:

  * Hai request đồng thời không làm mất số lượng đã cập nhật.
  * Tổng số lượng cuối cùng không vượt tồn kho.
  * Khi có xung đột phiên bản, hệ thống trả về lỗi rõ ràng.

### BR-CART-15: Tồn kho phải được xác minh tại thời điểm cập nhật

* Quy tắc: Hệ thống phải sử dụng số liệu tồn kho mới nhất trong cùng giao dịch hoặc cơ chế kiểm soát đồng thời trước khi lưu CartItem.
* Điều kiện áp dụng: Tồn kho có thể được thay đổi bởi các request hoặc đơn hàng khác.
* Cách xử lý: Kiểm tra lại availableStock ngay trước khi xác nhận cập nhật.
* Kết quả khi vi phạm: Từ chối request nếu tồn kho không còn đủ.
* HTTP Status: 409 Conflict.
* Mã lỗi nghiệp vụ: CART_STOCK_CHANGED.
* Trạng thái triển khai: Chưa được thể hiện.
* Tiêu chí chấp nhận:

  * Nếu tồn kho giảm trong quá trình xử lý, request không được lưu với số lượng vượt tồn kho.
  * Client nhận thông tin tồn kho đã thay đổi.
  * CartItem giữ nguyên nếu kiểm tra cuối cùng thất bại.

### BR-CART-16: Không trừ tồn kho thực tế khi chỉ thêm vào giỏ

* Quy tắc: Hệ thống phải không mặc định giảm tồn kho thực tế chỉ vì sản phẩm được thêm vào giỏ, trừ khi hệ thống có cơ chế giữ hàng được đặc tả riêng.
* Điều kiện áp dụng: Yêu cầu addToCart thành công.
* Cách xử lý: Chỉ cập nhật giỏ hàng; việc giữ hoặc trừ tồn kho phải theo chính sách Reservation hoặc Checkout.
* Kết quả khi vi phạm: Có thể phát sinh giữ hàng sai hoặc tồn kho không chính xác.
* HTTP Status: Không áp dụng khi xử lý thành công.
* Mã lỗi nghiệp vụ: Không áp dụng.
* Trạng thái triển khai: Cần xác minh với nghiệp vụ dự án.
* Tiêu chí chấp nhận:

  * Thêm sản phẩm vào giỏ không làm giảm stock nếu không có cơ chế reservation.
  * Nếu có reservation, thời gian giữ hàng và điều kiện hoàn trả phải được đặc tả riêng.

### BR-CART-17: Lỗi lưu dữ liệu phải được xử lý nhất quán

* Quy tắc: Hệ thống phải xử lý lỗi Repository hoặc cơ sở dữ liệu mà không làm lộ stack trace hoặc thông tin nội bộ.
* Điều kiện áp dụng: cartRepository.save phát sinh lỗi.
* Cách xử lý: Rollback transaction, ghi log nội bộ và trả về mã lỗi chuẩn hóa.
* Kết quả khi vi phạm: Client nhận thông báo lỗi hệ thống, giỏ hàng không bị cập nhật một phần.
* HTTP Status: 500 Internal Server Error hoặc 503 Service Unavailable.
* Mã lỗi nghiệp vụ: CART_PERSISTENCE_ERROR.
* Trạng thái triển khai: Cần đối chiếu Global Exception Handler.
* Tiêu chí chấp nhận:

  * Save thất bại không thay đổi dữ liệu.
  * Response không chứa câu lệnh SQL hoặc stack trace.
  * Lỗi được ghi log nội bộ.

## 4. Ma trận trường hợp biên

| Trường hợp đầu vào                 | Kết quả mong đợi                    |  HTTP Status | Mã lỗi                            |
| ---------------------------------- | ----------------------------------- | -----------: | --------------------------------- |
| quantity = -1                      | Từ chối, không thay đổi giỏ         |          400 | CART_INVALID_QUANTITY             |
| quantity = 0                       | Từ chối, không tạo CartItem         |          400 | CART_INVALID_QUANTITY             |
| Product không tồn tại              | Từ chối                             |          404 | CART_PRODUCT_NOT_FOUND            |
| Product Inactive                   | Từ chối                             |          409 | CART_PRODUCT_NOT_AVAILABLE        |
| Inventory = 0                      | Từ chối                             |          409 | CART_PRODUCT_OUT_OF_STOCK         |
| quantity lớn hơn stock             | Từ chối                             |          409 | CART_QUANTITY_EXCEEDS_STOCK       |
| current = 4, add = 2, stock = 5    | Giữ current = 4                     |          409 | CART_TOTAL_QUANTITY_EXCEEDS_STOCK |
| current = 3, add = 2, stock = 5    | Cập nhật thành 5                    | 200 hoặc 204 | Không có                          |
| userId không tồn tại               | Từ chối                             |          404 | CART_USER_NOT_FOUND               |
| userId không khớp JWT              | Từ chối                             |          403 | CART_ACCESS_DENIED                |
| Tổng quantity gây overflow         | Từ chối                             |          400 | CART_QUANTITY_OVERFLOW            |
| Hai request đồng thời gây xung đột | Một request bị từ chối hoặc thử lại |          409 | CART_CONCURRENT_UPDATE_CONFLICT   |
| Stock thay đổi trước khi save      | Từ chối cập nhật                    |          409 | CART_STOCK_CHANGED                |
| Repository save thất bại           | Rollback toàn bộ                    | 500 hoặc 503 | CART_PERSISTENCE_ERROR            |

## 5. Khuyến nghị cho đội phát triển

* Bổ sung validation bắt buộc `quantity > 0` tại DTO và Service.
* Kiểm tra trạng thái Product trước khi thêm vào giỏ.
* Tích hợp Inventory Service hoặc trường availableStock để kiểm tra tồn kho.
* So sánh tồn kho với tổng số lượng mới, không chỉ với quantity của request.
* Không nhận userId trực tiếp từ client nếu có thể lấy từ JWT Security Context.
* Bổ sung transaction cho toàn bộ quy trình đọc, kiểm tra và lưu.
* Sử dụng optimistic locking hoặc cơ chế cập nhật nguyên tử để tránh race condition.
* Bổ sung giới hạn số lượng tối đa theo sản phẩm.
* Chuẩn hóa mã lỗi và HTTP Status trong Global Exception Handler.
* Viết unit test và integration test cho toàn bộ trường hợp biên đã liệt kê.
