---
bump: minor
title: System skill to review a GitHub repo before trusting it
---
## vi
### Thêm mới
- **Skill `review-github-repo` (Soi repo GitHub).** Dán một link GitHub, Javis clone repo về thư mục tạm, chạy test, gõ lại đúng từng lệnh trong README, đối chiếu tài liệu với code thật, rồi kết luận theo bốn mức: nên dùng, dùng được có điều kiện, chỉ tham khảo, không nên dùng.

  Skill chưng ra từ một lần soi thật repo `CodebyKDvn/glimax` chứ không viết theo lý thuyết. Bảy bước trong skill đúng là bảy bước đã tìm ra lỗi lần đó: lệnh trong Quick Start không chạy được do thứ tự tham số argparse sai, lệnh nhận đường dẫn thì âm thầm quét nhầm thư mục hiện tại mà vẫn trả JSON như không có gì, con số "giảm 98,9% token" hoá ra là hằng số cứng trong code chứ không phải đo đạc, chạy ba lần ra ba kết quả khác nhau, và có lỗ chèn lệnh shell qua đường dẫn dự án.

  Sáu phép thử độ bền ghi thành danh sách chạy được: lặp ba lần so kết quả, thư mục có `node_modules` và `.venv`, đường dẫn có dấu cách, tìm `os.popen` và `shell=True` ghép chuỗi người dùng, thiếu dependency tuỳ chọn, và kiểm badge có `.github/workflows` thật hay chỉ là ảnh tĩnh. Rào an toàn nằm trong skill: chỉ clone vào thư mục tạm, cấm chạy script cài đặt của repo lạ, cấm kết luận "hỏng" khi mới đọc code chứ chưa chạy ra lỗi.

## en
### Added
- **Skill `review-github-repo` (Review a GitHub repo).** Paste a GitHub link and Javis clones the repo into a temporary directory, runs its tests, retypes each command from the README exactly as written, checks the documentation against the real code, then rules on it at one of four levels: use it, use it with conditions, read it for ideas only, do not use it.

  The skill was distilled from a real review of `CodebyKDvn/glimax`, not written from theory. Its seven steps are the seven that found the faults that time: a Quick Start command that cannot run because the argparse positional order is wrong, path-taking commands that silently scan the current directory instead and still return clean JSON, a headline "98.9% fewer tokens" that turns out to be a hard-coded constant rather than a measurement, three runs producing three different results, and a shell injection hole through the project path.

  Six robustness probes are written as a runnable list: repeat three times and compare, a directory containing `node_modules` and `.venv`, a path with spaces, a grep for `os.popen` and `shell=True` concatenating user input, a missing optional dependency, and whether a badge is backed by a real `.github/workflows` or is only a static image. The guard rails live in the skill: clone only into a temporary directory, never run a stranger's install script, and never call something broken on a reading of the code alone without having run it to a failure.
