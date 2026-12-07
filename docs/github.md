# GitHub 與 GitHub CLI

GitHub CLI 的指令是 `gh`。在儲存庫內執行會使用目前專案，或用 `-R OWNER/REPO` 指定目標。Git 提交的作者資料由 `git config` 控制，GitHub 的操作權限由登入帳號和組織規則控制。

## 登入與儲存庫

```sh
gh --version
gh auth login --hostname github.com --git-protocol https --web
gh auth status
gh auth setup-git
gh repo clone gm-ai-tech/git-tutorial
gh repo view gm-ai-tech/git-tutorial --web
```

已有 SSH 金鑰並在 GitHub 設定公鑰時，可用 `git@github.com:OWNER/REPO.git` 作為遠端網址。HTTPS 可使用 Git Credential Manager 或由 `gh auth setup-git` 設定 Git 憑證助手。

## Pull Request

PR 的 base 是接收變更的分支，head 是提出變更的分支。建立前先提交並推送 head。

```sh
gh pr create --base main --head feature/example --draft --title "改善範例" --body "說明變更目的及驗證方式。"
gh pr list --state open
gh pr view 123 --web
gh pr ready 123
gh pr checks 123 --watch
```

範例中的 `123` 是 PR 編號。推送新提交到同一 head 分支會更新既有 PR。審查別人的 PR 時，先讀差異，再於乾淨工作目錄檢出並依專案方式測試。

```sh
gh pr diff 123
gh pr checkout 123
gh pr review 123 --approve --body "已檢查變更並驗證範例。"
```

可用 `--comment` 留意見，或用 `--request-changes` 要求修改。審查者須具備相應權限。待檢查及審查完成後，可依專案允許的策略合併，例如 `gh pr merge 123 --squash`。Merge commit 會保留來源分支的個別提交與合併節點，squash 會把變更合成一筆，rebase merge 則逐筆加入線性歷史。有分支保護或合併佇列時，以 GitHub 顯示的要求為準。

## Fork 工作流程

在 GitHub 建立 fork，clone 自己的 fork，再把原始專案加為 `upstream`。若 `upstream` 已存在，先用 `git remote -v` 確認網址。

```sh
gh repo clone YOUR_USER/git-tutorial
cd git-tutorial
git remote add upstream https://github.com/gm-ai-tech/git-tutorial.git
git fetch upstream
git switch -c docs/fork-example upstream/main
# 編輯、暫存並提交後，推到自己的 fork
git push -u origin docs/fork-example
gh pr create -R gm-ai-tech/git-tutorial --base main --head YOUR_USER:docs/fork-example --title "補充文件" --body "新增範例並驗證指令。"
```

## Issues、Actions 與 Releases

下面的編號與標籤版本用作示例。執行前請確認目標、權限及專案設定。

| 任務 | 指令 |
| --- | --- |
| 列出開啟的 Issue | `gh issue list --state open` |
| 建立 Issue | `gh issue create --title "補充指令範例" --body "請補充使用情境和預期結果。"` |
| 查看 Issue | `gh issue view 42 --web` |
| 列出 Actions 執行 | `gh run list --limit 10` |
| 追蹤執行 | `gh run watch 123456 --exit-status` |
| 查看失敗步驟的日誌 | `gh run view 123456 --log-failed` |
| 發佈既有標籤 | `gh release create v1.0.0 --verify-tag --generate-notes` |
| 查看版本 | `gh release list` |

若 PR 解決同一儲存庫中的 Issue，可在 PR 內文加入 `Closes #42`。合併到預設分支時，GitHub 會關閉相連的 Issue。
