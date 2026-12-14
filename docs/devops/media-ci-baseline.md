# Ngày 01 · Chạy thử CI cho media

Ngày 14/12/2026, chạy cục bộ trên Windows 11 bằng PowerShell, Maven 3.9.15 và Oracle JDK 25.0.2. Nhánh `docs/day01-ci-baseline`, commit `179e813568c345bad3fce985088b5535e57481aa`. Không thay đổi mã nguồn giữa các lần chạy.

## Kết quả

Mỗi lệnh bắt đầu bằng `mvn -B -pl media -am` tại thư mục gốc YAS. Cả ba lần đều trả mã 0 và `BUILD SUCCESS`. Reactor gồm `yas` (POM cha), `common-library` (Common Library) và `media`, theo thứ tự đó.

| Bước | Maven Total time | Thời gian thực | yas | common-library | media | Log |
|---|---:|---:|---:|---:|---:|---|
| `clean test` có tải phụ thuộc | 45,051 s | 46,295 s | 4,672 s | 31,095 s | 7,776 s | `media-test.log` |
| `clean test` dùng cache | 15,897 s | 17,192 s | 0,293 s | 8,106 s | 7,027 s | `media-test-warm.log` |
| `package -DskipTests` | 21,120 s | 22,319 s | 0,210 s | 11,131 s | 9,304 s | `media-package.log` |

### Unit test

Đã đối chiếu dòng tổng kết của riêng media với hai file `TEST-*.xml` trong `media/target/surefire-reports/`. Cả hai lần cho kết quả giống nhau.

| Phạm vi | Test mỗi lần | Thất bại | Lỗi | Bỏ qua |
|---|---:|---:|---:|---:|
| FileSystemRepositoryTest | 4 | 0 | 0 | 0 |
| MediaServiceUnitTest | 13 | 0 | 0 | 0 |
| **Tổng media** | **17** | **0** | **0** | **0** |
| common-library, tính riêng | 7 | 0 | 0 | 0 |

Đã chạy lại test trước khi đóng gói để `clean` không xóa JAR cuối cùng. Bước package bỏ qua test vì đã xác minh trên cùng mã nguồn. Spring Boot tạo `media/target/media-1.0-SNAPSHOT.jar` (100.523.383 byte).

### Giới hạn

- **Integration test chưa chạy.** Các lệnh dừng ở test hoặc package, chưa tới các pha integration-test và verify của Failsafe.
- **Coverage chưa đo.** Có `media/target/jacoco.exec` (129.493 byte), chưa có `jacoco.xml`. [POM gốc](../../pom.xml) gắn mục tiêu JaCoCo report vào verify. Ngày cấu hình CI cần tạo báo cáo và đối chiếu với mục tiêu trên 70%.
- Lần thử trong sandbox dừng trước khi build vì `Permission denied: getsockopt` khi tải Spring Boot parent 4.0.2 từ Maven Central. Không có test nào chạy ở lần thử này. Đã lưu riêng `media-test-sandbox.log` và loại khỏi phép so sánh thời gian.

Log và bằng chứng nằm ngoài Git tại `../yas-evidence/` tính từ gốc YAS. Hai thư mục `media-test-xml/` và `media-test-warm-xml/` lưu báo cáo Surefire của từng lần. Hai file `media-test.exec` và `media-test-warm.exec` lưu dữ liệu JaCoCo tương ứng.
