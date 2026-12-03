# xiaogang's blog

个人博客源码仓库。文章用 Markdown 编写，由自建的 Node.js 静态生成器渲染为纯静态 HTML，通过 GitHub Pages 发布到 <https://suxiaogang223.github.io>。

## 目录结构

```
content/
  site.json        站点元信息（标题、作者、链接等）
  posts/*.md       博客文章
  pages/about.md   About 页
src/
  assets/          样式、脚本、字体等静态资源
scripts/
  build.mjs        静态生成器入口
dist/              构建产物（git 忽略）
.github/workflows/
  pages.yml        GitHub Pages 部署工作流
```

## 写一篇文章

在 `content/posts/` 新建 `*.md`，front matter 示例：

```md
---
title: 谓词下推(一)：概念和原理
date: "2024-11-16T10:00:00+08:00"
slug: pushdown1
summary: 从概念到复杂谓词过滤，解释谓词下推的基本原理。
tags:
  - lakehouse
draft: false
---
```

文章 URL 为 `/<yyyy>/<mm>/<dd>/<slug>/`。

`date` 推荐填写带时区的 ISO 发布时间，并用引号包住；北京时间使用 `+08:00`。首页、归档、标签页和 RSS 按实际发布时间倒序排列，页面显示到分钟。原有的 `YYYY-MM-DD` 仍可使用。URL 只取填写日期中的年月日，补充时分不会改变文章地址。

Paimon 系列旧文章原先只记录到日期；为区分同日文章，保留原日期并按系列先后补齐分钟。这些补录时间用于排序，不代表历史发布操作的精确时刻。后续文章填写实际发布时间。

需要英文版时，在同一目录添加同名的 `*.en.md`（例如 `github-pages-photography.en.md`），front matter 填写英文 `title` 和 `summary`，正文写英文译文。两版共用原文章的日期、标签和 URL，不会重复计入文章数量。右上角语言按钮会同时切换文章正文、标题和摘要；在文章地址后添加 `?lang=en` 可以直接分享英文版。没有译文的文章保留原文。

## 本地构建

```bash
npm ci
npm run build     # 输出到 dist/
npm run serve     # 构建后在 http://localhost:8000 预览
npm run clean     # 清理 dist/
```

需要 Node.js 22+。

## 部署

push 到 `main` 分支后，`.github/workflows/pages.yml` 会自动执行 `npm ci && npm run build`，并将 `dist/` 发布到 GitHub Pages。

## 路由

- `/` 首页
- `/archives/` 归档
- `/tags/`、`/tags/<tag>/` 标签
- `/about/` About
- `/<yyyy>/<mm>/<dd>/<slug>/` 文章页
- `rss.xml`、`sitemap.xml`、`404.html` 自动生成
