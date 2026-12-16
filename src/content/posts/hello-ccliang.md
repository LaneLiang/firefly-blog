---
title: 你好，这是 ccliang 的个人博客
published: 2026-12-16
pinned: true
description: 博客正式启用！记录建站初衷、后续内容方向，以及基于 Astro + Firefly 的写作流程。
tags: [建站, 随笔, Firefly]
category: 生活随笔
slug: hello-ccliang
---

欢迎来到 **ccliang's Blog**！

搭一个属于自己的静态博客，把平时零散的技术笔记、踩坑记录和生活随笔集中归档，既方便自己日后检索，也希望能帮到偶然路过的朋友。

## 这里会写些什么

* **技术笔记**：开发环境配置、工具链折腾、实用脚本与工程问题复盘。
* **生活随笔**：日常思考、阅读书影音记录以及偶尔的碎片灵感。

## 后续写作流程

以后写新文章只需在本地项目根目录执行：

```bash
pnpm new-post my-first-note
```

编辑 `src/content/posts/` 下新生成的 Markdown 文件，推送到 GitHub 后即可自动触发云端重新构建并上线。
