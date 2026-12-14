---
title: Git 基本指令與上傳流程
date: 2026-12-14
tags:
  - 分類/基礎
  - 分類/實作
  - 主題/Git
draft: false
description: 從安裝 Git 到把檔案推上 GitHub，六個步驟弄懂 init、add、commit、push。
---

今天 DevOps 課講 Git 的使用觀念，接續 [[Git、GitHub 與知識庫工作流]] 的主題二。老師在白板上畫了一張圖：左下是「本地資料夾」，右上是 GitHub 上的「遠端儲存庫 Repository」，中間用一條箭頭連起來。整堂課要搞懂的，就是**檔案怎麼從我的電腦一路跑到 GitHub 上**。

## 先看懂這張圖

```mermaid
flowchart LR
    A[本地資料夾<br>工作目錄] -- git add --> B[暫存區<br>Staging]
    B -- git commit --> C[本地儲存庫<br>.git]
    C -- git push --> D[(GitHub<br>Repository)]
```

- **本地資料夾**：平常寫檔案的地方
- **暫存區**：用 `git add` 挑出「這次要交的檔案」
- **本地儲存庫**：`git commit` 之後，這個版本就被記錄下來了，但還只在自己電腦裡
- **GitHub Repository**：`git push` 之後，別人（還有網頁上的自己）才看得到

## 上傳流程六步驟

### 1. 安裝 Git 命令列

到 git-scm.com 下載安裝，裝完開終端機確認：

```
git --version
```

第一次使用要先告訴 Git 你是誰，之後每個 commit 都會記上這個名字：

```
git config --global user.name "loga6842"
git config --global user.email "你的 GitHub 信箱"
```

### 2. 本地登入 GitHub，建立連線

GitHub 已經不能用帳號密碼推送。Windows 版 Git 內建 Git Credential Manager，第一次 `git push` 時會跳出瀏覽器視窗，登入 GitHub 授權一次就好，之後會自動記住。

### 3. 把本地資料夾變成 Git 專用資料夾

進到要管理的資料夾：

```
cd 你的資料夾
git init
```

執行後資料夾裡會多一個隱藏的 `.git`，從此這個資料夾的變動都會被 Git 追蹤。

### 4. 指定要上傳的檔案：git add

```
git add 檔名
git add .
```

`git add 檔名` 只加單一檔案，`git add .` 是把目前資料夾所有變動都加進去。加完可以用 `git status` 看哪些檔案變綠色（已加入暫存區）。

### 5. 這一次上傳到此為止：git commit

```
git commit -m "註解"
```

老師的說法很好記：commit 就是「這一次到此為止」，幫這個版本拍一張快照，`-m` 後面寫這次改了什麼。註解要寫清楚，例如 `"新增 VLAN 實作筆記"`，以後翻 `git log --oneline` 才看得懂。

### 6. 把 commit 上傳到 Repository：git push

先在 GitHub 網頁建立一個空的 repo，然後讓本地資料夾知道要推去哪裡：

```
git remote add origin https://github.com/loga6842/repo名稱.git
git branch -M main
git push -u origin main
```

第一次要加 `-u` 綁定分支，之後只要打 `git push` 就好。

### 7. 回 GitHub 網頁檢查

推完之後到 GitHub 的 repo 頁面重新整理，確認檔案真的有出現。看到檔案和 commit 註解就成功了 ✅

## 之後每次更新只要三行

```
git add .
git commit -m "這次改了什麼"
git push
```

## 容易搞混的地方

- **add 跟 commit 差在哪？** add 是「挑檔案放進籃子」，commit 是「把籃子封箱、貼上標籤」。沒有 add 就 commit，會出現 `nothing to commit`。
- **commit 了為什麼 GitHub 上沒有？** commit 只存在自己電腦，一定要 push 才會上去。
- **`git init` 只做一次**：每個專案資料夾做一次就好，不要在已經是 Git 資料夾的地方重複 init，更不要在整個桌面或使用者資料夾 init。
- **不要把密碼、金鑰 commit 上去**：公開 repo 大家都看得到，而且就算之後刪掉，歷史紀錄裡還查得到。

## 小結

| 步驟 | 指令 | 白話 |
| --- | --- | --- |
| 變成 Git 資料夾 | `git init` | 開始追蹤 |
| 挑檔案 | `git add` | 放進籃子 |
| 存版本 | `git commit -m` | 這次到此為止 |
| 上傳 | `git push` | 送到 GitHub |

這個部落格本身就是用這套流程發佈的：在 Obsidian 寫完筆記，`add`、`commit`、`push`，GitHub Actions 就會自動更新網站。

## 相關文章
<!-- 由 LLM 維護，請勿手改 -->
- [[Git、GitHub 與知識庫工作流]]：這堂課的整體架構，本篇補上其中的 Git 指令
- [[用 Obsidian 與 GitHub 建立部落格]]：實際用這些指令把部落格推上 GitHub

