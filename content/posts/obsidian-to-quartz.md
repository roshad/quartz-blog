---
title: 从 Obsidian 发布第一篇文章
tags:
  - 写作
---

我在原来的 Obsidian Vault 里写作。准备公开一篇笔记时，我把 Markdown 文件和它引用的图片复制到 Quartz 的 `content/`，再用浏览器预览生成的页面。

在博客目录运行 `npm run quartz -- build --serve`，打开 <http://localhost:8080>。

## 发布前检查

1. 把文章放进 `content/posts/`。文件名决定默认网址，文章的显示标题可以在 `title` 里修改。
2. 把正文引用的图片一起复制到 `content/`，保持原有相对路径，或者更新图片链接。
3. 点开文章里的每一个双链。目标也要发布时，把对应的笔记一并复制。还在写的引用，可以先改成纯文本。
4. 回到[[posts/index|文章归档]]，确认读者能找到新文章。
