# 會員登入與會員權益

> 來源：原始碼（`next/app/checkout/components/member-login/`、
> `next/lib/stores/checkout/member/use-checkout-member.ts`）
> + 知識庫（`references/workflows/checkout-flow.md` Step 3、`modules/checkout-member.md`、
> `modules/member-alert.md`、`modules/member-coupon.md`、`modules/member-history.md`）
> + E2E Page Object（`test/e2e/pages/checkout-page.ts` 的 `searchMember`／`dismissMemberAlert`、
> `member-alert-dialog.ts`）。
>
> ⚠️ **2026-12-16 撰寫，僅依原始碼＋知識庫＋E2E Page Object，未經 runtime 驗證**。

## 適用情境

右側「會員資訊」卡。登入會員後，各折扣 store 會自動刷新權益（點數折抵、點數折現活動、
會員優惠券），促銷結算對話框右側的「會員優惠券」「會員點數」「折扣碼」也才可用。

## 查詢與綁定

1. 在輸入框（`member-input`，placeholder「手機號碼/會員編號/員工編號」）輸入後按 Enter 或點
   「查詢」（`member-search-btn`）。`Esc` 取消；查詢中按鈕變「取消」（spinner）可中止；
   綁定中 disabled。
2. 模糊三階段查詢（`searchMemberCandidates`）後依筆數分流：

| 筆數 | 行為 |
|---|---|
| 0 筆 | 提示查無 |
| 1 筆 | 直接綁定 |
| ≥ 2 筆 | 開「選擇會員」彈窗（`select-member-dialog`），每列 `select-member-row` 顯示會員編號／名稱／手機／上次消費（門市、美容），按「選取」（`select-member-confirm`）綁定。背景會補上門市／美容最近一筆消費後覆蓋渲染。**關閉只清候選、不綁定** |

3. **綁定正式會員後**，各折扣 store 透過訂閱會員變化自動刷新：點數折抵強制重查、點數促銷
   更新有效活動、會員優惠券更新可用清單。

> 綁定正式會員後會**自動彈出「會員重點資訊」彈窗**（見下），E2E 一律先關掉它再繼續操作。
> 美容帶入未付款單時以 `suppressNextAlert` 跳過。

## 會員卡的四種狀態

### A. 未登入

卡片標題「會員資訊」+ 輸入框 +「查詢」按鈕。

### B. 暫存會員（離線）

黃框卡「暫存會員：{遮罩手機或編號}」+「離線」Badge + 登出 icon 鈕；說明「恢復網路後上傳時
將自動查詢並補填正式會員資料」。

### C. 員工

「員工：{姓名}」+ Badge + 員工編號；三顆按鈕：「歷史消費」（`member-history-btn`）、
「寵物資料」（`member-pets-btn`，開窗前先 `refreshPets`）、「登出員工」。

### D. 正式會員

可折疊卡，標題「會員：{姓名}」+ 等級 Badge（一般／金卡／黑卡）。展開內容：

| 內容 | 說明 |
|---|---|
| 會員編號、手機 | 手機遮罩顯示，眼睛圖示切換（`VisibilityToggle`） |
| 點數 | `MemberPointsInfo` |
| 優惠券張數 | 門市／美容／通用三類分別統計（`MemberCouponInfo`） |
| 升級差額／維持差額 | `MemberAmountInfo` |
| 「歷史消費」 | `member-history-btn` |
| 「會員資料」 | （無 testid）開會員資料彈窗 |
| 「優惠券」 | （無 testid）開會員優惠券彈窗 |
| 「登出會員」 | 中止查詢 + `clear()` + **回滾已套用會員優惠券** + `resetInvoice()` |

## 會員重點資訊彈窗（`member-alert-dialog`）

**正式會員一進 store 就自動開啟**。`data-testid="member-alert-dialog"`，footer 只有「關閉」
（`member-alert-close-btn`）。

| 區塊 | 內容 |
|---|---|
| 身分列 | 姓名、等級、會員編號、點數（金額）、優惠券張數 |
| **發票帶入列** | `member-alert-invoice-bar`：「載具」「統編」各一組帶入，帶入即切發票類型、寫入、**關閉彈窗**（RD-8295 從底部上移）。提示「發票資訊若需更新，請引導客人至寵物公園 APP 進行編輯」 |
| 推薦商品與建議 | 每寵一張卡（需 SIIR 開關命中且有登記寵物） |
| 購買與帳號狀態 | 四欄：過去是否購買飼料／LINE 帳號綁定狀態／APP 下載狀態／**過去是否曾美容消費**（RD-8724 新增，「已消費／未消費」，判準為 `emLastGroomingAt` 或 `emLastWashAt` 任一有值） |
| 未提領與待辦提醒 | 五欄：分批取（7 天內）、分批取（8-30 天）、已結客訂（待提領）、未結客訂（待付款）、美容未付款 |

## 其他會員對話框

| 對話框 | 觸發 | 內容 |
|---|---|---|
| 歷史消費 `member-history-dialog` | `member-history-btn` | 標題「{姓名} 的歷史消費」，近 2 年；**6 個 tab**：門市訂單／分批取訂單／分批取兌換單／寵日配訂單／截角兌換／美容服務。明細列 `member-history-item-cell-*`、美容卡 `grooming-*` |
| 會員資料 `member-detail-dialog` | 「會員資料」／員工「寵物資料」 | 基本資料、會籍、可用點數、寵物資訊 +「新增寵物」+ 每寵「編輯」。員工版標題「寵物資料」 |
| 會員優惠券 `member-coupon-dialog` | 「優惠券」 | 標題「會員優惠券」，三段：通用 → 門市 → 美容；紙本券 disabled 顯示 |

### 新增／編輯寵物（`add-pet-form`）

內嵌表單「新增寵物資料」／「編輯寵物資料」。

- **必填**：寵物名稱、種類、品種、性別、飼養狀態、年齡、出生/領養時間。
- **選填**：紙本月卡編號、標籤。
- 按鈕「取消」「儲存／儲存修改」。新增走中台 insert，**共用會員 XXXX 由中台擋**。

## 帶入會員（退貨流程用）

`bring-in-member-button/` 不在 `/checkout` 主頁，掛在銷售查詢明細
（`sale-detail-dialog`、`salon-sale-detail-dialog`）的「帶入會員」`bring-in-member-btn`。
美容購物車有內容且會換會員時，先開確認框「確定帶入會員？」
（`bring-in-member-confirm-dialog` / `bring-in-member-confirm-btn`）；帶入成功清發票資料並
關閉明細。見 `14-sales-query-and-return.md`。

## 注意事項

- 會員卡是 `MemberLogin`，其 key 隨 `inputResetVersion` 變化：**全部清除、切模式、暫結、
  復原、關帳清空**時整個重掛。
- 折扣碼**不走會員訂閱**：會員身分改變時 `usePosCoupon` 反而會清空候選折扣碼，所以暫結還原
  要等會員綁定之後才把折扣碼帶回（見 `09-suspend-transaction.md`）。
- 促銷結算對話框的「會員優惠券」「折扣碼」在**未登入會員**時停用；「會員點數折抵」在
  **離線、平台帶入外送單、購物車含店內專櫃料件或異業合作料件**時停用。
- 會員登出會回滾已套用的會員優惠券並重設發票——這是「返回付款頁」與「登出會員」都會動到
  優惠券的原因。