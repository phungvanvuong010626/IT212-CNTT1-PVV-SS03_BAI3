Prompt dành cho Antigravity
Act as a Senior System Analyst and Software Auditor.

Repository đã được index đầy đủ và tôi cần phân tích module Cart của hệ thống.

Hãy đọc implementation hiện tại của CartService, đặc biệt là phương thức addToCart(Long userId, Long productId, int quantity).

Thực hiện đồng thời 2 nhiệm vụ sau:

========================
TASK 1 - PHÂN TÍCH LỖ HỔNG LOGIC
========================

1. Rà soát toàn bộ luồng xử lý addToCart.
2. Xác định các lỗ hổng nghiệp vụ, validation còn thiếu và các trường hợp biên (edge cases).
3. Đánh giá rủi ro nếu người dùng:
   - Gửi quantity bằng 0.
   - Gửi quantity âm.
   - Gửi quantity quá lớn.
   - Thêm sản phẩm vượt quá số lượng tồn kho.
   - Thêm sản phẩm đã hết hàng.
4. Chỉ rõ:
   - Vị trí phát sinh lỗi.
   - Hậu quả nghiệp vụ.
   - Mức độ ảnh hưởng.
   - Đề xuất hướng khắc phục.

========================
TASK 2 - CẬP NHẬT SRS
========================

Dựa trên các lỗ hổng phát hiện được, hãy sinh ra phần "Business Rules" theo chuẩn SRS để đội phát triển sử dụng làm căn cứ sửa hệ thống.

Yêu cầu:

- Mỗi Business Rule phải có:
  - Rule ID
  - Rule Name
  - Description
  - Validation Logic
  - Error Response

- Bắt buộc đặc tả tối thiểu các quy tắc:

  BR-01: Sản phẩm phải tồn tại trước khi thêm vào giỏ hàng.

  BR-02: Quantity phải lớn hơn 0.

  BR-03: Quantity không được vượt quá tồn kho hiện tại.

  BR-04: Không cho phép thêm sản phẩm đã hết hàng.

  BR-05: Khi sản phẩm đã tồn tại trong giỏ hàng, tổng số lượng sau khi cộng dồn vẫn phải nhỏ hơn hoặc bằng tồn kho.

  BR-06: Hệ thống phải trả về thông báo lỗi nghiệp vụ rõ ràng khi vi phạm bất kỳ quy tắc nào.

- Nếu phát hiện thêm quy tắc nghiệp vụ còn thiếu thì bổ sung vào danh sách.

========================
OUTPUT FORMAT
========================

Section 1: Logic Gap Analysis

- Finding ID
- Issue Description
- Business Impact
- Recommended Fix

Section 2: SRS Business Rules

Dạng bảng:

| Rule ID | Rule Name | Description | Validation Logic | Error Response |

Section 3: Suggested Validation Flow

Mô tả luồng kiểm tra dữ liệu trước khi thực hiện cartRepository.save().
Giải thích

Prompt trên tận dụng khả năng Repository-wide Analysis của Antigravity để thực hiện đồng thời hai vai trò:

Software Auditor: Tìm các lỗ hổng logic trong code hiện tại như:
Không kiểm tra quantity <= 0.
Không kiểm tra sản phẩm hết hàng.
Không kiểm tra tồn kho.
Không kiểm tra tổng số lượng sau khi cộng dồn vượt quá tồn kho.
System Analyst: Chuyển các phát hiện kỹ thuật thành tài liệu SRS dưới dạng Business Rules chuẩn hóa để đội phát triển có thể dùng trực tiếp làm yêu cầu sửa lỗi và bổ sung chức năng.
