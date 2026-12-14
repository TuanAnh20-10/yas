# Day 01 - Branch Protection

## Kiểm tra trên fork

Ngày 14/12/2026, GitHub API của `TuanAnh20-10/yas` trả về `protected=false` cho `main`. Danh sách ruleset và danh sách quy tắc áp dụng cho nhánh đều trống. [Ảnh tổng hợp trạng thái](../evidence/day01/05-main-status.png) ghi lại kết quả truy vấn. Các ảnh gốc trên máy chụp biểu mẫu tạo mới, chưa xác nhận thao tác lưu.

## Cấu hình dự kiến cho protect-main

| Rule                          | Status  |
| ----------------------------- | ------- |
| Target branch                 | main    |
| Enforcement                   | Active  |
| Require Pull Request          | Enabled |
| Required approvals            | 0       |
| Restrict deletions            | Enabled |
| Block force pushes            | Enabled |
| Bypass list                   | Empty   |
| Jenkins Required Status Check | Pending |

## Các yêu cầu chưa hoàn thành

- Đề gốc yêu cầu 2 reviewer độc lập.
- Hiện tại dự án được thực hiện cá nhân nên dự kiến đặt
  Required approvals bằng 0.
- Cấu hình hiện tại chưa đáp ứng yêu cầu review của nhóm.
- Jenkins Required Status Check sẽ được cấu hình sau khi
  Jenkins Pipeline trả kết quả build thực tế về GitHub.
- Chưa sử dụng các check của GitHub Actions có sẵn
  để thay thế Jenkins.
