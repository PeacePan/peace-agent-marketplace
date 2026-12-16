# 美容結帳優惠彙整對話框（美容模式）

> 來源：原始碼（`next/app/checkout/components/salon-promotion-summary-dialog/`、
> `next/app/checkout/page.tsx` 的 `handleSalonConfirm`／`handleSalonPayLater`、
> `components/salon-gift-card-redemption-dialog/`）
> + 知識庫（`modules/salon-summary-and-validators.md`、`modules/salon-unpaid-sale-import.md`、
> `modules/deposit-point.md`）
> + E2E Page Object（`test/e2e/pages/salon-promotion-summary-dialog.ts`）與
> `test/e2e/9-salon/salon-promotion-summary-dialog.spec.ts`、`salon-payment-complete.spec.ts`。
>
> ⚠️ **2026-12-16 撰寫，僅依原始碼＋知識庫＋E2E Page Object，未經 runtime 驗證**。
> 2026-09-30 曾 runtime 驗證過「小計 → 本對話框 → 確認結帳 → 進入付款頁」的主線。

## 適用情境

美容模式按「小計」、9 項前置檢查全過之後開啟，是進入 `/salon-summary` 付款頁的**最後一站**。
操作員在此檢視各寵物的促銷套用結果，調整會員優惠券、點數折抵、禮物卡與折扣碼，最後按
「確認結帳」導頁，或按「後付款」建立一張未付款服務銷售單。

UI 結構對照商品側的促銷結算對話框（`07-promotion-summary-dialog.md`），但右欄多一個
「點數禮物卡」區，且 footer 多一顆「後付款」。

## 版面

`data-testid="salon-promotion-summary-dialog"`，標題「**美容結帳優惠彙整**」。

| 區域 | 內容 |
|---|---|
| 左欄「**寵物與促銷**」（flex-1，可捲） | `salon-pet-summary`，依寵物分組展示服務項目與套用的促銷 |
| 右欄「**優惠與折抵**」（`w-80`，可捲） | 由上到下：未解決促銷警告（有問題時才出現）→ 會員優惠券 → 分隔線 → 會員點數 → 點數禮物卡 → 分隔線 → 折扣碼 |
| Footer | 小計｜促銷｜折扣碼｜會員優惠券｜會員點數｜**應付金額** +「後付款」「確認結帳」 |

### 左欄「寵物與促銷」

- 容器 `salon-pet-summary`；空時顯示「**尚未加入服務項目**」。
- **依寵物分組**（保留加入順序），每組一卡：寵物顯示名 → 逐列「`名稱 × 數量`」+ 小計 →
  該寵物命中促銷時下方列「促銷顯示名」+ `-$折抵`。
- 資料來源：美容主 store 的 `cart`（服務項目）+ `monthCards`（購買包月）；
  促銷讀 `bestPromotions[petName]`。

### Footer

| 元素 | data-testid |
|---|---|
| 小計 | `salon-summary-subtotal` |
| 促銷 badge | `salon-summary-promotion-discount` |
| 折扣碼 badge | `salon-summary-coupon-discount` |
| 會員優惠券 badge | `salon-summary-pet-park-coupon-discount` |
| 會員點數 badge | `salon-summary-point-discount` |
| 應付金額 | `salon-summary-total` |
| 「後付款」按鈕 | `salon-promotion-summary-pay-later-btn` |
| 「確認結帳」按鈕 | `salon-promotion-summary-confirm-btn` |

- badge 金額 > 0 顯示 `-$金額`，否則顯示 `-`。
- **「後付款」僅在 `importedSnapshot === null` 時顯示**——鎖定匯入單不顯示後付款。
- 兩顆按鈕共用同一把 `isSubmittingRef` 互斥鎖：其中一顆處理中，兩顆都停用，避免連點重複建單。

## 右欄「優惠與折抵」各區

### 1. 未解決促銷警告（`unresolved-promotion-alert`）

**僅在 `unresolvedPromotionLines` 非空時出現**，destructive 色調掛在右欄最上方。

- 標題：「以下{折扣碼／優惠券／促銷}已失效，請移除後才能繼續結帳」（依失效項目類型組字）。
- 每列：名稱 + 徽章「已失效」+「移除」按鈕 `salon-unresolved-promotion-remove-btn`。

> 非空時「確認結帳」與「後付款」**都直接擋單**，提示「有 N 筆促銷已無法驗證，請先移除後再試」。
> 這是帶入未付款單時，鎖存的折扣碼／優惠券查無對應主檔的情況。

### 2. 會員優惠券（`pet-park-coupon-section`）

| 元素 | data-testid | 說明 |
|---|---|---|
| 容器 | `salon-pet-park-coupon-section` | 未綁定會員時顯示「請先綁定會員」 |
| 「優惠券 (N)」按鈕 | `salon-coupon-list-btn` | **僅 `availableSalonCoupons.length > 0` 時顯示** |
| 券號輸入框 | `salon-pet-park-coupon-serial-input` | placeholder「請刷入或輸入優惠券券號」，Enter 觸發驗證 |
| 「驗證」按鈕 | `salon-pet-park-coupon-verify-btn` | 輸入為空或驗證執行中 disabled |
| 已套用卡片「取消」 | `salon-pet-park-coupon-cancel-btn` | 無已套用券時顯示「尚未套用會員優惠券」 |

查無券號顯示本地錯誤「找不到此優惠券券號」；找到後交由 store 驗證，週期／門檻／互斥／
filter 由 store 判斷、失敗由 store toast。

**優惠券列表彈窗**（`salon-coupon-list-dialog`）：標題「**會員優惠券列表**」，分
「本銷售適用 N 張」與「本銷售不適用 N 張」兩段；全部券為空顯示「無可用優惠券」。
每項 `salon-coupon-list-item`：名稱、不適用原因徽章、有效期限、`折 $N` 徽章。

不適用原因文字：「需含{指定服務或包月服務／指定服務／指定包月服務}且消費滿$N」／
「需含…」／「消費滿$N可用」／「不可使用」。

> ⚠️ **列表卡片純展示、不可點擊套用**，套用一律走券號輸入框（與商品側相同）。

外層包 `AsyncBoundary`：載入顯示「載入會員優惠券中…」、錯誤顯示「無法載入會員優惠券，
請重新綁定會員」。

### 3. 會員點數（`point-discount-section`）

| 元素 | data-testid | 說明 |
|---|---|---|
| 容器 | `salon-point-discount-section` | 標題「會員點數」 |
| 「點數歷程」 | `salon-point-history-btn` | 非 WonderPet 正式會員、剩餘點數 0 或離線時 disabled |
| 「禮物卡兌換」 | `salon-gift-card-btn` | 未綁定會員「請先綁定會員」、員購「員購不可使用點數禮物卡」 |
| 已套用清除鍵 | `salon-point-discount-clear-btn` | 卡片「會員點數折抵」+ `-$金額` |
| 載入失敗 | `salon-point-discount-unavailable` | 連線類顯示灰色「連線不穩定」、其他顯示紅字「載入失敗：…」，**不顯示輸入列** |
| 可用點數 | `salon-point-discount-available` | 「可用 N 點（可折 $M）」 |
| 折抵金額輸入框 | `salon-point-discount-input` | number；placeholder 線上「輸入折抵金額」／離線「離線時無法使用點數折抵」 |
| 「套用」按鈕 | `salon-point-discount-apply-btn` | 執行中、輸入空、**離線**時 disabled |

- 非正整數不送出。上限由 store 依 `subtotal − 折扣碼 − 會員優惠券` clamp。
- **美容側離線時整個輸入列 disabled**（商品側只是換 placeholder）。

### 4. 點數禮物卡（`salon-deposit-point-section`）

標題「**點數禮物卡**」；`pointCards` 為空時**不渲染**。

每張卡 `salon-deposit-point-card`：名稱 + 卡號 + 徽章「已存入 N 點」或「待結帳 N 點」。
**只有「待結帳」的卡有移除鍵** `salon-deposit-point-remove-btn`；已存入不渲染移除鍵。

#### 禮物卡兌換（`salon-gift-card-redemption-dialog`）

從「禮物卡兌換」`salon-gift-card-btn` 開啟。標題「禮物卡兌換」，說明「輸入禮物卡序號驗證後
存入點數」。

| 元素 | data-testid |
|---|---|
| 員購提示 | `salon-gift-card-user-hint`「員購不可使用點數禮物卡」（並禁用整個流程） |
| 序號輸入框 | `salon-gift-card-serial-input`（placeholder「請輸入或刷入序號」，Enter 驗證，變動清空驗證結果） |
| 「驗證」 | `salon-gift-card-verify-btn` |
| 有效結果卡 | `salon-gift-card-valid-card`（活動名 +「有效」徽章 + 有效期 + 描述 +「兌換完成將立即加入 N 點」或「兌換後結帳完成將加入 N 點」） |
| 無效結果卡 | `salon-gift-card-invalid-card`（「無效」徽章 +「無效原因：」） |
| 「確認兌換」 | `salon-gift-card-confirm-btn`（未驗證、無效、員購、兌換中時 disabled） |

空序號 →「請輸入序號」。成功直接關閉；失敗 toast 保留。滿額門檻以 `summary.total` 判定。

> 商品側的同一個功能在 `promotion-summary-dialog` 右欄，testid 前綴**沒有 `salon-`**
> （`gift-card-serial-input`／`gift-card-verify-btn`／`gift-card-confirm-btn`），
> 且**無員購禁用**。

### 5. 折扣碼（`salon-coupon-section`）

| 元素 | data-testid |
|---|---|
| 容器 | `salon-coupon-section`（標題「折扣碼」） |
| 輸入框 | `salon-coupon-input`（placeholder「輸入折扣碼」，Enter 送出） |
| 「加入」按鈕 | `salon-coupon-apply-btn`（`applyByCode` 執行中或輸入空時 disabled） |
| 已加入卡片移除鍵 | `salon-coupon-remove-btn`（卡片顯示活動名稱 +「折扣碼 {code}」+ `-$折抵`） |

失敗（查無／過期／未達門檻）toast warning；成功清空輸入框並 `markUnpaidSaleModified` + 重算。

---

## 「確認結帳」導頁守門（`handleSalonConfirm`）

依序執行，**任一層 non-ok 即提示並回 `{ok:false}`，Dialog 保持開啟**：

| 順序 | 檢查 | 不通過時的提示 |
|---|---|---|
| 0 | 發票格式守門 `canCheckoutInvoice`（留空放行，格式錯誤才擋） | 該欄位的格式錯誤說明 |
| 0b | 發票配號足夠檢查 | 「該機台可用發票號碼已用盡，請聯繫財務調整配號區間」 |
| 1 | **機台模式**：SALON_WORKBENCH 且 total > 0 | 「美容工作臺模式無法直接完成付款，請改用「後付款」」 |
| 2 | **整單結構性檢核** `validateForCommit` | **逐條提示**（見下） |
| 3 | 未解決促銷警告非空 | 「有 N 筆促銷已無法驗證，請先移除後再試」 |
| 4 | `isUnpaidSaleModified === true` → 先 `calcBestPromotion()` | — |
| 5 | `validateServiceItemList`（折扣碼／會員優惠券／點數禮物卡／包月混單 4 區段） | 顯示對應原因 |
| 6 | `validateLockedPromotionAvailability`（**鎖定匯入單專屬**，重查鎖存的點數／優惠券／折扣碼額度） | 顯示對應原因 |
| 7 | `validateImportedSaleStillUnpaid`（帶入單再確認原單未被取消／結帳） | 顯示對應原因 |
| 8 | `reserveMonthCardUsages()` 包月使用預約 | 「包月服務預約失敗，請稍後再試」 |
| 9 | `ensureSessionSaleName()` 取預產銷售單編號 | 取不到只略過快照，不擋 |
| 10 | **點數折抵即時核銷**（`summary.pointDiscount > 0` 時） | 折現設定失效 →「會員點數折抵活動設定已失效，請先移除點數折抵後再試」；核銷失敗先歸還月卡預約，離線／網路層失敗 →「目前無網路連線，含點數折抵的結帳無法完成，請先移除點數折抵或稍後再試」 |
| 11 | 擷取交易快照 → 鎖定促銷重算 → **`router.push('/salon-summary')`** | 快照失敗不擋 |

任何例外：歸還月卡預約、提示、回 `{ok:false}`。

### 整單結構性檢核的訊息清單（`validateForCommit`）

加減項需填寫備註欄位／安親時數必須介於 1 到 24 小時之間／購買包月服務的銷售不能有除了加減項、
其他以外的服務項目／購物車已使用包月服務，無法同時購買包月服務／員工無法進行包月，請重新選擇
服務／`{寵物} 目前於此門市的可用包月服務有 N 組，加上目前購買 M 組，大於 15 組，無法購買，
請調整購買數量`／`寵物 X 無法只購買加減項，須包含其他單次項目或者使用包月服務項目`／
`寵物 X 購買服務總金額為 N 元，請重新調整品項金額`／必須設定價格／金額超過價格區間，請輸入
價格區間內的金額／必須設定數量／只有服務料件類型為安親的數量可以為小數，其餘類型必須為整數／
住宿天數必須介於 1 到 30 天之間／必須選定一個時間區間／結束時間必須晚於起始時間／
使用未付款包月服務的銷售總金額必須為 0，請先移除有價項目或先付款原包月銷售單／
已使用包月細項無法從購物車中變更或移除。

> **每一項錯誤各跳一則**紅色 toast，不是只跳第一則。

---

## 「後付款」（`handleSalonPayLater`）

建立一張**未付款服務銷售單**就結束，**不會進付款頁**。

守門：發票格式 → 未解決促銷警告非空擋單 → `isUnpaidSaleModified === true` 先重算 →
`validateServiceItemList` → `payLater()`（成功後不導頁，`payLater` 內部清空購物車並重置發票）。

> 「後付款」與「確認結帳」**共用同一組 9 項前置檢查**（`runSalonSubtotalChecks`），
> 避免繞過環境檢查直接建立中台單。但「後付款」**刻意不跑機台模式守門**——
> 美容工作臺正是靠它建立未付款單。

---

## 送出中與關閉行為

- **送出中**（`isSubmitting`）：右上 X 隱藏、Esc 與點遮罩外部都被擋。這是刻意設計——
  送出中若被中途關閉，會在非同步 IPC 還沒 resolve 前就先跑放棄分支（清空購物車、解鎖重算），
  等非同步完成後才鎖定 + 導頁，導致帶著已被清空的購物車進入下一頁。
- **確認結帳成功**：導頁 `/salon-summary`，促銷重算被鎖定（避免付款期間金額變動）。
- **非確認方式關閉**（X／Esc／點外部）：解鎖重算；若 `importedSnapshot !== null`
  （鎖定匯入單）視為**放棄結帳**，整組清空並**重開未付款單清單**讓人重選。

## 注意事項

- 左欄「寵物與促銷」是**純展示**，沒有 data-testid 的操作元素（只有外層容器有 testid）。
- 帶入未付款單（鎖定匯入單）時，右欄一樣掛載會員優惠券／折扣碼／點數折抵等互動元件，
  只是初始清單由原單鎖存的明細 seed 好；**服務項目與包月項目本身仍鎖定**（這個 Dialog
  從未提供新增／移除服務項目的入口），**只有促銷細項可再調整**。
- 系統自動套用的 PROMOTION 型明細已在左欄依寵物分組展示，右欄不重複列出。
- 美容付款頁只提供「完成結帳」；「後付款」只存在於本對話框。
- E2E Page Object `salon-promotion-summary-dialog.ts` **未封裝**：優惠券驗證、點數清除、
  禮物卡兌換、未解決促銷移除、footer 金額 badge。手動驗收時這些都要自己定位。