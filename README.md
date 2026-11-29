# Papermod Starter Pack

這是一個以 [Hugo](https://gohugo.io/) 與 [PaperMod](https://github.com/adityatelange/hugo-PaperMod) 建立的非官方部落格範例，預設以繁體中文（`zh-tw`）為主要語言。

專案包含常用頁面、文章範例、全文搜尋、深色／淺色主題切換，以及 GitHub Pages 自動部署設定。

> [!NOTE]
> 此專案是社群參考範例，並非 PaperMod 官方樣板。

## 功能

- 預設繁體中文介面與內容語系
- 支援中日韓（CJK）文字
- 自動跟隨系統的深色／淺色主題
- 閱讀時間、麵包屑與文章導覽
- Fuse.js 全文搜尋
- 程序碼區塊複製按鈕
- Pages CMS 設定，可透過視覺介面管理文章與獨立頁面
- 推送至 `main` 分支時自動部署到 GitHub Pages

## 快速開始

### 1. 使用此範本

在 GitHub 點選 **Use this template** 建立新專案，或直接複製：

```bash
git clone --recurse-submodules https://github.com/Niugnep65535/papermod-starter-pack.git
cd papermod-starter-pack
```

如果已經複製專案但尚未下載主題：

```bash
git submodule update --init --recursive
```

### 2. 安裝 Hugo

請安裝 Hugo Extended 版本。需要各作業系統的安裝方式，請參考 [Hugo 官方安裝文件](https://gohugo.io/installation/)。

確認安裝：

```bash
hugo version
```

### 3. 啟動本機網站

```bash
hugo server -D
```

開啟終端機顯示的網址（通常是 `http://localhost:1313/`）。

建立正式建置：

```bash
hugo --minify
```

產生的靜態網站會放在 `public/`。

## 專案結構

```text
.
├── .github/workflows/hugo.yml  # GitHub Pages 部署工作流程
├── content/                    # Markdown 文章與獨立頁面
│   ├── posts/                  # 部落格文章
│   ├── about.md                # 關於頁面
│   ├── blogroll.md             # 部落捲頁面
│   ├── now.md                  # 近況頁面
│   └── search.md               # 搜尋頁面
├── themes/PaperMod/            # PaperMod 主題 Git submodule
├── hugo.yaml                   # Hugo 與 PaperMod 設定
├── .pages.yml                  # Pages CMS 設定
└── public/                     # Hugo 建置輸出的靜態檔案
```

## 新增文章

在 `content/posts/` 建立一個 Markdown 檔案，例如：

```markdown
---
title: "我的第一篇文章"
date: 2026-11-29
draft: false
description: "文章摘要"
tags:
  - Hugo
categories:
  - 網誌
---

這裡開始撰寫文章內容。
```

本機預覽草稿：

```bash
hugo server -D
```

發布前將 `draft` 設為 `false`。

## 修改網站設定

主要設定位於 `hugo.yaml`：

- `baseURL`：正式網站網址
- `languageCode`：語系代碼，預設為 `zh-tw`
- `title`：網站名稱
- `menu.main`：頂部導覽列
- `params.defaultTheme`：預設主題模式
- `params.editPost.URL`：文章的「編輯此頁」連結
- `params.assets`：網站 favicon 設定

如果部署到 GitHub Pages，請先將 `hugo.yaml` 中的 `baseURL` 改成實際網址。例如：

```yaml
baseURL: "https://username.github.io/repository-name/"
```

部署在自訂網域時，則填入該網域：

```yaml
baseURL: "https://example.com/"
```

若「編輯此頁」連結指向其他專案，請將 `params.editPost.URL` 修改為目前版本庫的 `content` 目錄網址。

## 使用 Pages CMS

專案內已包含 `.pages.yml`，可搭配 [Pages CMS](https://pagescms.org/) 管理：

- `content/posts/` 中的文章
- `content/` 下的獨立頁面
- `hugo.yaml` 網站設定

首次使用時，請在 Pages CMS 中連接此 GitHub 專案，並確認讀寫權限與預設分支。

## 部署到 GitHub Pages

`.github/workflows/hugo.yml` 已設定為：

1. 監聽 `main` 分支的推送事件
2. 下載含主題的完整程式碼
3. 安裝最新版 Hugo Extended
4. 執行 `hugo --minify`
5. 部署 `public/` 到 GitHub Pages

在 GitHub 專案中完成以下設定：

1. 開啟 **Settings → Pages**
2. 在 **Build and deployment** 選擇 **GitHub Actions**
3. 推送變更到 `main` 分支

也可以從 **Actions** 頁面手動執行 **Deploy Hugo site to Pages** 工作流程。

## 授權

專案程式碼採用 [MIT License](LICENSE) 授權。

PaperMod 主題採用其自身授權條款。
