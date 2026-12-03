---
title: "第一篇文章：站点已上线"
date: 2026-12-03T09:10:00+08:00
lastmod: 2026-12-03T09:10:00+08:00
draft: false
description: "个人博客静态站已经完成初始化。"
categories: ["随笔"]
tags: ["Hugo", "静态站"]
cover:
  image: ""
  alt: ""
  caption: ""
  relative: false
comments: false
---

博客已经完成初始化，并完成第一次静态构建。

## 这个站点能做什么

这个站点使用 Hugo 生成，文章全部使用 Markdown 编写。它可以用于长期沉淀内容，例如：

- 技术文章
- 工具教程
- 项目复盘
- 配置记录
- 读书笔记

## 本地写作

在项目根目录执行：

```powershell
& 'D:\WangYuJun\Tool\Hugo\hugo.exe' server -D
```

然后打开终端显示的地址即可预览。

## 正式构建

```powershell
& 'D:\WangYuJun\Tool\Hugo\hugo.exe' --minify --gc
```

构建结果会输出到 `public` 目录。
