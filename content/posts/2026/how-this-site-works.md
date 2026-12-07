---
title: "这个站是怎么搭的"
date: 2026-12-07T20:40:00+08:00
draft: false
slug: "how-this-site-works"
description: "静态博客的选型、部署链路，以及中文排版和搜索为什么这么处理。"
tags: ["Hugo", "静态博客", "GitHub Pages"]
categories: ["技术"]
ShowToc: true
---

把搭建过程记下来，免得以后忘了当初为什么这么选。

## 技术选型

整体是 **Hugo + PaperMod 主题 + GitHub Actions**，托管在 GitHub Pages 上，没有任何后端。

选择静态博客的理由很直接：

1. 没有服务器要维护，不担心被扫、被打、证书过期
2. 全部内容是 Markdown，跟着 git 走，迁移成本极低
3. 访问速度靠 CDN，比小机器扛得住

代价是评论、搜索这类"动态功能"要额外想办法，后面细说。

## 部署链路

写完文章推送代码，剩下的交给 GitHub Actions：

```yaml
on:
  push:
    branches: [main]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          submodules: recursive
      - run: hugo --minify --gc
      - uses: actions/upload-pages-artifact@v3
        with:
          path: ./public
```

关键一步是在仓库设置里把 Pages 的 Source 切成 **GitHub Actions**。如果留在"Deploy from a branch"，工作流会一直等一个永远不会来的部署任务。

## 中文排版

默认主题是给英文调的，中文直接套用会显得又挤又松。改了三处：

- 字体用系统字体栈，不引 Google Fonts（国内加载会卡白屏）
- 正文行高提到 1.85，字号略放大到 1.06rem
- 标题行高收紧到 1.45，和正文拉开对比

## 站内搜索为什么不用现成的

大多数静态博客主题的搜索用的是 Fuse.js，它按空格切词。中文没有空格，结果就是整段当一个词，搜"静态博客"什么都搜不到。

所以这里换了个做法：构建时把文章正文导出成 JSON，浏览器里按**二元组**切分建倒排索引。搜"静态博客"会拆成"静态""态博""博客"，只要原文里有相邻的两个字就能命中。文档量在几百篇的规模下，建索引是毫秒级的，不带任何外部依赖。

## 评论

暂时没上。Plan B 是 giscus 或者自建的 Waline，等以后绑了域名再说——现在评论框里挂个自建服务，证书又是自签的，浏览器会直接拦掉请求。

## 小结

域名和 RSS 都在后面加，域名只是改一行 baseURL 的事。目前先保证一件事：**写起来不别扭，发出去不失败。**
