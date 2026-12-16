# 銷售查詢與退換貨

> 來源：原始碼（`next/app/checkout/components/sales-query-dialog/`、
> `salon-sales-query-dialog/`、`unfinished-return-guard.tsx`、`resumed-return-notice.tsx`、
> `cancel-return-confirm-dialog.tsx`、`credit-refund-unconfirmed-panel/`、
> `credit-refund-processing-dialog/`、`oppay-refund-lock-notice.tsx`）
> + 知識庫（`modules/return-exchange.md`、`modules/sale-detail-dialog.md`、
> `modules/salon-sales-query-dialog.md`、`modules/reprint.md`）
> + E2E Page Object（`test/e2e/pages/sales-query-dialog.ts`、`sale-detail-view-dialog.ts`、
> `return-confirm-dialog.ts`、`exchange-flow.ts`、`return-refund-journey.ts`、
> `salon-sale-detail-dialog.ts`、`salon-return-flow.ts`、`order-detail-dialog.ts`、
> `delivery-mark-info-dialog.ts`、`credit-refund-unconfirmed-panel.ts`）
> + `test/e2e/5-return-exchange/`、`test/e2e/9-salon/salon-return-*.spec.ts`。
>
> ⚠️ **2026-12-16 撰寫，僅依原始碼＋知識庫＋E2E Page Object，未經 runtime 驗證**。
> 退貨會建立離線退貨單並可能實際退款，**驗收時優先選「取消」路徑**，除非情境明確需要驗證退款。

## 適用情境

對**已完成的銷售單**執行查看明細、換購、退貨、補印、標記外送／客訂單。
商品與美容各有一套對話框，從功能選單的兩個分頁進入。

| 進入方式 | 對話框 |
|---|---|
| 功能選單 → 商品分頁「銷售查詢(退換貨)」（`menu-exchange-return-btn`） | `SalesQueryDialog`（`sales-query-dialog-title`） |
| 功能選單 → 美容分頁「銷售查詢(退換貨)」（`menu-salon-return-btn`） | `SalonSalesQueryDialog`（`salon-sales-query-dialog-title`） |

---

## 一、商品側：銷售查詢

### 搜尋欄

- 關鍵字輸入框，placeholder「**輸入發票號碼、銷售單編號、會員編號或電話**」，Enter 或按鈕觸發。
- 日期範圍：起始／結束各一個 Popover + Calendar，**變更即立即查詢**。
- 底部顯示「共 N 筆記錄」。

### 銷售表

| 欄位 |
|---|
| 銷售編號、付款時間、會員名稱、通路、銷售金額、發票號碼、銷售狀態、門市/機台、查看 |

每列 `sale-row-{銷售單編號}`，狀態欄 `sale-status-{銷售單編號}`。

### 選取一列後的操作（`selected-record-actions`）

| 按鈕 | data-testid | 說明 |
|---|---|---|
| 換購 | `sale-exchange-btn` | 進入換購流程 |
| 退貨 | `sale-return-btn` | 進入退貨流程 |
| 標記外送 | `sale-mark-delivery-btn` | 開外送單標記資訊對話框 |
| 標記客訂單 | `sale-mark-customer-order-btn` | — |
| 補印類按鈕 | — | 皆含 AlertDialog 二次確認（標題「確認{動作}」） |

### 訂單明細彈窗（`sale-detail-dialog`）

Dialog 寬 720px。查看模式依序為：換購（視條件）／退貨（視條件）、補印折讓單（視條件）、
補印發票明細、補印小白單、帶入會員、列印銷售明細。

| 元素 | data-testid |
|---|---|
| 換購 | `sale-detail-exchange-btn` |
| 列印銷售明細 | `sale-detail-print-sales-detail-btn` |
| 補印折讓單 | `sale-detail-reprint-credit-note-btn` |
| 客訂單連結 | `sale-detail-customer-order-link` |
| 無法退換貨 | `validation-error-dialog` + `validation-error-message` |

**購買明細**分四區：一般商品（含變價、時價、優惠券轉換品項）／加購／贈品／點加金。
**折扣明細**區分「品項促銷」（交錯顯示於品項下方）與「整單層級折扣」。

> **列印銷售明細**是純唯讀功能：不寫入資料、不改銷售單狀態、**離線可用**。
> 送印前會過 `ragdollAPI.printPreview.open()` 列印預覽 gate（見 `entries/print-preview/`），
> A4 誤觸不會直接出紙。列印分 **7 組**（符合活動／變價／無活動／加購／贈品／點加金／優惠券），
> 與螢幕的 4 類分類**刻意不共用**。顧客姓名一律套隱碼。

**帶入會員**（`bring-in-member-btn`）：美容購物車有內容且會換會員時，先開確認框
「確定帶入會員？」（`bring-in-member-confirm-dialog` / `bring-in-member-confirm-btn`）；
帶入成功清發票資料並關閉明細。

### 外送單標記資訊對話框（`delivery-mark-info-dialog`）

| 元素 | data-testid |
|---|---|
| 容器 | `delivery-mark-info-dialog` |
| 「列印」 | `delivery-mark-print-btn` → 開列印預覽，確認後才印 |
| 「編輯」 | `delivery-mark-edit-btn` |
| 「關閉」 | `delivery-mark-close-btn` |
| 空狀態 | `delivery-mark-empty-state` |

> 尚未標記外送時按「列印」會攔截並提示需先完成外送資訊填寫。

---

## 二、退貨／換購流程（scene-driven）

```
IDLE → INVOICE_VERIFY（若需發票驗證）→ REFUND_OPERATION → COMPLETED
```

場景以 `ReturnExchangeScene` Discriminated Union 驅動 `ReturnConfirmDialog`
（`return-confirm-dialog`）的渲染。

### 前置驗證（`startFlow`，依序）

| 順序 | 驗證項 | 條件 | 結果 |
|---|---|---|---|
| 1 | 同門市檢查 | 銷售單門市 ≠ 目前門市 | 「需相同門市才可進行退換貨」 |
| 2 | 換購通路 | EXCHANGE + OCARD／FAST_BUY／外送平台 | 外送平台單「外送通路訂單，無法進行換購」；OCARD／FAST_BUY「此通路不支援換購」 |
| 3 | 宜睿禮券 | payments 含 EDENRED | 「使用宜睿禮券不可進行退換貨」 |
| 3.5 | 大哥付分期付款 | payments 含 `OPPAY_INSTALLMENT` | **不阻擋**，共用正式大哥付退款路徑 |
| 4 | 客訂單載入 | `customerOrderName` 存在 | **不阻擋**，改查中台載入客訂單供換購知情確認 |
| 5 | 重複退貨防呆 | `resolveReturnFlowResumeDecision` | `BLOCKED` →「此銷售單已有退貨記錄」；`IN_DOUBT` →「請勿重複退款，請聯繫系統維運確認款項」；`RESUME` → 直接恢復進 REFUND_OPERATION；`FRESH` → 繼續 |
| 6 | 發票判斷 | 有 eGUINo + 無載具 + 無捐贈碼 | → INVOICE_VERIFY |

> **開帳檢查不在上表**：建立退貨單前查當班未結帳日結單，查無即 throw——
> EXCHANGE 為「尚未開帳，無法進行換購」、其餘為「尚未開帳，無法進行退貨」。
> RD-8154 移除選單入口的未開帳限制後，這是未開帳情境的唯一防線。

### INVOICE_VERIFY：發票條碼驗證

需驗證 = 三條件**同時成立**：有 `eGUINo`、`eGUICarrier` 為空、`donationCode` 為空。
（統一編號銷售屬電子發票但沒有載具，同樣需要驗證。）

| 元素 | data-testid |
|---|---|
| 條碼輸入框 | `invoice-barcode-input` |
| 「驗證」 | `invoice-verify-btn` |

系統依銷售單的 `paidAt` 與今日帳務日（套 07:00 營業日規則）推算配號期別，組出 **19 碼候選條碼**：
`{民國年3碼}{結束月份2碼}{發票號碼10碼}{來源末4碼}`。

隨機碼有兩種來源（`offlineReferenceName ?? body.name` 與 `body.name`），各自組成一組候選，
**刷入條碼符合候選清單中任一筆即通過**。

### REFUND_OPERATION：退款操作

標題「退貨 — 退款操作」或「換購 — 退款操作」。含訂單摘要、已退記錄列表、尚需退款金額、
退款方式選擇。

| 元素 | data-testid |
|---|---|
| 退款方式下拉 | `refund-method-select`（原生 select 為 `refund-method-select-native`） |
| 退款金額輸入框 | `refund-amount-input` |
| 「退貨」／送出 | `refund-submit-btn` |
| 尚需退款金額 | `remaining-amount-display` + `remaining-amount-value` |
| 「確認完成」 | `refund-confirm-complete-btn` |
| 全退挂客訂提示 | `full-return-customer-order-notice` |

**退款方式清單**：從原銷售 payments 取得，**過濾掉 `STASH_REFUND` 與消費券**後補回
「**暫退款**」選項。

- **含外送平台付款時不提供現金選項**（外送平台有自己的退款流程）。
- 未選退款方式或金額無效 →「請選擇退款方式並輸入有效金額」。
- 「確認完成」在處理中時圖示換成 spinner（本地寫入仍在處理，非當機）。

**大哥付退款**：送中台退款前先寫入待確認標記，只有結果明確且本地退款列寫入成功後才清空。
重打大哥付仍結果未知時，操作員確認款項尚未退出後解除鎖定
（toast「已解除鎖定，可改用暫退款或取消退貨」）。

**取消退貨**：**僅含現金／暫退款時**可取消並刪除退貨單；已有外部金流退款則維持停用。

**待補寫的信用卡款項**：刷卡機已退款、POS 尚未記錄的款項，有的話在改用其他方式退款與
確認完成前都要先讓店員確認；尚需退款金額容不下這些款項時，提示與確認框改為說明無法補記。

### COMPLETED：退貨完成

| 元素 | data-testid |
|---|---|
| 「完成」 | `return-completed-done-btn` |
| 不可重複退款提示 | `return-completed-no-repeat-hint` |

寫入 `status = 'DONE'` 並觸發上傳後即直接進入，**不再等待客訂連動事件的結果**（RD-7987）——
全退時關聯客訂由中台 `completeReturnTransaction` 自動處理，前端不呈現任何中繼畫面。

**換購**：進 COMPLETED 後才把原訂單商品帶入購物車，並還原原銷售單的所有促銷快照。

### 發票處置（同週期作廢 vs 跨週期折讓）

| 情境 | 處置 |
|---|---|
| 同配號週期 | 應作廢原發票 |
| 跨週期且 total > 0 | 開立**折讓證明單**（`creditNoteNo` 等於退貨單 name） |
| 跨週期且 total ≤ 0 | 不做任何發票操作 |

> 折讓證明單由 `OldEnglish/SyncAgent` 每日 01:37／09:37／17:37 產檔上傳關貿。
> 要讓某筆折讓**重送**，必須把同步狀態寫回字串「**待同步**」——清空並不會觸發重送。

---

## 三、美容側：美容銷售查詢

### 與商品側的差異

| 面向 | 商品側 | 美容側 |
|---|---|---|
| 搜尋 | 關鍵字 + 日期範圍 | 關鍵字（四路：name／eGUINo／memberName／手機，並行查詢後去重）+ 日期 + **狀態／型別下拉** |
| 狀態篩選 | — | `salon-sales-query-status-filter`：PAID／UNPAID／PARTIAL_REFUND／REFUND／CANCELED／ALL |
| 型別篩選 | — | `salon-sales-query-type-filter`：NORMAL／BUY_PACKAGE／USE_PACKAGE／EMPLOYEE |
| 分頁 | — | `salon-sales-query-load-more`（緊鄰底部「共 N 筆記錄」） |
| 列操作分流 | 換購／退貨 | **PAID 單分流**：無月卡購買 →「退貨」`salon-sales-query-return-btn`；有月卡購買 →「**退包月**」`salon-sales-query-return-month-card-btn` |
| 補印 | 補印發票明細／小白單／折讓單 | `salon-sales-query-reprint-invoice-btn`／`-coupon-btn`／`-credit-note-btn`（各含 `-confirm` 二次確認） |

### 美容銷售查詢 testid 一覽

| 元素 | data-testid |
|---|---|
| 標題／關閉 | `salon-sales-query-dialog-title`／`salon-sales-query-dialog-close-btn` |
| 搜尋框 | `salon-sales-query-search-input` |
| 狀態／型別篩選 | `salon-sales-query-status-filter`／`salon-sales-query-type-filter` |
| 資料列／查看 | `salon-sales-query-row`／`salon-sales-query-view-btn` |
| 分頁 | `salon-sales-query-load-more` |
| 退貨／退包月 | `salon-sales-query-return-btn`／`salon-sales-query-return-month-card-btn` |
| 補印 | `salon-sales-query-reprint-{invoice|coupon|credit-note}-btn` + `-confirm` |
| 明細彈窗 | `salon-sale-detail-title`／`salon-sale-detail-info`／`salon-sale-detail-info-toggle`／`salon-sale-detail-close-btn` |
| 退貨確認 | `salon-return-confirm-dialog` |
| 退款方式／金額 | `salon-refund-method-select`（`-native`）／`salon-refund-amount-input` |
| 送出／確認完成 | `salon-refund-submit-btn`／`salon-refund-confirm-complete-btn` |
| 尚需退款 | `salon-remaining-amount-display` |
| 不需退款／已退記錄 | `salon-refund-not-needed`／`salon-refund-record-row` |
| 完成 | `salon-return-completed-done-btn`／`salon-return-completed-no-repeat-hint` |
| 發票驗證 | `salon-invoice-barcode-input`／`salon-invoice-verify-btn` |
| 退包月選單 | `month-card-usage-row`／`month-card-total-refund`／`month-card-confirm-btn` |

### 退包月（MONTH_CARD 模式）

有月卡購買的 PAID 單走「退包月」，進入 `PASS_SELECTION` 場景：從月卡使用清單
（`month-card-usage-row`）勾選要退的項目，確認後進退款操作。

> 退包月的發票處置**完全不查詢配號週期**，快速跳過條件成立時一律開立折讓單、
> **絕不作廢原發票**——因為顧客可能仍保留同一張發票下未退的其他服務或月卡。
> 退包月也是**唯一仍擋大哥付**的退貨路徑（退款方式固定為現金／暫退款，沒有路徑能取消
> 原大哥付分期扣款）。

---

## 四、退貨中斷與恢復

| 元件 | 行為 |
|---|---|
| `UnfinishedReturnGuard` | 掛在 Header，**銷售員已登入且已開帳時**自動打開本機退到一半的退貨單 |
| `resumed-return-notice` | 恢復中斷的退貨流程時的通知 |
| `cancel-return-confirm-dialog` | 取消退貨的二次確認 |
| `oppay-refund-lock-notice` | 大哥付退款鎖定中的提示 |

`resolveReturnFlowResumeDecision` 回 `RESUME` 時直接恢復進 REFUND_OPERATION，
不重新走前置驗證。

---

## 五、信用卡退款未確認（RD-8550、RD-8585）

這三個元件掛在**銷售查詢的退貨流程**，不在付款頁：

| 元件 | 說明 |
|---|---|
| `credit-refund-processing-dialog` | 退款處理中彈窗（含取消按鈕，RD-8585 驗收回補） |
| `credit-refund-unconfirmed-panel` | 退款結果未確認面板：One 碼重複退款另給「已有退款紀錄」結果，面板只引導以**暫退款**登錄（RD-8550）；退款成功但重新查詢退貨單失敗時收起面板並鎖定 |
| `oppay-refund-lock-notice` | 大哥付退款鎖定提示 |

> 玉山刷卡機（RD-8585）：指定金額刷卡失敗與退款的中文訊息依 `readerType` 查表，
> `ESUN` 用玉山對照表（**同碼不同義，查不到不回退台新表**）。玉山跨日退貨前核對卡號。

---

## 注意事項

- 退貨單編號格式：`R` + 收銀機編號 5 碼 + `yyMMdd` + 3 位當日流水，共 15 碼。
- 退貨單狀態：`NEW`（已建立尚未退款）／`PARTIAL`（至少一筆退款已寫入）／`DONE`。
- 退貨是**本地優先寫入**，上傳走 `triggerUploadOfflineReturns` 背景工作。
- 商品側的 `sales-query-dialog` testid 比美容側少很多（表格列只有 `sale-row-*` 與
  `sale-status-*`），驗收時多半要靠文字定位。
- 列印期間與三個補印按鈕共用「**同時只印一張**」的限制。
- 換購的完整流程（快照還原、促銷聯集）權威來源是
  `ragdoll-project-knowledge/references/modules/exchange-standby.md` 與 `return-exchange.md`。