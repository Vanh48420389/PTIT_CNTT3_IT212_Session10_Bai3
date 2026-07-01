\[Vai trò\]  
Bạn là một System Analyst (Chuyên viên Phân tích Hệ thống) cấp cao.  
\[Ngữ cảnh\]  
Trong workspace hiện tại, tôi đã index mã nguồn của module Giỏ hàng (Cart) trong dự án Guai-api. Hãy tập trung vào method \`addToCart(Long userId, Long productId, int quantity)\` nằm trong file \`CartService.java\`.  
\[Yêu cầu thực hiện\]  
Dựa vào đoạn code hiện tại, hãy thực hiện 2 nhiệm vụ sau:  
1\. Phân tích lỗ hổng logic: Chỉ ra các điểm thiếu sót, các góc khuất nghiệp vụ (edge cases) có thể gây lỗi hệ thống nếu đưa lên môi trường thực tế (Ví dụ: chuyện gì xảy ra nếu quantity \<= 0? Chuyện gì xảy ra nếu số lượng yêu cầu vượt quá số lượng hàng còn trong kho?).  
2\. Viết danh sách "Quy tắc nghiệp vụ (Business Rules)": Từ các lỗ hổng đã phát hiện, hãy thiết lập lại các quy tắc nghiệp vụ theo chuẩn tài liệu SRS. Các quy tắc này sẽ được giao cho team Dev để làm căn cứ vá lỗi và tái cấu trúc (refactor) đoạn code trên.  
\[Định dạng đầu ra\]  
\- Phần 1: Liệt kê ngắn gọn các lỗ hổng logic.  
\- Phần 2: Trình bày danh sách Business Rules rõ ràng, bao gồm mã BR (Business Rule ID), Mô tả quy tắc, và Hành động của hệ thống (System Action / Exception handling).   
Chào bạn, với tư cách là một System Analyst, dựa trên ngữ cảnh của hàm addToCart(Long userId, Long productId, int quantity) trong file CartService.java của dự án Guai-api, tôi xin phân tích các góc khuất nghiệp vụ thường bị bỏ sót khi Dev mới chỉ code luồng "Happy Path", đồng thời chuẩn hóa lại thành các Quy tắc nghiệp vụ (Business Rules) để team có cơ sở tái cấu trúc (refactor).

### **Phần 1: Phân tích lỗ hổng logic & Edge Cases**

Việc chỉ nhận đầu vào và lưu trực tiếp vào database (hoặc Redis) mà không qua các lớp kiểm duyệt chặt chẽ sẽ gây ra các hệ lụy nghiêm trọng sau khi lên môi trường Production:

* **Lỗ hổng kiểm soát đầu vào (Input Validation Flaw):**  
  * quantity \<= 0: Nếu user (thông qua API can thiệp) gửi số lượng âm hoặc bằng 0, hệ thống có thể lưu rác vào DB hoặc gây lỗi tính toán tổng tiền (nhân với số âm làm giảm tổng đơn hàng).  
  * userId hoặc productId bị null hoặc không tồn tại trong hệ thống.  
* **Xung đột tồn kho (Inventory Conflict):**  
  * **Thêm mới vượt tồn kho:** Yêu cầu quantity lớn hơn stockQuantity (số lượng trong kho) hiện tại của sản phẩm.  
  * **Cộng dồn vượt tồn kho:** Nếu sản phẩm X đã có 3 cái trong giỏ, kho chỉ còn 5 cái. Lần gọi API này truyền vào quantity \= 3. Nếu chỉ xét 3 \<= 5 thì lọt, nhưng tổng trong giỏ sẽ thành 6 \> 5, dẫn đến lỗi khi thanh toán.  
* **Bỏ qua trạng thái sản phẩm (Product State Ignorance):**  
  * Sản phẩm đã bị xóa (Deleted), bị ẩn (Inactive/Draft), hoặc ngừng kinh doanh nhưng vẫn được thêm vào giỏ hàng.  
* **Bỏ qua giới hạn nghiệp vụ (Business Constraints):**  
  * Không có giới hạn số lượng tối đa của một mặt hàng được phép mua trong một đơn (chống đầu cơ/gom hàng).  
* **Xung đột tương tranh (Concurrency / Race Condition):**  
  * Nếu user bấm nút "Thêm vào giỏ" liên tục 5 lần trong 1 giây (Double-click/Spam request), hệ thống có thể tạo ra 5 bản ghi trùng lặp thay vì cộng dồn số lượng, hoặc gây sai lệch dữ liệu do không có cơ chế khóa (Locking) ở tầng logic.

### **Phần 2: Danh sách Quy tắc nghiệp vụ (Business Rules)**

Dưới đây là tài liệu hóa các quy tắc cần thiết để team Dev thực hiện Refactor hàm addToCart.

| Mã BR | Tên Quy tắc / Mô tả chi tiết | Hành động của hệ thống / Xử lý ngoại lệ (System Action) |
| ----- | ----- | ----- |
| **BR-CART-001** | **Validate dữ liệu đầu vào (Input Validation)**  Các tham số userId và productId bắt buộc phải khác null. Tham số quantity bắt buộc phải là số nguyên dương (quantity \> 0). | \- Bắn exception **HTTP 400 (Bad Request)**. \- Message: "Số lượng sản phẩm phải lớn hơn 0." hoặc "Dữ liệu đầu vào không hợp lệ." |
| **BR-CART-002** | **Xác thực thực thể (Entity Validation)**  Người dùng (userId) và Sản phẩm (productId) phải tồn tại trong hệ thống. Tài khoản người dùng phải ở trạng thái ACTIVE. | \- Bắn exception **HTTP 404 (Not Found)** nếu không tìm thấy Entity. \- Bắn **HTTP 403 (Forbidden)** nếu user bị khóa. |
| **BR-CART-003** | **Kiểm tra trạng thái sản phẩm (Product Status Check)**  Sản phẩm được thêm vào giỏ bắt buộc phải đang ở trạng thái kinh doanh hợp lệ (ví dụ: status \== ACTIVE hoặc isPublished \== true). | \- Bắn exception **HTTP 400 (Bad Request)**. \- Message: "Sản phẩm này hiện không còn kinh doanh." |
| **BR-CART-004** | **Kiểm tra khả dụng tồn kho (Stock Availability Check)**  Tổng số lượng yêu cầu KHÔNG được vượt quá số lượng tồn kho khả dụng hiện tại. **Công thức:** (Số lượng đang có trong giỏ của user) \+ quantity \<= Tồn kho hiện tại. | \- Bắn exception **HTTP 409 (Conflict)** hoặc **HTTP 400**. \- Message: "Số lượng yêu cầu vượt quá số lượng hiện có trong kho. Kho chỉ còn lại {X} sản phẩm." |
| **BR-CART-005** | **Kiểm tra giới hạn mua tối đa (Max Quantity Limit)**  Tổng số lượng của một sản phẩm trong giỏ hàng không được vượt quá hạn mức tối đa do hệ thống quy định (Ví dụ: MAX\_ITEMS\_PER\_PRODUCT \= 50). | \- Bắn exception **HTTP 400 (Bad Request)**. \- Message: "Bạn chỉ được phép mua tối đa {Y} sản phẩm này trong một đơn hàng." |
| **BR-CART-006** | **Gộp sản phẩm (Merge Cart Items)**  Nếu productId đã tồn tại trong giỏ hàng của userId, hệ thống không tạo bản ghi (record) mới mà phải thực hiện cập nhật (update) cộng dồn cột quantity. | \- **Thành công:** Trả về **HTTP 200 (OK)** kèm thông tin giỏ hàng đã cập nhật. \- Lưu ý Dev: Cần cân nhắc sử dụng Optimistic Locking (ví dụ: @Version trong JPA) để tránh Race Condition khi cập nhật cộng dồn. |

Team Dev cần dựa vào bảng BR trên để bổ sung các lớp kiểm tra (Validation logic) trước khi gọi đến hàm cartRepository.save(). Nếu cần chi tiết hóa thêm về luồng cache (Redis) cho module này, hãy cho tôi biết\!

