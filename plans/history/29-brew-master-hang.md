# 29. Brew Master 卡住、回覆語言跟著筆記

**日期**：2026-12-13
**分支**：`fix/brew-master-hang`（squash 進 main）
**來源**：換了 `GOOGLE_GENERATIVE_AI_API_KEY` 之後，一按 Brew Master 就一直轉

## 原因

key 本身沒問題，模型版本也還能用（`gemini-3.5-flash` 被 Google 自動導到 `gemini-3.6-flash`）。真正的原因是 Gemini 回應時快時慢：同一把 key 用 curl 直接打、完全不經過 SDK，量到 12 秒、43 秒、8.8 秒，幾分鐘後又降到 1.5 秒。而 `generateText` 沒有設逾時，所以 Google 一慢，按鈕就一直停在「思考中」。

## 改了什麼

- **`src/app/(app)/brews/advice.ts`**
  - `generateText` 加上 `timeout: { totalMs: 25_000 }`。`totalMs` 連 SDK 自己的重試也算在內。逾時會丟出 `TimeoutError`，由既有的 `catch` 接住，畫面顯示 `ai.unavailable`。額度一樣是先扣再呼叫，逾時也照扣（跟豆袋掃描同理）。
  - 回覆語言從「App 語言優先」改成「**筆記用什麼語言就回什麼語言**」。這杯沒寫筆記時才用 App 語言。有筆記時，App 語言完全不放進 prompt，因為模型看到 prompt 裡寫明的語言名稱，就會讓它壓過筆記，即使註明那只是 fallback 也一樣。另外，短的中文筆記（「很苦」）看不出繁簡，所以中文預設回繁體。
  - system prompt 拿掉了「do not switch to English out of habit」。這句會讓模型刻意避開英文，英文筆記反而回成別的語言。
- **套件**：`@ai-sdk/google` 4.0.12 → 4.0.139，`ai` 7.0.15 → 7.1.5。兩個要一起升：新的 provider 用 `@ai-sdk/provider@4.0.40`，舊的 `ai` 綁 4.0.2，build 會出現型別錯誤（`JSONObject` 不相容）。

## 決策

- **模型維持 `gemini-3.5-flash`，不換 flash-lite。** flash-lite 快很多（約 1 秒、也比較便宜），但判斷不了語言：短的英文筆記會回西班牙文或德文，加上明確指示後又全部回繁中，連英文、日文筆記也一樣。

## 已知問題：回覆語言不穩定（未解）

只靠 prompt 讓模型判斷筆記的語言，就算用 flash 也不可靠。測試裡「too sour, thin」有時回英文、有時回繁中。試了四種 prompt 寫法都沒辦法每次都對，最後決定先維持現狀。

如果之後要修，建議由程式碼決定語言，不交給模型猜：筆記含中文字就回繁中，全是拉丁字母就回英文，沒寫筆記就用 App 語言。App 只支援這兩種語言，所以這樣就能涵蓋所有情境。代價是其他語言的筆記不會原樣跟著回。

## 驗證

- 用跟 app 相同的 `generateText` 呼叫直接測，沒走 UI，避免要登入和扣額度：1ms 逾時會丟出 `TimeoutError`；新版套件下 flash／flash-lite 都正常回答。
- `pnpm lint`、`pnpm build` 通過。
- **還沒在網頁上實測**：測試途中把開發用 key 的額度用光了（429），要等額度恢復後，在 `pnpm dev` 實際按一次 Brew Master 和豆袋掃描。

## 沒做

- 豆袋掃描（`src/app/(app)/beans/scan.ts`）一樣沒有逾時，同樣可能卡住。
