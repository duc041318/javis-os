---
bump: patch
title: Ignore the Graphify output folder in git
---
## vi
### Cải thiện
- **Thư mục `graphify-out/` không còn bị đưa lên git.** Bản đồ mã do Graphify dựng ra (hơn 60 MB) tạo lại được bất cứ lúc nào bằng `graphify update .`, nên giờ git bỏ qua nó.

## en
### Improved
- **The `graphify-out/` folder stays out of git.** The code map Graphify builds (over 60 MB) can be rebuilt any time with `graphify update .`, so git now ignores it.
