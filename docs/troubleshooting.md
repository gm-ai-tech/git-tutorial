# 疑難排解與進階操作

## 發生合併或 rebase 衝突

1. 執行 `git status` 找出未解決的檔案。
2. 開啟檔案，整合 `<<<<<<<`、`=======`、`>>>>>>>` 標記中的內容並移除標記。
3. 驗證結果，然後用 `git add -- PATH_TO_FILE` 標記已處理。
4. 合併用 `git merge --continue`，rebase 用 `git rebase --continue`。若 rebase 在下一筆又遇到衝突，重複這些步驟。

要取消進行中的操作，分別使用 `git merge --abort` 或 `git rebase --abort`。執行 merge 或 rebase 前先提交或暫存手上的變更，較容易回復。

## 撤銷與救援

| 情況 | 指令與結果 |
| --- | --- |
| 暫存錯檔案 | `git restore --staged -- README.md`，保留工作目錄的編輯 |
| 丟棄檔案未暫存的修改 | 先用 `git diff -- README.md` 確認，再用 `git restore -- README.md` 將檔案還原成暫存區版本 |
| 修正最後一次尚未推送的提交 | 先暫存要加入的修改，再用 `git commit --amend`，提交 SHA 會變更 |
| 重做最後一次尚未推送的提交 | `git reset --soft HEAD~1`，需已有父提交，原本已暫存的內容保留 |
| 撤銷已共享的一般提交 | `git revert COMMIT_SHA`，新增反向提交，確認後再推送 |
| 找回被 reset 或 rebase 移走的提交 | `git reflog` 找到 SHA，再用 `git branch rescue/recovered COMMIT_SHA` 保留 |
| 預覽未追蹤檔案清理 | `git clean -nd`，確認清單後才考慮 `git clean -fd`，後者會直接刪除 |

`git reset --hard` 會重設分支、暫存區與已追蹤的工作檔案，未提交的變更可能無法恢復。Reflog 記錄本機的參照移動，且會過期。處理 merge commit 的 revert 需要先確認要保留哪個父節點。

## 暫存手上的工作

```sh
git stash push -u -m "暫存文件修改"
git stash list
git stash show -p 'stash@{0}'
git stash apply 'stash@{0}'
```

`-u` 包含未追蹤檔案。`apply` 會保留 stash，確認還原成功並核對索引後，再用 `git stash drop 'stash@{0}'` 刪除對應項目。

## 推送或拉取失敗

| 訊息或狀態 | 處理方式 |
| --- | --- |
| `non-fast-forward` 或 pull 遇到分岔 | `git fetch origin` 後用 `git status -sb` 與 `git log --oneline --graph --all -20` 查來源。將遠端提交整合進工作分支，再推送 |
| 沒有 upstream | 第一次推送用 `git push -u origin YOUR_BRANCH` |
| `Authentication failed` 或 `Permission denied (publickey)` | 用 `git remote -v` 確認 URL。HTTPS 檢查憑證助手與 GitHub 帳號，SSH 用 `ssh -T git@github.com` 檢查帳號對應 |
| 分支保護拒絕直推 | 把提交推到工作分支並建立 PR，依儲存庫規則完成檢查 |
| Detached HEAD | 若已在該狀態建立提交，用 `git switch -c rescue/detached` 立刻保留 |

個人工作分支若經 rebase 且團隊允許改寫，可用 `git push --force-with-lease origin YOUR_BRANCH`。先 fetch 並檢查該遠端分支的提交，確認沒有其他人需要保留的變更。預設 lease 會使用本機遠端追蹤參照，背景 fetch 可能更新它。

## 取用單筆提交、標記版本及其他常用操作

| 用途 | 指令 |
| --- | --- |
| 把一筆提交套用到目前分支 | `git cherry-pick COMMIT_SHA`。衝突處理後用 `git cherry-pick --continue`，取消用 `git cherry-pick --abort` |
| 建立並推送版本標籤 | `git tag -a v1.0.0 -m "v1.0.0"`，再用 `git push origin v1.0.0` |
| 建立獨立工作目錄 | `git worktree add -b fix/urgent ../git-tutorial-urgent main`，完工後用 `git worktree remove ../git-tutorial-urgent` |
| 拉取專案已設定的 submodule | `git submodule update --init --recursive` |
| 在已追蹤檔案搜尋文字 | `git grep -n 'search text'` |
| 二分搜尋首次出錯的提交 | `git bisect start`，標記 `git bisect bad` 和 `git bisect good GOOD_SHA`，逐步測試後標記結果，完成時用 `git bisect reset` |
