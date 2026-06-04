# BÁO CÁO PHÂN TÍCH LOGIC: LỖI XÁC THỰC API HÀNG TỒN KHO TRÊN JWT FILTER

## 1. Hiện tượng lỗi khi vận hành hệ thống
Mặc dù người dùng gửi yêu cầu kèm theo mã JWT hoàn toàn hợp lệ ở tiêu đề (Header) mang tên Authorization, hệ thống quản lý hàng tồn kho vẫn từ chối truy cập và trả về mã lỗi 403 Forbidden. Thông tin định danh của người dùng không thể được ghi nhận vào hệ thống context của Spring Security.

---

## 2. Nguyên nhân cốt lõi (Root Cause)
Lỗi xảy ra do sự mâu thuẫn dữ liệu và đảo lộn thứ tự logic khi gọi hàm kiểm tra tính toàn vẹn của mã token giữa `JwtAuthenticationFilter` và `JwtTokenProvider`.

- Tại lớp `JwtAuthenticationFilter` ban đầu, điều kiện kiểm tra được viết:
  ```java
  if (StringUtils.hasText(jwt) && tokenProvider.validateToken(jwt, null))