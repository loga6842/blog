---
title: Git、GitHub 與知識庫工作流
date: 2026-12-14
tags:
  - 分類/基礎
  - 主題/Git
draft: false
description: 用 Obsidian 寫筆記、LLM Wiki 整理、Git 推上 GitHub，再用 Quartz 發布成 GitHub Pages 網站的整體流程。
---

今天的課從白板上的一張架構圖開始：筆記怎麼從自己的電腦，一路變成網路上看得到的網頁。這個部落格本身就是用這套流程做出來的。

## 課程主題

1. **主題一：框架**：整體工作流程與架構
2. **主題二：Git 使用指令與概念**
3. **主題三：多人協作**

## 整體架構

資料流向：**我 → 本地筆記庫（Obsidian）→ GitHub 遠端儲存庫（Repository）→ 網頁（GitHub Pages）**

- **本地端**：在自己電腦上用 Obsidian 寫筆記，全部放在同一個資料夾（筆記庫 / Vault），格式是 Markdown。
- **遠端**：用 Git 把筆記庫推送（push）到 GitHub 上的 Repository，有備份、有版本紀錄，也方便多人協作。
- **發布**：Repository 的內容透過 GitHub Pages 變成公開網頁；Quartz 負責把 Obsidian 的 Markdown（含雙向連結）轉成靜態網站。

## LLM Wiki：用 AI 整理筆記

架構旁邊還有一條支線：LLM Wiki 連到筆記庫，讓 AI 讀取筆記內容，協助整理文章、標籤，並維持 Markdown 與連結格式，最後同樣交給 Quartz 發布。

> [!note] 白板字跡
> 白板左下角幾個手寫字（文章、標籤、學習、網頁）是依照片辨識，之後再對照上課內容確認。

## 流程總結

| 步驟 | 工具 | 做什麼 |
| --- | --- | --- |
| 1. 撰寫 | Obsidian | 用 Markdown 寫學習筆記 |
| 2. 整理 | LLM Wiki（AI） | AI 讀取筆記，協助整理文章、標籤 |
| 3. 版本控制 | Git | 在本地記錄每次修改 |
| 4. 上傳 | GitHub Repository | 推送到遠端儲存庫備份、協作 |
| 5. 發布 | Quartz + GitHub Pages | 把筆記變成公開網頁 |

## 待補充

- 主題二的實際 Git 指令，例如 `git init`、`git add`、`git commit`、`git push`
- 主題三多人協作的做法，例如分支與 Pull Request

## 相關文章
<!-- 由 LLM 維護，請勿手改 -->
- [[Git 基本指令與上傳流程]]：補上主題二的 Git 指令
- [[用 Obsidian 與 GitHub 建立部落格]]：實際建站與發文的步驟
- [[目錄]]：全部文章與概念的索引
