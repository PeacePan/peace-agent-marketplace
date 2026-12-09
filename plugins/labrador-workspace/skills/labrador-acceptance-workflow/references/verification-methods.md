# 驗證方法

對應 SKILL.md 的 Step 7。環境固定是 dev（見 SKILL.md「環境規則」）；token 怎麼取得見 `environments-and-auth.md`。

## 目錄

1. HTTP 契約：模板與請求內容
2. 回應判讀：錯誤形狀與狀態碼
3. 驗證模式：寬鬆與嚴格
4. 權限驗證
5. 冪等與併發
6. 資料落地：回應、稽核紀錄、資料庫
7. migration 與表結構
8. 批次 job
9. 中台 push 端點
10. 外部系統
11. 文件類條件
12. 常見陷阱

---

## 1. HTTP 契約：模板與請求內容

shell 狀態不會跨工具呼叫保留，函式要在用到它的同一個呼叫裡定義（或存成暫存目錄內的檔案再 `source`）。zsh 不會對未引號的變數斷詞，JSON 一律用檔案帶，不要塞在命令列。

```bash
BASE=https://crm-api-development.wonderpet.asia
TOKEN_FILE="$CLAUDE_JOB_DIR/tmp/labrador-token"     # 權限 600；用完刪除

# 用法：lab <方法> <路徑> [JSON 請求檔]。印出回應標頭、本文與狀態碼；不印請求標頭，所以 token 不會出現
lab() {
  local method="$1" path="$2" body="${3:-}"
  if [ -n "$body" ]; then
    curl -sS -m 30 -X "$method" "$BASE$path" -H "Authorization: Bearer $(cat "$TOKEN_FILE")" \
      -H 'Content-Type: application/json' --data @"$body" -D - -w '\nHTTP=%{http_code}\n'
  else
    curl -sS -m 30 -X "$method" "$BASE$path" -H "Authorization: Bearer $(cat "$TOKEN_FILE")" \
      -D - -w '\nHTTP=%{http_code}\n'
  fi
}
```

- **成功回應**的標頭有 `X-Request-Id` 與 `X-Timestamp`；**失敗回應（400、401、422）沒有這個標頭**（RD-8616 驗收實測），ID 在本文的 `requestId` 欄位。兩種都是稽核紀錄與日誌的對照鑰匙，**每個呼叫都記下來**；腳本要兩處都取，只讀標頭的話錯誤路徑的 ID 會全是空的，事後補不回來。
- **不要用 `curl -v`、`set -x`**：會把 `Authorization` 印出來。
- 請求內容有「JSON 裡的 JSON 字串」時（例如 `transactionData` 是字串），用 `node` 產生，避免跳脫字元出錯：
  ```bash
  node -e '
  const inner = { /* 內層物件 */ };
  console.log(JSON.stringify({ name: "…", transactionData: JSON.stringify(inner) }));
  ' > <暫存目錄>/body.json
  ```
- 無 token 的探針：把 `-H "Authorization: …"` 拿掉即可。
- 暫存檔（請求內容、回應）放暫存目錄，不放進 repo。

## 2. 回應判讀：錯誤形狀與狀態碼

失敗回應一律是 `{ statusCode, errorCode, message, requestId, timestamp }`（`AllExceptionsFilter`）。**斷言要看 `errorCode`**，因為同一個狀態碼可能代表不同意義。

| 狀態 | `errorCode`（常見） | 代表 | 呼叫端該不該重送 |
|---|---|---|---|
| 400 | `VALIDATION_FAILED` | 欄位缺漏、格式錯、嚴格模式下多帶未列舉欄位（`DomainValidationError` 與 `ValidationPipe`） | 不重送，改了再送 |
| 401 | `UNAUTHORIZED` | 沒帶 token、簽章錯、過期（**不分原因**）；`/auth-temp/signin` 的 `INVALID_OTP` | 不重送 |
| 403 | `FORBIDDEN`、`FORBIDDEN_FIELD` | 沒有角色、沒有該資源該動作的權限、端點沒標 `@AccessResource`（連管理者也進不去）；欄位級授權 | 不重送 |
| 404 | `NOT_FOUND`、`USER_NOT_FOUND` | 查無資料 | 視情況 |
| 409 | 衝突類 | `ConflictError` | 視情況 |
| 422 | 各模組自己的 `DomainError` 碼 | 業務規則確定不會好（例：`TASK_EVENT_NOT_SUPPORTED`、`STORE_NOT_FOUND`） | **不重送** |
| 429 | `TOO_MANY_REQUESTS` | 限流 | 稍後 |
| 500 | `INTERNAL_ERROR` | 未預期錯誤，不洩漏細節；也可能是稽核寫不進去 | 可重送 |
| 502 | `JAVACAT_UNAVAILABLE`、`JAVACAT_AUTH_FAILED` | 中台連不上 | 可重送 |

push 端點（`/migration/*/push`）是例外：邊界違反整批 400，通過邊界後的單筆錯誤**不回 422**，而是整批 200、該筆在 `results[]` 標失敗（見第 9 節）。

## 3. 驗證模式：寬鬆與嚴格

- 全域的 `ValidationPipe` 是**寬鬆**的：多帶未列舉的欄位不報錯、也不剝除（Labrador 多數端點接的是上游 schema）。
- 端點自己掛 `strictValidationPipeOptions()` 才是**嚴格**：多帶未列舉欄位回 400。
- 所以規格寫「未列舉欄位回 400」要先確認該 controller 有掛嚴格 pipe；寬鬆端點多帶欄位沒被擋**不是缺陷**。判斷方式：讀 controller 有沒有 `@UsePipes(new ValidationPipe(strictValidationPipeOptions()))`。
- query 與 path 參數沒有隱式轉型：布林要用 `@BooleanQueryParam()` 之類的裝飾器，`?includeDeleted=false` 才不會被當成 `true`；驗布林與數字參數時兩種值都試。

## 4. 權限驗證

- 權威來源是 `Labrador/docs/role-permission-matrix.md`（各角色在每個資源上的初始權限、各資源支援的動作）與 Swagger 上端點的 `x-resource-no`。
- **SYSTEM 不是萬能**：只有權限矩陣裡有列的資源與動作；多數資源只有 `R`。
- **ADMIN 全放行，但資源「支援的動作」是所有人的硬上限**：端點的動作不在資源支援範圍內，連管理者都是 403。
- admin-only 資源：`ROLE`、`USER_ROLE`、`ROLE_PERMISSION`、`AUDIT_LOG`，不能開給其他角色。
- 動作由 HTTP method 推得（`POST`→新增、`GET`→查詢、`PATCH`／`PUT`→修改、`DELETE`→刪除），`@AccessAction` 可覆寫（例：`POST /migration/posmember/reconcile` 標 `read`）。
- 實際生效的權限值以 `GET /api/v1/role-permission`（ADMIN）為準，初始矩陣之後管理者可能調整過。
- 驗收做法：每個「角色 × 動作」一列。**dev 拿得到對應 token 的才實測**（見 `environments-and-auth.md` 4.3），其餘標 ⚠️ 並引用 PR 的權限 e2e 測試。
- 回應要區分 401（沒身分）與 403（有身分沒權限）。

## 5. 冪等與併發

- **重送**：同一個鍵送兩次，預期第二次回「既有紀錄」（常見是 200，第一次是 201），且關鍵欄位（例如 `createdAt`）與第一次相同；**不要重送內容不同的版本**去驗「不覆寫」以外的行為，除非規格寫了。
- **併發**：同一個鍵同時送 N 個，預期恰好一個是新增（201）、其餘是既有（200），全部都不是 5xx。N 取小一點（≤ 5）：預設限流每個 IP 每 60 秒 60 次，而且併發會壓縮在同一瞬間。可以用這支（暫存目錄內；Node 22 內建 `fetch`）：
  ```js
  'use strict';
  const fs = require('node:fs');

  const [baseUrl, path, bodyFile, countText] = process.argv.slice(2);
  const token = fs.readFileSync(process.env.TOKEN_FILE, 'utf8').trim();
  const body = fs.readFileSync(bodyFile, 'utf8');
  const count = Number(countText);

  (async () => {
    const results = await Promise.all(
      Array.from({ length: count }, async () => {
        const response = await fetch(`${baseUrl}${path}`, {
          method: 'POST',
          headers: { Authorization: `Bearer ${token}`, 'Content-Type': 'application/json' },
          body,
        });
        return response.status;
      }),
    );
    const tally = {};
    for (const status of results) tally[status] = (tally[status] ?? 0) + 1;
    console.log(JSON.stringify(tally));   // 例：{"201":1,"200":4}
  })();
  ```
  這支只印各狀態碼的次數，不印回應本文。
- 「表裡只有一列」要看資料列才算數：回應全是 201／200 的組合加上 `createdAt` 相同可以佐證，**直接證據要路徑 B**（`SELECT count(*) …`）。

## 6. 資料落地：回應、稽核紀錄、資料庫

證據由弱到強：回應 → 稽核紀錄 → 資料庫。

**6.1 回應**：欄位值、`X-Request-Id`、狀態碼。寫入類端點的回應通常就是新增後的紀錄。

**6.2 稽核紀錄**（ADMIN token；`AUDIT_LOG` 只有管理者能查）：

```bash
lab GET '/api/v1/audit-log?resourceNo=<資源編號>&recordNo=<紀錄編號>&from=2026-12-01&to=2026-12-01'
```

- 參數：`operator`、`roleNo`、`resourceNo`、`action`、`recordNo`、`statusCode`（完全比對）、`path`（前綴比對）、`from`／`to`（`YYYY-MM-DD` 台北日，含頭含尾）、`cursor`（翻頁，用上一頁的 `nextCursor`，不能與 `page` 同用）、`page`／`pageSize`（預設 1／20，上限 100）。
- 回 `{ total, page, pageSize, items, nextCursor }`，由新到舊。連續翻頁用 `cursor`：表一直在新增，用 `page` 可能重複或漏列。
- 每個 API 呼叫都有紀錄，**包含被拒的 401／403**（`/health` 例外）。寫入類操作記修改前後（`@AuditSnapshot`），個資與 `otp`、`token` 等會遮蔽或丟棄；**交易資料本文不記**。
- 用途：確認「這次呼叫確實發生、用什麼角色、狀態碼是什麼、記錄編號是什麼」，並與你自己記的 `X-Request-Id` 對照。查詢本身的紀錄在查完才寫，不會出現在這次的結果裡。
- 稽核紀錄保存 5 年，**無法由 API 刪除**；驗收呼叫會永久留在 dev 的稽核紀錄裡。

**6.3 資料庫**（路徑 B，須同意）：做法與常用查詢見 `environments-and-auth.md` 第 3 節。

## 7. migration 與表結構

新表或新欄位的卡，逐項對 `migration.sql` 檢查：

| 項目 | 怎麼確認 |
|---|---|
| 表與欄位型別、NOT NULL、預設值 | 對 `migration.sql` 與 `schema.prisma`；dev 上用 `information_schema.columns`（路徑 B） |
| UNIQUE、CHECK、FK | `pg_constraint`（路徑 B）；列舉欄位用 CHECK 而不是 PostgreSQL `ENUM`（Labrador 慣例） |
| 索引 | `pg_indexes`（路徑 B） |
| 新資源的權限列 | 新資源的 SYSTEM 權限列寫在**新增該資源的那支 migration**；dev 上查 `role_permission`（路徑 B），行為上看 SYSTEM token 是否真的能呼叫 |
| migration 已套用 | `_prisma_migrations`（路徑 B）；行為上看新端點能寫入。容器啟動時自動 `prisma migrate deploy`，migration 失敗會讓部署停在舊版（歷史上有 P3009 擋死後續部署的案例） |

沒有資料庫存取時：能由行為證明的（新端點成功寫入、約束造成的 400／422）判 ✅；只能靠讀 `migration.sql` 的，判 ⚠️ 並寫明證據等級是「論證」，附上整合測試的結果當旁證（若有跑）。

## 8. 批次 job

job 由 `src/cli.ts` 執行，與 HTTP 是兩個入口，總表是 `job_run`。

- **觸發（dev，須使用者同意）**：`Labrador/bin/jobs-run.sh development <job_name> --note='<原因>' [--params='<JSON object>']`。`--note` 必填（事後追查的唯一線索，也用來分辨排程與手動）；**不要直接 `aws ecs run-task`**。需要 AWS 憑證。job 常常會改真實的 dev 業務資料（發點、發券、重算等級），事前先問清楚範圍，並用 `--params` 限定對象，登記進殘留清單。
- **先看 job 有沒有支援縮小範圍或試算的參數**（讀 `job-registry.ts` 與 job 的 `params` 型別）；有就先用最小範圍。
- **觀察**：`GET /api/v1/job-run`（SYSTEM 與 ADMIN 可查）看新的那一列：
  - `status`：`running`／`succeeded`／`failed`／`skipped`。**`skipped` 代表被鎖擋掉、其實沒跑**（`exclusive` 搶不到鎖時 exit code 是 0），不是成功；
  - `progress`、`params`、`note`、`last_heartbeat_at`。`note` 為空代表排程觸發，手動一定有；
  - 心跳停了超過 30 分鐘會被自動回收成失敗；急著重跑用 `POST /api/v1/job-run/{id}/void`（寫入，只有 ADMIN 能呼叫，須同意）。
- **CLI exit code**：0 成功（也包含搶不到鎖而跳過）、1 失敗（`run` 拋錯、參數錯誤、手動沒帶 `--note`）、143 收到 SIGTERM 後收工。
- **冪等**：補跑範圍可能重疊，所以 job 要冪等。同參數重跑一次，結果與副作用應一致，不應重複發放。
- 日誌在 CloudWatch，task family 是 `labrador-<env>-job`；**讀日誌內容須同意**。
- 這份驗證不在本機跑 job（本機不是驗收環境）。

## 9. 中台 push 端點

`POST /api/v1/migration/<中台表名>/push`：中台資料異動時以「胖事件」推進 CRM。權限是 `MIGRATION`（只有 SYSTEM 與 ADMIN）。**驗收是模擬中台去推**，用 SYSTEM token。

- 請求：頂層 `push_id`、`documents[]`；每個 document 有 `_id`、`body`；`body` 有 `name` 與 `_updatedAt`。上游欄位沿用中台的 camelCase，不轉換。
- 回應：**整批 HTTP 200**，每筆在 `results[]` 有 `status`（`created`／`updated`／`skipped_stale`／`failed` 等），失敗的帶 `errorCode` 與 `retryable`。只有邊界違反（缺 `push_id`、缺 `_id`／`body`／`name`／`_updatedAt`）才整批 400。
- **防舊蓋新**：`_updatedAt` 比 CRM 已有的舊，該筆回 `skipped_stale`。驗法：先推一筆，再用較舊的 `_updatedAt` 推同一筆，預期 `skipped_stale` 且資料不變。
- 資料來源：中台 dev 的真實紀錄（唯讀，`mcp-wonderpet-table-local` 先 `javacat_switch_environment(env: "dev")`，查詢給日期範圍）或 PR 測試的 fixture。
- 副作用：push 會寫 dev 的 CRM 表，可能被下游排程（發點、等級、發券）讀到，登記進殘留清單。
- **`docs/push-validation.md` 的「錯誤碼分層」把語意錯誤寫成 422，與程式不符**（程式是整批 200 加 `results[]` 標失敗），以程式與 PR 測試為準。

## 10. 外部系統

JavaCat（中台）、Emarsys、S3 等：

- 出錯時由外而內定位：呼叫端 → Labrador → 外部服務，用 `errorCode` 與 `requestId` 回到程式碼找出處（`JAVACAT_*` 是中台連線問題，不是 Labrador 的業務缺陷）。
- 會對外送信、簡訊、推播、寫外部系統的操作，先問使用者（對象、環境、誰會收到），只打一次，失敗的回應本身就是證據，不用重試迴圈去「試出」成功。
- 登入的 OTP 會寄給真人（見 `environments-and-auth.md` 4.2）。

## 11. 文件類條件

規格常有「文件」一節（例：`docs/role-permission-matrix.md` 加一列、`docs/naming-convention.md` 的 Swagger 分類）。直接讀 PR 的檔案內容，內容符合就是 ✅，證據等級寫「論證（讀檔）」，附檔名與行。

## 12. 常見陷阱

| 陷阱 | 怎麼避免 |
|---|---|
| 把 Swagger 的 `info.version` 當版本證據 | 版號只在版更卡升版；用建置狀態與端點探針（SKILL.md Step 4） |
| 時區誤判 | timestamptz 回應是 UTC（`Z`），台北是 UTC+8；送 `+08:00` 的時間，回應會是換算後的 `Z`，比的是同一瞬間而不是字串；date-only 欄位是 `YYYY-MM-DD`（台北日） |
| 429 被當成缺陷 | 預設每個 IP 每 60 秒 60 次（回應標頭 `x-ratelimit-limit`、`x-ratelimit-remaining`、`x-ratelimit-reset` 直接給上限、剩餘次數與重置秒數，RD-8616 驗收實測）；push 與 CRM 寫入端點每秒 100 次；先算請求數 |
| 寫入後立刻讀取讀到舊資料 | 若環境有設 read replica，`GET` 走 replica，等幾秒再讀；寫入類端點自己讀既有紀錄時走 primary |
| 500 就判缺陷 | 寫入類操作會先寫稽核，**稽核寫不進去就擋下操作回 500**；dev 也可能正在重新部署；先排除這兩項 |
| 寬鬆端點多帶欄位沒被擋就判 ❌ | 只有掛嚴格 pipe 的端點才會擋（第 3 節） |
| 「客訂事件加壞 JSON」得到 400 而不是 422 | 驗證順序是先解析 JSON、再判斷事件種類；各端點的順序以程式為準 |
| 把個資貼進報告 | 回應與交易資料含會員與付款資料；只摘錄必要欄位，手機、email、地址遮蔽 |
| 以為 `docs/` 的敘述一定對 | 文件與程式有落差時以程式與 PR 測試為準，並把落差列進報告（例：第 9 節的 422 敘述） |
| zsh 未引號的萬用字元與 `for x in $var` | `no matches found` 會讓 `&&` 鏈靜默中止；變數不斷詞，用陣列 |
| 機器沒有 `jq`、`timeout`、`psql` | 用 `node -e` 解析 JSON、`scripts/run-with-timeout.py` 限時、`node` 的 `pg` 查資料庫 |
