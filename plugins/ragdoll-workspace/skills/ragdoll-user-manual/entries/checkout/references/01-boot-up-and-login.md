# 開機與銷售員登入

> 來源：原始碼（`next/app/checkout/page.tsx`、`components/saler-login.tsx`、
> `components/saler-keypad-popover.tsx`、`next/lib/stores/standby/saler/use-saler.ts`）
> + 知識庫（`references/workflows/checkout-flow.md` Step 1）
> + E2E Page Object（`test/e2e/pages/checkout-page.ts` 的 `loginSaler`、`checkout-journey.ts`）。
>
> **2026-12-16 更新**：補 RD-8761（英數帳號、轉大寫）、RD-8756（銷售員被外部清除時立即跳鍵盤）、
> 錯誤訊息更正、`lockOpen` 行為、「繼續使用」快捷鈕。
> 2026-09-08 曾對 dev 環境（`http://localhost:3100/checkout`）截圖驗證；本次改寫到的部分
> 驗證狀態一併失效。

## 適用情境

機台開機後，需先登入銷售員才能進行任何結帳相關操作（掃描、開帳、小計等）；
`PosMenuDrawer`（功能選單）在未登入銷售員時整個 disabled。

## 操作步驟

1. 應用程式啟動後主視窗直接載入 `/checkout`（`electron/main/main.ts` 的 entryURL 固定為
   `<base>/checkout`），不會經過根路由 `/`（可參考 `entries/home/AGENT.md` 了解 `/` 這個路由
   本身的性質，但實際開機流程不會途經它）。
2. 未登入時，頂欄 `SalerLogin` 顯示唯讀輸入框（`data-testid="saler-input"`，
   placeholder「**請輸入員編／帳號**」）與「登入」按鈕（`data-testid="saler-login-btn"`，
   驗證中顯示「驗證中...」，空值或登入中 disabled）。點擊輸入框會開啟數字鍵盤 Popover
   （`data-testid="saler-keypad-popover"`）。
3. 於鍵盤輸入員工工號或英數帳號，按 Enter 確認（或點擊「登入」按鈕）。
4. 登入成功後，畫面顯示「銷售員: {顯示名稱}」（`data-testid="saler-name-display"`）與
   「登出」按鈕（`data-testid="saler-logout-btn"`）。登入成功**不會**額外跳出 toast 提示
   （RD-7567 已移除，只會清掉先前殘留的 toast）。

## 數字鍵盤（`saler-keypad-popover`）

### 按鍵

`7-9 / 4-6 / 1-3 / C / 0 / backspace` +「確認」（空值 disabled）+「**繼續使用 {上一位姓名}**」
（有 `lastSaler` 才顯示）。

> 畫面上的數字鍵盤**只有 0–9、C、退格**；英數輸入靠實體鍵盤。

### 實體鍵盤（RD-8761）

- 以 `e.code` 解析數字（`Digit*`／`Numpad*`）與英文字母（`KeyA`–`KeyZ`），**英文一律轉大寫**。
- **注音輸入法開啟、或按住 Shift／Caps Lock 都能直接輸入**，不用切輸入法。
- 無 `code` 的掃描槍退回單一英數字 `e.key` 轉大寫。
- 忽略 Ctrl／Meta／Alt 組合鍵與符號鍵。
- `Backspace` 刪除、`Enter` 確認。
- **登入處理中（`isLoading`）時實體鍵一律忽略**，與畫面按鍵全部 disabled 一致：
  Enter 不觸發確認、輸入與 Backspace 不改內容。

### 鎖住行為（`lockOpen`）

| 情境 | `lockOpen` | 行為 |
|---|---|---|
| **未登入**時開啟 | `true` | 全頁黑色半透明遮罩（z-40），**點外部與焦點移出都關不掉**；鍵盤只在登入成功後關閉，失敗時鍵盤與遮罩維持強制開啟 |
| 已登入點姓名切換銷售員 | `false` | 可自由關閉 |

### 登出

點擊「登出」按鈕（`saler-logout-btn`）立即登出，並**強制重新彈出鍵盤**要求重新登入。

## 系統驗證行為

### 登入查詢（`useSaler.login`，strategy `takeLeading`）

- 空白輸入直接回傳 `USER_NOT_FOUND`。
- 否則以 `ragdollAPI.db.list('user', …)` 取候選後，在 JS 端以「**精確大小寫優先、否則不分
  大小寫完全相等**」篩出目標，保留資料庫原始 `user.body.name`。

### 錯誤碼與訊息

| 錯誤碼 | 訊息 |
|---|---|
| `USER_NOT_FOUND` | 「找不到此銷售員」（含空值、本地查無；**已封存的帳號在同步時即從本地 user 表移除**，本地無法與不存在區分，同走此路徑） |
| `USER_DISABLED` | 「目前輸入的帳號 {帳號} 已封存，請重新確認」 |
| `API_ERROR` | 「登入失敗，請稍後再試」 |

> ⚠️ **2026-12-16 更正**：舊版手冊寫 `USER_DISABLED` →「此帳號已停用」，
> 現況是「目前輸入的帳號 {帳號} 已封存，請重新確認」。

### 重複觸發防護（RD-8108）

`login` 為 `takeLeading`，框架層對被忽略的呼叫回傳 `undefined` 而非型別宣告的 `LoginResult`。
呼叫端在 `runningActions.login` 為 true 時直接 return，`await login` 後再擋一次 `if (!result) return`
（入口守門讀的是 render 閉包快照，補漏非 discrete event 的重複呼叫）。

## 銷售員被外部清除時（RD-8756）

**清除銷售員的三個時機**：

| 時機 | 位置 |
|---|---|
| 一般結帳完成 | `summary/components/checkout-button.tsx` 的清除購物車步驟 |
| 美容結帳完成 | `salon-summary/components/salon-checkout-button.tsx` Step 5 |
| 美容後付款成功 | `use-salon-services.ts` 的 `clearAfterPayLater`（**只在成功時清，放棄結帳不清**） |

三處都以 `setSaler(null)` 清除，`lastSaler` 保留給「繼續使用」。

**購物車頁的強制開鍵盤**：`isKeypadShown = isKeypadOpen || (!isLoggedIn && !disableLogout)`。
結帳頁（`disableLogout = false`）只要沒有銷售員就強制開鍵盤，涵蓋「銷售員在元件外被清除、
頁面沒有重新掛載」的情境（後付款完成後停在購物車頁）。

**付款頁不強制開**：`/summary` 與 `/salon-summary` 都用 `<SalerLogin disableLogout />`，
清除銷售員時不彈鍵盤，避免全頁遮罩蓋住結帳完成彈窗。

## 注意事項

- 已登入時點擊姓名文字（`saler-name-display`）可重新開啟鍵盤切換銷售員。
- 下一筆銷售需重新登入，或按鍵盤下方的「繼續使用 {姓名}」快捷鈕。
- 主管員編（變價授權）與銷售員員編的比對規則**不同**：銷售員登入改不分大小寫，
  變價授權的主管員編仍維持**完全比對**（見 `10-item-info-and-price.md`）。
- 未登入時鍵盤關不掉是刻意的：避免店員關掉鍵盤後在沒有銷售員的狀態下操作結帳。