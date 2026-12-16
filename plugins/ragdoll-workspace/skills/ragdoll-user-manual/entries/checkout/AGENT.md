# 結帳入口（`/checkout`）Agent 指引

> **2026-12-16 更新**：依 `RD-8652-feature/ragdoll/crm-offline-transaction` @ `ac0728ddfb` 的
> 原始碼重寫（原版撰寫於 2026-09-08，其間 `next/app/checkout/` 與 `next/app/sidemenu/` 有
> **132 個檔案變動**）。
>
> ⚠️ **本次更新未做 runtime 驗證**（撰寫當下 dev 環境未啟動），僅依原始碼＋知識庫
> （`Ragdoll/.claude/skills/ragdoll-project-knowledge/`）＋E2E Page Object
> （`test/e2e/pages/checkout-page.ts`、`checkout-journey.ts`）。2026-09-08 曾對 dev 環境截圖
> 驗證過版面；本次改寫到的部分驗證狀態一併失效。

## 入口資訊

- 網址：`/checkout`
- 頁面標題：「萬達寵物 POS 應用程式」，頁首品牌列顯示 Logo +「寵物公園」+ 版號
- 主元件：`next/app/checkout/page.tsx`（`CheckoutPage`，2344 行）

**本文件範圍**：`/checkout` 這個路由的**主頁面本身**（版面、銷售員登入、開帳守門、模式切換、
會員區、結帳摘要卡）與**功能選單總覽**。結帳流程的各站（加購與贈品彈窗、促銷結算對話框、
美容模式、未付款銷售、退貨換購、外送匯入等）各自收在 `references/` 底下，見下方
「業務流程索引」。

`/checkout` 同時承載**一般商品**與**美容**兩種模式，兩者共用同一個路由與同一組對話框子系統。

---

## 介面佈局

```
┌─ CheckoutHeader ─────────────────────────────────────────────┐
│ Logo 寵物公園 vX.X.X 檢查更新 │ 連線 發票機 二顯 │ SalerLogin │開錢櫃│功能選單│
├─ ClosingUploadNotice（關帳超過 10 分鐘未送達中台時才出現）─────┤
├─ CheckoutInfoBar ────────────────────────────────────────────┤
│ 門市 機台 銷售人員 通路 帳務日 銷售時間 │ 同步時間▾ 立即同步   │
├──────────────────────────────┬───────────────────────────────┤
│ 左側 flex-1                  │ 右側 w-[320px]                │
│  ItemInput（模式＋條碼／美容）│  MemberLogin（會員卡）        │
│  CartList（商品明細／服務明細）│  InvoiceOptions（發票方式）   │
│                              │───────────────────────────────│
│                              │  CheckoutSummary（固定底部）   │
└──────────────────────────────┴───────────────────────────────┘
```

### 頂欄（`checkout-header.tsx` + `pos-header.tsx`）

| 區域 | 內容 |
|---|---|
| 左側 | Logo +「寵物公園」h1 + `UpdateIndicator` |
| 右側（依序） | `HeaderConnectionIndicator` → `SalerLogin`（**有登出鈕**）→「開錢櫃」→「功能選單」（`PosMenuDrawer`，`disabled={!salerName}`） |

**更新指示器**：版號常駐 `update-current-version`；外層 testid 隨狀態變
`update-indicator-{idle|checking|downloading|ready|error}`。idle 顯示 `update-check-btn`
（aria「檢查更新」）；checking「檢查更新中…」；downloading `update-download-progress`
「下載新版 N%」；ready `update-install-btn`「新版 X 立即更新」；error「更新失敗，稍後再試」。
點 ready badge 開 `update-confirm-dialog`，**有未處理交易時標題改「更新會中斷目前交易」**。

**連線指示器**（`header-connection-indicator.tsx`）：

- 網路：Wifi 綠「已連線」／WifiOff 紅「離線」
- 發票機：Printer 圖示三色（綠＝實際連線、黃＝白名單測試門市顯示「發票機（測試門市）」、
  紅＝未連線）；代理程式在跑時旁掛綠點 `pos-agent-indicator`
- **二顯切換** `customer-display-toggle`（aria「開啟二顯／關閉二顯」，快捷鍵 F9）

**「開錢櫃」按鈕**：`hasCashDrawer` 才顯示（**美容工作台與查價機沒有錢櫃**）；呼叫
`ragdollAPI.devices.invoice.open()`，無裝置機台直接略過。

**關帳尚未送達中台提示列**（`ClosingUploadNotice`）：關帳超過 10 分鐘仍未送達中台時，
Header 下方出現「關帳尚未送達中台」提示列。

### 資訊列（`checkout-info-bar.tsx`）

左→右：門市、機台、銷售人員（未登入顯示 `-`）、通路（`checkout-channel`）、帳務日、
銷售時間（`checkout-sale-time`，空間不足依序省略年→月日）。

右側：

- 「資料同步時間：」**可點開 Popover「更新紀錄」**（`checkout-sync-history-trigger`、
  `checkout-last-sync-at`、`checkout-sync-history-list`），展開時查最近 24 小時同步紀錄，
  每列「時間 › 訊息 ×N」。
- 立即同步：只剩圖示按鈕 `checkout-sync-now`（aria「立即同步／同步中」），同步中 disabled。

### 左側：商品輸入與清單

**`ItemInput`**：

| 元素 | data-testid | 說明 |
|---|---|---|
| 模式下拉 | `mode-dropdown-trigger` | 顯示 icon +「商品」/「美容」 |
| 模式選項 | `mode-option-item`／`mode-option-salon` | 美容離線時 disabled |
| 條碼輸入框（商品模式） | `item-barcode-input` | placeholder「掃描或輸入貨號 / 國際條碼」 |
| 掃描中 | `item-scan-loading` | — |
| 「查詢」按鈕 | （無 testid） | disabled = 未開帳或掃描中 |
| 「外送」按鈕 | `import-delivery-trigger` | 見 `15-delivery-import.md` |
| 「帶入未付款銷售」（美容模式） | `open-unpaid-sales-btn` | 離線 disabled；見 `13-unpaid-sales.md` |
| 「新增/修改服務」（美容模式） | `open-edit-services-btn` | 離線 disabled；見 `11-salon-mode.md` |

美容模式已帶入未付款單時，卡片底部顯示摘要 banner「已帶入服務銷售單 {單號}
（N 隻寵物 / M 項服務）」+「編輯項目」+ X「取消帶入」。

**`CartList`**：

- 標題：商品模式「**商品明細**」（刻意不顯示件數）；美容模式「**服務明細 (N 件)**」。
- 空車提示：商品「尚無商品，請掃描或輸入商品」／美容「尚無服務，請新增美容服務或帶入包月」。
- **未開帳提示**：`reportStatus === 'CLOSED'` 且空車時，改顯示「目前為關帳狀態，如需結帳請先
  完成開帳動作」+ `cart-opening-entry-btn`「立即開帳」。
- 商品列（`CartItemDefault`）：序號或「變價」標籤、貨號【條碼】、名稱（**點名稱開商品資訊
  Dialog**）、數量 `− / 數字 / +`（數字可點開數字鍵盤 `cart-item-amount`）、變價列劃線原價、
  `item-edit-btn`（變價）、`item-remove-btn`、下方「已套用促銷／可能適用促銷 N 組」可展開
  （原單促銷列 `cart-item-snapshot-promotion`）。
- 美容列：「已購包月」區塊 + 依寵物分組（🐾 名稱），每列 `− / 數量 / +`、小計、Info、
  `salon-service-remove-btn`。

> `cart-item-compact.tsx` 存在，但 `CartList` 都未傳 `variant`，結帳頁一律走 default。

### 右側（固定寬 320px）

| 區域 | 內容 |
|---|---|
| 會員卡 | `MemberLogin`，四種狀態，見 `08-member-login.md` |
| 發票方式卡 | `InvoiceOptions`，**四種**：列印發票／手機載具／統一編號／捐贈發票 |
| 結帳摘要卡（固定底部） | `CheckoutSummary`，見 `04-checkout-and-payment.md` |

`MemberLogin` 的 key 隨 `inputResetVersion` 變化，**全部清除／切模式／暫結／復原／關帳清空**
時會整個重掛。

**發票方式卡**：radio `invoice-type-carrier`／`invoice-type-tax-id`／`invoice-type-donate`，
輸入框 `invoice-carrier-input`／`invoice-tax-id-input`／`invoice-donation-input`（最多 7 碼）；
標題列右側顯示目前類型；**再點一次已選中的類型＝切回「列印發票」**（紙本）。

---

## 開帳狀態守門（`guardCheckout`）

`page.tsx:278-295`（舊版寫 `149-165`，已位移）：

- `isCheckoutDisabled = openCloseEntryState.reportStatus !== 'OPENED'`
- `guardCheckout()`：`reportStatus === 'REOPEN'` 時 toast warning「已超過營業時間，請先至
  功能選單重新開帳」；其餘非 `OPENED` 狀態 toast warning「請先至功能選單進行開帳」。

`reportStatus` 由 `calcReportStatus` 算：無未關帳日結單 → `CLOSED`；有且在營業日內 → `OPENED`；
有但跨日 → `REOPEN`。

**呼叫 `guardCheckout` 的位置**：

| 位置 | 行為 |
|---|---|
| `ItemInput`：帶入未付款銷售、新增/修改服務、外送、分批取序號 | 直接擋下 |
| `ItemInput`：條碼提交 | 走 `onBlockedSubmit`，顯示 toast 並**清空輸入、保持 focus** |
| `CartList`：一般／變價／美容的數量增減、直接設量、變價、移除 | 直接擋下。**時價商品列沒有守門**；Info 按鈕不守門 |
| 小計 `handleSubtotalClick` | 第一道 |

> **未開帳不是全頁遮罩**：只有「空車 + `CLOSED`」時購物車區顯示關帳提示與「立即開帳」按鈕。
> `REOPEN` 時空車只顯示一般提示，靠 toast 導向功能選單。另外 `disabled` 會傳給 `ItemInput`
> （查詢鈕 disabled）與 `CheckoutSummary`（小計 disabled）。

---

## 與美容模式的關係

`item-input.tsx` 有模式下拉選單（`mode-dropdown-trigger`，選項 `mode-option-item`「商品」／
`mode-option-salon`「美容」）。

**切換模式會清掉什麼**（`clearCartsForModeSwitch`，`page.tsx:572-605`）：交易邊界、點數折抵
預扣歸還、商品購物車、加購贈品、POS 促銷、發票、POS 折扣碼、會員優惠券、會員點數、點數折現
活動、整單折扣、外送帶入、點加金、換購待機、外送標記、客訂來源單號、快照草稿、台新付款狀態、
美容 services state、輸入框重置（`MemberLogin` 重掛）。

**保留**：**會員（`checkoutMember`）與銷售員（`saler`）**。

> ⚠️ **2026-12-16 更正**：舊版手冊多處寫「切換模式會清空購物車**與已綁定會員**」，
> 實際只清購物車，會員與銷售員都保留。要連會員一起清只能按「全部清除」
> （`resetCheckoutState` = `clearCartsForModeSwitch` + `checkoutMember.clear`）。

**沒有守門、沒有二次確認**：模式切換不呼叫 `guardCheckout`、不問確認，直接清車。

**離線限制**（`useSalonOnlineGate`，看 `navigator.onLine`）：「美容」選項、兩顆美容按鈕、
美容小計都 disabled；**離線仍可切回商品模式**。

關帳完成（→ `CLOSED`）會自動清空整車（`useClearCartOnRegisterClose`）。

美容模式的完整操作見 `11-salon-mode.md` 與 `12-salon-promotion-summary-dialog.md`。

---

## 功能選單（`PosMenuDrawer`）

觸發按鈕：頂欄「功能選單」（`pos-menu-btn`），未登入銷售員時 `disabled`。開啟後是右側滑出的
Drawer，標題「功能選單」，依「商品」（`menu-tab-item`）／「美容」（`menu-tab-salon`）分頁呈現。
預設分頁對應目前的結帳模式，但可在 Drawer 內自由切換分頁瀏覽，**不影響實際結帳模式**；
每次開啟重算 `calcReportStatus`。

完整按鈕清單見 `05-pos-menu-drawer-overview.md`。

---

## 業務流程索引

### 主頁面操作

| 流程 | 參考檔案 |
|------|---------|
| 開機與銷售員登入／登出 | `references/01-boot-up-and-login.md` |
| 開帳與關帳 | `references/02-open-register.md` |
| 搜尋與加入商品 | `references/03-search-and-add-items.md` |
| 小計與結帳送出（守門鏈） | `references/04-checkout-and-payment.md` |
| 功能選單按鈕總覽 | `references/05-pos-menu-drawer-overview.md` |
| 會員登入與會員權益 | `references/08-member-login.md` |
| 交易暫結與復原 | `references/09-suspend-transaction.md` |
| 商品資訊彈窗、變價與時價定價 | `references/10-item-info-and-price.md` |
| 未付款銷售帶入與取消 | `references/13-unpaid-sales.md` |

### 結帳流程（小計之後）

| 流程 | 參考檔案 |
|------|---------|
| 加購與贈品彈窗（商品模式） | `references/06-addon-gift-dialog.md` |
| 促銷結算對話框（商品模式）→ `/summary` | `references/07-promotion-summary-dialog.md` |
| 美容模式結帳（模式差異、新增/修改服務、小計守門） | `references/11-salon-mode.md` |
| 美容促銷結算對話框 → `/salon-summary` | `references/12-salon-promotion-summary-dialog.md` |

### 其他對話框子系統

| 流程 | 參考檔案 |
|------|---------|
| 銷售查詢與退換貨 | `references/14-sales-query-and-return.md` |
| 外送匯入與外送相關檢查 | `references/15-delivery-import.md` |
| 報表、專櫃、客訂、截角、分批取等 | `references/16-other-dialogs.md` |

### 下一站

| 流程 | 參考檔案 |
|------|---------|
| 付款頁（商品模式） | `entries/summary/AGENT.md` |
| 美容付款頁 | `entries/salon-summary/AGENT.md` |

---

## 掛在 Header 的其他元件

- **`UnfinishedReturnGuard`**：銷售員已登入且已開帳時，自動打開本機**退到一半的退貨單**
  （見 `14-sales-query-and-return.md`）。
- **`ClosingUploadNotice`**：見上方頂欄。

---

## 與 `ragdoll-project-knowledge` 的分工

本文件只記錄操作路徑與畫面結構。業務規則與限制（如截角兌換的完整守門邏輯、開帳時「卡帳」
偵測與處理流程、折扣管線 10 個計算器的順序等）的權威來源是同專案的
`ragdoll-project-knowledge` skill（`Ragdoll/.claude/skills/ragdoll-project-knowledge/references/`），
本文件不重複維護規則細節，只在必要處連結過去。

---

## 重要限制（2026-12-16 核對）

- 未開帳（`reportStatus !== 'OPENED'`）時無法掃描、變更數量、移除、變價、小計，也開不了
  帶入未付款銷售、新增/修改服務、外送。**時價商品列與 Info 按鈕例外**（沒有守門）。
- 客訂功能需先登入銷售員。
- 截角兌換需先登入正式會員 + 已開帳。
- 切換商品/美容模式**清空購物車但保留會員與銷售員**；要連會員一起清用「全部清除」。
- 「活動列表」「工單列表」目前僅顯示「{名稱} 功能開發中」提示，尚未有實際功能。
- 功能選單在未登入銷售員時整個 disabled。
- 美容工作台與查價機**沒有錢櫃**，頂欄不顯示「開錢櫃」按鈕。