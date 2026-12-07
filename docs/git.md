# 日常 Git 操作

## 安裝與身分

```sh
git --version
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --show-origin --get user.email
git help commit
```

在特定儲存庫內使用 `git config --local user.email "work@example.com"` 可覆蓋全域設定。這個信箱會寫入提交。需要隱私時，可使用 GitHub 帳號設定提供的 noreply 信箱。

## Clone 或初始化

已有遠端歷史時從 clone 開始。

```sh
git clone https://github.com/gm-ai-tech/git-tutorial.git
cd git-tutorial
git remote -v
git branch -vv
```

新專案使用 `git init -b main`。如果 GitHub 上已有空的儲存庫，在本機完成第一次 commit 後，使用 `git remote add origin REMOTE_URL` 和 `git push -u origin main`。若遠端已經有提交，先 clone 再加入現有檔案。

## 工作目錄、暫存區與提交

`git add` 把目前檔案內容放進暫存區，`git commit` 將暫存內容記錄為一次本機提交。若在 `add` 後再次編輯，請重新暫存你想納入的變更。

| 指令 | 用途 |
| --- | --- |
| `git status -sb` | 查看分支、同步狀態及修改 |
| `git diff` | 查看已追蹤檔案尚未暫存的變更 |
| `git add -- README.md` | 暫存指定檔案 |
| `git add -p` | 逐段選擇已追蹤檔案的變更 |
| `git add -A` | 暫存整個儲存庫的新增、修改與刪除 |
| `git diff --cached` | 確認下一次提交的內容 |
| `git commit -m "docs: 補充推送範例"` | 記錄本機提交 |
| `git mv old.md new.md` | 移動檔案並更新暫存區 |
| `git rm -- obsolete.md` | 刪除已追蹤檔案並暫存刪除 |

## 分支與遠端同步

想先了解分支指向什麼，以及提交和合併時分支如何移動，可參考 [Git 分支流程圖與 SVN 比較](branches.md)。

```sh
git switch main
git pull --ff-only
git switch -c feature/example
# 完成修改、暫存與提交後推送
git push -u origin feature/example
```

`-u` 設定目前分支的上游，後續可直接 `git push`。使用 `git branch -vv` 查看上游設定。已有遠端分支時，可用 `git switch --track origin/feature/example` 建立對應的本機分支。

| 指令 | 用途 |
| --- | --- |
| `git fetch --prune origin` | 更新遠端追蹤分支，移除已消失的遠端追蹤參照 |
| `git pull --ff-only` | 擷取並只允許快轉更新，遇到分岔就停止 |
| `git merge origin/main` | 把遠端 main 的最新擷取結果合入目前分支 |
| `git rebase origin/main` | 將目前分支的提交重放到遠端 main 上，提交 SHA 可能改變 |
| `git push` | 將本機提交推到已設定的上游 |
| `git branch -d feature/example` | 刪除本機分支，由 Git 檢查是否已合併 |
| `git push origin --delete feature/example` | 刪除遠端分支，先確認團隊已用完該分支 |

把最新 main 帶入既有工作分支前，先執行 `git fetch origin` 並確認目前位於工作分支。共享分支通常適合 merge。對自己的分支使用 rebase 前，先確認團隊是否允許改寫已推送的歷史。

Squash merge 後，`git branch -d` 可能仍拒絕刪除，因為原始提交未被 main 的歷史包含。先確認 PR 已合併、分支沒有後續提交，再決定是否使用 `git branch -D`。

## 檢視歷史

```sh
git log --oneline --graph --decorate --all -20
git log -- README.md
git show COMMIT_SHA
git diff origin/main...HEAD
git blame -- README.md
```

三點差異從共同祖先比較到目前提交，適合預覽工作分支帶來的變更。要確認本機和遠端是否分岔，先 fetch，再執行 `git log --left-right --oneline 'HEAD...@{upstream}'`。

## .gitignore

`git status --ignored -s` 可檢查忽略結果，`git check-ignore -v -- .env` 可查出匹配規則。新增規則後，已追蹤的檔案仍須用 `git rm --cached -- PATH_TO_FILE` 停止追蹤，接著提交這項變更。若秘密曾被提交，先撤銷或輪替憑證，再按團隊流程處理歷史。
