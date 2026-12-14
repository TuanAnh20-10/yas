# YAS · Kết quả ngày 01

Mốc mã nguồn `179e813568c345bad3fce985088b5535e57481aa`, nhánh `docs/day01-ci-baseline`. Môi trường lab ngày 14/12/2026 dùng Windows 11, Maven 3.9.15, JDK 25.0.2, Docker CLI và Engine 28.4.0, Docker Compose v2.39.2-desktop.1.

## Kết quả chạy cục bộ

Từ thư mục gốc YAS, `-pl media` chọn dịch vụ media. `-am` đưa POM cha `yas` và thư viện bắt buộc `common-library` vào reactor. Cả ba đều thành công trong mỗi bước.

| Lệnh | Maven Total time | Kết quả |
|---|---:|---|
| `mvn -B -pl media -am clean test` | 45,051 s | 17 test media và 7 test common-library đạt |
| Chạy lại cùng lệnh khi đã có cache | 15,897 s | Cùng số test, không lỗi hoặc bỏ qua ở cả hai lần |
| `mvn -B -pl media -am package -DskipTests` | 21,120 s | Tạo `media/target/media-1.0-SNAPSHOT.jar` trên cùng mã nguồn |

Surefire ghi nhận 4 test của `FileSystemRepositoryTest` và 13 test của `MediaServiceUnitTest`. Chưa chạy integration test. Coverage **chưa đo** vì chỉ có `jacoco.exec`. Cần tạo báo cáo ở pha `verify` và đối chiếu mục tiêu trên 70%. Log lưu ngoài repo tại `../yas-evidence/`.

Xem [số liệu chi tiết](media-ci-baseline.md) và [ảnh tổng hợp từ log Maven](../evidence/day01/04-media-test.png).

## Đối chiếu Git và xử lý lỗi

- Ở commit `b4840783`, `git diff --name-only origin/main...HEAD` chỉ liệt kê `day01.md`, `services.md` và `ci-scope.md` trong `docs/devops/`. Theo quy tắc đề xuất, check vẫn trả thành công với lý do bỏ qua build ứng dụng.
- File tạm chưa stage trong `media/` cho kết quả `media` qua `git ls-files --others --exclude-standard`. Diff giữa hai commit không đổi. Đã xóa file và kiểm tra lại trạng thái Git. Cần thử Jenkins bằng PR thật có nhiều commit.
- Lần đầu Maven báo `Permission denied: getsockopt` khi tải POM Spring Boot 4.0.2 vì sandbox chặn mạng. Sau khi cho phép truy cập Maven Central, cả hai lần test đều có `BUILD SUCCESS`. XML Surefire xác nhận riêng media có 17 test, 0 bỏ qua, 0 thất bại, 0 lỗi.
- Docker ban đầu báo `Access is denied` khi đọc named pipe trong sandbox. Chạy lại `docker version` với quyền truy cập Docker xác nhận cả Client và Server.

## Quy tắc nhánh main

Khi kiểm tra ban đầu, GitHub API trả về `protected=false` và danh sách ruleset trống. Ảnh màn hình tạo quy tắc chỉ thể hiện cấu hình dự kiến. Xem [trạng thái bàn giao](branch-protection.md) và [ảnh tổng hợp từ GitHub API](../evidence/day01/05-main-status.png). Chưa đạt yêu cầu hai người duyệt. Chỉ bật required check sau khi Jenkins trả kết quả thật về GitHub.

Xem [bản đồ 14 thành phần](services.md) và [quy tắc chọn phạm vi CI](ci-scope.md).
