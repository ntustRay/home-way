# home-way

## Shared authentication

Use the published @ntustray/web-authentication-component npm package for authentication UI, state and provider adapters. Read its README and API before changing a login flow. Keep the existing identity service, account IDs, callbacks and server-side authorization. Existing passwords may be shorter than the new-password policy. Fix reusable behavior in the package and then update the dependency and lockfile here. Set locale explicitly for this application. Verify account switching, failed sign-out and private-data isolation.

## 專案導覽

從[架構與資料流](agents/architecture/README.md)找修改入口。[project.json](project.json) 提供看板可讀的路徑與驗證指令。變更流程後，在已啟用 RepoTrail 的環境執行 `codegraph sync`，核對 `.repotrail/workflow.json` 的來源位置。
