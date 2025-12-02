# Blog4AI · AI 论文精读笔记站点

整体站点结构与样式参考了 [PaperCache](https://github.com/shenh10/papercache)，基于 **Jekyll + GitHub Pages** 搭建，用于个人记录 AI / ML 论文阅读笔记。

## 本地运行

1. 确保本机已安装 Ruby（推荐 3.x）：

   ```bash
   ruby -v
   ```

2. 在项目根目录安装依赖：

   ```bash
   bundle install
   ```

3. 启动本地预览：

   ```bash
   bundle exec jekyll serve --livereload
   ```

   默认访问：`http://127.0.0.1:4000`

## 新建一篇论文笔记

在 `_posts` 目录下新建形如 `YYYY-MM-DD-slug.md` 的文件，例如：

```bash
2025-02-01-gpt4-technical-report.md
```

推荐的 Front Matter 模板：

```yaml
---
layout: post
title: "你的笔记标题（中文）"
paper_title: "论文原文标题（英文）"
paper_authors: "作者列表"
venue: "会议 / 期刊"
year: 2024
paper_url: "https://arxiv.org/abs/xxxx.xxxxx"
category_id: llm       # llm / diffusion / systems / theory / others
tags:
  - LLM
  - Prompting
thumb: "https://你的配图地址"  # 可选
---
```

正文部分可以参考示例文章 `_posts/2025-01-01-example-llm-paper.md` 的结构：**TL;DR → 问题与动机 → 方法拆解 → 实验 → 个人评价 → 和实际工作的连接**。

## 部署到 GitHub Pages 或 Vercel

- GitHub Pages：
  - 将本仓库推送到 GitHub，仓库设置中开启 Pages，选择 `GitHub Actions` 或 `gh-pages` 分支。
  - 可以直接参考 PaperCache 的部署方式：`papercache.vercel.app` 以及 `shenh10.github.io/papercache` 的做法见其 README 说明 [`https://github.com/shenh10/papercache`](https://github.com/shenh10/papercache)。
- Vercel：
  - 使用 Vercel 连接 GitHub 仓库，选择静态输出目录为 `_site` 即可。


