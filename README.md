# BÀI 4 – THIẾT LẬP CỔNG GIAO TIẾP (PORT) CHO HỆ THỐNG XÉT NGHIỆM

## 1. Mục tiêu

### Kiến thức

* Hiểu cơ chế cấu hình mặc định của Spring Boot
* Hiểu vai trò của file `application.properties`

### Kỹ năng

* Thay đổi Port mặc định của ứng dụng
* Cấu hình Context Path cho hệ thống

---

# 2. Bối cảnh nghiệp vụ

Hệ thống xét nghiệm của bệnh viện cần chạy trên:

* Port riêng biệt
* Đường dẫn API riêng

để:

* tránh xung đột với hệ thống khác
* dễ quản lý và phân tách dịch vụ

Ví dụ:

```text id="sb4_1"
http://localhost:8081/api/v1
```

---

# 3. Phân tích cơ chế Default Properties của Spring Boot

## ✅ Spring Boot quản lý cấu hình như thế nào?

Spring Boot cung cấp sẵn:

* các giá trị cấu hình mặc định
* cơ chế tự động cấu hình (Auto Configuration)

Ví dụ:

* Port mặc định: `8080`
* Context Path mặc định: `/`
* Logging mặc định
* Database mặc định

Các cấu hình này được Spring Boot tự động áp dụng nếu lập trình viên không ghi đè.

---

# 4. Các nơi Spring Boot đọc cấu hình

Spring Boot ưu tiên đọc cấu hình theo thứ tự:

| Mức ưu tiên | Nguồn cấu hình                     |
| ----------- | ---------------------------------- |
| Cao nhất    | Command Line Arguments             |
|             | Environment Variables              |
|             | application.properties             |
| Thấp hơn    | Default Properties của Spring Boot |

---

# 5. Có thể tìm danh sách cấu hình ở đâu?

## ✅ Tài liệu chính thức Spring Boot

Danh sách đầy đủ properties:

```text id="sb4_2"
https://docs.spring.io/spring-boot/appendix/application-properties/index.html
```

Bao gồm:

* server.port
* spring.datasource.*
* logging.*
* spring.jpa.*
* và hàng trăm cấu hình khác

---

# 6. Thực thi cấu hình

## 📄 File:

```text id="sb4_3"
src/main/resources/application.properties
```

---

## Nội dung cấu hình

```properties id="sb4_4"
# đổi port
server.port=8081

# context path
server.servlet.context-path=/api/v1
```

---

# 7. Giải thích từng cấu hình

## ✅ server.port

```properties id="sb4_5"
server.port=8081
```

→ Đổi cổng mặc định:

```text id="sb4_6"
8080 → 8081
```

---

## ✅ server.servlet.context-path

```properties id="sb4_7"
server.servlet.context-path=/api/v1
```

→ Thêm tiền tố cho toàn bộ URL của ứng dụng.

Ví dụ:

### Trước:

```text id="sb4_8"
http://localhost:8080/books
```

### Sau:

```text id="sb4_9"
http://localhost:8081/api/v1/books
```

---

# 8. Kết quả sau khi chạy ứng dụng

Console:

```text id="sb4_10"
Tomcat started on port 8081
```

Truy cập ứng dụng bằng:

```text id="sb4_11"
http://localhost:8081/api/v1
```

---

# 9. Lợi ích thực tế

| Cấu hình     | Lợi ích                 |
| ------------ | ----------------------- |
| Port riêng   | Tránh xung đột ứng dụng |
| Context Path | Phân tách API rõ ràng   |
| Properties   | Không cần sửa Java code |

---

# 10. Kết luận

* Spring Boot hỗ trợ cấu hình mạnh mẽ thông qua `application.properties`
* Có thể thay đổi hành vi ứng dụng mà không cần sửa mã nguồn
* Việc cấu hình Port và Context Path rất quan trọng trong hệ thống thực tế

---
