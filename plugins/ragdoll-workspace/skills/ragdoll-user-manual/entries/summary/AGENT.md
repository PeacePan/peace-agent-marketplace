# 結帳摘要／付款確認（`/summary`）Agent 指引

> **2026-12-16 更新**：依 `RD-8652-feature/ragdoll/crm-offline-transaction` @ `ac0728ddfb` 的
> 原始碼逐檔比對重寫（手冊原版依據 `origin/release/ragdoll` @ `5f4ad0f579`，2026-09-29）。
> 其間 `next/app/summary` 與 `next/app/salon-summary` 有 **153 筆 commit**。
>
> **2026-09-30 曾 runtime 驗證**（dev v1.2.0，門市「長安總部測試」機台 00301）：付款頁佈局、
> 購買明細與折扣區、現金鍵盤（含 Esc／送出 0／足額後改金額）、信用卡鍵盤預設值（未送出）、
> 信用卡（離線）、PandaGo、外送付款方式面板（一般通路全停用）、One 碼／宜睿票券對話框開啟與
> 關閉、標記外送單必填檢查、發票方式載具輸入與漏印攔截、「請先選擇付款方式並完成付款」攔截、
> 現金完成結帳（含進度彈窗與完成畫面）、返回按鈕。
>
> ⚠️ **2026-12-16 的更新未做 runtime 驗證**（撰寫當下 dev 環境未啟動），僅依原始碼＋知識庫
> （`Ragdoll/.claude/skills/ragdoll-project-knowledge/`）＋E2E Page Object。下列標註
> 「2026-09-30 已驗證」的段落是舊驗證結果，其後若被本次更新改寫到，以新文字為準但**驗證狀態
> 一併失效**，驗收時請重新確認。
>
> **本次更新的重點**：新增「大哥付分期付款」付款方式、付款區改兩列版面、信用卡與 One 碼各多
> 一個「無法確認」面板、**刷卡授權成功當下即落地建單取號**（RD-8430）、發票取號失敗的強制取消
> 對話框、裝置代理程式未執行的多道把關、收款前的加購／贈品活動時段重檢。

## 入口資訊

- 網址：`/summary`；畫面上的子標題是「付款確認」（頁首品牌列仍是「寵物公園」）。
- 主元件：`next/app/summary/page.tsx`（`SummaryPage`）；付款元件在
  `next/app/summary/components/`，**美容付款頁 `/salon-summary` 重用其中大部分元件**
  （見 `entries/salon-summary/AGENT.md`）。
- 唯一正常進入方式：`/checkout`（商品模式）點「小計」→ 加購與贈品彈窗 →「確認選擇」→
  促銷結算對話框 →「確認結帳」（`promotion-summary-confirm-btn`）→ 通過一連串守門後導頁。
  前兩站的完整操作見 `entries/checkout/references/06-addon-gift-dialog.md` 與
  `07-promotion-summary-dialog.md`；本頁這邊的守門清單見 `references/01-enter-and-review.md`。
- 首頁的「訂單查詢」按鈕也連到 `/summary`，但購物車為空會立刻被導回 `/checkout`，
  並不是訂單查詢頁（見 `entries/home/AGENT.md`）。
- 空車守門：進入後若購物車品項數為 0 且不在結帳流程中，會 `router.replace('/checkout')`。
  重新整理付款頁（購物車 store 不持久化）也會因此被導回結帳頁。
- 進入時會自動關閉前一頁殘留的 toast，付款頁是乾淨畫面。
- 頁首的銷售員區塊沒有「登出」按鈕（`SalerLogin disableLogout`），付款流程中不能登出。

---

## 介面佈局

| 區域 | 內容 |
|------|------|
| 頁首品牌列 | 「寵物公園」logo、連線狀態指示、銷售員資訊（無登出） |
| 資訊列 | 門市、機台、銷售人員、通路（`data-testid="checkout-channel"`）、帳務日、銷售時間、資料同步時間；**付款頁不顯示「立即同步」按鈕**（要同步請回結帳頁） |
| 子標題列 | 返回箭頭（`summary-back-btn`）+「付款確認」 |
| 左上：購買明細 | 依序：一般商品（含促銷標籤）、加購商品、贈品、點＋金商品；換購時多一列「原訂單金額 – 單號」；最下方「折扣明細」（整單折扣／折扣碼／點數折抵／會員優惠券） |
| 左中：折扣與應付 | 商品小計、商品促銷、優惠券、點數折抵、折扣碼、整單折扣、（換購）原訂單抵扣／換購找零／換購差額、**應付金額**、「共 N 件商品」 |
| 左下：付款方式 | 4 欄格線的付款按鈕（見下表） |
| 右側上半 | 「標記外送單」按鈕、「發票方式」卡、「發票明細列印」開關、（離線時）離線提示 |
| 右側固定底部 | 付款摘要清單（已選付款方式、找零、尚欠…）+ 「完成結帳」按鈕（`checkout-btn`） |

離線時（`isOnline` 為假）右側會出現黃色提示「⚠️ 目前為離線模式，結帳後發票將於連線後補印」。

---

## 付款按鈕一覽（左下，**兩列**）

> 2026-12-16 更新：版面從單一的 4 欄格線改成兩列。第一列固定 4 欄；第二列有消費券時 5 欄、
> 4 顆以下用 4 欄。

### 第一列（`payment-method-row-1`，固定 4 欄）

| 按鈕 | data-testid | 性質 | 說明索引 |
|------|-------------|------|---------|
| 現金 | `cash-payment-btn` | 主付款 | `references/02-cash-and-credit-card.md` |
| One 碼 | `taishin-pay-btn` | 主付款（全額） | `references/03-other-payment-methods.md` |
| 信用卡 | `credit-card-payment-btn` | 全額＝主付款；指定金額＝副付款 | `references/02-cash-and-credit-card.md` |
| 信用卡(離線) | `credit-card-offline-btn` | 副付款 | `references/02-cash-and-credit-card.md` |

### 第二列（`payment-method-row-2`）

| 按鈕 | data-testid | 性質 | 說明索引 |
|------|-------------|------|---------|
| 大哥付分期付款 | `oppay-btn` | 主付款（全額）；**恆顯示** | `references/03-other-payment-methods.md` |
| 宜睿票券 | `edenred-voucher-btn` | 副折抵 | `references/03-other-payment-methods.md` |
| PandaGo | `pandago-btn` | 主付款（全額） | `references/03-other-payment-methods.md` |
| 外送 | `delivery-payment-trigger` | 主付款（全額），展開 4 個平台 | `references/03-other-payment-methods.md` |
| 消費券 | `stimulus-voucher-btn` | 副付款；**僅特定門市顯示**，不顯示時該格**直接不渲染**（2026-12-16 起已移除佔位 `stimulus-voucher-slot-placeholder`） | `references/03-other-payment-methods.md` |

> 按鈕文字現況：消費券顯示「消費券」（有金額時「消費券 $N」），「消費券（不找零）」只剩數字
> 鍵盤的標題；外送按鈕文字是「**外送**」（舊版為「外送付款方式」）。

「主付款」同時只能有一筆，後選的會取代先選的；「副付款／副折抵」可與主付款並存。
付款方式之間的互斥規則與對應提示文字見 `references/04-payment-summary-and-restrictions.md`。

### 各按鈕的 disabled 條件（2026-12-16 逐顆核對）

| 按鈕 | disabled 條件 |
|---|---|
| 現金 | 信用卡（全額）成功 ‖ One 碼成功 ‖ 大哥付鎖定 |
| One 碼 | One 碼成功且未选中 ‖ 已核銷宜睿 ‖ 大哥付鎖定 |
| 信用卡 | 處理中或已成功 ‖ One 碼成功 ‖ 全額成功 ‖ 已有指定金額 ‖ 大哥付鎖定 |
| 信用卡(離線) | 信用卡處理中或已成功 ‖ One 碼成功 ‖ 已有離線信用卡 ‖ 大哥付鎖定 |
| 大哥付分期付款 | 只看通路白名單（`STORE`／`EMPLOYEE`）或付款已鎖定 |
| 宜睿票券 | One 碼成功 ‖ 美容側禁用（包月／住宿／安親） ‖ 大哥付鎖定 |
| PandaGo | One 碼成功 ‖ 大哥付鎖定 |
| 外送 | One 碼成功 ‖ 大哥付鎖定 ‖ 已付清 |
| 消費券 | One 碼成功 ‖ 已有消費券 ‖ 大哥付鎖定 |

> **大哥付鎖定會鎖住全部付款鍵**：大哥付進入鎖定期間（含「結果未定」與「已完成」）時，
> 其他付款方式一律停用。刷卡授權成功已落地或落地進行中時，也借用同一組鎖定旗標鎖住全部付款鍵。

---

## 業務流程索引

| 流程 | 參考檔案 |
|------|---------|
| 進入付款頁（守門條件）與畫面核對 | `references/01-enter-and-review.md` |
| 現金、信用卡（全額／指定）、信用卡（離線） | `references/02-cash-and-credit-card.md` |
| One 碼、大哥付分期付款、宜睿票券、消費券、PandaGo、外送付款 | `references/03-other-payment-methods.md` |
| 付款摘要清單、可否移除、互斥規則與提示文字 | `references/04-payment-summary-and-restrictions.md` |
| 發票方式、明細列印、標記外送單、完成結帳、返回 | `references/05-invoice-delivery-mark-and-complete.md` |

---

## 與 `ragdoll-project-knowledge` 的分工

本文件只記錄操作路徑與畫面。付款資料層（主付款／副付款三層結構）、規則表設計、
完成結帳呼叫鏈的權威來源是同專案的 `ragdoll-project-knowledge` skill
（`Ragdoll/.claude/skills/ragdoll-project-knowledge/references/modules/payment.md`、
`modules/edenred-voucher.md`、`modules/taishin-one-pay.md`、`modules/invoice.md`），
本文件不重複維護規則細節。

---

## 重要限制（2026-12-16 依原始碼核對）

- 付款頁沒有「取消交易」按鈕，離開的唯一途徑是左上「返回」。**返回鍵的 disabled 清單**：
  結帳進行中 ‖ 已落地（`preCommittedSaleName`）‖ 信用卡指定金額已刷 ‖ One 碼成功 ‖
  宜睿核銷中 ‖ 宜睿查詢中 ‖ 信用卡（全額）成功 ‖ 大哥付鎖定。
- **已核銷宜睿不再鎖返回鍵**，改為按下列 toast「已核銷宜睿票券無法撤銷，請直接完成結帳」；
  宜睿結果未定時也不擋，只 toast 提醒。
- 購物車、會員、外送標記在「返回」時都會保留；只會重置付款層並回滾會員優惠券、歸還已預扣的
  點數折抵。大哥付非鎖定時一併重置大哥付 store。
- 信用卡（真實刷卡）一筆銷售只能刷一次（全額或指定金額擇一）；信用卡（離線）另限一筆。
- One 碼、宜睿票券、消費券、大哥付彼此互斥或限制搭配（見 `references/04-…`）。
- **「建立銷售紀錄失敗才代表交易未成立」只適用於未走刷卡授權落地的路徑**（現金、離線信用卡
  單獨使用、台新、大哥付等）。刷卡授權成功且款項補齊時，銷售單與發票號碼**已在付款頁落地**，
  「完成結帳」偵測到已落地只做收尾（見 `references/05-…`）。
- 結帳完成後（清除購物車步驟）**銷售員會被登出**：按「返回購物車」回到 `/checkout` 時，頁首
  銷售員欄回到「輸入員編／登入」，並自動彈出員編鍵盤，鍵盤下方多一顆「繼續使用 {姓名}」快捷鈕
  （2026-09-30 runtime 已驗證）。`lastSaler` 保留給「繼續使用」。
- 現金已足額（含找零）時，要改成另一個非 0 的金額會被「已付清款項」擋下；須先送出 0 清除
  （或按摘要列 ×）再重新輸入（2026-09-30 runtime 已驗證）。大哥付已收款成功時，現金輸入
  （含按 0 清除）一律被忽略。
- 多則 toast 同時存在時，畫面左下會多一顆「全部關閉（N）」；提示不會自動消失時可用它一次清掉。
- **付款已鎖定（已落地或落地中）時，付款摘要所有列的 ✕ 都消失**。

## 已修正的舊疑點（2026-09-30 提出，2026-12-16 確認已修）

1. ~~信用卡（指定金額）已刷成功後「返回」按鈕仍可按~~ → **已修**：`hasPartialCreditCaptured`
   加入返回鍵 disabled 清單，`handleBack` 也改用 `hasCapturedCreditPayment` 擋下。兩頁行為一致。
2. ~~信用卡刷卡失敗後按「重試」一律以未付金額全額重刷~~ → **已修**：重試**沿用上次金額**
   （全額或指定金額），依金額分流。

## 待確認事項（2026-12-16 更新後仍未實機驗證）

1. **刷卡授權成功即落地**（RD-8430）的完整路徑：落地失敗、取號逾時、強制取消退款、
   「暫緩上傳」登記的釋放時機，都只有原始碼依據。
2. **大哥付分期付款**全流程（簡訊發送 → 客人付款 → 推播／輪詢確認 → 30 秒鎖定期）需要
   實際門號與外部服務。
3. 信用卡與 One 碼的「無法確認」面板三步驟（ASK／CHARGED／NOT_CHARGED）的實際走法。
4. 裝置代理程式未執行時的多道把關（進結帳頁前、刷卡前、收款前、完成結帳前）。
