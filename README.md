# QuickBite — Session 04

Bài tập container hóa Java Spring Boot và PostgreSQL bằng Docker Compose.

- [Báo cáo thực hành](report_session04.md)
- [Ảnh và log kiểm chứng](evidence/)
- [Dockerfile](Dockerfile)
- [Docker Compose](docker-compose.yml)

## Chạy ứng dụng

Yêu cầu Docker Compose và JDK 17.

```sh
./gradlew clean bootJar
docker compose up -d --build
docker compose ps
```

Trên Windows dùng `./gradlew.bat clean bootJar`. Nếu chưa cài Java, dùng PowerShell:

```powershell
docker run --rm -v "${PWD}:/workspace" -w /workspace eclipse-temurin:17-jdk-alpine sh ./gradlew clean bootJar --no-daemon
docker compose up -d --build
```

Kiểm tra: http://localhost:8080/actuator/health

```sh
docker compose logs -f backend
docker compose down
```

`docker compose down` giữ volume `quickbite_db_data`. Không dùng `down -v` nếu cần giữ dữ liệu.

Các tài khoản, mật khẩu và khóa JWT mặc định trong mã là dữ liệu mẫu của bài thực hành, chỉ dùng cho môi trường học tập cục bộ. Không dùng chúng cho hệ thống production.
