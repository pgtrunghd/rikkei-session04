# Báo cáo thực hành Session 04 — QuickBite

## 1. Mục tiêu và môi trường

Container hóa backend Java Spring Boot và PostgreSQL trong cùng Docker Compose.
Thực hiện trên Windows, Docker Desktop (Linux containers), Java 17 và Gradle Wrapper.
Mã backend được kế thừa từ dự án QuickBite của Session 02.

## 2. Đóng gói backend

Biên dịch trên máy có JDK 17:

```sh
./gradlew clean bootJar
```

Máy thực hành chưa cài JDK, vì vậy dùng JDK 17 trong container để chạy chính Gradle Wrapper:

```powershell
docker run --rm -v "${PWD}:/workspace" -w /workspace eclipse-temurin:17-jdk-alpine sh ./gradlew clean bootJar --no-daemon
```

Kết quả: `build/libs/user-service.jar`. Dockerfile dùng `eclipse-temurin:17-jre-alpine`, thư mục `/app`, sao chép JAR thành `app.jar` và chạy `java -jar app.jar`.

## 3. Thiết kế Docker Compose

| Thành phần | Cấu hình |
| --- | --- |
| db | postgres:15-alpine |
| Database | quickbite_db |
| User / password thực hành | postgres / secret |
| Volume | quickbite_db_data → /var/lib/postgresql/data |
| Cổng DB | Không publish ra host |
| backend | build từ Dockerfile, host 8080 → container 8080 |
| JDBC | jdbc:postgresql://db:5432/quickbite_db |
| Network | quickbite_network, cả hai dịch vụ cùng tham gia |
| Phụ thuộc | Backend đợi healthcheck PostgreSQL thành công |

`SERVER_PORT=8080` ghi đè cổng 8081 mặc định của dự án cũ.
Hostname `db` là tên service và được phân giải qua DNS nội bộ Docker.
Mật khẩu `secret` chỉ dùng cho bài thực hành theo đề.

## 4. Khởi chạy và giám sát

```sh
docker compose config --quiet
docker compose up -d --build
docker compose ps
docker compose logs backend
```

Bằng chứng kết quả chạy thật được lưu trong thư mục `evidence/`.

## 5. Kiểm thử bảo toàn dữ liệu và dọn dẹp

Tạo một bảng kiểm chứng trong DB, ghi một dòng, chạy `docker compose down`,
sau đó khởi động lại và truy vấn để xác nhận dòng dữ liệu vẫn còn.
Cuối cùng chạy `docker compose down` để dọn container và network.
Không sử dụng `down -v`, vì tùy chọn đó xóa volume dữ liệu.

## 6. Tệp nộp bài

- `Dockerfile`
- `docker-compose.yml`
- `report_session04.md`
- `evidence/`: log gốc, kết quả kiểm thử và ảnh chụp.

## 7. Chạy lại sau khi lấy mã nguồn

Build JAR trước, rồi chạy `docker compose up -d --build`.
Kiểm tra `http://localhost:8080/actuator/health`.
Xem log trực tiếp: `docker compose logs -f backend` (Ctrl+C để thoát theo dõi).
Dọn dẹp: `docker compose down`.

## 8. Kết quả kiểm chứng thực tế ngày 30/11/2026

- Gradle: **BUILD SUCCESSFUL**, JAR được tạo thành công.
- `docker compose ps`: backend **Up**, db **Up (healthy)**; DB không publish cổng host.
- HikariCP: **Added connection org.postgresql.jdbc.PgConnection**, **Start completed**.
- Spring Boot: **Started UserServiceApplication**; Tomcat chạy cổng **8080**.
- `/actuator/health`: **status UP**.
- Lần chạy cuối: không có bản ghi cấp **WARN** hoặc **ERROR** trong log backend.
- Dòng `id=1`, `note=volume survives compose down` vẫn còn sau `down` rồi `up`.
- Đã dừng và xóa container/network; volume **quickbite_db_data** được giữ lại.

Đã bỏ cấu hình Hibernate dialect dư thừa, tắt Open-in-View và SpringDoc trong Compose
để xử lý cảnh báo cấu hình, không hạ mức logging để che cảnh báo.
Lần tạo schema đầu có thông báo constraint chưa tồn tại; lần chạy lại trên schema đã khởi tạo không còn cảnh báo.

Các ảnh là ảnh chụp trình xem chỉ đọc của **đầu ra lệnh thực tế**. Log JSON được chuyển
thành timestamp, level và message cho dễ đọc; log nguyên bản có trong `evidence/backend.log`.
Các timestamp trong log gốc ở UTC.

### Ảnh 1 — Trạng thái hai dịch vụ

![docker compose ps](evidence/01-compose-ps.jpg)

### Ảnh 2 — Backend và kết nối PostgreSQL

![Backend startup logs](evidence/02-backend-logs.jpg)

### Ảnh 3 — Dọn container/network, giữ volume

![docker compose down](evidence/03-compose-down.jpg)
