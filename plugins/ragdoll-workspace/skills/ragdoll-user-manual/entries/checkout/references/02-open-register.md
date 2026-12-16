# 開帳與關帳

> 來源：原始碼（`next/app/checkout/page.tsx`、`components/opening-entry-dialog/index.tsx`、
> `components/closing-entry-dialog/index.tsx`、`components/cart-list.tsx`、
> `next/app/sidemenu/pos-menu-drawer/index.tsx`、
> `next/lib/stores/standby/open-close-entry/use-open-close-entry.ts`）
> + 知識庫（`modules/open-close-entry.md`）
> + E2E Page Object（`test/e2e/pages/checkout-journey.ts` 的 `closeShift`）。
>
> **2026-12-16 更新**：新增關帳整節、`menu-closing-btn`／`closing-entry-confirm-btn` testid、
> 殘留標記AlertDialog、關帳尚未送達中台提示列、關帳自動清空購物車。
> 2026-09-08 曾對 dev 環境截圖驗證（當時機台確實處於未開帳狀態）。

## 帳務狀態（`reportStatus`）

由 `calcReportStatus` 算：

| 狀態 | 條件 | 意義 |
|---|---|---|
| `CLOSED` | 無未關帳日結單 | 已關帳 |
| `OPENED` | 有，且在營業日內 | 正常營業中 |
| `REOPEN` | 有，但跨日 | 跨日未關帳，需先清帳 |

`isCheckoutDisabled = reportStatus !== 'OPENED'`。

## 開帳守門（`guardCheckout`）

- `REOPEN` → toast warning「已超過營業時間，請先至功能選單重新開帳」
- 其餘非 `OPENED` → toast warning「請先至功能選單進行開帳」

掃描、數量變更、移除、變價、小計、帶入未付款銷售、新增/修改服務、外送等操作型動作在執行前
都會呼叫 `guardCheckout()`。**時價商品列與商品資訊（Info）按鈕例外**，沒有守門。

---

## 一、開帳

### 適用情境

未開帳時，空車狀態的購物車區顯示「目前為關帳狀態，如需結帳請先完成開帳動作」與
`cart-opening-entry-btn`「立即開帳」按鈕。

### 兩種進入方式

1. **空車提示內按鈕**：`cart-opening-entry-btn`「立即開帳」（僅 `reportStatus === 'CLOSED'`
   且空車時出現）。
2. **功能選單**：「功能選單」（`pos-menu-btn`）→ 商品分頁「開帳」（`menu-opening-btn`）。
   已開帳時顯示 Badge「已開帳」+ 高亮框，按鈕文字變「**修改開帳金額**」；
   `reportStatus === 'REOPEN'` 時 disabled，點擊改 toast「請先清帳後再開帳」並**直接開啟關帳
   對話框**。

> 兩個入口各自持有開關狀態，開的是同一個 `OpeningEntryDialog`。

### 操作步驟

對話框標題：未開帳「**開帳**」／已開帳「**修改開帳金額**」。

1. 輸入「開櫃櫃金」（`id="tillMoney"`，數字，不可為負數，為空視為 0）。
   **空值時自動帶入最近一筆歷史紀錄的櫃金**；修改模式帶入當班金額。
2. 輸入「前日留存」（`id="retentionMoney"`，數字，預設 0）。
3. 可選：下方「**最近開帳紀錄（點擊帶入金額）**」表格（帳務日／開櫃櫃金／前日留存），
   點擊任一列可直接帶入該筆金額到上方輸入框。
4. 點擊「**確認開帳**」（無 testid，以按鈕文字定位；處理中顯示「處理中...」）。
   「取消」關閉。

### 確認流程與卡帳偵測

1. 櫃金 < 0 → toast「開櫃櫃金不能為負數」，不送出。
2. 呼叫 `checkStuckRemoteReport` 偵測中台是否卡著舊日結單：

| 偵測結果 | 畫面 | 按鈕 |
|---|---|---|
| 卡舊日結單 | AlertDialog「**偵測到跨日未關閉的日結單**」…「是否要用目前登入的操作員（{姓名}）關閉它？」 | `stuck-report-cancel-btn`／`stuck-report-confirm-btn`；確認後關舊帳再開帳 |
| 殘留標記（`MARKER_RESIDUAL`） | AlertDialog「**中台機台狀態異常**」…「請直接按『先開帳營業』」 | `marker-residual-cancel-btn`／`marker-residual-confirm-btn`（「先開帳營業」） |
| 無卡帳 | 直接 `confirmOpening` | — |

3. 錯誤訊息含「機台已為開帳狀態」→ warning toast。

### 開帳成功後

- Dialog 直接關閉作為完成回饋（**不會**額外跳 toast）。
- 功能選單的「開帳」按鈕顯示「已開帳」Badge，用途轉為「修改開帳金額」——已開帳時再開此
  對話框，改的是**同一張日結單**而非新開一張，且**不再偵測卡帳**。
- 修改模式走 `updateOpening`，本機成功即關閉；中台同步失敗時 toast
  「開帳金額已更新，但同步中台失敗，請稍後再修改一次」。

---

## 二、關帳

### 進入方式

功能選單 → 商品分頁「**關帳**」（`menu-closing-btn`）。`reportStatus === 'CLOSED'` 時
disabled，點擊 toast「請先進行開帳」（**不收合選單**）。

### 版面

標題「**關帳作業**」。開啟即抓關帳統計。

| 區域 | 內容 |
|---|---|
| 頂部四格 | 銷售數量 / 總金額、當日開櫃櫃金、前日留存、**應存現金** |
| 左「付款合計」 | 各付款方式逐列：現金、消費券（不找零）、離線信用卡、信用卡、宜睿禮券、One 碼支付、大哥付分期付款、UberEats – 離線、FoodPanda – 離線、寵速配 – 離線、PandaGo、O'card、街口、全盈+PAY、全支付、LinePay、Pi 支付 + **溢收** |
| 右「退款合計」 | 同付款方式 + 折讓單、作廢發票、支出單編號（逐筆）、合計 |
| 異常回報 | textarea（`id="closing-memo"`，選填） |

**開帳尚未同步中台時**：開啟即 toast「開帳尚未同步至中台，顯示本地統計（僅供參考）」，
並顯示離線 banner「離線統計僅供參考，不含退貨與支出資料。連線後可重新查詢完整統計。」

### 操作步驟

1. 核對頂部四格與左右兩欄合計。
2. （選填）在「異常回報」填寫備註。
3. 按「**確認關帳**」（`closing-entry-confirm-btn`，destructive 樣式；處理中文字為
   「檢查未上傳單據...」→「處理中...」）。「取消」關閉。

### 確認流程

1. `ensureOfflineUploaded()` 補傳離線單據。
2. 仍有殘留**只提示不擋**（RD-7714），文案範例「目前離線，尚有 銷售單 N 筆…未上傳，
   請連線後再關帳」。
3. `confirmClosing(memo)`。
4. toast「**已完成清帳動作**」→ 關閉對話框 → 重算 `calcReportStatus`。
5. **自動清空購物車**（`useClearCartOnRegisterClose`）——這也會連帶清空會員卡的輸入狀態。

### 關帳尚未送達中台提示列

關帳超過 **10 分鐘**仍未送達中台時，Header 下方出現 `ClosingUploadNotice` 提示列
「關帳尚未送達中台」。

---

## 注意事項

- 關帳與開帳是**同一張日結單**的兩端：`REOPEN`（跨日未關帳）時不能直接再開帳，必須先走
  關帳清帳。
- 關帳會清空購物車，所以**暫結要在關帳前做**；關帳清空也會觸發暫結復原的邊界檢查
  （見 `09-suspend-transaction.md`）。
- 無裝置機台（美容工作台、查價機）沒有錢櫃，頂欄不顯示「開錢櫃」按鈕。
- 開帳的完整卡帳業務規則（卡帳偵測的後端判定等）權威來源是
  `ragdoll-project-knowledge/references/modules/open-close-entry.md`。