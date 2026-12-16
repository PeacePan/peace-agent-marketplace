# 美容結帳摘要／美容付款確認（`/salon-summary`）Agent 指引

> **2026-12-16 更新**：依 `RD-8652-feature/ragdoll/crm-offline-transaction` @ `ac0728ddfb` 的
> 原始碼比對重寫（原版依據 `origin/release/ragdoll` @ `5f4ad0f579`，2026-09-29）。
> 其間 `next/app/summary` 與 `next/app/salon-summary` 有 **153 筆 commit**。
>
> 2026-09-30 曾在 Ragdoll dev 視窗（v1.2.0，門市「長安總部測試」機台 00301）做過部分 runtime
> 驗證。測試資料：會員 `PETPARK_APP00012345`（吳O儒，一般會員，寵物「321」）、服務「短毛貓洗澡」
> （000028，$1,000）——這位會員與這個服務在本機上都有歷史美容單，可重複使用。
>
> **2026-09-30 已 runtime 驗證**：從美容模式加入服務→小計→美容結帳優惠彙整對話框→確認結帳→
> 進入付款頁；付款頁佈局（標題、無標記外送單、服務項目與金額分項）、外送四顆平台全部停用、
> 一般洗澡下宜睿可用、現金鍵盤與尚欠、先現金後開信用卡鍵盤的預設值、返回（新單路徑：回
> `/checkout` 且購物車與會員保留）、全部清除。
>
> ⚠️ **2026-12-16 的更新未做 runtime 驗證**（撰寫當下 dev 環境未啟動），僅依原始碼＋知識庫
> ＋E2E Page Object。**下方便是本次更新反轉的幾項**：資訊列（原本沒有 → 有了）、先現金後刷
> 信用卡（原本取代現金 → 已修為保留）、One 碼二次確認（原本沒有 → 兩頁相同）、信用卡指定
> 已刷後的返回鍵（原本只有美容鎖 → 兩頁都鎖）、結帳完成後銷售員（原本不登出 → 兩頁都登出）。
>
> **未驗證（⚠️ 僅依原始碼）**：宜睿對包月／住宿／安親的停用提示、完成結帳（美容五步驟與完成
> 彈窗）、信用卡實際刷卡、帶入未付款單路徑、點數折抵預扣與歸還、返回的其餘鎖定條件、
> 大哥付、月卡預約心跳。下次補測建議：住宿服務測宜睿提示、帶入未付款單、（有刷卡機時）
> 先現金後刷卡。

## 入口資訊

- 網址：`/salon-summary`；畫面上的子標題是「**美容付款確認**」（頁首品牌列仍是「寵物公園」）。
- 主元件：`next/app/salon-summary/page.tsx`（`SalonSummaryPage`）；專屬元件
  `components/salon-summary-details.tsx`（左上服務項目與金額）、`components/salon-checkout-button.tsx`
  （完成結帳）。付款區重用 `next/app/summary/components/` 的 `PaymentBlock`、`PaymentSummaryList`、
  `PrintDetailToggle`、`CreditCardProcessing`、`CheckoutProcessing`。
- 正常進入方式：`/checkout` 切到「美容」模式（`mode-option-salon`）→ 加入服務項目／包月 →「小計」→
  **美容結帳優惠彙整對話框** →「確認結帳」（`salon-promotion-summary-confirm-btn`）→ 通過守門後
  導頁。前兩站的操作見 `entries/checkout/references/11-salon-mode.md` 與
  `12-salon-promotion-summary-dialog.md`；本頁這邊的守門清單見 `references/01-enter-and-review.md`。
- 同一對話框另有「**後付款**」（`salon-promotion-summary-pay-later-btn`）：建立一張未付款服務銷售單就結束，
  **不會進本頁**；帶入既有未付款單（鎖定匯入單）時該按鈕不顯示。
- 空車守門：購物車與包月**都**為空且不在結帳流程中，會先解鎖促銷重算再 `router.replace('/checkout')`。
  （帶入「純買包月」的未付款單時購物車為空、包月有值，屬合法付款狀態，不會被導回。）
- 進入時自動關閉前一頁殘留的 toast。
- 二顯：主視窗離開 `/checkout`、`/summary` 到本頁時，二顯回到閒置畫面，**不會**進入付款中畫面
  （見 `entries/customer-display/AGENT.md`）。

---

## 與 `/summary` 的差異一覽

> 2026-12-16 逐項核對。**標記 🔄 的是本次更新反轉的項目**（舊版手冊寫反了或已過時）。

| 項目 | `/summary`（商品） | `/salon-summary`（美容） |
|------|--------------------|--------------------------|
| 子標題 | 付款確認 | 美容付款確認 |
| 銷售通路 | 由銷售單決定（一般為門市銷售，外送匯入單為平台） | 固定**門市銷售** |
| 資訊列（門市、機台、帳務日…） | 有 | 🔄 **有了**（RD-8512）：與商品側同一個 `CheckoutInfoBar`，通路固定「門市銷售」，**無同步按鈕** |
| 離線提示「目前為離線模式…」 | 有 | **沒有**（未 import `ConnectionStatus`） |
| 標記外送單按鈕 | 有 | **沒有** |
| 左上內容 | 購買明細＋折扣與應付區 | 服務項目（含購買包月）＋小計／促銷／折扣碼／會員優惠券／會員點數／應付金額 |
| 換購、外送匯入帶入 | 有 | 沒有 |
| 宜睿票券 | 一律可用 | **包月／住宿／安親不適用，按鈕停用並顯示原因** |
| 外送付款 | 依通路 | 通路固定門市，**四個平台永遠停用** |
| 大哥付分期付款 | 通路限 `STORE`／`EMPLOYEE` | 也有，通路固定 STORE，**恆可用** |
| One 碼處理中離開 | 送出後不可離開（✕／Esc／點外部一律無效） | 🔄 **兩頁相同**（共用同一個 `TaishinPayInput`）。舊版「美容無二次確認、直接重置」已失效——商品側的二次確認對話框與延遲補正也一併移除了 |
| 先現金、再用信用卡「全額入口」 | 信用卡寫成副付款，**現金保留** | 🔄 **已修**（RD-8278）：`shouldStoreCreditAsSidecar` 判定，已有主付款時寫入指定金額副付款，**現金保留**。兩頁行為一致 |
| 信用卡（指定）已刷後的返回鍵 | 鎖定 | 🔄 **兩頁都鎖**（商品側已補上） |
| 結帳進行中的返回鍵 | 由全螢幕彈窗遮住 | 另外明確鎖定；另多「**重查帶入單狀態中**」也鎖 |
| 完成結帳按鈕 | `checkout-btn` | `salon-checkout-btn` |
| 完成結帳前是否重驗折扣碼等 | 否 | 是（非帶入單時） |
| 帶入未付款單的重查 | 無此概念 | **有**：刷卡、One 碼、宜睿、大哥付、完成結帳前都重查原單是否仍為未付款，等待期間鎖返回鍵與付款內容 |
| 月卡使用預約 | 無 | **有**：確認結帳時預約，**每 2 分鐘心跳續約**，返回時歸還 |
| 結帳完成後銷售員 | **被登出** | 🔄 **也被登出**（RD-8756，2026-12-09）：Step 5 清空前 `setSaler(null)`。建單失敗與強制取消退款時保留 |
| 二顯 | 付款中畫面 | 閒置畫面 |

### 共用與獨立元件

**共用**（來自 `next/app/summary/components/`）：`PaymentBlock`、`PaymentSummaryList`、
`PrintDetailToggle`、`InvoiceOptions`、`CreditCardProcessing`、`CheckoutProcessing`、
`InvoiceCommitFailureDialog`、`OppayPhoneInput`、`OppayWaiting`、`SalerLogin`、`CheckoutInfoBar`、
付款 store、`usePaymentGuard`、`useCreditCard`、`CheckoutCommitHandle` 型別。

**獨立**：`SalonSummaryDetails`（左上服務項目與金額）、`SalonCheckoutButton`
（`salon-checkout-btn`）、帶入單重查、月卡預約心跳、宜睿禁用判定、`isLeaving` 載入圈。

---

## 介面佈局

| 區域 | 內容 |
|------|------|
| 頁首品牌列 | 「寵物公園」logo、連線狀態指示、銷售員資訊（無登出） |
| 資訊列 | 與 `/summary` 同一個 `CheckoutInfoBar`：門市、機台、銷售人員、通路（固定「門市銷售」）、帳務日、銷售時間、資料同步時間（可點開同步紀錄 Popover）；**無「立即同步」按鈕** |
| 子標題列 | 返回箭頭（`salon-summary-back-btn`）＋「美容付款確認」 |
| 左上：服務項目（`salon-summary-details`） | 標題「服務項目」；逐列服務項目：名稱、「寵物名 × 數量」、**原價小計**（不含促銷）；購買包月併列（寵物名由寵物清單反查）。下方：小計（`salon-summary-detail-subtotal`）、促銷、折扣碼、會員優惠券、會員點數（各分項有折抵時顯示紅字 `-$金額`，否則顯示 `-`）、**應付金額**（`salon-summary-detail-total`，最小為 $0）。**金額算法（已驗證＋型別定義）**：「小計」＝服務項目原價合計 **−促銷**（已扣掉促銷）；「促銷」列只是該分項的資訊，**不會再扣一次**；應付＝小計 −折扣碼 −會員優惠券 −會員點數。實測服務 $1,000、促銷「新客專屬_首次體驗洗澡5折」−$500 → 小計 $500、促銷 −$500、應付 $500。讀畫面時容易誤以為 500−500=0，驗收時請照此算法核對 |
| 左下：付款方式 | 與 `/summary` 相同的 4 欄付款按鈕格線 |
| 右側 | 「發票方式」卡、「發票明細列印」開關、付款摘要清單、「完成結帳」（`salon-checkout-btn`） |

按「返回」後、換頁前會短暫顯示置中的載入圈（避免看到金額瞬間歸零）。

---

## 業務流程索引

| 流程 | 參考檔案 |
|------|---------|
| 進入付款頁（守門條件）、畫面與返回行為 | `references/01-enter-and-review.md` |
| 付款方式與 `/summary` 的差異（宜睿禁用、外送、信用卡） | `references/02-payment-differences.md` |
| 完成結帳、進度彈窗與失敗處理 | `references/03-complete-checkout.md` |
| 現金、鍵盤、付款摘要、互斥提示文字等共用操作 | `entries/summary/references/02～04-*.md` |

---

## 與 `ragdoll-project-knowledge` 的分工

本文件只記錄操作路徑與畫面。美容付款流程、促銷四來源截頂計算、未付款單帶入鎖定等業務規則的權威來源
是同專案 `ragdoll-project-knowledge` skill（`Ragdoll/.claude/skills/ragdoll-project-knowledge/
references/modules/salon.md`、`salon-summary-and-validators.md`、`salon-unpaid-sale-import.md`、
`decisions/salon-summary-back-reopen-unpaid-dialog.md`），本文件不重複維護規則細節。

---

## 重要限制（2026-12-16 依原始碼核對）

- 美容付款頁只提供「完成結帳」；「後付款」在 `/checkout` 的美容結帳優惠彙整對話框。
- 本頁沒有「取消交易」按鈕，離開的唯一途徑是左上「返回」，鎖定條件見 `references/01-…`。
- 帶入既有未付款單（鎖定匯入單）時，金額原封不動沿用匯入快照（除非在對話框編輯過促銷細項）；
  在本頁按「返回」＝放棄補款，整組清空並回到未付款單清單重選。
- 「完成結帳」的唯一硬失敗點是「建立銷售紀錄」，其餘步驟失敗只標記錯誤（見 `references/03-…`）。
  **但刷卡授權成功已落地時只做收尾**（RD-8430），見 `entries/summary/references/05-…`。
- **帶入未付款單時，刷卡、One 碼、宜睿、大哥付、完成結帳前都會重查原單是否仍為未付款**，
  等待期間鎖住返回鍵與付款內容；「完成結帳」按鈕在重查狀態中也停用並顯示「處理中...」。
- **月卡使用預約**：確認結帳時預約，**每 2 分鐘心跳續約**；按「返回」時歸還。
- 無裝置機台（美容工作台）沒有錢櫃與發票機，完成結帳的開錢櫃與列印發票步驟標 skipped。

## 已修正的舊疑點（2026-09-30 提出，2026-12-16 確認已修）

1. ~~先收現金、再用「信用卡」全額入口刷卡會取代已輸入的現金~~ → **已修**（RD-8278）：
   `shouldStoreCreditAsSidecar` 判定，已有主付款時寫入指定金額副付款，現金保留。兩頁行為一致。
2. ~~商品側信用卡指定金額後返回鍵未鎖、美容側已鎖，兩頁不一致~~ → **已修**：商品側補上，
   兩頁都鎖。

## 待確認事項（2026-12-16 更新後仍未實機驗證）

1. **信用卡授權成功即落地**在美容單的完整路徑（建單失敗、取號逾時、強制取消退款）。
2. **大哥付分期付款**在美容單的實際走法（通路固定 STORE，恆可用）。
3. **帶入未付款單的重查**與**月卡預約心跳**的實際行為。
4. 宜睿對包月／住宿／安親的停用提示文字（需住宿或安親服務資料）。
