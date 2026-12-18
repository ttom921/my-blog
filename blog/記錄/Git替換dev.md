---
title: Git 替換 `dev` 分支內容為 `v0.7version`
authors: ttom
tags: [git]
---

# Git 替換 `dev` 分支內容為 `v0.7version`（含備份與還原指南）
<!-- truncate -->

## 目的
在不修改 Jenkins CI/CD 監聽設定（固定抓取 `dev` 分支）的前提下，先將現有的 `dev` 分支進行備份，再把本地的 `v0.7version` 分支內容覆蓋至 `dev` 並推送到遠端觸發部署。

---

## 一、 備份與替換步驟

### 1. 備份目前的 `dev` 分支
建立 `dev-backup` 分支並推送至遠端保存，確保隨時可還原。
```bash
# 切換到 dev 並同步最新狀態
git checkout dev
git pull origin dev

# 建立備份分支並推上遠端
git branch dev-backup
git push origin dev-backup
```

### 2. 將 `v0.7version` 覆蓋至 `dev` 並推送
*(註：此步驟假設 `v0.7version` 為本地端已存在的分支)*
```bash
# 切換到本地的 v0.7version 分支
git checkout v0.7version

# 強制將本地的 dev 分支指向 v0.7version
git branch -f dev

# 切換回 dev 並強制推送至遠端（觸發 Jenkins）
git checkout dev
git push origin dev --force-with-lease
```

---

## 二、 異常排解

### 狀況 A：找不到 `v0.7version` 分支
若系統提示找不到該分支，可透過以下指令確認分支或標籤的實際名稱（檢查大小寫或是否為 Tag）：
```bash
git branch      # 查看本地所有分支
git branch -r   # 查看遠端所有分支
git tag         # 查看所有標籤 (Tags)
```
*(註：若 `v0.7version` 是 **Tag** 而非 Branch，請改用 `git checkout -B dev v0.7version` 進行覆蓋)*

### 狀況 B：推送時被拒絕（`rejected` / Branch Protection）
若遠端倉庫（GitLab / GitHub）對 `dev` 開啟了**分支保護（Protected Branch）**導致無法 Force Push，可改用「不改寫歷史的覆蓋法」：
```bash
git checkout v0.7version
git merge -s ours dev -m "Merge dev into v0.7version (keep v0.7version content)"
git checkout dev
git merge v0.7version
git push origin dev
```

---

## 三、 還原步驟（回復至替換前狀態）

若需要將 `dev` 恢復成原本的版本，直接透過先前建立的 `dev-backup` 還原即可：

```bash
# 1. 切換到本地的 dev 分支
git checkout dev

# 2. 將 dev 完全還原成 dev-backup 的狀態
git reset --hard dev-backup

# 3. 強制推送至遠端，讓遠端 dev 也恢復原狀
git push origin dev --force-with-lease
```

### 清理備份分支（非必要）
確認系統與 `dev` 分支皆運作正常後，若不再需要保留備份，可執行以下指令刪除：
```bash
git branch -d dev-backup               # 刪除本地備份
git push origin --delete dev-backup    # 刪除遠端備份
```

---

## ⚠️ 注意事項
* **團隊同步**：執行 `--force-with-lease` 會改寫遠端 `dev` 的歷史紀錄。若有其他成員同時在 `dev` 上開發，請通知他們執行以下指令同步最新狀態，避免產生衝突：
  ```bash
  git fetch --all && git reset --hard origin/dev
  ```
