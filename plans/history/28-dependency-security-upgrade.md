# 28. 套件資安升級（next、better-auth、zod）

**日期**：2026-12-13
**分支**：`fix/dependency-security-upgrade`（squash 進 main）
**來源**：做 history 27 時順手跑了 `pnpm audit --prod`，結果是 4 critical、9 high

## 升了什麼

| 套件 | 前 | 後 | 為什麼 |
| --- | --- | --- | --- |
| next | 16.3.3 | 16.5.1 | Image Optimization 未經驗證就能遠端執行程式碼（≤16.4.0；端點預設開啟，沒用 `next/image` 也受影響）、Server Actions DoS、多個 `use cache`／cookie 洩漏。修補版本 ≥16.4.5 |
| eslint-config-next | 16.2.10 | 16.5.1 | 跟 next 同版 |
| better-auth | ^1.6.23 | 1.7.30（精確鎖版） | OAuth state 被當成 magic link 登入成他人（<1.7.7，本專案有 Google 登入）、OAuth Proxy 冒名登入、drizzle-adapter 併發請求可超過限流 |
| zod | ^4.4.3 | ^4.6.7 | server action 驗證使用者輸入用的直接依賴，有一個執行期的 high（超大集合耗盡記憶體）。原本 spec 沒有列，屬於範圍追加 |

audit 結果：**4 critical／9 high → 0 critical／3 high／1 moderate**。剩下 4 項都是 next 鎖住的建置期工具：browserslist（經 styled-jsx）、source-map-js（經 postcss）、baseline-browser-mapping。它們只處理我們自己的設定與原始碼，不處理使用者輸入，等 next 更新後會跟著消失。

better-auth 改成精確鎖版，是因為 1.7.0～1.7.2 曾經要求一個後來又被拿掉的 account `issuer` 欄位。這個套件的 minor 版會變動 schema，不讓 `^` 自動往上跳，下次升級交給 audit 提醒。

## 程式改動

- **`src/lib/auth.ts`**
  - **`getAndDelete`**：better-auth 1.7 規定自訂的 `secondaryStorage` 一定要有這個方法（一次讀出並刪除，用在一次性 token）。用 Upstash 的 `getdel` 補上。
  - **`increment`**：原本先 `incr`，回傳值是 1 時才 `expire`，分成兩個請求；兩步之間如果失敗，就會留下永不過期的計數。照官方的 Upstash 範例改成 `multi().incr().expire(key, ttl, "NX").exec()`，一次送出。
- **`export-button.tsx`**：eslint-config-next 16.5 新增的規則 `no-location-assign-relative-destination` 誤報這一行。`/api/export` 是 route handler 的檔案下載，不是頁面；改成 `router.push` 會變成 RSC fetch，下載就壞了。所以只在這一行停用，並寫明理由。
- **`AGENTS.md`**：next 16.5 的 `next dev` 自動加進「Next.js upgrade reminders」區塊，並把開頭的 H1 改成 H2。照 AGENTS 的說明一起 commit。

Next 16.4、16.5 只移除了兩個 experimental flag（`appNewScrollHandler`、`lockDistDir`），本專案都沒有用到。**升級後 docs 的路徑從 `node_modules/next/dist/docs/01-app/…` 改成 `node_modules/next/dist/docs/app/…`**，history 27 引用的 `data-security.md` 現在在 `app/guides/data-security.md`。

## schema

沒有用 `npx auth generate`，因為那要另外下載 CLI。改用 `getAuthTables(auth.options)`（`better-auth/db`）列出 1.7 需要的表和欄位，再跟 `auth-schema.ts` 的 drizzle 欄位逐一比對：**0 差異**。需要的表只有 user、account；session 和 verification 在 `secondaryStorage`（Redis）裡。不需要 migration。

## 實測（dev server 重啟後，一次性腳本已刪）

22/22 PASS，外加 Google 登入由使用者手動確認。

| 項目 | 結果 |
| --- | --- |
| 頁面：journal、explore、settings、brew 詳情與編輯、bean 詳情 | 全部 200 |
| email：註冊 → 登出 → 登入 → 改密碼 → 用新密碼登入 | 全部 200 |
| cookie cache（history 24） | 從另一個 context `revoke-sessions` 之後，B 仍能渲染 /settings，代表只靠 cookie、沒有讀 Redis |
| 越權（history 27） | 9/9，每項都附對照組 |
| 註冊限流（history 19） | 暫時設 `enabled: true`，7 次得到 200×5、429×2，測完改回。同時驗證了 `multi` 版的 `increment` |
| Google 登入 | 使用者手動確認可登入 |

測試資料和帳號都在 `finally` 裡清掉了，事後查資料庫，殘留 0 筆。限流測試共寄出約 7 封驗證信到 `delivered+*@resend.dev`。

## 測試中發現（不是這次造成的）

**Brew Master 和豆袋掃描目前不能用**：Gemini API 回 `402 RESOURCE_EXHAUSTED`（"Your prepayment credits are depleted"）。原因是開發用 key 的預付額度用完了，跟程式碼和升級都無關，用升級後的 SDK 直接呼叫就能重現。要處理就是儲值，或換成 AI Studio 免費層的 key（上線前本來就要換）。

附帶影響：`askBrewMaster` 在呼叫 AI 之前就先扣月額度（刻意的設計，跟豆袋掃描一致），所以每次失敗的嘗試都會扣掉使用者的次數。畫面上只顯示「unavailable」，看不出是額度問題，只有 server log 有完整錯誤。
