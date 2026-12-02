# Bài làm DevOps – ShopLite

Họ tên: Bùi Xuân Huy Đức 
Mã sinh viên: 101102
Lớp: CNTT1
Repository: https://github.com/DanhGiaNangLuc/HCM-KS24--CNTT1_DevOps_DanhGiaNangLuc.git

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [x] 4.1.1 Git  - [x] 4.1.2 Nginx  - [x] 4.1.3 PostgreSQL
- [x] 4.2.1 Dockerfile  - [x] 4.2.2 docker-compose  - [x] 4.2.3 CI

## Pha 2 (được dùng AI)

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | `docker compose up` báo lỗi dịch vụ không tồn tại (`service "api" not found`) | Service `web` khai báo `depends_on: - api` thay vì `shop` | Sửa `depends_on` của `web` trỏ tới `shop` | `docker compose -f junior/docker-compose.yml config` |
| 2 | Container `web` (Nginx) crash khi khởi động (xem qua `docker logs`) | Mount nhầm thư mục `./nginx/` đè lên file cấu hình `/etc/nginx/conf.d/default.conf` | Sửa volume thành `./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro` | `docker compose -f junior/docker-compose.yml ps` (`web` trạng thái `Up`) |
| 3 | Service `shop` báo lỗi không tìm thấy database `shoplite` trong log | Service `db` tạo `POSTGRES_DB: shop` không khớp với `DB_NAME: shoplite` của `shop` | Đổi `POSTGRES_DB: shoplite` trong `junior/docker-compose.yml` | `curl -s http://localhost:8085/actuator/health` (`db` báo `UP`) |
| 4 | Gọi API qua cổng 8085 báo lỗi `502 Bad Gateway` | `junior/nginx/default.conf` cấu hình `proxy_pass http://shop:8080` trong khi `shop` chạy cổng `9090` | Sửa `proxy_pass http://shop:9090;` trong `junior/nginx/default.conf` | `curl -i http://localhost:8085/api/products` trả về `200 OK` |
| 5 | `shop` lỗi kết nối DB ở lần chạy đầu trên volume trống do DB chưa khởi tạo xong | Thiếu `healthcheck` cho `db`, `shop` và thiếu `condition: service_healthy` | Thêm `healthcheck` cho `db` (cổng 5432), `shop` (cổng 9090) và dùng `condition: service_healthy` | `docker compose -f junior/docker-compose.yml ps` (cả hai `(healthy)`) |

### Pipeline phát hành (release.yml): lỗi đã sửa

1. **Sai sự kiện kích hoạt:** Đổi `on: release: types: [published]` thành `on: push: tags: ['phat-hanh-*']` để chạy khi push tag phát hành.
2. **Thiếu quyền ghi GHCR:** Thêm `packages: write` vào mục `permissions` để được phép đẩy image lên `ghcr.io`.
3. **Lỗi thực thi Gradle trên Linux:** Sửa `gradlew test` thành `chmod +x gradlew && ./gradlew test`.
4. **Chưa bật đẩy image:** Đổi `push: false` thành `push: true` trong bước `docker/build-push-action@v6`.
5. **Tên chủ sở hữu chứa chữ hoa & nâng cao:** Chuyển `github.repository_owner` sang chữ thường (`tr '[:upper:]' '[:lower:]'`), truyền `APP_VERSION=${{ github.ref_name }}` qua `build-args` và gắn thêm tag `latest`.

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Phân tích nguyên nhân lỗi không chạy được `junior/docker-compose.yml` và `.github/workflows/release.yml` | Chỉ ra 5 lỗi cấu hình trong `junior/` (sai tên service `api`, mount nhầm thư mục nginx, lệch tên DB `shop`/`shoplite`, lệch cổng proxy `8080`/`9090`, thiếu `healthcheck`) và các lỗi trong `release.yml` (sai trigger, thiếu `packages: write`, `push: false`, chữ hoa tên owner) | **Giữ** toàn bộ phần sửa lỗi cốt lõi và kiểm chứng thực tế bằng `docker compose up` + `curl`. **Sửa** thêm `mem_limit: 512m` và `restart: unless-stopped` cho các dịch vụ trong `junior/` để đạt tiêu chí nâng cao. |
| 2 | Cách truyền tên tag phát hành vào `/api/version` của image Docker | Thêm `ARG APP_VERSION=dev` và `ENV APP_VERSION=${APP_VERSION}` vào `app/Dockerfile`, sau đó truyền `build-args` trong `release.yml` | **Giữ** vì giữ nguyên giá trị mặc định `dev` khi chạy container độc lập ở Pha 1, đồng thời tự động nhận tên tag khi build phát hành ở Pha 2. |
