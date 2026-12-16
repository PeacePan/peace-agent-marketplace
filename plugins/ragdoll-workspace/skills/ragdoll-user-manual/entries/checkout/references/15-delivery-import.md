# 外送匯入與外送相關檢查

> 來源：原始碼（`next/app/checkout/components/import-delivery-dialog/`、
> `delivery-picking-dialog/`、`delivery-amount-mismatch-dialog.tsx`、
> `use-delivery-amount-mismatch-dialog.tsx`、`helpers/delivery-picking.ts`、
> `helpers/delivery-amount-check.ts`、`helpers/delivery-mark-channel.ts`）
> + 知識庫（`modules/delivery-import.md`「金額一致性守門」）
> + E2E Page Object（`import-delivery-dialog.ts`、`delivery-picking-dialog.ts`、
> `delivery-amount-mismatch-dialog.ts`、`delivery-mark-form-dialog.ts`）與
> `test/e2e/6-delivery-import/`、`test/e2e/6-delivery-mark-print/`。
>
> ⚠️ **2026-12-16 撰寫，僅依原始碼＋知識庫＋E2E Page Object，未經 runtime 驗證**。

## 外送的四個不同東西（容易混淆，先分清）

| 名稱 | 是什麼 | 入口 |
|---|---|---|
| **外送匯入** | 從外送平台把訂單帶入購物車，產生非門市通路的銷售單 | `/checkout` 條碼輸入框右側「外送」按鈕 |
| **外送付款方式** | 付款頁的付款按鈕（UberEats／Foodomo／FoodPanda／寵速配） | `/summary` 左下付款區 |
| **外送揀貨數量檢查** | 平台帶入單小計後的逐項刷入核對 | 小計守門通過後自動開啟 |
| **標記外送單** | 把一筆銷售標記為「送貨到府」並記錄收貨資訊 | `/summary` 右側「標記外送單」按鈕 |

通路模式（`mode`）三種：`idle`（一般門市銷售）、`platform_imported`（平台帶入）、
`manual_channel_only`（手動建立外送單）。**只有 `platform_imported` 會開揀貨彈窗**；
手動建立外送單的商品本來就是門市自己一件件刷進去的，維持總件數核對。

---

## 一、外送匯入對話框（`ImportDeliveryDialog`）

> 來源：原始碼（`next/app/checkout/components/import-delivery-dialog/`、
> `next/lib/stores/standby/imported-delivery-order/`、`electron/main/delivery-import/`）
> + 知識庫（`modules/delivery-import.md`）
> + E2E Page Object（`import-delivery-dialog.ts`）與 `test/e2e/6-delivery-import/`。

入口：商品模式下，條碼輸入框右側的「外送」按鈕（`data-testid="import-delivery-trigger"`）。
容器 `data-testid="import-delivery-dialog"`。

### 目的：受控結帳模式

把外送平台的訂單帶入 POS 結帳流程後，進入「**受控結帳模式**」：商品價格鎖定平台定價、
折扣 pipeline 短路、UI 防呆鎖定。

### 四個步驟

| 步驟 | 容器 testid | 內容 |
|---|---|---|
| ① 選平台 | `platform-select-step` | 「請選擇要切換的外送平台通路」：UberEats／FoodPanda／Foodomo／**寵速配**，另有「手動建立外送單」`platform-manual-channel`。提示「需連線中台才能查詢平台訂單」 |
| ② 選訂單 | `order-list-step` | 訂單列表：訂單編號、商品數量、訂單金額、建立時間、等待時間、配送狀態。每列 `order-row`，「帶入」`order-list-import-button` |
| ②b 寵速配輸入編號 | `fast-buy-input-step` | 寵速配**不走列表查詢**，改輸入訂單編號：`fast-buy-order-input`（placeholder「請輸入寵速配訂單編號」）+「確認」`fast-buy-confirm-button`（三層驗證） |
| ③ 選促銷與整單折扣 | `promotion-select-step` | 促銷清單（促銷名稱、促銷編號、促銷期間、備註；無適用時「無適用促銷」）+ 整單折扣清單（整單折扣名稱、折扣編號；無適用時「無適用整單折扣」），捲動區 `promotion-select-scrollarea`／`order-discount-select-scrollarea`，整單折扣可多選（全選框 `order-discount-header-checkbox`），「確認」`promotion-confirm-button` |

**列表排序**：三個平台的列表一律依建立時間**新到舊**，預設選取第一筆即最新一筆。

### 手動建立外送單（`manual_channel_only`）

選「手動建立外送單」時不查平台，商品由門市自己一件件刷進購物車。

> **與平台帶入單的關鍵差異**：手動建立外送單**不開揀貨彈窗**（商品本來就是自己刷的，
> 逐項再刷一次沒有核對意義），維持 RD-7796 的總件數核對；但**購物袋守門仍然適用**。

### 缺料與匯入失敗

| 情況 | 畫面 |
|---|---|
| 訂單有品項在本地查無料件 | `missing-item-row` 逐列列出 |
| 匯入過程失敗 | `import-result-error`（`import-result-error.tsx`） |

### 帶入後的行為

- 通路寫入 `useImportedDeliveryOrder`，小計與確認結帳的金額守門改走外送分支
  （見下方第三節）。
- 購物袋售價：寵速配在 `scanItem` 層直接歸零；其他通路的袋子由包裝費促銷處理。
- 帶入進行中 Dialog 關閉互動全部守門。
- 訂單快取 TTL 5 分鐘（`orderCache`），換 channel 時清掉。

---

## 二、外送揀貨數量檢查（RD-7805）

### 觸發

小計守門全過 + 換購快照還原後，`mode === 'platform_imported'` 且通路在正向白名單
（UberEats／foodpanda／Foodomo／寵速配）內。**美容模式排除**（美容單無商品件數可核對）。

與 RD-7796 的「檢查數量」欄位**互斥**——同一個 `requiresDeliveryPicking()` 同時決定
「開不開揀貨彈窗」與「顯不顯示檢查數量欄位」，不會雙重核對或雙重放行。

### 版面

標題「外送揀貨數量檢查」+ 通路 Badge。開窗時已揀歸零、自動 focus 刷入欄；條碼表
（主 + 副條碼）載入前輸入框 disabled、placeholder「條碼載入中...」。

### 操作步驟

1. 在刷入欄（`delivery-picking-input`，placeholder「請刷入商品條碼 / 貨號」）逐項刷入
   條碼或貨號，按 Enter 或「確認刷入」。
   - 比對順序：貨號直接命中 → 主／副條碼（UPC-A 前導 0 會展開比對）。
   - 查無 →「購物車內查無此商品：{輸入}」。
   - **超刷不在刷入當下攔截**：已揀達應揀後再刷仍照實 +1，只 toast
     「{名稱} 已超過應揀數量，請重置該品項重新刷入」，並在表格上標紅。
2. 對照明細表逐列核對。欄位：狀態圖示／貨號／商品名稱／應揀／已揀／重置；
   每列 `delivery-picking-row-{貨號}`。未達灰叉、達標綠勾、超刷紅三角。
   已揀為 0 時「重置」disabled。
3. 全部品項「已揀 = 應揀」後按「**揀貨完成，繼續結帳**」
   （`delivery-picking-confirm`）。未湊齊就按 →「尚有商品未刷入完成，無法確認」。
4. 另有「重新刷入」（全部歸零）與「取消」。

進度顯示「揀貨進度 N / M」（`delivery-picking-progress`）；有超刷時另顯示紅字
「有品項超過應揀數量，請重置該品項後重新刷入」（`delivery-picking-over-hint`）。

### 放行條件

`isComplete` 要求**每一列**已揀 = 應揀（且清單非空），**不只比總數**——A 超刷 1、B 少刷 1
時總數相等但實際揀錯，逐列比對才擋得住。超刷列要**重置該列重刷**才能放行。

### 完成後

以**空選擇**直接呼叫 `handleAddonGiftConfirm([])`，**跳過加購與贈品彈窗**直接進促銷結算
（受控結帳三 tab 本就全鎖，跳過必然空選的步驟，金額與促銷計算路徑不變）。

### 提示策略

刷入成功與歸零成功**不 toast**（連刷十幾件會疊出一整排提示遮住明細表）；toast 只留給需要
停下來處理的異常：查無此商品、超過應揀數量、未湊齊就按確認。

> 應揀口徑取自**購物車**而非訂單快照（門市改數量後清單跟著走，不會出現「訂單要 2 件、
> 購物車剩 1 件」的永久卡死）。依 `name` 聚合（部分變價會把同一 name 拆成兩列），
> 排除運費料件，購物袋料件照列。

---

## 三、外送平台金額不一致（僅 UberEats）

### 觸發

促銷結算「確認結帳」守門第 6c 步：UberEats 帶入單線上重取平台最新總額後，
`posTotal − 袋數 × 袋價 ≠ 平台總額`（平台總額 ≤ 0 時不比對）。

### 版面與操作

AlertDialog `data-testid="delivery-amount-mismatch-dialog"`，標題「外送平台金額不一致」，
說明「請確認是否需要變價，或有缺貨退款品項被掃入購物車」。

| 元素 | data-testid |
|---|---|
| POS 結算總計 | `delivery-amount-mismatch-dialog-pos` |
| 平台訂單金額 | `delivery-amount-mismatch-dialog-platform` |
| 差額 | `delivery-amount-mismatch-dialog-difference`（「$N（POS 較平台少）」或「POS 較平台多」） |
| 返回修改 | `delivery-amount-mismatch-dialog-back`（主要樣式，**Esc 同效**） |
| 仍要結帳 | `delivery-amount-mismatch-dialog-continue`（次要樣式） |

### 各通路的金額守門差異

| 通路 | 守門 |
|---|---|
| 寵速配（FAST_BUY） | 金額守門在購物袋必需檢查**之前**：不一致直接 toast 擋下，不給「仍要結帳」 |
| UberEats | 購物袋檢查**之後**線上重取平台總額（5 秒逾時、失敗退回帶入金額）→ 比對 → 跳本彈窗 |
| foodpanda／Foodomo | **不比對** |

通過後、導頁前才把 UberEats 最新總額寫回 store。

---

## 四、購物袋料件守門

兩個位置會檢查：

1. **小計守門第 5 步**：通路為 `platform_imported` 或 `manual_channel_only` 時，
   `normalItems` 中無購物袋料件 → warning toast
   「寵速配、UberEats、FoodPanda、Foodomo 訂單需至少有一筆購物袋料件」。
2. **確認結帳守門第 6b 步**：`bagPolicy.required` 且袋數為 0 → 同一則 toast 擋下。

購物袋料件以名稱白名單 `isShoppingBagItem` 判斷；異業合作守衛的「購物車是否有其他商品」
也用它過濾（塑膠袋不視為其他商品）。

> 寵速配帶入的購物袋在 `scanItem` 層直接歸零（`FAST_BUY + isShoppingBagItemName → price = 0`）；
> 其他通路的袋子由包裝費促銷處理，不在 scanItem 層歸零。

---

## 注意事項

- `delivery-picking-dialog.ts` 的 Page Object 檔頭註解寫「含手動建立訂單」，但程式碼
  `requiresDeliveryPicking` 只認 `platform_imported`——**以程式碼為準**。
- 揀貨彈窗不受門市檔「檢查數量關閉區間」影響（那是外送流程當下唯一的核對手段，一律開啟）。
- 揀貨狀態 `pickedMap` 是彈窗 local state（不寫 store、不寫 DB），**開窗即歸零**，
  避免關窗期間購物車變動的髒狀態。
- 標記外送單的完整操作見
  `entries/summary/references/05-invoice-delivery-mark-and-complete.md`。