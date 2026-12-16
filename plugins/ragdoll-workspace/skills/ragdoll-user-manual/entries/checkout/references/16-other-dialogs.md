# 其他對話框子系統（價格查詢、客訂、截角、分批取、專櫃、點數歷程）

> 來源：原始碼（`next/app/sidemenu/dialogs/`（`price-search-dialog`、`customer-order-dialog`、
> `voucher-redemption-dialog`、`batch-pickup-query-dialog`）、
> `next/app/checkout/components/counter-management-dialog/`、
> `store-counter-quick-report-dialog/`、`store-counter-daily-report-dialog/`、
> `point-history-dialog/`、`batch-redemption-dialog/`）
> + 知識庫（`modules/price-search.md`、`customer-order.md`、`voucher-redemption.md`、
> `batch-redemption.md`、`member-history.md`）
> + E2E `test/e2e/6-price-search/`、`10-customer-order/`、`7-voucher-redemption/`。
>
> ⚠️ **2026-12-16 撰寫，僅依原始碼＋知識庫＋E2E，未經 runtime 驗證**。
> 本篇是**操作層級**的總覽，各子系統的完整業務規則權威來源是對應的知識模組。

## 入口總表

| 子系統 | 入口 | 對話框標題 |
|---|---|---|
| 價格查詢 | 功能選單 → 商品分頁「價格查詢」（`menu-price-search-btn`） | 價格查詢 |
| 客訂 | 功能選單 → 商品分頁「客訂」（`menu-customer-order-btn`） | 客訂查詢 / 提領 |
| 截角兌換 | 功能選單 → 商品分頁「截角」（`menu-voucher-redemption-btn`） | 截角兌換 |
| 分批取查詢／退貨 | 功能選單 → 商品分頁「分批取」（`menu-batch-pickup-query-btn`） | 分批取查詢／退貨 |
| 分批取商品兌換 | **商品模式條碼輸入框掃入 MAPE 開頭序號**（沒有選單入口） | 分批取商品兌換 |
| 專櫃管理 | 功能選單 → 商品分頁「專櫃管理」（無 testid，**僅支援專櫃門市才渲染**） | 專櫃管理 |
| 點數歷程 | 促銷結算對話框右欄「點數歷程」（`point-history-btn`）／美容結帳優惠彙整「點數歷程」（`salon-point-history-btn`） | 點數歷程 |
| 回報問題 | 功能選單 → 商品分頁「回報問題／連線異常教學」（`menu-issue-report-btn`） | （系統問題回報） |
| 禮物卡兌換 | 促銷結算對話框右欄「禮物卡兌換」（`gift-card-redeem-btn`）／美容側 `salon-gift-card-btn` | 禮物卡兌換 |

---

## 一、價格查詢（`PriceSearchDialog`）

原本是功能選單側欄開 iframe 導向 Maltese，現為 Ragdoll 內建對話框，**兩個 tab**。

### Tab1 單一料件搜尋

1. 輸入貨號或國際條碼（支援 12／13 碼轉換）→ Enter 或「查詢」。
2. 找到 → 顯示結果標頭（displayName + 貨號・合併條碼）+ **內嵌商品介紹 6 個 tab**
   （與 `10-item-info-and-price.md` 同一個 `ItemInfoContent`）。
3. 查無 → 空狀態，輸入框 placeholder 改為「{關鍵字} 查無符合的料件」。
4. **每次查詢結束後（不論查得或查無）清空輸入框並取回焦點**，讓門市可連續刷入下一筆（RD-8174）。

**帶入購物車**：結帳頁注入 `importItemsToCart` 時（**美容模式不注入**），查得料件後右下顯示
「帶入購物車」按鈕（單筆）。**時價商品／異業合作料件禁帶並顯示原因**。

### Tab2 多筆料件篩選

1. 關鍵字（**空白分隔多個**）→ 本地 SQLite 模糊查詢，限萬達寵物（`subsidiary = 'WP'`）。
2. 查詢完成後整批查詢可售庫存，支援庫存篩選下拉（全部／有庫存／無庫存）。
3. 列表左側顯示勾選欄與底部「帶入購物車」按鈕，可**批次**帶入（時價／異業合作禁止勾選）；
   帶入進行中 Dialog 關閉互動全部守門。
4. 表頭凍結；點列開啟巢狀商品介紹 Dialog。

> 查詢上限 500 筆，截斷時提示縮小關鍵字範圍。
> 多關鍵字時只查 `displayName` 並在 client 端做 AND 過濾。

---

## 二、客訂查詢 / 提領（`CustomerOrderDialog`）

客訂單＝客人訂貨（缺貨調貨）的單據：建單 → 調貨 → 到貨通知 → 分次提領 → 結案。
資料主檔在中台（`poscustomerorder`），**Ragdoll 不落地**。

### 入口守門

無銷售員時 toast「請先登入銷售員」且不開啟。

### 查詢

- **搜尋鍵**（單一輸入框、多欄位 OR 疊加、上限 2000 筆）：聯絡電話（含手機正規化）、
  客訂編號、銷售單編號、料件編號、會員編號、發票號碼。
- 列表預設只顯示「未提領／部分未提領」。
- **被篩選隱藏時必須提示**（RD-8381）：關鍵字非空白且有單被篩選擋下時，列表上方顯示
  「另有 N 筆符合搜尋條件的客訂單被篩選隱藏：{篩選項}」與「**顯示這些客訂單**」按鈕。
  按鈕只放寬擋到單的項目（領取狀態加勾被擋的狀態、結帳狀態改不篩選、建立時間只清被越過的那一端）。
  此時空列表文案改為「目前篩選條件下沒有客訂單」。
- **強線上功能**：查詢全部需連線（兩段式 gate：`navigator.onLine` UI 提示 +
  `ragdollAPI.isOnline()` 權威判斷）。建單、異動、取消、提領已改為**本地優先寫入**，
  離線亦可寫入本地表。

### 狀態

| 軸 | 值 |
|---|---|
| 提領狀態 | `NEW` 未提領／`PARTIAL` 部分提領／`DONE` 已提領／`CANCEL` 已取消 |
| 結帳狀態 | **衍生值＝`saleName` 有無**（掛了銷售單＝已結帳），不獨立儲存 |

### 與結帳的連動

- **帶入結帳**：從明細把客訂單商品帶入購物車，`sourceCustomerOrderName` 有值。
  小計時會跑**客訂數量守門**（見 `04-checkout-and-payment.md`）：購物車數量不足時開
  「客訂數量不足」彈窗，二擇一「重新確認」或「不綁客訂，繼續結帳」。
- **全退 × 客訂連動**：全退時關聯客訂由中台 `completeReturnTransaction` 自動處理
  （新單 → 取消、部分提領 → 提光），前端不呈現中繼畫面。
- **標記客訂單**：銷售查詢選取列的「標記客訂單」（`sale-mark-customer-order-btn`）。

### 列印

單張／列表列印都走 `ragdollAPI.printPreview.open()` 列印預覽 gate（RD-8157）。

---

## 三、截角兌換（`VoucherRedemptionDialog`）

把「截角活動（`posvoucher`）」的兌換記錄到中台（`posvoucherlog`）。

### 入口守門（兩關，都是 toast）

| 順序 | 條件 | toast |
|---|---|---|
| 1 | 非正式 WonderPet 會員（暫存、員工都不行） | 「截角兌換前，請先完成會員登入」 |
| 2 | 未開帳（`currentReport` 為 null） | 「請先開帳後再進行截角兌換」 |

### 核心約束

- **必須在線**：直接 insert 中台，不走離線中介路徑。**斷網不能用**。
- **`type = STORE` 限定**：只取 `type === 'STORE'` 的活動，排除 SALON 與 OCARD。
- **以「組」為單位兌換，組數不設上限**（RD-8162）：`amount` 是「一組幾件」，本次兌換總件數
  必須是它的整數倍，不成組不得送出。UI **不夾擠數量**，只在確認兌換時擋下並提示
  「本活動需整組兌換，數量需為 N 的倍數」。
- **可售庫存不擋兌換，只供顯示**：庫存不足、帳面負庫存都不夾擠、不停用加一、不提示。
  列上仍顯示庫存數字與顏色分級（≤0 紅字）供人為判斷。**唯一保留的夾擠是下界 0**。
- **表頭 `amount` ＝ 兌換組數**（`ceil(總件數 / 一組件數)`），中台扣庫只依表身。

### 兌換完成

中台建單成功後顯示**兌換完成彈窗**（活動名稱 + 逐筆料件 + 兌換總數量），
**關閉彈窗才收尾**（關對話框 + **清會員**）；建單失敗維持錯誤提示且對話框不關，可重試。

---

## 四、分批取

分批取有**兩個不同的入口**，容易混淆：

### 4-1 分批取查詢／退貨（`BatchPickupQueryDialog`）

功能選單 →「分批取」開啟。刷入序號查詢該批的兌換狀態，也可對已兌換的項目退貨。

| 元素 | data-testid |
|---|---|
| 刷入欄 | `batch-pickup-scan-input`（placeholder「請刷入需要退貨的商品」） |
| 數量 −／＋ | `batch-pickup-qty-minus`／`batch-pickup-qty-plus` |
| 操作按鈕 | `batch-pickup-operate-btn` |
| 退款金額 | `batch-pickup-refund-amount` |
| 確認退貨 | `batch-pickup-confirm-return-btn` |

### 4-2 分批取商品兌換（`BatchRedemptionDialog`）

**僅商品模式**：條碼輸入框掃入 **MAPE 開頭序號**時開啟。美容模式沒有條碼框，**無進入入口**。

守門：開帳 → 已使用會員優惠折扣券時「已使用會員優惠折扣券，不可使用分批取兌換」→
`validateAndLoad`，`READY` 才開；過期／不存在轉中文業務提示。

標題「分批取商品兌換」+ 會員姓名／編號／手機 +「序號：{序號}」+ 到期時間（無 testid）。

- **主商品區塊**（`master-section`）：「可兌換」「本次兌換」兩欄、兌換期限、
  「可兌換料件」展開鈕（全部可兌換料件與庫存 + 庫存數）。
- 料件卡以 −／＋ 調整數量（＋ disabled：達跨 master 上限或本組合計達可兌換組數）。
- 底部「本次兌換合計 N 件」+「取消」+「**兌換完成**」（送出中或不可送出時 disabled）。

---

## 五、專櫃管理（`CounterManagementDialog`）

**僅 `isSailorCounterClosed` 非 null／undefined（支援專櫃門市）時才渲染**這顆按鈕。

| 元素 | 說明 |
|---|---|
| 店內專櫃狀態開關 | Switch，顯示「開店中」／「打烊」 |
| 專櫃速報 | `StoreCounterQuickReportDialog` |
| 專櫃日報表 | `StoreCounterDailyReportDialog`——產出當日店內專櫃銷售日報表，**需於打烊後操作**；未打烊時按了 toast「店內專櫃日報表需於店內專櫃打烊後才可點選」 |

兩個報表對話框都有各自的列印（`print.ts`）。

---

## 六、點數歷程（`PointHistoryDialog`）

從促銷結算對話框右欄「點數歷程」（`point-history-btn`）或美容結帳優惠彙整
（`salon-point-history-btn`）開啟。

| 元素 | data-testid |
|---|---|
| 容器 | `point-history-dialog` |
| 資料列 | `point-history-row` |
| 合計 | `point-history-total` |
| 載入失敗 | `point-history-load-failed` |
| 「關閉」 | `point-history-close-btn` |

按鈕 disabled 條件：非 WonderPet 正式會員、剩餘點數 0、或離線。

---

## 七、禮物卡兌換

商品側與美容側各一個對話框，**testid 前綴不同**：

| | 商品側 | 美容側 |
|---|---|---|
| 入口按鈕 | `gift-card-redeem-btn` | `salon-gift-card-btn` |
| 序號輸入框 | `gift-card-serial-input` | `salon-gift-card-serial-input` |
| 「驗證」 | `gift-card-verify-btn` | `salon-gift-card-verify-btn` |
| 「確認兌換」 | `gift-card-confirm-btn` | `salon-gift-card-confirm-btn` |
| 員購禁用 | 無 | **有**（`salon-gift-card-user-hint`「員購不可使用點數禮物卡」） |
| 說明文字 | 「輸入禮物卡序號驗證後**兌換**點數」 | 「輸入禮物卡序號驗證後**存入**點數」 |

操作：輸入序號 →「驗證」（Enter 亦可，變動清空驗證結果）→ 顯示有效／無效結果卡 →
「確認兌換」。空序號 →「請輸入序號」。成功直接關閉；失敗 toast 保留。

已套用的禮物卡顯示在促銷結算對話框右欄的「禮物卡點數」／「點數禮物卡」區，
「已存入」不可移除、「待結帳」可移除。

---

## 八、回報問題／連線異常教學（`menu-issue-report-btn`）

功能選單 → 商品分頁。點擊後**收合選單等 550ms** 再呼叫
`ragdollAPI.triggerIssueReport('')`，開啟系統的問題回報流程。

---

## 注意事項

- 客訂與截角兌換都**不落地本地 SQLite**（交易資料非主檔，可提領／可兌換數量必須即時，
  快照會導致超領）。
- 截角兌換**完成後會清會員**——這是刻意的，不是 bug。
- 分批取的兩個入口名稱相近但功能不同：「分批取查詢／退貨」是選單入口，
  「分批取商品兌換」是掃 MAPE 序號觸發。
- 價格查詢的「帶入購物車」在**美容模式不注入**，所以美容模式下兩個 tab 都看不到帶入按鈕。
- 專櫃管理是**條件渲染**，不支援專櫃的門市完全看不到這顆按鈕（不是 disabled）。