# 美容模式結帳（`/checkout` 的美容模式）

> 來源：原始碼（`next/app/checkout/page.tsx` 的 `handleModeSwitch`／`handleSalonSubtotalClick`、
> `components/item-input.tsx`、`cart-list.tsx`、`components/edit-services-dialog/`、
> `helpers/salon-subtotal-flow.ts`、`next/lib/salon/pre-checkout-checks.ts`、
> `next/lib/salon/gate/use-salon-online-gate.ts`）
> + 知識庫（`modules/salon.md`、`modules/salon-subtotal-and-precheck.md`）
> + E2E Page Object（`test/e2e/pages/checkout-page.ts` 的 `switchToSalonMode`／
> `openEditServicesDialog`／`addSalonServiceItem`／`openUsePackageDialog`、
> `use-package-dialog.ts`）與 `test/e2e/9-salon/`。
>
> ⚠️ **2026-12-16 撰寫，僅依原始碼＋知識庫＋E2E Page Object，未經 runtime 驗證**。

## 適用情境

`/checkout` 承載兩種模式。切到「美容」模式後，左側的條碼輸入列整列換成兩顆按鈕，
清單從「商品明細」變成「服務明細」，小計走完全不同的守門與促銷計算。

## 模式切換

| 項目 | 行為 |
|---|---|
| 下拉 | `mode-dropdown-trigger`，選項 `mode-option-item`「商品」／`mode-option-salon`「美容」 |
| 離線 | 「美容」選項 disabled；**離線仍可切回商品模式** |
| 清掉 | 交易邊界、點數折抵預扣歸還、商品購物車、加購贈品、POS 促銷、發票、折扣碼、會員優惠券、會員點數、點數折現活動、整單折扣、外送帶入、點加金、換購待機、外送標記、客訂來源單號、快照草稿、台新付款狀態、美容 services state、輸入框重置 |
| **保留** | **會員（`checkoutMember`）與銷售員（`saler`）** |
| 守門 | **沒有**——不呼叫 `guardCheckout`、不二次確認，直接清車 |

> ⚠️ **2026-12-16 更正**：舊版手冊多處寫「切換模式會清空購物車**與已綁定會員**」。
> `clearCartsForModeSwitch` 的註解明言「切商品/美容模式時 MUST 保留已綁定的會員」，
> 不含 `checkoutMember.clear`。要連會員一起清只能按「全部清除」。

## 左側畫面差異

### 輸入卡

| 模式 | 內容 |
|---|---|
| 商品 | 條碼框 `item-barcode-input` +「查詢」+「外送」`import-delivery-trigger` |
| 美容 | 「帶入未付款銷售」`open-unpaid-sales-btn` +「新增/修改服務」`open-edit-services-btn`（兩者離線 disabled） |

**已帶入未付款單時**，卡片底部多一條 banner：「已帶入服務銷售單 {單號}（N 隻寵物 / M 項服務）」
+「編輯項目」+ 取消帶入 X 鈕（sr-only「取消帶入」）。

> 「新增/修改服務」的前置檢查：開帳（`onBlockedSubmit`）→ 會員（未綁定或暫存會員時
> toast「請先登入會員」）。

### 清單

- 標題「**服務明細 (N 件)**」（商品模式是「商品明細」，刻意不顯示件數）。
- 空狀態「尚無服務，請新增美容服務或帶入包月」。
- 未開帳時兩模式都顯示「立即開帳」`cart-opening-entry-btn`。
- 「**已購包月**」區（`monthCards`，唯讀列）。
- 依寵物分組「🐾 {寵物名}」，每列：名稱、`{編號} · ${單價} × {數量}`、−/＋ stepper
  （− 在 `amount <= 0.5` 時 disabled）、小計、刪除 `salon-service-remove-btn`。
  數量變更被擋時 toast 原因。

## 右側差異

兩模式相同（`MemberLogin` + `InvoiceOptions` + `CheckoutSummary`），但結帳摘要卡有兩處不同：

- 美容模式**不顯示「檢查數量」欄**（`showQtyCheck` 排除 salon）。
- 小計按鈕走 `onSalonSubtotal`，disabled 只看 `!online || isSalonSubtotalLoading`
  （商品模式是 `isLoading || 未開帳 || 檢查數量鎖定`）。

---

## 新增／修改服務對話框（`edit-services-dialog`）

### 進入

`open-edit-services-btn`「新增/修改服務」，或帶入摘要 banner 的「編輯項目」。
標題「**編輯美容項目**」，帶入單時另顯示 `(單號)`。開啟時預載美容服務料件主檔。

### 版面：三欄

| 欄 | 容器 testid | 內容 |
|---|---|---|
| 左 | `pet-list-pane` | 寵物清單（標題「寵物 (N)」+「新增」`add-pet-btn`） |
| 中 | `service-list-pane` | 作用中寵物的服務清單 |
| 右 | `category-menu-pane` | 服務類型分類選單 |

### 頂部工具列（`salon-schedule-toolbar`）

- 「**排定時間**」`salon-scheduled-datetime-btn`（格式 `YYYY/MM/DD HH:mm`）開 Popover
  `salon-scheduled-datetime-picker`（日曆 + 時／分 Select）；「現在」清除該寵物登錄。
  **每寵物一筆，未設定＝當下**。
- **帶入 UNPAID 單時整個排定時間區塊隱藏**（`hideSchedule`）。
- 「**帶入歷史消費**」`salon-import-history-btn`。
- 無作用中寵物時，排定時間與帶入歷史消費皆停用。

### Footer

左「已選 N 項，總計 $M」；右「取消」與「**加入購物車並結束**」——
**兩者都只關閉 Dialog**，購物車由各表單即時同步（不是按了才加入）。無 testid。

### 右欄：分類選單

標題「服務類型」。最上方是獨立的 amber 色「**使用包月**」按鈕，其下依序：
包月、單次洗澡、單次美容、接送、加值、單項、加減項、住宿、安親。
每列右側為作用中寵物在該分類的計數 badge。

點擊分流：

| 條件 | 行為 |
|---|---|
| `activePetName == null` | toast「請先設定飼主寵物」 |
| 「使用包月」 | 開 `use-package-dialog` |
| 其他分類 | 開 `category-picker-dialog` |

> **永不 in-place 切換中欄**——中欄永遠是作用中寵物的服務清單。

### 分類選擇子 Dialog（`category-picker-dialog`）

標題「選擇「{分類}」服務」+「加入至 {寵物}」。

| 欄位 | 說明 |
|---|---|
| 服務編號 | 包月時為「包月服務編號」 |
| 服務名稱 | 包月時為「包月服務名稱 / 使用次數」 |
| 數量 | `qty-input-{編號}`，安親 step 0.5、其餘 1 |
| 售價區間 / 售價 | `price-input-{編號}` |
| 備註 / 收費原因 | `note-input-{編號}`，**`maxLength = 1000`**（RD-8744）。加減項 placeholder「備註 / 收費原因（**必填**）」、其餘「（選填）」 |
| 加入 | `add-btn-{編號}` |

住宿／安親另有 `start-input-{編號}`、`end-input-{編號}`（datetime-local，與數量雙向連動）。

**初值**：售價 =（min + max）/ 2、數量 1、起始時間 = 排定日期當天目前時刻的下一整點
（23 時夾住）、結束 = 起始 + 1。

每列 `picker-row-{料件編號}`。「加入」成功 toast「已加入 {名稱}」並清空該列；失敗 toast
警告保留輸入。任一列加入中整表加入鈕停用。底部「完成」關閉。

無可選項目顯示「此分類目前無可選服務項目」。

**料件過濾**：生效窗 →（BUY_PACKAGE）門市販售群組 → 寵物分類 → 物種。

> **RD-8760**：BUY_PACKAGE 每次開啟重載包月主檔；有設 `storeGroups` 的方案須通過
> `isPackageSellableInStore` 才顯示，**讀取失敗／缺值一律保守隱藏（fail-closed）**。

### 左欄：寵物清單

- 已綁定會員／員工時，Popover `pet-picker-popover` **掛載即自動展開並載入**；未綁定不自動展開。
- Popover 上區塊「選擇飼主寵物」，狀態分流：「載入寵物中…」／「請先選擇會員後再新增寵物」／
  連線不穩「目前連線不穩定，暫時無法載入飼主寵物，請稍後再試」／「載入寵物失敗，請稍後再試」
  +「重新載入」／「飼主無其他可加入寵物」。
- 每列 `pet-option-row`：頭像鈕 `pet-option-toggle-{編號}` 展開／收合資訊面板
  `pet-option-panel-{編號}`；主鈕 `pet-option-{編號}`（aria「加入 {名稱}」）點擊即加入。
- 下區塊「新增寵物」摺疊表單（沿用 `add-pet-form`，**員工不允許**，顯示「尚未綁定飼主，
  無法建立寵物」）；新增成功後自動加入本次結帳。
- 已加入寵物卡 `pet-card-{編號}`：右上角項數 badge、頭像鈕 `pet-avatar-btn-{編號}`
  （開寵物明細，**不切換作用中**）、名稱／品種、「小計 $N」、移除鈕（sr-only「移除寵物」）；
  **點卡切換作用中寵物**。

**寵物明細**（`pet-detail-dialog`）：容器 `pet-detail-dialog`，欄位 `pet-detail-fields`：
種類／品種／性別／年齡／飼養狀態／出生/領養／紙本月卡／本次服務（`N 項・$M`），
下方「寵物標籤（N）」或「無寵物標籤」，右下「關閉」。

### 中欄：服務清單

標題「{寵物} 的服務清單 · {品種}」+ 右側「小計 $N」。

空狀態：有寵物「尚無服務項目，請於右側選擇服務類型新增」／無寵物「請先於左側選擇寵物」。

表格欄：服務編號／服務名稱（含分類 badge、備註副標）／售價／數量／小計／刪除鈕（sr-only「刪除」）。

> **RD-8744**：備註副標以 `whitespace-normal` + `wrap-anywhere` 覆寫 TableCell 的 nowrap，
> 長備註可換行不撐寬整列。

---

## 使用包月（`use-package-dialog`）

標題「使用包月服務」+「加入至 {寵物}」。

表格欄：勾選／銷售編號／流水號／指定寵物（無寵物顯示「不限」）／包月服務名稱／
剩餘次數（`剩/總`）／狀態／購買包月門市／展開。

狀態徽章：「未付款」／「已付款」；未付款且被其他單用過再加「**已使用，需先付款**」。

**展開列**（點列切換）：多筆未使用時標題「請選擇這次要使用的服務項目」，逐筆 checkbox
`month-card-unused-item`；已使用／已預約為停用 `month-card-locked-item`，括號提示
「使用時間：YYYY-MM-DD HH:mm」或「兌換紀錄已成功送出，請稍候再查看確認」。

底部「已選 N 組」+「取消」+「**使用選取的包月**」`use-selected-packages-btn`
（未選或處理中 disabled）。

**送出守門**：

| 情境 | toast |
|---|---|
| 未付款卡被其他單用過 | 「使用未付款的包月服務時僅能使用一筆，請將購買此包月服務的銷售進行付款」 |
| 勾了卡但沒展開勾項目 | 「此包月含多筆未使用項目，請先展開勾選這次要使用的項目」 |

逐筆加入，任一筆失敗即中止、已加入者保留。

**空狀態與失敗**：「載入包月服務中…」／連線不穩「目前連線不穩定，暫時無法查詢可使用的包月，
請稍後再試」+ 重新整理／其他失敗 `use-package-load-failed` +「重新整理」／
「會員沒有此門市可使用的包月服務」／「無法確認目前門市，暫時無法列出可使用的包月，
請重新整理或聯絡資訊人員」。

**可用月卡過濾**：即時查中台該會員名下 `PAID / PARTIAL_REFUND / UNPAID` 的
`BUY_PACKAGE_SERVICE_ITEM` 單 + 帶入單自身月卡；去重、未退貨、有剩餘次數、寵物分類符合。
**門市過濾**：本店購買一律列出，他店月卡須方案 `useStoreGroups` 且本機 `pos_store_group`
有「單一群組」同時含購買門市與目前門市；取不到目前門市時全部不列。

---

## 帶入歷史消費（`history-sales-dialog`）

**進入守門**：無會員 →「請先選擇會員」；無作用中寵物 →「請先選擇寵物」；
離線 →「目前為離線狀態，無法查詢歷史消費」；網路狀態查詢失敗 →「無法確認網路狀態，請稍後再試」。

標題「帶入歷史消費」+ 寵物名 `history-sales-pet`。範圍：**近 2 年 1 個月**、
`PAID`／`REFUND`／`PARTIAL_REFUND`、**只列作用中寵物**。

每張單一組 `history-sale-group`：表頭寵物 + 單號 + 發票號碼／銷售狀態（已付款／已退款／
部分退款）／門市／銷售建立時間／銷售付款時間；表格欄：勾選／服務編號／服務名稱／類型／
售價／數量／小計／排定時間。列 `history-sale-row` 點擊或 checkbox 勾選。

**不可勾選原因**（灰掉、name 下方顯示、title 提示）：

| 原因 |
|---|
| 使用包月項目，請由「使用包月」加入 |
| 本地查無此服務料件，無法帶入 |
| 住宿 / 安親需設定起訖時間，請由分類加入 |
| 本地查無此包月服務，無法帶入 |
| 本門市不可販售此包月方案，無法帶入（**RD-8760**，fail-closed） |

底部「已選 N 項」+「取消」+「**加入服務清單**」`history-import-btn`（未選或匯入中 disabled）。
成功 toast「已加入 N 項服務」並關閉；失敗整批不加入、toast 保留。無資料顯示
「{寵物} 查無歷史服務紀錄」。

---

## 美容小計流程

### 入口

小計按鈕 `subtotal-btn` 在美容模式改呼叫 `onSalonSubtotal` → `handleSalonSubtotalClick`
→ `runSalonSubtotalFlow`。整段流程期間按鈕停用、文字「資料處理中...」。

### `runSalonSubtotalFlow` 順序鏈

1. **`subtotal()` 前置檢查**：回傳 `{ok:false}` 時**直接早退**——不重算、不重載優惠券、
   不开 Dialog。
2. **是否重算**：`isUnpaidSaleModified !== false` 時（`null` = 全新購物車、`true` = 帶入已改
   或一般流程）依序 `resetPointDiscountForSubtotal()` → `calcBestPromotion()`。
   `=== false`（帶入未付款單且未修改）時**跳過重算**，保留原單金額。
3. **開 Dialog 前並行兩件事**：`updateAvailableSalonCoupons()`（重算本銷售可用會員優惠券清單；
   未綁定／暫存會員清空、查詢失敗 fail-safe 清空不拋出）+ `prepareMemberPointsForSummary()`
   （重查剩餘點數 + 靜默重載點數折現設定，各自失敗只記錄、不擋小計）。
4. **`openDialog()`** → 開啟美容結帳優惠彙整對話框（見 `12-salon-promotion-summary-dialog.md`）。

### 9 項前置檢查（`runSalonSubtotalChecks`）

| # | 錯誤碼 | 條件 | 訊息 |
|---|---|---|---|
| 1 | `MACHINE_MODE_PRICE_ONLY_DISABLED` | `machineMode === 'PRICE_ONLY'` | 此機台為純看價模式，無法進行結帳 |
| 2 | `NO_OPENING_REPORT` | 未開帳 | 尚未開帳，請先至功能選單開帳 |
| 3 | `CROSS_DAY` | 超過營業日起點 24 小時 | 已超過營業日，請先關帳後重新開帳 |
| 4 | `EMPTY_CART` | `cart` 與 `monthCards` 皆空 | 購物車為空，請先加入服務項目 |
| 5 | `INVOICE_DEVICE_NOT_READY` | 發票機未連線且**非** SALON_WORKBENCH | 發票機尚未連線，請確認發票機狀態 |
| 6 | `USE_PACKAGE_UNPAID_ALREADY_USED` | 未付款包月月卡已被用過一次 | 使用未付款的包月服務時僅能使用一筆，請將購買此包月服務的銷售進行付款 |
| 7 | `USE_PACKAGE_STORE_NOT_ALLOWED` | 跨店使用包月門市群組不符 | 此包月卡購買門市不可於本門市使用，請確認方案使用門市群組設定 |
| 8 | `BUY_PACKAGE_STORE_NOT_ALLOWED` | 購買包月未開放本門市販售 | 此包月方案未開放於本門市販售，請確認方案門市群組設定 |
| 9 | `PACKAGE_MIX_WITH_NORMAL` | 有 BUY_PACKAGE 且同時有非加減項／其他項目 | 購買包月服務的銷售不能有除了加減項、其他以外的服務項目 |

**不通過時**：寫入 `state.preCheckErrors`，**逐條 toast**（`kind:'business'`，scope
`salon.subtotal`），回 `{ok:false}`，**不呼叫促銷計算**。

全過 → 呼叫 Worker 算最佳促銷寫入 `bestPromotions`。有次數上限的促銷查不到使用次數時
**小計照常**，另提示「目前連線不穩定，有次數上限的促銷暫時無法套用，其餘照常結帳；
恢復連線後重新按小計即可」。Worker 拋錯時提示並回 `ok:false`。

> **美容工作臺（SALON_WORKBENCH）不在小計擋**：它無收銀與發票裝置，但小計、瀏覽促銷、
> 建立未付款單（後付款）都應正常運作。此限制延後到「確認結帳」才擋
> （見 `12-salon-promotion-summary-dialog.md`）。發票機連線檢查對 SALON_WORKBENCH **豁免**
> （RD-8175）；**裝置代理程式確定未執行時也放行**（RD-8347，載具 + 現金不需要發票機）。

### 帶入未付款單後的小計

`UnpaidSalesDialog` 的「帶入」走同一條 `handleSalonSubtotalClick`；若 pre-check 未過
（Dialog 沒開），**整組清空（`resetAfterPayLater`）並重開未付款單清單**。

### 離線閘門（`useSalonOnlineGate`）

訊號源為 `navigator.onLine` + `online`／`offline` DOM 事件，**純 UI hint** 用來 disable 按鈕。

使用處：模式下拉的「美容」選項、「帶入未付款銷售」、「新增/修改服務」、小計按鈕。

store 端 `fetchUnpaidSales`／`cancelUnpaidSale`／`importFromUnpaidSale`／`payLater`
四支 action 的進入點另跑 `await ragdollAPI.isOnline()` **二次確認**。

---

## 美容模式與商品模式差異總表

| 面向 | 商品模式 | 美容模式 |
|---|---|---|
| 輸入列 | 條碼框 + 查詢 + 外送 | 帶入未付款銷售 + 新增/修改服務（+ 帶入 banner） |
| 分批取兌換 | MAPE 條碼可進 | **無入口**（沒有條碼框） |
| 清單 | 商品明細 | 服務明細（已購包月 + 依寵物分組） |
| 檢查數量欄 | 顯示（非外送帶入、非門市關閉區間） | **不顯示** |
| 小計 disabled | loading／未開帳／檢查數量鎖定 | 離線／美容小計 loading |
| 小計守門 | 開帳 → 銷售員 → 有商品 → 發票 → 購物袋 → 檢查數量 | **9 項 pre-check** |
| 小計後 | 加購／贈品彈窗 → 促銷結算對話框 | **直接開美容結帳優惠彙整對話框** |
| 促銷對話框 | 左「商品與促銷」右「優惠與折抵」 | 左「寵物與促銷」右「優惠與折抵」，另有未解決促銷警告、點數禮物卡區 |
| 後付款 | 在 `/summary` 付款頁 | **在促銷對話框內**（鎖定匯入單不顯示） |
| 確認結帳導頁 | `/summary` | `/salon-summary` |
| 付款頁返回 | 回 `/checkout`，保留購物車 | 一般路徑同商品；**鎖定匯入單整組清空並重開未付款單清單** |
| 點數禮物卡入口 disabled | 無可用點數 | 未綁會員／員購 |
| 點數折抵離線 | 離線 placeholder | 離線 **disabled** |

## 注意事項

- 「加入購物車並結束」與「取消」**都只關閉 Dialog**——服務項目是在分類子 Dialog 按「加入」
  時就即時同步進購物車的，不是按 footer 才加入。
- 分類選單**永不 in-place 切換中欄**，一律開子 Dialog。
- 住宿／安親的起訖時間與數量**雙向連動**，改一邊另一邊跟著走。
- 安親的數量可以是小數（step 0.5），其餘類型必須為整數。
- 帶入歷史消費**只列作用中寵物**，且包月與住宿／安親項目不可帶入（要由分類或使用包月加入）。
- 使用包月的「使用包月」按鈕名稱含計數 badge，E2E 定位時**不可用 exact 比對**。