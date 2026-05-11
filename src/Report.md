Phần 1 - Phân tích

Spring Boot có sẵn rất nhiều cấu hình mặc định (Default Properties) như:

Port mặc định: 8080
Context Path: /
Encoding UTF-8
Logging
Thymeleaf cache
Database configuration
Multipart upload
Session timeout

Các cấu hình này được Spring Boot tự động quản lý thông qua:

application.properties
application.yml
Auto Configuration
Có thể tìm danh sách cấu hình ở đâu?
1. Tài liệu chính thức của Spring Boot

Spring Boot Common Application Properties

2. Metadata trong IDE

Trong IntelliJ IDEA:

Gõ:
server.

IDE sẽ tự gợi ý tất cả cấu hình liên quan.

Lợi ích của Default Properties
Giảm cấu hình thủ công
Ứng dụng chạy ngay
Dễ tùy biến
Chuẩn hóa dự án Spring Boot