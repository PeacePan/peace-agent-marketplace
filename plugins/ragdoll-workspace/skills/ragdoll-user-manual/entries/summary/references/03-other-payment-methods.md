# One 碼、大哥付分期付款、宜睿票券、消費券、PandaGo、外送付款

> 來源：原始碼（`next/app/summary/page.tsx`、`components/payment-block/index.tsx`、
> `taishin-pay-input.tsx`、`taishin-pay-unverified-panel.tsx`、`oppay-phone-input.tsx`、
> `components/oppay-waiting/index.tsx`、`edenred-voucher-panel.tsx`、`pandago-dialog.tsx`、
> `delivery-payment-panel.tsx`、`delivery-order-no-dialog.tsx`、`confirm-delivery-platform.ts`、
> `next/lib/hooks/use-stimulus-voucher-display.ts`、`next/lib/utils/checkout/payment-business-rules.ts`）
> + E2E Page Object（`test/e2e/pages/summary-page.ts`）與 `test/e2e/12-oppay-installment/`。
>
> **2026-12-16 更新**：新增大哥付分期付款整節；One 碼整段大改（移除二次確認、新增
> PROCESSING／VERIFYING／DECLINED／UNVERIFIED 四種畫面）；宜睿補錯誤卡片與核銷前提示；
> 消費券與外送按鈕文字更正。
> runtime（2026-09-30，dev v1.2.0）已驗證：One 碼對話框開啟／關閉與摘要列變化、宜睿票券對話框
> 開啟、PandaGo 全流程、外送付款方式面板（一般通路全停用）、消費券按鈕在本店不顯示。
> **未驗證（⚠️ 僅依原始碼）**：One 碼實際付款與延遲回應、大哥付全流程、宜睿票券查詢／核銷、
> 消費券輸入、外送平台訂單編號對話框、各種「無法確認」面板——皆需外部服務、實體設備或特殊
> 門市／訂單條件。

## One 碼（`taishin-pay-btn`，主付款，全額）

### 操作步驟

1. 點「One 碼」→ 通過守門後對話框「One 碼付款」（`taishin-pay-dialog`）開啟，說明「請刷入或輸入
   One 碼序號」，輸入框 `taishin-barcode-input`（placeholder「請輸入序號...」），右側「驗證」
   （`taishin-confirm-btn`）。
2. 刷入或輸入序號。系統會在背景辨識序號前綴；**辨識成功前「驗證」維持停用色**，畫面不顯示支付別
   名稱（TAIWAN_PAY 與 iPASS MONEY 共用前綴，付款前無法確定，待付款結果回來才確定）。
3. 按「驗證」（或 `Enter`）→ 按鈕轉為 loading、輸入框停用。對話框內依狀態顯示：
   - `PROCESSING`「付款處理中，請稍候…」
   - `VERIFYING`「正在向台新確認付款結果…第 N / M 次查詢」
4. **送出後就不可離開**：✕、`Esc`、點遮罩外部一律無效。
   （2026-09-30 舊版的「台新 One 碼付款處理中」二次確認對話框、以及「延遲成功回應抵達後補回
   One 碼付款並提示」的處理，**都已移除**。）
5. 結果：
   - **成功**：對話框自動關閉，「One 碼」按鈕顯示 ✓（`taishin-pay-success`），其餘付款按鈕全部
     停用，「返回」被鎖住，摘要列「One 碼」不可移除。
   - **確定拒絕**（`DECLINED`）：輸入框變紅框，顯示「One 碼回應：{原因}。請顧客重新產生 One 碼
     後再刷入，本筆未扣款。」與「**更換付款方式**」（`taishin-pay-change-method-btn`），
     **不顯示 ✕**。
   - **無法確認**（`UNVERIFIED`）：渲染無法確認面板（見下）。
6. 驗證結束後輸入框**自動聚焦並全選舊條碼**（RD-8337），方便直接刷下一組。

### One 碼「無法確認」面板（`taishin-pay-unverified-panel`）

**第一屏 ASK**「One 碼付款未回應」／「系統已向台新查詢 N 次仍無結果…」，兩顆按鈕：
`taishin-pay-choice-charged`（顧客已收到扣款通知）、`taishin-pay-choice-not-charged`（顧客未收到）。

| 屏 | 容器 testid |
|---|---|
| CHARGED | `taishin-pay-charged-view` |
| NOT_CHARGED | `taishin-pay-not-charged-view` |

兩屏的返回鈕都是 `taishin-pay-return-btn`。對話框內的處理中／查詢中提示為
`taishin-pay-verify-notice`（查詢中）或對應的處理中提示。

**CHARGED 屏**「顧客已收到扣款通知」，給兩條路：

| 方法 | 內容 |
|---|---|
| 方法 1 | 改以現金收款（需開立支出單）（A007 調整項-少存） |
| 方法 2 | 再次以 One 碼收款 |

必須勾「已通知財務確認（金額、送出時間、門市機台）」
（`taishin-pay-reported-checkbox`）才能按「返回繼續結帳」，否則 toast
「請先勾選「已通知財務確認」，再返回繼續結帳」。

**NOT_CHARGED 屏**「顧客未收到扣款通知」：「上一步」「返回繼續結帳」。

### 系統驗證行為

- **對話框一開，右下摘要就會出現「One 碼 $應付」（沒有 ✕）與「尚欠 $應付」**——此時尚未付款，
  只是主付款已被設為 One 碼；`Esc` 或點對話框外關閉（**僅在尚未送出時**）會重置，摘要列隨之消失。
- 選 One 碼會**取代**已輸入的現金等主付款（主付款單一互斥）；但已有信用卡（指定／離線）、
  消費券時被擋，toast「One 碼不得搭配其他付款方式」；已核銷宜睿時按鈕直接停用。
- 送給台新的品項清單使用 `item.name` 作為料件編號。
- 購物車全部品項都沒有料件編號時無法啟動，toast「台新 One 碼付款無法啟動：本次結帳無可送出的
  料件編號，無法完成 One 碼付款」。
- 收款前會重檢加購／贈品活動時段（已有不可逆款項時只送 Sentry 不擋）。

---

## 大哥付分期付款（`oppay-btn`，主付款，全額）

> 2026-12-16 新增。恆顯示在付款區第二列第一顆。

### 操作步驟

1. 點「大哥付分期付款」（`oppay-btn`）→ 對話框「大哥付分期付款」（`oppay-phone-dialog`）：
   「請輸入用戶的台灣大哥大手機門號以送出簡訊」。
2. 輸入框 `oppay-phone-input`（placeholder `09XXXXXXXX`，**只收數字、上限 10 碼**）。有會員時
   可按「帶入會員手機」（`oppay-use-member-mobile-btn`）。格式錯誤顯示紅字
   「手機號碼須為 09 開頭 10 碼」（`oppay-phone-format-error`）；其他錯誤為 `oppay-phone-error`。
3. 按「送出」（`oppay-phone-submit-btn`）；「取消」（`oppay-phone-cancel-btn`）關閉。
4. 送出後全螢幕遮罩（`oppay-waiting`）：預設顯示「**付款簡訊已發送**」＋遮罩後的門號
   `0912-***-678`（`oppay-mobile`，另有 `oppay-mobile-inline`）＋「請提醒客人開啟簡訊中的連結
   完成付款」＋「**等待客人付款中…**」（`oppay-polling-hint`，`aria-live="polite"`）。
   有 QRCode 網址時多一個文字連結「客人沒收到簡訊？顯示 QRCode」
   （`oppay-show-qrcode-btn`），**展開後不收回**（QRCode 為 `oppay-qrcode`）。
5. 等客人付款。按「**確認付款結果**」（`oppay-complete-btn`）向中台確認：
   - 中台仍待付款 → toast「中台尚未收到付款結果，請稍後再次確認」。
   - 推播／輪詢確認成功 → toast「大哥付分期付款已完成付款，請繼續結帳」。
   - 「確認付款結果」在 **30 秒鎖定期間停用**並顯示「（剩 N 秒）」（`oppay-remaining`）。
6. 要中途改用其他付款方式：按「**選擇其他付款方式**」（`oppay-leave-btn`）→ 確認框
   「確定選擇其他付款方式？」（`oppay-leave-confirm-dialog`），按鈕「取消」「確定放棄」
   （`oppay-leave-confirm-btn`）。

### 系統驗證行為

- **大哥付鎖定期間**（含「結果未定」UNCERTAIN 與「已完成」SUCCESS）**鎖住其他所有付款鍵**。
- 守門提示：「已使用「大哥付分期付款」，請完成結帳動作」、
  「大哥付分期付款處理中，請先完成或離開結帳頁，不可改用其他付款方式」、
  「大哥付分期付款不得搭配其他付款方式」（已有指定金額、離線信用卡、消費券或部分現金主付款時）、
  「目前應付金額為 0，無法使用大哥付分期付款」。
- 通路限制：只有 `STORE`／`EMPLOYEE` 可用。
- 摘要列「大哥付分期付款」，金額為**建立交易當下送出的金額**，**不可移除**。
- 大哥付已收款成功時，現金輸入（含按 0 清除）一律被忽略。
- 收款前會重檢加購／贈品活動時段；大哥付鎖定属于不可逆款項之一。

---

## 宜睿票券（`edenred-voucher-btn`，副折抵）

### 操作步驟

1. 點「宜睿票券」→ 通過守門後對話框「宜睿票券核銷」（`edenred-voucher-dialog`）：「請刷入或輸入
   票券序號」，輸入框 `edenred-voucher-input`，「驗證」（`edenred-query-btn`，`Enter` 亦可）。
2. 驗證成功切到票券詳情：「票券驗證成功」＋產品編號、產品名稱、類別、券種、餘額、到期日期；
   「折抵金額」輸入框（`edenred-redeem-amount`）——**單次使用的面額券固定用面額、不可改**，
   其他券可在 1 ～「餘額與剩餘應付的較小值」之間調整。
3. 按「確認核銷」（`edenred-authorize-btn`）。核銷前會顯示兩行提示
   （`edenred-authorize-notice`），第一行粗體：「**按下「確認核銷」後，票券會立即扣款且無法取消，
   購物車也不能再修改。**…」；核銷中按鈕文字變「正在向宜睿確認核銷結果…」。
   琥珀色提醒「若此筆訂單尚須支付餘額，則僅可使用信用卡與現金結帳，請先與客人確認付款方式喔！」
   仍在；按鈕「返回」「確認核銷」。
4. 「確認核銷」是**不可逆**的即時交易。成功後回到輸入場景（面板**不會**自動關閉，
   `queriedVoucher` 清空），底部顯示「已核銷 N 張票券 −$金額」與「餘額應付 $金額」，或（已滿足時）
   「金額已滿足，可直接結帳」；可繼續加下一張，按 `Esc` 關閉面板。
5. 查詢或核銷失敗：面板內顯示紅色錯誤（`edenred-error-msg`）。核銷結果未定時清掉目前查詢的票券，
   **需重新查詢**；同票券同金額沿用流水號。

### 錯誤卡片（2026-12-16 新增）

| 卡片 | 內容 |
|---|---|
| 「核銷結果無法確認」 | 徽章「結果不明」 |
| 「核銷未成功」 | 拒絕時顯示中文原因；特定情況顯示回報代碼前 8 碼（`edenred-error-report-code`） |

### 系統驗證行為

- 核銷後：One 碼停用；PandaGo／外送付款被守門擋下（toast「若使用宜睿票券，餘額僅可透過現金/
  信用卡結帳」）；消費券被擋（toast「消費券不可與宜睿票券搭配使用」）；餘額只能用現金或信用卡
  （含離線）。
- **已核銷任何一張、或核銷／查詢進行中，「返回」鍵不再 disabled**，改為按下列 toast
  「已核銷宜睿票券無法撤銷，請直接完成結帳」；宜睿結果未定時也不擋，只 toast 提醒。
  摘要列「宜睿票券」仍不可移除。
- 宜睿折抵**不會**反映在「應付金額」，只顯示在右下摘要；找零與尚欠都已扣除宜睿。
- 信用卡（全額）已成功時點宜睿，toast「已使用「信用卡(全額)」完成付款，請完成結帳動作」，
  面板不會開。
- 美容付款頁針對包月／住宿／安親會停用此按鈕，見 `entries/salon-summary/`。
- 收款前會重檢加購／贈品活動時段。

---

## 消費券（不找零）（`stimulus-voucher-btn`，副付款）

- **只有特定門市會顯示**：種子店家檔命中關鍵字「顯示消費券」的機台才有此按鈕；其餘門市該格
  **直接不渲染**（2026-12-16 起已移除佔位 `stimulus-voucher-slot-placeholder`，後方按鈕不會位移）。
  查詢未完成或失敗時一律不顯示。
- 按鈕文字為「**消費券**」（有金額時「消費券 $N」）；「消費券（不找零）」只剩數字鍵盤的標題。
- 操作：點按鈕 → 前置檢查通過 → 數字鍵盤（標題「消費券（不找零）」，快捷鍵同現金，7 位數上限）→
  輸入券面**總額** →「確認」。輸入 0 靜默忽略。
- 券面不設未付上限、**不找零**：超過應付的部分顯示在摘要底部「溢收（不找零）」。
- 只能搭配現金／信用卡。提示：「消費券不可與宜睿票券搭配使用」、「此付款方式不可與消費券搭配」
  （主付款為 One 碼／PandaGo／外送／大哥付）、「已輸入消費券金額，請先移除再重新輸入」、「已付清款項」。
- 摘要列「消費券(不找零)」可用 × 移除後重輸（付款未鎖定時）。

---

## PandaGo（`pandago-btn`，主付款，全額）

1. 點「PandaGo」→ 對話框「PandaGo」（`pandago-dialog`）：「請輸入 PandaGo 訂單編號（6 碼英數字）」，
   輸入框 `pandago-order-no-input`（placeholder「例：abc123」，最多 6 字）。
2. 輸入未滿 6 碼或含非英數字：輸入框下方紅字「PandaGo 訂單編號為 6 碼英數字」
   （`pandago-format-error`），「確認」（`pandago-confirm-btn`）維持停用色。**只驗證格式，不會查詢平台。**
3. 合法後按「確認」（或 `Enter`）→ 對話框關閉，按鈕顯示 ✓，摘要出現「PandaGo $應付」＋ ✕
   （`payment-summary-remove-PANDAGO`）；視為已付清全額，「外送」按鈕同時停用。
4. 已付清（例如已足額現金）時再選 PandaGo 會被守門擋下並 toast「已付清款項」；已核銷宜睿或已輸入
   消費券時也被擋（toast「若使用宜睿票券，餘額僅可透過現金/信用卡結帳」／「若使用消費券，餘額僅可
   透過現金/信用卡結帳」）。PandaGo 會取代已輸入的現金；先選 PandaGo 之後再加信用卡（指定／離線）
   則被擋，toast「此付款方式不可與信用卡指定金額搭配」／「…信用卡(離線)指定金額搭配」。

---

## 外送付款（`delivery-payment-trigger`，主付款，全額）

- 點「**外送**」展開浮層「選擇外送平台」（`delivery-payment-panel`），2×2 四顆：**UberEats**、
  **Foodomo**、**FoodPanda**、**寵速配**（testid `delivery-payment-uber_eats`／`-foodomo`／
  `-food_panda`／`-fast_buy`）。
- **一般門市通路下四顆全部停用**；只有銷售單通路等於該平台（外送匯入單）時對應那顆可點，
  停用時滑鼠停留的提示為「此付款別限定 {通路} 通路」。已付清時整顆觸發按鈕也停用。
- 選平台後先跑付款守門，通過才開對話框「{平台} 外送訂單編號」（`delivery-order-no-dialog`）：
  平台匯入單的編號**唯讀**（說明「請輸入外送訂單編號（已帶入，請確認一致）」），手動情境則可編輯
  （說明「請輸入外送訂單編號」）；「確認」（`delivery-order-no-confirm-btn`）需編號非空白，
  「取消」（`delivery-order-no-cancel-btn`）只關閉不提交。
- 確認後主付款設為該平台；匯入單若選的平台與訂單平台不同，完成結帳時會被擋
  （見 `05-…`「完成結帳前的攔截」）。
- 外送匯入本身（如何產生非門市通路的銷售單）見
  `entries/checkout/references/15-delivery-import.md`。