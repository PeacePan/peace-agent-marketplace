# 小計與結帳送出（商品模式）

> 來源：原始碼（`next/app/checkout/components/checkout-summary.tsx`、
> `next/app/checkout/page.tsx` 的 `handleSubtotalClick`／`proceedToAddonGift`／
> `confirmAddonGiftSelection`、`helpers/qty-check.ts`、`helpers/subtotal-bag-check.ts`、
> `helpers/customer-order-qty-check.ts`、`helpers/delivery-picking.ts`）
> + 知識庫（`references/workflows/checkout-flow.md` Step 4、`modules/checkout.md`
> 「檢查數量守門」「客訂數量守門」「外送揀貨數量檢查」）
> + E2E Page Object（`test/e2e/pages/checkout-page.ts` 的 `clickSubtotal`／`fillQtyCheck`）。
>
> ⚠️ **2026-12-16 更新，僅依原始碼＋知識庫＋E2E Page Object，未經 runtime 驗證**。
> 2026-09-08 版本曾對 dev 環境截圖驗證過結帳摘要卡的版面；本次改寫未重做。

## 適用情境

購物車已加入商品、已開帳、已登入銷售員後，按右側「結帳摘要」卡的「**小計**」送出結帳。
小計是整條結帳流程的入口：往後會依序經過**小計守門 → 加購與贈品彈窗 → 促銷結算對話框
→ `/summary` 付款頁**。

```
小計 → ① 守門鏈（開帳／銷售員／購物車／發票／購物袋／檢查數量／客訂）
     → ② 換購快照還原（有換購時）
     → ③ 分岔：平台帶入外送單 → 外送揀貨彈窗（完成後跳過 ④）
              其他           → 商品促銷預算 → ④ 加購與贈品彈窗
     → ⑤ 促銷結算對話框（依促銷設定而定，可能不出現）
     → ⑥ 確認結帳守門 → /summary
```

④ 見 `06-addon-gift-dialog.md`，⑤⑥ 見 `07-promotion-summary-dialog.md`。

## 結帳摘要卡（右側）

| 元素 | data-testid | 說明 |
|---|---|---|
| 銷售小計／總金額 | `cart-total-display` | 有折扣時另顯示折扣金額 |
| 檢查數量輸入框 | `qty-check-input` | placeholder「請輸入商品總件數」，只收數字 |
| 「小計」按鈕 | `subtotal-btn` | 處理中顯示 spinner +「資料處理中...」 |
| 「全部清除」按鈕 | `clear-all-btn` | 二次確認 `clear-all-confirm` |
| 交易暫結面板 | — | 見 `09-suspend-transaction.md` |

### 「小計」按鈕的 disabled 條件

`isLoading || disabled || isSubtotalLockedByQtyCheck`：

- `isLoading` = 連線檢查中｜點加金兌換中｜小計處理中｜會員權益刷新中｜暫結還原中。
- `disabled` = `isCheckoutDisabled`，即開帳狀態 `reportStatus !== 'OPENED'`
  （見 `02-open-register.md` 的 `guardCheckout`）。
- `isSubtotalLockedByQtyCheck` = 檢查數量欄位**有 focus 且值為空**時鎖定
  （防掃描槍的 Enter 誤觸）。

### 檢查數量欄位（RD-7796）

- **件數口徑**：`getCartItemCount()`（一般 + 變價 + 時價）。變價列計入；贈品與加購由後續
  彈窗才加入，**不在口徑內**。
- **畫面刻意不顯示件數**（小計按鈕與商品明細標題都不顯示），防止人員照抄畫面件數規避
  人工點數核對。
- **顯示條件**（`showQtyCheck`）：非美容模式、非平台帶入外送單、且不在門市檔關閉區間
  （`pos_store.disableCheckAmountStartAt/EndAt` 兩者皆有設定且涵蓋當下時不顯示；
  fail-safe：讀取失敗維持開啟）。
- **清空機制**：購物車任何加刪／調量都會清空已輸入的檢查數量（以三列表 `uuid:amount`
  派生的簽章監聽）。
- **Enter 鍵**：欄位內按 Enter 與按「小計」按鈕走**同一套完整守門**。

## 小計守門鏈（`handleSubtotalClick`，依序）

任一項不通過就停在結帳頁，**不會**開啟後續彈窗。

| 順序 | 檢查 | 觸發條件 | 不通過時的行為 |
|---|---|---|---|
| 0 | 重入防護 | 小計處理中或暫結還原中 | 直接 return（無提示） |
| 1 | 開帳守門 `guardCheckout()` | `reportStatus === 'REOPEN'` | toast「已超過營業時間，請先至功能選單重新開帳」 |
| 1b | 同上 | `reportStatus !== 'OPENED'` | toast「請先至功能選單進行開帳」 |
| 2 | 銷售員 | 未登入銷售員 | 業務提示「請先登入銷售員」 |
| 3 | 購物車 | 無商品 | 業務提示「請先加入商品」 |
| 4 | 發票格式 | `invoiceError` 有值 | 業務提示「發票資訊有誤，請先確認發票選項」 |
| 5 | 外送購物袋 | 通路為 `platform_imported` 或 `manual_channel_only`，且 `normalItems` 中無購物袋料件 | warning toast「寵速配、UberEats、FoodPanda、Foodomo 訂單需至少有一筆購物袋料件」 |
| 6 | 檢查數量 | 非平台帶入外送單，且不在門市檔關閉區間 | 空值 → focus 欄位、**無提示**；不一致 →「輸入數量有誤，請重新核對刷入的購物車商品總數」+ focus + 全選 |
| 7 | 客訂缺貨 | `sourceCustomerOrderName` 有值，且重查客訂明細後購物車未涵蓋 | 開啟「客訂數量不足」AlertDialog（見下） |
| 8 | 續行 | 以上全過 | 進入 `proceedToAddonGift()` |
| catch | 任何例外 | — | 業務提示「換購快照載入失敗，請重試」 |

> 購物袋判斷只看 `normalItems`（變價／時價不計），以名稱白名單 `isShoppingBagItem` 判斷。
> 客訂核對查不到明細、斷網、查詢失敗一律**放行**（缺口查不出來就不阻斷結帳）。

### 客訂數量不足彈窗（RD-7293）

`data-testid="customer-order-shortage-dialog"`，標題「購物車商品數量不符合客訂單所需」，
說明「以下客訂商品的購物車數量少於客訂數量。可返回補足數量，或改以不綁定客訂單的方式繼續
結帳（本筆銷售不會掛回客訂單，客訂單維持未結狀態）。」

每列 `customer-order-shortage-row`：「{名稱} 客訂數量 N 購物車數量 N 尚差 N」。

| 按鈕 | data-testid | 行為 |
|---|---|---|
| 重新確認 | `customer-order-shortage-recheck` | 關閉彈窗留在結帳頁補足數量，**不解除綁定**（補足後仍會掛回客訂單） |
| 不綁客訂，繼續結帳 | `customer-order-shortage-continue` | 解除綁定後續行 `proceedToAddonGift()`；客訂單維持未結 |

## `proceedToAddonGift()`：換購還原與分岔

1. **換購快照還原**（僅 `exchangeStandby.snapshot !== null`）：`importExchangeSnapshots()`
   載入商品促銷／整單折扣／折扣碼三類快照，失敗則 return 停在購物車；商品有變動時 toast
   「商品已變更，促銷資訊將重新驗證」。商品未變動時再還原會員優惠券／會員點數／加購贈品／
   點加金；已變動時只還原優惠券與點數，加購／贈品／點加金只在第一次小計預選原單
   （彈窗開啟即重驗）。
2. **分岔**：
   - `requiresDeliveryPicking()` 為 true（非美容模式 + `platform_imported` + 通路在
     UberEats／foodpanda／Foodomo／寵速配白名單內）→ 開「外送揀貨數量檢查」彈窗並 return。
     完成後以**空選擇**直接確認，跳過加購彈窗。
   - 否則 → 先算一次商品促銷預算（RD-8224，失敗回 null 不擋）→ 開啟加購與贈品彈窗。

## 全部清除

「全部清除」（`clear-all-btn`，loading 中 disabled）點擊後彈出二次確認對話框（標題「清除」，
內文「請再次確認是否要清除所有資料」），需點擊「確定」（`clear-all-confirm`）才會真正清空，
點擊「關閉」可取消。

## 交易暫結

「小計」列旁另有 `SuspendTransactionPanel`（交易暫結／取回），操作細節見
`09-suspend-transaction.md`。

## 注意事項

- 小計之後的「加購與贈品」彈窗是**固定出現**的；「促銷結算對話框」則**依促銷與折抵設定
  而定**，沒有出現時直接進付款頁。驗收時不要因為促銷結算對話框沒出現就判定流程壞掉。
- 加購彈窗「確認選擇」到促銷結算開啟之間會重查優惠券與點數、重算折扣，這段期間「小計」
  按鈕顯示「資料處理中...」。
- 美容模式的小計邏輯不同（`useSalonOnlineGate` 離線時 disabled、點擊交由父層
  `onSalonSubtotal` 處理、走 9 項前置檢查），見 `11-salon-mode.md`。
- 提示文字統一經過**訊息處理中心**（30 秒去重、連線類改黃色 warning），見
  `07-promotion-summary-dialog.md`「注意事項」。