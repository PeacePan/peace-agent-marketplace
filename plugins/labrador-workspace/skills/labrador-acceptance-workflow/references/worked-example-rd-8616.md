# 實例：RD-8616 離線交易紀錄接收端

這是用本 SOP 為 RD-8616 規劃並實際執行驗收的紀錄（2026-12-01，dev，合併 commit `e85717b289`，dev 當時跑的是含它的最新版 `db8f521fb3`）。Step 7 表格的預期結果，實測全部符合；實測中發現的修正見文末。

## 卡片摘要

- `POST /api/v1/offline-transaction` 與 `offline_transaction` 表：Ragdoll 結帳、退貨完成後，把離線交易紀錄也送一份給 CRM，存成「待處理」。**只有接收端**；建單的處理 job（RD-8654、RD-8672）與 Ragdoll 改送 CRM（RD-8652、RD-8655）都還沒做。
- 父系 RD-7301（CRM），分支欄位 `RD-8616-feat/labrador/offline-transaction`，卡名沒有 Labrador 字樣，靠分支欄位判定屬於 Labrador。
- 驗收條件 6 條（紀錄見 Jira `customfield_10030`），規格有更多（嚴格校驗、時間格式、併發、角色權限）。
- 權限：資源 `OFFLINE_TRANSACTION`，只支援新增；SYSTEM 與 ADMIN 可呼叫，客服、行銷 403。

## Step 4：版本證據（已實測）

| 證據 | 結果 |
|---|---|
| 合併 commit `e85717b289` 的建置狀態 | `AWS CodeBuild ap-northeast-1 (Labrador) | success | 2026-11-30T02:04:10Z` |
| dev `/api/v1/health` | `{"status":"ok"}` |
| dev Swagger | `POST /api/v1/offline-transaction`、資源 `OFFLINE_TRANSACTION`、tags `["Sale"]`、回應碼 `200,201,400,403,422` |
| `info.version` | `0.10.0`（與 staging 相同，**不能當證據**） |

結論：這張卡已在 dev。路徑是 A（dev 黑箱 HTTP）；條件 2 的「沒有多存一筆」要直接證據的話加路徑 B。

## Step 5：身分

- 「以 Ragdoll 的身分送」→ 應用程式認證卡（RD-8637、RD-8642）未完成，所以用 **SYSTEM**（service token，使用者提供）。
- 權限的 403 驗證：客服與行銷的 token 需要真實使用者，dev 沒有就標 ⚠️，旁證是 `test/offline-transaction.e2e-spec.ts` 的「客服／行銷的使用者 token → 403」與「沒帶 token → 401」。可以用 ADMIN 的 OTP 登入補驗「管理者也能送」。

## Step 6：測試資料與副作用規劃

**資料**：卡片要求「從 dev 中台挑離線交易紀錄，補上 Ragdoll 的時間」：

- 中台 `posofflinetransaction` 取商品銷售、商品退貨、美容銷售、美容退貨各一筆，再加一筆客訂建單（`COMPLETE_CUSTOMER_ORDER_CREATE_TRANSACTION`）、一筆原單開發票的退貨。用 `mcp-wonderpet-table-local`，先 `javacat_switch_environment(env: "dev")`，查詢給日期範圍。
- **要挑 `storeName` 非空的**：中台允許 `storeName` 空值（舊版 POS 沒寫），Labrador 要求必填，空的會 400。
- 門市編號要是 CRM 有的：`GET /api/v1/store`（SYSTEM 有 `R`），欄位是 `storeNo`；沒有的門市編號自己編一個（例如 `ZZ-NOSTORE-RD8616`）用在條件 6。
- 把中台紀錄的 `transactionData`（字串）解析後補時間再轉回字串：
  ```bash
  node -e '
  const record = JSON.parse(require("fs").readFileSync(process.argv[1], "utf8"));   // 中台紀錄（name、taskEventName、storeName、transactionData）
  const data = JSON.parse(record.transactionData);
  data.finishCheckoutArgs = { ...(data.finishCheckoutArgs ?? {}), paidAt: "2026-12-01T11:15:00+08:00" };   // 銷售補 paidAt；退貨改補 finishArgs.finishedAt
  console.log(JSON.stringify({ name: "RD8616-ACC-01", taskEventName: record.taskEventName, storeName: "<CRM 有的門市編號>", transactionData: JSON.stringify(data) }));
  ' <中台紀錄檔> > <暫存目錄>/c1.json
  ```
  送 `+08:00` 的時間，預期回應是換算後的 UTC（`2026-12-01T03:15:00.000Z`），驗「同一瞬間」。

**呼叫清單與副作用**（預期總共約 20 個呼叫，遠低於預設限流每分鐘 60 次；這支端點沒有專屬的 `@Throttle`）：

| 類別 | 呼叫 | 寫入 |
|---|---|---|
| 成功路徑 | 商品銷售、商品退貨、原單開發票的商品退貨、美容銷售、美容退貨各一筆；併發驗證再用一個新編號 | 6 筆 `offline_transaction`（`RD8616-ACC-01`…）；重送不新增 |
| 拒絕路徑 | 銷售缺 `paidAt`、退貨缺 `finishedAt`、客訂、假門市、未列舉欄位、時間無時區、小數秒用逗號、未知事件、無 token | 0 筆，只多稽核紀錄 |

**殘留與清理**：6 筆 `RD8616-ACC-%` 的資料列，**處理 job（RD-8654）上線 dev 之前要清掉**，否則它會讀這些「待處理」紀錄，用裡面的單據內容去建單。清理走路徑 B（須同意）。稽核紀錄無法刪。

**要一次問使用者的事**：SYSTEM token 的取得方式；對 dev 寫入 6 筆的計畫；登入 dev 中台唯讀挑資料（OTP 寄給使用者）；要不要連資料庫驗證與清理。

## Step 7：逐條預期結果

回應欄位：`name`、`taskEventName`、`storeName`、`paidAt`、`finishedAt`、`eGUICanceledAt`、`status`、`createdAt`；不適用的時間是 `null`。

| # | 呼叫 | 預期 |
|---|---|---|
| 1 | 商品結帳（補 `paidAt`） | 201；`name` 與送出相同；`status` 為「待處理」；`paidAt` 與補上的時間同一瞬間；`finishedAt`、`eGUICanceledAt` 為 `null` |
| 2 | 同一筆再送 | 200；`createdAt` 與第一次相同 |
| 3 | 商品退貨、美容結帳、美容退貨 | 各 201；`taskEventName` 對應；退貨帶 `finishedAt`，原單開發票的另帶 `eGUICanceledAt` |
| 4a | 商品結帳不補 `paidAt` | 400 `VALIDATION_FAILED`，訊息只寫欄位路徑，沒有交易資料內容 |
| 4b | 退貨不補 `finishedAt` | 400 `VALIDATION_FAILED` |
| 5 | 客訂建單紀錄（`transactionData` 要是合法 JSON 物件字串） | 422 `TASK_EVENT_NOT_SUPPORTED`。**客訂事件加壞 JSON 會先被擋成 400**（驗證順序），所以用合法 JSON |
| 6 | `storeName` 改成 CRM 沒有的 | 422 `STORE_NOT_FOUND`（時間要先是合法的，才走得到查門市這一步） |

**補充查核**（規格有寫、條件沒列）：

| 路徑 | 預期 | 備註 |
|---|---|---|
| 多帶未列舉欄位 | 400 | 這支掛了嚴格 pipe，所以成立 |
| 時間無時區、純日期、`2026-02-31`、小數秒用逗號（`…:00,5Z`） | 400 `VALIDATION_FAILED`，不是 500 | 逗號小數秒是 PR 補修的案例 |
| 未知任務事件 | 400 | DTO 認的是中台的七種，不在裡面的 400 |
| 同編號併發 N 個（≤ 5） | 恰一個 201，其餘 200，沒有 5xx | `scripts` 沒有現成的，用 `verification-methods.md` 第 5 節的 `fetch` 腳本 |
| 客服、行銷 token | 403 | dev 沒有帳號則 ⚠️，旁證 e2e 的 `it.each` |
| 無 token | 401 | 可以直接驗 |
| 稽核紀錄 | `GET /api/v1/audit-log?resourceNo=OFFLINE_TRANSACTION&recordNo=<name>`（ADMIN）有 201 與 200 兩筆，內容不含交易資料本文 | 需要 ADMIN token |
| 重送內容不同 | 仍回第一次的紀錄、不報錯（程式明寫「不比對也不覆寫」） | 這是設計，不是缺陷；若規格要求比對才列落差 |

**路徑 B 的資料列檢查**（只選需要的欄位，不印 `transaction_data`）：

```sql
SELECT offline_transaction_no, task_event_name, status, paid_at, finished_at, egui_canceled_at, created_at
FROM offline_transaction WHERE offline_transaction_no LIKE 'RD8616-ACC-%' ORDER BY id
SELECT count(*) FROM offline_transaction WHERE offline_transaction_no = 'RD8616-ACC-01'     -- 重送後仍是 1
SELECT offline_transaction_no, transaction_data->'finishCheckoutArgs'->>'paidAt' AS paid_at_in_data FROM offline_transaction WHERE offline_transaction_no = 'RD8616-ACC-01'
```

## 判定時要注意

- 這張卡的接收端是「模擬呼叫端」驗的，每條 ✅ 的「驗證方式」標「實機·dev・模擬 Ragdoll」，未涵蓋範圍寫「Ragdoll 真實送出的整合由 RD-8652、RD-8655 驗；處理 job 由 RD-8654、RD-8672 驗」。
- 條件 2 的「沒有多存一筆」：回應 `createdAt` 相同即可判 ✅（條件自己就是這樣定義的）；有路徑 B 的 `count(*)` 更好，沒有也不扣分。
- 這支端點目前沒有專屬限流，用預設每 IP 每分鐘 60 次；同一間門市多台 POS 共用出口 IP 時，尖峰是否會被 429 擋下，原始碼看不出來，列為「其他觀察」，不影響判定。

## 實測結果與回寫 SOP 的修正（2026-12-01）

**實測**（SYSTEM token，來自使用者建立的 `.env`；測試資料是依契約組出的最小資料，沒有登入中台挑真實紀錄；門市 `211` 取自 `GET /api/v1/store?pageSize=2`，回應是 `{ items, pagination }`，門市編號欄位 `storeNo`，dev 當時共 168 間）：

| 階段 | 呼叫 | 結果 |
|---|---|---|
| 拒絕路徑 | 14 項（無 token、壞 token、條件 4a／4b／5／6、未列舉欄位、四種壞時間、未知事件、壞 JSON、時間非字串） | 全部符合預期的狀態碼與 `errorCode` |
| 成功路徑 | 6 項（條件 1、2、3a～3d） | 全部符合：201／200 的組合、欄位值、UTC 換算、`createdAt` 相同 |
| 併發 | 同編號 5 個 | 恰一個 201、四個 200，建立時間全部相同 |

**回寫 SOP 的修正**：

1. **失敗回應沒有 `X-Request-Id` 標頭**，ID 在本文的 `requestId`。第一批拒絕路徑的腳本只讀標頭，14 個呼叫的 ID 全是空的、事後補不回來（為了補 ID 而重送會多 14 筆稽核紀錄，不值得）。已改寫 `verification-methods.md` 第 1 節。
2. token 放使用者指定、已被 `.gitignore` 忽略的 `.env` 可行；`!` 指令在隔離 worktree 的 session 可能沒有執行，改請使用者在自己的終端機執行。已寫進 `environments-and-auth.md`。
3. 這支端點的 `offline_transaction` 沒有讀取端點，SYSTEM 也只有新增權限，所以「表裡只有一列」「殘留清理」都需要資料庫存取（路徑 B）；沒有時，條件 2 以回應的 `createdAt` 相同判定，殘留清單交給使用者。
