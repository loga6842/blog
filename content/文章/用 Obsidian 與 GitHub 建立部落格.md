---
title: 用 Obsidian 與 GitHub 建立部落格
date: 2026-12-14
tags:
  - 分類/實作
  - 主題/Git
  - 主題/Quartz
draft: true
description: 從建立 GitHub 倉庫、設定 GitHub Pages，到在 Obsidian 寫好第一篇文章並發佈上線的完整紀錄。
---

這個網站就是今天的成果！把平常在 Obsidian 寫的 Markdown 筆記，推到 GitHub 之後自動變成一個公開的部落格。這篇記錄整個建置過程，以及第一篇文章是怎麼發出去的。整體架構可以先看 [[Git、GitHub 與知識庫工作流]]。

## 整體流程

```mermaid
flowchart LR
    A[Obsidian<br>寫文章] --> B[GitHub Desktop<br>Commit / Push]
    B --> C[GitHub<br>Repository]
    C --> D[GitHub Actions<br>Quartz 建置]
    D --> E[GitHub Pages<br>網站上線]
```

| 工具 | 用途 |
| --- | --- |
| Obsidian | 寫文章的編輯器，整個資料夾就是筆記庫 |
| GitHub Desktop | 用按鈕完成 commit、push，不用打指令 |
| GitHub | 存放筆記庫 |
| GitHub Actions + Quartz | 每次 push 自動把 Markdown 轉成網站 |
| GitHub Pages | 免費架站 |

## 筆記庫的資料夾

```
blog/
├─ content/            ← 會發佈成網站
│   ├─ index.md        ← 首頁
│   ├─ 文章/            ← 我寫的文章
│   ├─ 概念/            ← VLAN、Trunk 這類名詞解釋
│   ├─ 目錄.md
│   └─ 更新紀錄.md
├─ raw/                ← 上課筆記、講義（不發佈）
├─ templates/          ← 文章範本（不發佈）
└─ .github/workflows/
    └─ deploy.yml      ← 自動部署設定
```

好處是本機**不用安裝 Quartz 也不用 Node.js**：網站是在 GitHub Actions 上建置的，我只要負責寫 Markdown。

## 一、用 Obsidian 打開資料夾

Obsidian →「開啟資料夾作為儲存庫」→ 選 `blog` 資料夾。

> [!example] 📸 截圖
> Obsidian 左側檔案列表，看得到 content、raw、templates 資料夾

## 二、建立 GitHub 倉庫

1. 到 github.com，右上角 **+** → **New repository**
2. 名稱填 `blog`
3. 選 **Public**
4. 按 **Create repository**

倉庫名稱會變成網址的一部分，所以我的網站是 `loga6842.github.io/blog`。

> [!example] 📸 截圖
> New repository 頁面，標出名稱與 Public

## 三、用 GitHub Desktop 上傳

1. 安裝並登入 GitHub Desktop
2. **File → Add local repository** → 選 `blog` 資料夾
3. 按 **Publish repository**

這一步其實就是 [[Git 基本指令與上傳流程]] 裡的 `git init`、`git add`、`git commit`、`git push`，只是 GitHub Desktop 幫我用按鈕完成。

> [!example] 📸 截圖
> GitHub Desktop 的 Publish repository 視窗

## 四、開啟 GitHub Pages

到倉庫的 **Settings → Pages → Build and deployment → Source** 選 **GitHub Actions**。

`deploy.yml` 已經寫好了：每次 push 到 `main` 分支，就會用 Quartz 建置 `content/` 資料夾，再部署到 GitHub Pages。`raw`、`templates` 這些資料夾有設定排除，不會出現在網站上。

> [!example] 📸 截圖
> Settings → Pages，標出 Source 選了 GitHub Actions

## 五、確認部署成功

到倉庫的 **Actions** 頁籤，看到 build 和 deploy 兩個步驟都是綠色勾勾，等兩三分鐘打開 `https://loga6842.github.io/blog/` 就能看到網站。

> [!example] 📸 截圖
> Actions 頁籤的綠色勾勾，以及網站首頁

## 六、發出第一篇文章

1. 在 Obsidian 按 **Ctrl + N** 新增文章，放進 `content/文章/`
2. 用「插入範本」套用「文章範本」，會自動帶出 frontmatter：

```
---
title: 文章標題
date: 2026-12-14
tags:
  - 分類/實作
draft: true
description: 一句話摘要
---
```

3. 寫內容，打 `[[` 可以連到其他文章或概念頁
4. 還沒寫完就保持 `draft: true`，不會出現在網站上；確認沒問題再改成 `false`
5. 打開 GitHub Desktop，左下角寫一句說明 → **Commit to main** → **Push origin**

幾分鐘後重新整理網站，文章就出現了 🎉

> [!example] 📸 截圖
> 左邊 Obsidian 編輯畫面、右邊網站上的文章頁面，並排比較

## 七、讓 AI 幫忙整理

這個筆記庫裡有一份 `CLAUDE.md`，寫好了 AI 助理的維護規則。寫完文章後對 AI 說「收錄這篇」，它會幫忙補標籤、更新目錄、概念頁和「相關文章」，我只要專心寫內容。

## 卡住的地方

> [!warning] 自己補上
> 寫下自己實際遇到的問題和解法，例如 Actions 紅燈、網站一片白、文章沒出現。

常見問題先記下來：

- **Actions 出現 environment protection 錯誤**：到 Settings → Environments 刪掉舊的 `github-pages` 環境，再推一次
- **文章沒出現**：檢查是不是還是 `draft: true`，或檔案放在 `content/` 外面
- **網址 404**：確認 Pages 的 Source 選的是 GitHub Actions，並等部署跑完

## 相關文章
<!-- 由 LLM 維護，請勿手改 -->
- [[Git、GitHub 與知識庫工作流]]：這套發佈流程的整體架構
- [[Git 基本指令與上傳流程]]：GitHub Desktop 背後實際在做的 Git 指令
