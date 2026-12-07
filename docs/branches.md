# Git 分支流程圖與 SVN 比較

## Git branch 的含義

分支是**指向某筆提交、可以移動的名稱**。例如 `main` 指向主線目前的提交，`feature/search` 指向搜尋功能的提交。每筆提交保留父提交的關係，因此沿著分支目前指向的提交往回看，就能找到這條開發線的歷史。一般情況下，`HEAD` 指向目前檢出的本機分支。 [Pro Git 的分支說明](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell)

```mermaid
flowchart TD
    start["起點：main 和 HEAD 位於提交 A"]
    create["git switch -c feature/search<br/>建立並切換分支，兩條分支仍指向 A"]
    feature["在 feature/search 提交 B<br/>feature/search 指向 B，main 仍指向 A"]
    main["切回 main 並提交 C<br/>main 指向 C，feature/search 仍指向 B"]
    merge["在 main 執行 git merge feature/search<br/>main 移到合併提交 M，兩個父提交為 C 和 B"]
    start --> create --> feature --> main --> merge
```

1. 建立分支時，`main` 和 `feature/search` 都從提交 A 開始，共用已有歷史。
2. 在功能分支提交 B 時，只有 `feature/search` 前進。切回 `main` 提交 C 時，C 的父提交也是 A，兩條開發線就此分岔。
3. 在 `main` 合併功能分支後，合併提交 M 同時連接 C 和 B。`feature/search` 仍指向 B。若 `main` 一直停在 A，且允許快轉合併，Git 可直接把 `main` 移到 B。

`git branch` 列出本機分支，並以星號標示目前分支。`git branch feature/search` 只建立分支，`git switch -c feature/search` 則同時建立並切換。用 `git log --graph --oneline --decorate --all` 可以查看目前的提交關係。

## Git branch 與 SVN branch

| 面向 | Git | SVN（Apache Subversion） |
| --- | --- | --- |
| 分支代表什麼 | 指向提交的具名參照，例如 `feature/search` | 儲存庫裡的一個目錄路徑，例如 `/branches/feature-search`。主線常放在 `/trunk` |
| 如何建立 | `git branch feature/search` 在本機建立參照，沿用現有提交 | 常用伺服器端的 `svn copy TRUNK_URL BRANCH_URL -m "Create branch"`。SVN 使用廉價複製，保留複製來源與修訂資訊 |
| 如何切換 | `git switch feature/search`，依本機提交更新工作目錄 | `svn switch BRANCH_URL`，將工作副本切到儲存庫中的分支路徑 |
| 如何提交及分享 | `git commit` 先保存在本機，`git push` 再分享給遠端 | `svn commit` 直接寫入中央儲存庫，需要連線及相應權限 |
| 如何記錄合併 | 可以快轉分支參照，也可建立含兩個父提交的合併提交 | `svn merge` 將來源變更套用至目標工作副本，再由 `svn commit` 寫入。SVN 通常以 `svn:mergeinfo` 追蹤已合併的來源修訂 |

假如你熟悉 SVN 的 `/trunk` 與 `/branches/feature-search`，可以把兩者分別對應到 Git 的 `main` 與 `feature/search`。在 Git，切換分支後仍在同一個工作目錄操作。 [Version Control with Subversion 的分支與合併章節](https://svnbook.red-bean.com/en/1.7/svn.branchmerge.html)

## Git 的優勢

- **離線也能持續工作。** 一般 clone 會取得歷史，因此可在本機建立分支、提交、比較差異與查詢歷史。重新連線後再與遠端同步。
- **建立分支輕量，適合平行開發。** 新分支沿用已有提交，可依功能、修正或實驗建立短期分支，分別提交、測試，再整合回主線。
- **分享前可整理提交。** 暫存區可以選擇本次提交包含哪些修改。`commit --amend` 與互動式 rebase 可整理尚未分享的歷史，讓同事更容易逐筆審查。
- **可以搭配多個遠端。** 例如從上游擷取更新、推送到自己的 fork，再用 GitHub PR 送審。GitHub 可把審查與自動化檢查放在同一個 PR。

[Pro Git 的版本控制概覽](https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control) · [GitHub PR 說明](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests)
