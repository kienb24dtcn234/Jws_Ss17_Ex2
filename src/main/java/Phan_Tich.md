Phần 1 — Phân tích logic ￼

Code lỗi có 2 vấn đề:

1. ‎`validateToken(jwt, null)` — truyền ‎`null` thay vì ‎`UserDetails`. Theo ‎`JwtTokenProvider` mẫu, ‎`validateToken` cần ‎`UserDetails` để so sánh ‎`username.equals(userDetails.getUsername())`. Truyền ‎`null` → ‎`NullPointerException` hoặc trả về ‎`false` → không vào được block bên trong → user không được xác thực.

2. Thiếu set ‎`SecurityContextHolder` — dù có load ‎`UserDetails` (dòng 71), code không tạo ‎`UsernamePasswordAuthenticationToken` và không set vào ‎`SecurityContextHolder`. Spring Security không biết user đã xác thực → trả về 403.

Thứ tự đúng: Lấy username từ JWT trước → load ‎`UserDetails` → validate token với ‎`UserDetails` → set ‎`SecurityContextHolder`.

