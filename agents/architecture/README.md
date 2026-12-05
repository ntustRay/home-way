# Home Way 專案架構

這個 Next.js App Router 專案用 Clerk 識別登入者，Prisma 存放個人檔案與房源模型。優先閱讀已接通的個人檔案流程，能看清楚後續房源功能要沿用哪些界線。

## 個人檔案與身分

[建立個人檔案頁](../../app/profile/create/page.tsx) 透過 [FormContainer](../../components/form/FormContainer.tsx) 的 `useFormState()` 呼叫 [createProfileAction](../../utils/actions.ts)。Action 取得 Clerk 使用者，驗證表單，再以 `clerkId` 建立 Prisma Profile，更新 Clerk 的 `hasProfile` 狀態。查詢與更新同樣依目前登入者的 ID；資料模型見 [schema.prisma](../../prisma/schema.prisma)。

[共用登入元件](../../components/shared-auth.tsx) 連接 hosted adapter 與 Clerk。改登入或登出，要一起確認 [middleware](../../middleware.ts) 的受保護路由與 [session route](../../app/api/auth/session/route.ts) 回傳的狀態。

## 房源功能的實作位置

[房源表單](../../app/rentals/create/page.tsx) 傳資料到 `createPropertyAction()`。目前該函式驗證登入者與 `propertySchema` 並回傳訊息，尚未寫入 Property；[收藏](../../app/favorites/page.tsx) 與[訂房](../../app/bookings/page.tsx) 仍為佔位頁。驗收房源建立時，應以開發資料庫是否真的出現該筆資料為準。

依 [CI](../../.github/workflows/ci.yml)，在 Node.js 24 下執行 `npm ci`、`npx prisma generate`、`npx tsc --noEmit`、`npm run build`。登入與資料隔離的手動驗證使用開發帳號和測試資料。
