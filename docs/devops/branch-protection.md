# Day 01 - Branch Protection

## Kiểm tra trên fork

Ngày 14/12/2026, sau khi lưu [protect-main](https://github.com/TuanAnh20-10/yas/rules/29482725), GitHub API xác nhận `protected=true` trên fork `TuanAnh20-10/yas`. Quy tắc chỉ áp dụng cho `refs/heads/main`, không có ngoại lệ hoặc đối tượng được bỏ qua. [Ảnh trạng thái ban đầu](../evidence/day01/05-main-status.png) được tạo trước khi lưu quy tắc.

## Cấu hình đang áp dụng

Ảnh cấu hình gồm [trạng thái và danh sách bypass](../evidence/day01/01-ruleset-main.png), [nhánh đích](../evidence/day01/02-target-branch.png) và [các quy tắc bảo vệ](../evidence/day01/03-branch-protection.png).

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
- Hiện tại dự án được thực hiện cá nhân nên đã đặt
  Required approvals bằng 0.
- Cấu hình hiện tại chưa đáp ứng yêu cầu review của nhóm.
- Jenkins Required Status Check sẽ được cấu hình sau khi
  Jenkins Pipeline trả kết quả build thực tế về GitHub.
- Chưa sử dụng các check của GitHub Actions có sẵn
  để thay thế Jenkins.
