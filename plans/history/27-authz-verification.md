# 27. 越權存取實測與修補

**日期**：2026-12-13
**分支**：`fix/authz-verification`（squash 進 main）
**來源**：proposal doc「C AI 與資安紀錄」的「尚未實測的項目」：越權檢查原本只有程式審查，沒有測試結果

## 修了什麼

`src/app/(app)/brews/advice.ts` 的 `getCachedBrewAdvice` 只用 `brewId` 查 `brew_advice`，沒有檢查呼叫者是誰。它在 2026-07-06 做 AI Brew Master（`9310f8d`）時寫進來。

介面上它只在作者自己的詳情頁被呼叫（`page.tsx` 用 `isOwner` 擋著），所以畫面看不出問題。但它是從 `"use server"` 檔案 export 的。**production build 的 `server-reference-manifest.json` 裡列著它**，所以它是可以直接 POST 的真端點。Next 的 dead-code elimination 只會拿掉完全沒被引用的 action，而它有被 server component 引用。

改法：函式內 `requireSession()`，查詢時 `innerJoin(brews)` 並加上 `brews.userId = session.user.id`。兩個呼叫端（詳情頁、`askBrewMaster`）在呼叫前都已經確認過擁有者，行為不變。`getSession` 有 `React.cache`，詳情頁不會多查一次 session。

Next 文件依據：`node_modules/next/dist/docs/01-app/02-guides/data-security.md` 寫明「treat Server Actions as reachable via direct POST requests and verify authentication and authorization inside each one」。

## 審查範圍

所有 `"use server"` 檔案（`brews/actions.ts`、`beans/actions.ts`、`rating-actions.ts`、`scan.ts`、`advice.ts`、`set-password-action.ts`）、`api/export/route.ts`、brews/beans 詳情與編輯頁、`u/[username]`、`explore`。除了上面這個，其他都已經有 session 加上擁有者或公開性檢查。

## 實測

一次性腳本：puppeteer 加資料庫，跑完就刪。打的是 dev server。以攻擊者的方式進行：不經過介面，直接從 dev manifest 取出 action ID，用 `fetch` 帶 `Next-Action` header POST。每一項都附一個預期會成功的對照組，用來證明這個請求確實打到了 action。

| 測試 | 結果 | 對照組 |
| --- | --- | --- |
| B 開 A 的私人沖煮網址 | 404 | A 開同一頁 200，看得到建議 |
| B 對 A 的私人沖煮呼叫 `deleteBrew` | 資料仍在 | B 刪自己的沖煮成功 |
| A 對自己的公開沖煮呼叫 `rateBrew` | "You can't rate your own brew."，0 筆評分 | A 評 B 的公開沖煮，寫入 1 筆 |
| B 對 A 的私人沖煮呼叫 `rateBrew` | "Brew not found." | — |
| B 對 A 的私人沖煮呼叫 `getCachedBrewAdvice` | **修補前讀到建議全文，修補後讀不到** | A 讀自己的建議正常 |

測試資料和帳號 B 都在 `finally` 裡清掉了，事後查過資料庫，殘留 0 筆。

## 踩到的坑

- **登入不能用點擊**：puppeteer 點登入按鈕後頁面停在 `/login`，沒有錯誤訊息。改成在頁面裡讀出預填值，再 `fetch('/api/auth/sign-in/email')`。帳密只在瀏覽器裡流動，沒有進腳本輸出。
- **`page.evaluate` 內不能宣告具名箭頭函式**：tsx（esbuild keepNames）會插入 `__name`，瀏覽器端報 `ReferenceError`。
- **tsx 腳本要用 `.mts`**：用 `.ts` 不支援 top-level await（輸出成 cjs）。
- 帳號 B 用 `delivered+authz-*@resend.dev` 註冊，Resend 的測試地址會收信但不會送達真人。總共約 5 封驗證信，佔一點 Resend 額度。

## 順手發現（另開）

`pnpm audit`：next 16.3.3 與 better-auth 1.6.23 都有 critical 漏洞（Image Optimization 未經驗證就能遠端執行程式碼、OAuth state 可以登入成別人）。已排成下一條 `fix/dependency-security-upgrade`。

## 文件同步

proposal doc 已更新：「尚未實測的項目」換成「越權實測結果」；「前端隱藏」表新增「已存的 AI 建議」；新增協作案例 4；「02」「03」補上對應的條目。
