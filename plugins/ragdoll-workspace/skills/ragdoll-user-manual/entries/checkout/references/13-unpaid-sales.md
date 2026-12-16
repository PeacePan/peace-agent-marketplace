# 未付款銷售帶入與取消（美容模式）

> 來源：原始碼（`next/app/checkout/components/unpaid-sales-dialog/`、
> `next/app/checkout/page.tsx` 的 `handleImportedUnpaidSale`）
> + 知識庫（`modules/salon-unpaid-sale-import.md`、
> `decisions/salon-summary-back-reopen-unpaid-dialog.md`）
> + E2E `test/e2e/9-salon/rd8198-month-card-dedup-unpaid.spec.ts`、
> `salon-return-resume-interrupted.spec.ts`。
>
> ⚠️ **2026-12-16 撰寫，僅依原始碼＋知識庫＋E2E，未經 runtime 驗證**。

## 適用情境

美容模式專屬。客人先做服務、之後再付款（「後付款」建立的中台 UNPAID 服務銷售單），
或包月未付款單等情境。門市從清單把這些單**帶入**購物車續結，或直接**取消**它們。

## 進入方式（三個入口）

| 入口 | 說明 |
|---|---|
| 美容模式「帶入未付款銷售」 | `open-unpaid-sales-btn`（**先過 `guardCheckout()`**，離線 disabled） |
| 美容結帳對話框放棄關閉鎖定匯入單時 | 自動重開清單讓人重選 |
| 帶入後 pre-check 未過時 | 自動重開 |

## 對話框版面

標題「**帶入未付款服務銷售單**」。開啟即查本店未付款單並清空勾選。

| 狀態 | 畫面 |
|---|---|
| 載入中 | `unpaid-sales-loading`「載入中…」 |
| 查詢失敗 | `unpaid-sales-fetch-failed` +「重新整理」 |
| 無資料 | 空狀態「無未付款單」 |

表格欄：**勾選**、服務單號、會員（名稱 + 手機）、寵物（+ 摘要・共 N 項服務）、金額、建單時間、操作。
**點整列即切換勾選**。

## 每列操作

| 操作 | 行為 |
|---|---|
| 「帶入」（無 testid） | `importFromUnpaidSale` → 成功關 Dialog 並走小計流程 `handleImportedUnpaidSale`，自動開啟美容促銷結算對話框（**鎖定匯入單**） |
| 「⋯」選單（aria「更多操作 {單號}」）→「查看明細」 | 開服務單明細彈窗 |
| 「⋯」選單 →「僅帶入會員」 | **只綁會員**、關 Dialog、不結算 |

### 服務單明細彈窗（`sale-detail-dialog`）

`data-testid="sale-detail-dialog"`，標題「服務單明細 {單號}」+ Badge「未付款」。
資訊格：會員／會員編號／手機／發票載具／發票統編／建單時間；下方明細表。
底部三顆按鈕：「關閉」「僅帶入會員」「帶入整筆訂單」。

## 取消未付款銷售

1. 勾選要取消的單（可多選）。
2. 按「**取消銷售（N）**」（`cancel-unpaid-sales-btn`，未勾選時 disabled）。
3. 確認框「取消未付款銷售」／「確定要取消以下 N 筆銷售單嗎？**此操作無法復原。**」，
   列出單號，按鈕「返回」「確認取消」。
4. 先**整批預檢** `checkUnpaidSalesCancellable`，**任一被擋就整批中止**；
   逐筆取消過程中遇阻擋即停。

## 帶入後的鎖定行為

帶入未付款單後，美容促銷結算對話框進入「**鎖定匯入單**」狀態：

- 金額原封不動沿用匯入快照（除非在對話框編輯過促銷細項）。
- 「後付款」按鈕**不顯示**（`showPayLater = importedSnapshot === null`）。
- 服務項目與包月項目本身仍鎖定（對話框從未提供新增／移除服務項目的入口），
  **只有促銷細項可再調整**。
- 在 `/salon-summary` 按「返回」＝放棄補款，整組清空並**自動重新開啟未付款單清單**讓人重選。
- 付款頁的刷卡、One 碼、宜睿、大哥付、完成結帳前都會**重查原單是否仍為未付款**。

見 `12-salon-promotion-summary-dialog.md` 與 `entries/salon-summary/`。

## 注意事項

- 這個對話框只在**美容模式**出現；商品模式的條碼列沒有對應按鈕。
- 「僅帶入會員」是一條常被忽略的捷徑：客人只是來續結、但系統裡掛著一張舊未付款單時，
  可以只綁會員不帶入明細。
- 取消是**不可逆**的，確認框明講「此操作無法復原」。
- 帶入未付款單時若鎖存的折扣碼／優惠券／點數額度已不足，會在「確認結帳」守門被擋下
  （見 `entries/salon-summary/references/01-enter-and-review.md`）。