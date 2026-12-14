# Phạm vi CI cho monorepo YAS

## Kết quả mong đợi

| File thay đổi trong PR | Phạm vi dự kiến |
|---|---|
| Chỉ tài liệu trong `docs/` | Jenkins vẫn trả check thành công cho commit hiện tại và ghi “Chỉ thay đổi tài liệu, bỏ qua build ứng dụng”. |
| Chỉ code `media/` | Test rồi package `media` cùng các phụ thuộc Maven bắt buộc bằng `-pl media -am`. Khi đến bước Docker, chỉ tạo image media. |
| Code trong `media/` và `cart/` | Chọn cả hai đúng một lần, kể cả khi nhiều file cùng đổi. Dùng `-pl cart,media -am`. Chỉ tạo image của hai service này khi đến bước Docker. |
| Module dùng chung như `common-library/` | Chọn các service phụ thuộc trực tiếp và gián tiếp. Khi bản đồ phụ thuộc chưa đầy đủ, chạy toàn bộ reactor Maven. |
| `pom.xml` gốc hoặc cấu hình build toàn repo | Kiểm tra toàn bộ module chịu ảnh hưởng. Với POM gốc, chạy toàn bộ reactor. Nếu cấu hình tác động cả UI, kiểm tra thêm các ứng dụng Node.js. |
| Đường dẫn lạ hoặc thiếu lịch sử Git | Ghi rõ đường dẫn hoặc lỗi xác định commit gốc. Chạy rộng trên toàn bộ reactor và các ứng dụng Node.js. Không báo thành công nếu chưa thực hiện được kiểm tra. |

## Cách chọn phạm vi

1. Lấy nhánh đích và commit đầu nhánh PR. So sánh từ tổ tiên chung đến đầu nhánh PR để bao quát thay đổi còn hiệu lực của mọi commit. Với file đổi tên, xét cả đường dẫn cũ và mới. Có thể dùng `git diff --no-renames --name-only -z origin/main...HEAD` để nhận cả hai.
2. Nếu thiếu lịch sử, thử lấy thêm lịch sử. Nếu vẫn không xác định được phạm vi, diff lỗi hoặc không có đường dẫn, chạy rộng và ghi lý do. Chỉ bỏ qua build khi diff thành công, danh sách có dữ liệu và mọi file đều là tài liệu trong `docs/`.
3. Với PR hỗn hợp, bỏ qua phần tài liệu rồi hợp các tập service và loại tên trùng. Ví dụ, `docs/devops/day01.md` cùng `media/pom.xml` vẫn chọn media. Quy tắc chạy rộng được ưu tiên khi có cả đường dẫn đã biết và đường dẫn lạ.
4. Tách danh sách service cần tạo image khỏi danh sách Maven cần biên dịch. `-am` thêm các thư viện mà service cần. Khi chính thư viện thay đổi, phải tìm các service dùng thư viện đó theo chiều ngược lại.

## Đối chiếu bằng Git trong lab

Sau khi fetch và commit tài liệu, chạy `git diff --name-only origin/main...HEAD`. Dự kiến có đúng ba file `docs/devops/ci-scope.md`, `docs/devops/day01.md` và `docs/devops/services.md`.

Tạo duy nhất một file tạm `media/day01-probe.*` chưa stage. Dùng `git ls-files --others --exclude-standard -- media/`, lọc đúng tên file vừa tạo và lấy phần trước dấu `/` đầu tiên. Dự kiến in `media`. Xóa file ngay cả khi phép thử lỗi rồi kiểm tra `git status --short`.

Diff giữa hai commit không chứa file chưa commit. Phép thử cục bộ chỉ kiểm tra cách nhận diện đường dẫn. Khi tích hợp Jenkins, cần thử PR thật thay đổi code, bao gồm PR có commit đầu đổi media và commit cuối chỉ sửa tài liệu. Kết quả mong đợi vẫn là chạy CI cho media.
