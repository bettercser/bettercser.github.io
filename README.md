# 日子手记
主页 https://bettercser.github.io/

## 写一篇手记
在 GitHub 仓库的 `_posts` 目录点 Add file → Create new file，也可以直接在本机编辑。文件名使用实际日期和简短英文标题，例如 `2026-12-28-walk.md`。复制下面的内容，换掉标题和正文。

```markdown
---
layout: post
title: 傍晚散步
---

从这里开始写。
```

照片可以放进 `assets/photos/`，在正文写 `![照片说明](/assets/photos/walk.jpg)`。仓库与文章均公开。

本地写完后运行 `git add _posts assets`、`git commit -m "更新手记"`、`git push`。推送至 main 后，GitHub Pages 自动构建，首页按日期倒序显示文章。
