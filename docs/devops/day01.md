# Ngày 01 · Khảo sát CI của YAS

Mốc mã nguồn `179e813568c345bad3fce985088b5535e57481aa`, nhánh `docs/day01-ci-baseline`. Môi trường lab dùng Windows 11, Maven 3.9.15 và JDK 25.0.2. Repo dùng Maven cài trên máy.

## Kết quả chạy cục bộ

Từ thư mục gốc YAS, Maven chọn `yas`, `common-library` và `media`. Cả ba đều thành công trong mỗi bước.

| Lệnh | Maven Total time | Kết quả |
|---|---:|---|
| `mvn -B -pl media -am clean test` | 45,051 s | 17 test media và 7 test common-library đạt |
| Chạy lại cùng lệnh khi đã có cache | 15,897 s | Cùng số test, không lỗi hoặc bỏ qua ở cả hai lần |
| `mvn -B -pl media -am package -DskipTests` | 21,120 s | Tạo `media/target/media-1.0-SNAPSHOT.jar` trên cùng mã nguồn |

Surefire ghi nhận 4 test của `FileSystemRepositoryTest` và 13 test của `MediaServiceUnitTest`. Chưa chạy integration test. Coverage **chưa đo** vì chỉ có `jacoco.exec`. Cần tạo báo cáo ở pha `verify` và đối chiếu mục tiêu trên 70%. Log lưu ngoài repo tại `../yas-evidence/`.

## Việc cần xác minh trên GitHub

Theo ghi chép cấu hình fork, `main` yêu cầu PR và đang để 0 approval cho lab cá nhân. Chưa đạt yêu cầu hai người duyệt. Chỉ chọn Jenkins làm required status check sau khi job thật gửi kết quả về GitHub. Giữ PR mở cuối ngày.

Xem [bản đồ 14 thành phần](services.md) và [quy tắc chọn phạm vi CI](ci-scope.md).
