# 促銷結算對話框（商品模式）

> 來源：原始碼（`next/app/checkout/components/promotion-summary-dialog/`、
> `next/app/checkout/page.tsx` 的 `confirmAddonGiftSelection`／`handlePromotionSummaryConfirm`）
> + 知識庫（`references/workflows/checkout-flow.md` Step 5、`modules/discount-pipeline.md`、
> `modules/deposit-point.md`、`modules/point-discount-reservation.md`）
> + E2E Page Object（`test/e2e/pages/promotion-summary-dialog.ts`、`checkout-journey.ts`）。
>
> ⚠️ **2026-12-16 撰寫，僅依原始碼＋知識庫＋E2E Page Object，未經 runtime 驗證**
> （撰寫當下 Ragdoll dev 環境未啟動）。

## 適用情境

商品模式在加購與贈品彈窗按「確認選擇」之後開啟，是進入 `/summary` 付款頁的**最後一站**。
操作員在此檢視商品促銷結果，並套用會員優惠券、點數折抵、禮物卡點數、折扣碼與整單折扣，
最後按「確認結帳」導頁。

## 是否一定會出現

**不一定**。加購與贈品彈窗是小計後固定出現，但促銷結算對話框**依促銷與折抵設定而定**——
沒有出現時直接進入付款頁（見 `test/e2e/pages/checkout-journey.ts` 的 `confirmCheckoutWith`：
`promoDialog.waitForOpen()` 失敗就跳過）。驗收時若發現按完「確認選擇」直接到了付款頁，
不是漏跳，是這個對話框本來就可能不出現。

## 版面

`data-testid="promotion-summary-dialog"`，標題「**本銷售適用促銷結算**」。三塊：

| 區域 | 內容 |
|---|---|
| 左側「商品與促銷」 | 純展示，**無任何 data-testid、無任何操作** |
| 右側「優惠與折抵」（固定寬 320px） | 由上而下：會員優惠券 → 會員點數 → 禮物卡點數 → 折扣碼 → 整單折扣 |
| 底部結算列 | 商品小計｜商品促銷｜優惠券｜整單折扣｜折扣碼｜點數折抵｜**應付金額** +「確認結帳」 |

底部各分項有折抵時顯示紅字 `-$金額`，沒有時顯示 `-`。**整單折扣**是例外：正值顯示紅字
`-$X`，負值（加價）顯示**琥珀色 `+$X`**。應付金額取 `Math.max(0, total)`，最小 $0。

### 左側「商品與促銷」（純展示）

- 無任何促銷 →「此筆銷售單無適用的促銷活動」。
- 每個已套用的商品促銷 → 綠勾 + 活動名稱，逐列「料件編號／商品名稱／$單價 × 數量 = $小計」，
  右側「原 $X」「-X」「促 $X」。已套用的優惠券也用同一張卡片顯示。
- 無促銷的商品 →「其他商品（無促銷）」分組 + 逐列明細 + 右側小計。
- 有套用整單折扣時多一個琥珀色卡片（名稱 + `-X`）。
- 有任一者時多「加購/贈品/點＋金」區：「加購：名稱 × 數量 $金額」「贈品：… [免費]」
  「點＋金：… N點 + $金額」「優惠券贈品：… -金額」。

## 右側「優惠與折抵」五個區塊

### 1. 會員優惠券

| 元素 | data-testid | 說明 |
|---|---|---|
| 「優惠券 (N)」按鈕 | `coupon-list-btn` | N = 可用券數；**僅有會員且券清單非空時才顯示** |
| 券號輸入框 | `member-coupon-serial-input` | placeholder「請刷入或輸入優惠券券號」，Enter 驗證 |
| 「驗證」按鈕 | `member-coupon-verify-btn` | 空值／處理中／無會員時 disabled |
| 降級畫面 | `member-coupon-unavailable` | 載入失敗（連線類）時整塊降級 |

操作：刷入或輸入券號 →「驗證」（或 Enter）。券號輸入框在**無會員**或**平台帶入外送單**時
disabled；未登入會員時整塊顯示灰底「尚未登入會員」。

驗證失敗的紅字：「找不到此優惠券券號」「此優惠券僅限美容通路使用」
「優惠券「X」無法使用：{原因}」「此優惠券不符合當前購物車使用條件」。

**優惠券列表彈窗**（點「優惠券 (N)」開啟）：標題「會員優惠券列表」，分「本銷售適用 N 張」
與「本銷售不適用 N 張」兩組，每張 `coupon-list-item` 顯示名稱、類型 Badge（贈品券／折價券／
折扣券／免運券）、不適用原因 Badge（「需含指定商品且消費滿$X」「需含指定商品」「消費滿$X可用」
「不可使用」）、起訖日期、「展開說明」／「收合說明」，折價券另顯示「折 $X」。無資料顯示
「無可用優惠券」。

> ⚠️ **列表卡片不可點擊套用**，一律回到上方券號輸入框驗證。這是容易誤判的操作點。

**價格倒掛提醒**：套用後總額反而更高時跳 AlertDialog「提醒您！」／「目前的價格已比使用
優惠券更划算，建議客人下次再使用喔！」，列出「使用優惠券：」「不使用優惠券：」「優惠券名稱：」
「單筆折抵上限：」，按「確認」**一律不套用**。

已套用的券以卡片顯示（副標「已驗證套用」）+ X 移除並重算。

### 2. 會員點數

| 元素 | data-testid | 說明 |
|---|---|---|
| 「點數歷程」按鈕 | `point-history-btn` | 未登入／可用點數 0／離線時 disabled |
| 「禮物卡兌換」按鈕 | `gift-card-redeem-btn` | 無可用點數時 disabled |
| 折抵金額輸入框 | `points-discount-input` | number；Enter 也可套用 |
| 「套用」按鈕 | `points-discount-apply` | 輸入 ≤ 0 時 disabled |
| 降級畫面 | `member-points-unavailable`、`member-points-unavailable-applied` | 載入失敗時 |

- 未套用時顯示「可用 N 點（可折 $X）」。
- 輸入框 placeholder 有三種，反映停用原因：「離線時無法使用點數折抵」
  「專櫃料件不可使用點數折抵」「輸入折抵金額」。
- **可折上限** = min(剩餘點數可換算金額, 小計, 小計 × 整單折扣上限%)；套用時再 clamp 到上限。
- **停用條件**：離線、平台帶入外送單、購物車含店內專櫃料件、含異業合作料件。
- 已套用顯示卡片「使用 N 點」／「已套用」／金額 + X 移除（先退點 → 清折抵 → 重算）。

### 3. 禮物卡點數

標題「禮物卡點數」；`appliedPointCards` 為空時**整個區塊不渲染**。每張顯示 ✓ 名稱 +「+N 點」：

| 狀態 | Badge | data-testid | 可移除 |
|---|---|---|---|
| 已存入 | 「已存入」 | `point-card-status-deposited-{券碼}` | ❌（點數已進帳本） |
| 待結帳 | 「待結帳」 | `point-card-status-pending-{券碼}` | ✅ `point-card-remove-{券碼}` |

「禮物卡兌換」開啟 `GiftCardRedemptionDialog`：輸入序號 → 11 步純函式驗證 →「確認兌換」。
`willDepositImmediately = true` 時立即存入中台並刷新可用點數；false 時留到結帳時寫入
`lines.pointCards`。

### 4. 折扣碼

| 元素 | data-testid |
|---|---|
| 輸入框 | `discount-code-input`（placeholder「輸入折扣碼」，Enter 套用） |
| 「套用」按鈕 | `discount-code-apply-btn` |
| 已套用卡片外層 | `applied-pos-coupon`（可能多筆同名，以索引區分） |

- **停用條件**：平台帶入外送單，或**未登入會員**（折扣碼限會員），或處理中。
- 套用流程：先重算（連既有折扣碼一併驗證）→ `addPosCoupon`（自動轉大寫、trim）→ 再重算
  → **清空輸入框**。所以「輸入框被清空」就是「本次套用已落定」的訊號。
- 同一張折扣碼允許重複刷入疊加，卡片可能出現多筆同名紀錄。
- 原單帶入的折扣碼無法移除 → toast「原單帶入的折扣碼無法移除」。

### 5. 整單折扣

| 元素 | data-testid |
|---|---|
| 開關（Switch） | `order-discount-toggle`（aria-label「整單折扣開關」） |
| 已套用卡片 | `order-discount-applied-card` |
| 外送口袋清除提示 | `order-discount-delivery-pocket-notice` +「重新選取」`order-discount-delivery-pocket-reselect-btn` |

- **停用條件**：換購模式（說明「換購銷售沿用原單整單折扣，無法調整」）、切換中、
  FAST_BUY 帶入。
- 開 → 立即開啟「選擇整單折扣」彈窗；關 → 清除口袋折扣並重算。

**「選擇整單折扣」彈窗**：標題「選擇整單折扣」。無候選顯示「目前沒有適用的口袋整單折扣」。
每張卡片 `order-discount-list-item`（RadioGroup）顯示名稱、Badge（「N 折 (上限$X)」／「折 $X」／
外送口袋「自訂金額」）、日期（`YYYY-MM-DD ~ YYYY-MM-DD` 或「無到期」）、每週限制
（「每週 X、X 有效」）、編號、對象（非會員／會員常駐／一般會員／金卡會員／黑卡會員／會員口袋／
員工／UberEats／FoodPanda／Foodomo／外送口袋／OCard）、說明。

外送口袋卡片選取後展開「折抵」`order-discount-delivery-mode-discount`／「加價」
`order-discount-delivery-mode-surcharge` + 金額輸入 `order-discount-delivery-amount-input`
（提示「門市售價高於平台選「折抵」、低於平台選「加價」，再輸入金額」）。金額驗證：
非大於 0 整數 →「請輸入大於 0 的折抵金額/加價金額」；折抵超過應付 →
「折抵金額不可超過目前應付金額 $X」。

底部「關閉」`order-discount-list-close-btn`、「套用」`order-discount-list-apply-btn`
（未選／處理中／外送口袋金額空白時 disabled）。

## 「確認結帳」與導頁守門

按鈕 `data-testid="promotion-summary-confirm-btn"`，文字「確認結帳」+ ✓ 圖示；處理中顯示
spinner 並 disabled。**唯一的 disabled 條件是 `isConfirming`**（連線檢查中）。

按下後 `handlePromotionSummaryConfirm()` 依序跑以下檢查，**任一項失敗對話框保持開啟、
不導頁**（回傳 `false`，只有 `true` 才關閉）：

| 順序 | 檢查 | 觸發條件 | 不通過時的提示 |
|---|---|---|---|
| 0 | 重入防護 | 處理中再按 | 直接 return（no-op，無提示） |
| 1 | 發票格式 | `invoiceError` 有值 | 顯示後端驗證訊息原文，回退「請確認發票資訊」 |
| 2 | 發票機探測 | `checkInvoiceDevice()` | ① 代理程式確定未執行（非白名單）→ 跳「裝置代理程式未執行」確認彈窗，取消即中止；② 沒回應 + 非白名單 → 紅字「發票機目前無回應，請確認發票機是否正常運作」；③ 沒回應 + 白名單 → 黃色「發票機目前無回應」**放行** |
| 3 | 折扣重算 | `calculateCheckoutDiscount()` 回傳 undefined | 中止（use-sale 已提示原因） |
| 4 | 加購／贈品活動時段 | 已選活動已結束或查不到 | 「加購／贈品活動「X」已結束（或「已下檔或不存在」），請返回購物車重新按「小計」並確認加購／贈品後再結帳」；讀取失敗 →「無法確認加購／贈品活動時間，請返回購物車重新按「小計」確認加購／贈品，或稍後再試」 |
| 5 | 發票配號 | 應付 > 0 且機台帳務別為 EGUI（查無機台檔也視為需檢查） | 「該機台可用發票號碼已用盡，請聯繫財務調整配號區間」 |
| 6a | FAST_BUY 金額一致 | 寵速配帶入單：`posTotal − 袋數×袋價 ≠ 平台總額` | 「結算總計 $X 與外送平台訂單金額 $Y 不一致，無法進入付款，請重新確認購物車商品數量與金額」 |
| 6b | 購物袋再檢查 | `bagPolicy.required` 且袋數 0 | 「寵速配、UberEats、FoodPanda、Foodomo 訂單需至少有一筆購物袋料件」 |
| 6c | UberEats 金額比對 | UberEats 帶入單：線上重取平台最新總額後比對不符 | 跳「外送平台金額不一致」彈窗（見下），「返回修改」或 Esc → 中止 |
| 7 | 預產銷售單編號 | `ensureSessionSaleName()` | 取不到只略過快照，**不擋** |
| 8 | 點數折抵即時核銷 | 有 `DISCOUNT_BY_POINTS` 促銷 | 活動設定失效 →「會員點數折抵活動設定已失效，請先移除點數折抵後再試」；離線核銷失敗 →「目前無網路連線，含點數折抵的結帳無法完成，請先移除點數折抵或稍後再試」 |
| 9 | 交易快照擷取 | `sessionSaleName !== null` | 失敗只略過，**不擋** |
| 10 | 導頁 | 全部通過 | 寫回 UberEats 最新總額 → `router.push('/summary')` → 回傳 `true` |

### 「外送平台金額不一致」彈窗

`data-testid="delivery-amount-mismatch-dialog"`，標題「外送平台金額不一致」，說明「請確認
是否需要變價，或有缺貨退款品項被掃入購物車」。三列：「POS 結算總計」`-dialog-pos`、
「平台訂單金額」`-dialog-platform`、「差額」`-dialog-difference`（「$N（POS 較平台少）」或
「POS 較平台多」）。「返回修改」`-dialog-back`（主要樣式，Esc 同效）、
「仍要結帳」`-dialog-continue`（次要樣式）。

### 「裝置代理程式未執行」彈窗

`data-testid="agent-service-down-dialog"`（`data-scene="enter-checkout"`），標題「裝置代理程式
未執行」，說明「目前無法使用發票機與刷卡機，請洽系統部確認裝置代理程式。確認後仍可進入結帳頁，
但請留意：」+ 四點說明。「取消」`agent-service-down-cancel`、「確認，進入結帳頁」
`agent-service-down-confirm`。

## 確認處理中與關閉行為

- **處理中**（`isConfirming`）：右上 X 隱藏、Esc 與點遮罩外部都被擋。這是刻意設計——
  核銷點數折抵等真實金流動作進行中若被中途關閉，會在 `onConfirm` 的 Promise 還沒 resolve
  前就先跑放棄分支，導致畫面提前離開卻仍有核銷在背景執行。
- **確認結帳時**：先 `ensureSessionSaleName()` 取得預產銷售單編號，有點數折抵先核銷；
  同時擷取交易快照（背景、不等待、不提示門市）。
- **非確認方式關閉**（X／Esc／點外部）→ 回滾：退回已兌換的點加金、
  `rollbackPetParkCoupons()` 退回優惠券、`depositPointActions.reset()` 清除待結帳的禮物卡
  （已存入的卡點數保留帳本）。
- 中止時（守門失敗）會還原 `isPromotionSummaryConfirmedRef` 與已兌換清單，所以**之後即使
  改用關閉方式離開，仍會回滾**。

## 點數折抵是「確認結帳當下」就核銷

會員點數折抵不是等到「完成結帳」才扣，而是在按「確認結帳」的瞬間就向中台同步核銷
（`reservePointDiscount`）。因此在付款頁按「返回」時要把這筆預扣歸還
（見 `entries/summary/references/05-invoice-delivery-mark-and-complete.md` 的「返回」段）。

## 注意事項

- 左側「商品與促銷」**完全沒有 data-testid、也沒有任何操作**，驗收時只能靠文字與截圖核對。
- 右側已套用卡片（優惠券、點數）的 X 移除按鈕**沒有 data-testid**；只有折扣碼卡片外層有
  `applied-pos-coupon`。E2E 以 `nth(index)` 定位。
- 促銷結算右側的「會員優惠券」「會員點數」兩區塊載入失敗時，連線類顯示**灰色降級畫面**
  （標題照留、按鈕與輸入框停用、顯示「連線不穩定，請稍後重試」），**不影響確認結帳**。
- 錯誤提示統一經過**訊息處理中心**：同一句話 30 秒內只顯示一次，前一則關掉才放行下一則；
  連線類錯誤（網路不穩／伺服器異常／逾時）一律以**黃色 warning** 呈現（約 5 秒自動消失），
  業務訊息與非預期錯誤才是紅色。斷言「提示再次出現」之前要先確認前一則已不在畫面上。
- 美容模式的對應對話框是「美容結帳優惠彙整」，見
  `12-salon-promotion-summary-dialog.md`。