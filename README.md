# Git 與 GitHub 操作指南

從第一次提交到團隊協作。範例以預設分支 `main`、遠端 `origin` 為例，並可在 PowerShell 或 Bash 中執行。看到 `COMMIT_SHA`、`YOUR_USER` 等字樣時，請替換成實際值。

| 你想做什麼 | 閱讀 |
| --- | --- |
| 設定 Git、建立分支、提交、拉取、推送 | [日常 Git 操作](docs/git.md) |
| 看懂分支怎麼移動、比較 Git 與 SVN | [Git 分支流程圖與 SVN 比較](docs/branches.md) |
| 開 PR、審查、合併、管理 Issue、查看 GitHub Actions | [GitHub 與 GitHub CLI](docs/github.md) |
| 解衝突、撤銷錯誤、找回提交、診斷推送失敗 | [疑難排解與進階操作](docs/troubleshooting.md) |
| 查看本指南的更新 | [變更紀錄](CHANGELOG.md) |

## 五分鐘走完一個 PR

先確認已有 Git、GitHub CLI 和儲存庫存取權。在已 clone 的儲存庫內，從乾淨的工作目錄開始。

```sh
gh auth status
git switch main
git pull --ff-only
git switch -c docs/update-guide
```

編輯 `README.md` 後，檢查並提交變更，再開啟 PR。

```sh
git status --short
git diff -- README.md
git add -- README.md
git diff --cached
git commit -m "docs: 更新操作指南"
git push -u origin docs/update-guide
gh pr create --base main --head docs/update-guide --title "更新操作指南" --body "補充操作步驟，並檢查文件連結。"
```

如果你透過 fork 貢獻，請使用 [fork 工作流程](docs/github.md#fork-工作流程)。若團隊習慣用瀏覽器，推送後可在 GitHub 的 **Pull requests → New pull request** 建立。

## 官方參考

- [Git 指令手冊](https://git-scm.com/docs)
- [GitHub 文件](https://docs.github.com/)
- [GitHub CLI 手冊](https://cli.github.com/manual/)
