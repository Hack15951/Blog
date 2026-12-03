---
title: "Hugo 博客写作说明"
date: 2026-12-03T09:20:00+08:00
lastmod: 2026-12-03T09:20:00+08:00
draft: false
description: "记录如何在本地新增、预览和发布 Hugo 文章。"
categories: ["技术"]
tags: ["Hugo", "Markdown", "写作"]
cover:
  image: ""
  alt: ""
  caption: ""
  relative: false
comments: false
---

## 新建文章

在项目根目录执行：

```powershell
& 'D:\WangYuJun\Tool\Hugo\hugo.exe' new posts\article-name.md
```

生成后打开文件，把 `draft` 改为 `false`：

```yaml
draft: false
```

## 预览文章

草稿模式预览：

```powershell
& 'D:\WangYuJun\Tool\Hugo\hugo.exe' server -D
```

正式预览，不包含草稿：

```powershell
& 'D:\WangYuJun\Tool\Hugo\hugo.exe' server
```

## 构建静态文件

```powershell
& 'D:\WangYuJun\Tool\Hugo\hugo.exe' --minify --gc
```

产物目录：

```text
public
```

## 文章命名建议

建议文件名使用英文短横线，例如：

```text
hugo-writing-guide.md
ci-report-notes.md
qt-serialport-debug.md
```

文章标题可以在 front matter 中使用中文。
