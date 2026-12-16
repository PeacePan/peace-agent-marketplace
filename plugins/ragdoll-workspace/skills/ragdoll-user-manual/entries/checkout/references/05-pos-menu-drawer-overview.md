# 功能選單（`PosMenuDrawer`）按鈕總覽

> 來源：原始碼（`next/app/sidemenu/pos-menu-drawer/index.tsx`、
> `next/app/checkout/components/checkout-header.tsx`）。
>
> **2026-12-16 更新**：新增「回報問題／連線異常教學」、關帳 `menu-closing-btn`、
> 開帳 `REOPEN` 改導向關帳、截角與客訂的入口守門、專櫃管理改為條件顯示。

## 適用情境

驗收「POS 系統功能按鈕不可因業務狀態 disabled、一律改為可點擊 + toast 說明」這類規範時
（例如 RD-8153），本篇是功能選單所有按鈕的權威清單，含目前已落地與尚未落地 toast 模式的按鈕。
也是所有對話框子系統（銷售查詢、價格查詢、客訂、截角、分批取、專櫃管理）的總入口。

## 操作步驟：開啟功能選單

1. 點擊頂欄「功能選單」按鈕（`data-testid="pos-menu-btn"`）。未登入銷售員時此按鈕
   disabled（`disabled={!salerName}`）。
2. 右側滑出 Drawer，標題「功能選單」，依「商品」（`data-testid="menu-tab-item"`）／「美容」
   （`data-testid="menu-tab-salon"`）分頁呈現。
3. 預設分頁對應目前的結帳模式，但可在 Drawer 內自由切換分頁瀏覽，**不影響實際結帳模式**。
4. 每次開啟會重算 `calcReportStatus`（所以開帳／關帳後重開選單，按鈕狀態才是新的）。

## 商品分頁按鈕清單

| 按鈕 | data-testid | disabled | 點擊行為 |
|---|---|---|---|
| 開帳 / 修改開帳金額 | `menu-opening-btn` | `REOPEN` | 已開帳時顯示 Badge「已開帳」+ 高亮框，文字變「修改開帳金額」；`REOPEN` 時 toast「請先清帳後再開帳」並**直接開啟關帳對話框**；否則開 `OpeningEntryDialog`（見 `02-open-register.md`） |
| 關帳 | `menu-closing-btn` | `CLOSED` | `CLOSED` 時 toast「請先進行開帳」（**不收合選單**）；否則開 `ClosingEntryDialog`（見 `02-open-register.md`） |
| 銷售查詢(退換貨) | `menu-exchange-return-btn` | — | 開 `SalesQueryDialog`（`sales-query-dialog-title`），見 `14-sales-query-and-return.md` |
| 價格查詢 | `menu-price-search-btn` | — | 開 `PriceSearchDialog`（美容模式不顯示帶入勾選），見 `16-other-dialogs.md` |
| 客訂 | `menu-customer-order-btn` | — | 無銷售員時 toast「請先登入銷售員」且不開啟；否則開 `CustomerOrderDialog` |
| 截角 | `menu-voucher-redemption-btn` | — | 非正式 WonderPet 會員時 toast「截角兌換前，請先完成會員登入」；未開帳（`currentReport` 為 null）時 toast「請先開帳後再進行截角兌換」；兩關都過才開 `VoucherRedemptionDialog`，**完成後清會員** |
| 分批取 | `menu-batch-pickup-query-btn` | — | 開 `BatchPickupQueryDialog` |
| 專櫃管理 | （無 testid） | — | 僅 `isSailorCounterClosed` 非 null／undefined（**支援專櫃門市**）時才渲染；開 `CounterManagementDialog`：店內專櫃狀態開關（開店中／打烊）、「專櫃速報」、「專櫃日報表」 |
| **回報問題／連線異常教學** | `menu-issue-report-btn` | — | **2026-12-16 新增**：收合選單等 550ms 後呼叫 `ragdollAPI.triggerIssueReport('')` |
| 關閉選單 | （無） | — | — |

## 美容分頁按鈕清單

| 按鈕 | data-testid | 點擊行為 |
|---|---|---|
| 銷售查詢(退換貨) | `menu-salon-return-btn` | 開 `SalonSalesQueryDialog`（`salon-sales-query-dialog-title`） |
| 活動列表 | （無 testid） | **尚未實作**：`handleMenuClick('活動列表')`（無 callback），觸發 `toast({ description: '活動列表 功能開發中', variant: 'info' })`，不開啟任何畫面 |
| 工單列表 | （無 testid） | **尚未實作**：同上，「工單列表 功能開發中」 |
| 關閉選單 | （無） | — |

## 「disabled 按鈕改 toast」規範的落地現況

`handleMenuClick(action, callback?)` 的邏輯是：有 callback 就執行，沒有 callback 就顯示
`${action} 功能開發中` 的 info 級 toast。「活動列表」「工單列表」這兩個美容分頁按鈕**目前是
可點擊的**（沒有被 HTML `disabled` 屬性擋住），點擊後會顯示 toast 說明尚未實作，而不是呈現
灰階不可點擊狀態——這正是「功能按鈕不可因業務狀態 disabled、一律改為可點擊 + toast 說明」
規範已經落地的範例。

驗收此類規範時，操作方式是：

1. 開啟功能選單，切到對應分頁。
2. 觀察目標按鈕是否呈現可點擊樣式（非灰階、無 `disabled` 屬性）。
3. 點擊該按鈕，確認**沒有**因為按鈕本身 disabled 而完全無反應，而是出現 toast 提示或正常
   開啟對應功能畫面。
4. 用 `read_electron_logs` 或畫面觀察確認 toast 文字內容是否合理說明「為何無法使用」或正確
   導向對應功能。

## 注意事項

- 商品分頁的多數按鈕在對應前置條件不滿足時，**目前仍是用 HTML `disabled` 屬性擋住**
  （例如「關帳」在 `CLOSED` 狀態 disabled、「開帳」在 `REOPEN` 狀態 disabled），**不是**全部
  都已改為「可點擊 + toast」模式。驗收涉及商品分頁按鈕的條件時，需先確認該按鈕本次驗收範圍
  是否包含在「改為可點擊」的規範要求內，不可一概而論。
- 「開帳」與「關帳」是例外：它們在 disabled 狀態下**點擊仍會跳 toast 說明**
  （「請先清帳後再開帳」／「請先進行開帳」），且關帳那顆不收合選單。
- 「客訂」「截角」的守門是**入口 toast**（在 `handleCustomerOrder`／`handleVoucherRedemption`
  內），不是 HTML disabled。
- 「專櫃管理」是**條件渲染**，不是 disabled：不支援專櫃的門市完全看不到這顆按鈕。
- 「回報問題」會先收合選單再等 550ms 才觸發，這是給 Drawer 關閉動畫留時間。