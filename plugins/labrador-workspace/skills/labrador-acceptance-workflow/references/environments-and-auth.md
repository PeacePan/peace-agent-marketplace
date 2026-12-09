# 環境與身分

對應 SKILL.md 的 Step 4、Step 5。**驗收一律在 dev，預設就是 dev；staging 與 production 只有使用者明確指示才能存取**（見 SKILL.md「環境規則」）。

## 目錄

1. 環境與網址
2. 證明 dev 跑的是待驗收版本
3. 路徑 B：資料庫唯讀驗證
4. 各角色 token 的取得
5. 本機跑測試（只當旁證）

---

## 1. 環境與網址

| 環境 | API 網址 | 使用規則 | 部署來源（`buildspec.yml`） |
|---|---|---|---|
| dev | `https://crm-api-development.wonderpet.asia` | 預設，驗收都在這 | `master` → 叢集 `labrador-dev` |
| staging | `https://crm-api-staging.wonderpet.asia` | 只有使用者明確指示 | `staging/labrador` → `labrador-staging` |
| production | `https://crm-api.wonderpet.asia` | 只有使用者明確指示，且預設唯讀 | `release/labrador` → `labrador-production` |

- Swagger UI：`<網址>/api/docs`；OpenAPI JSON：`<網址>/api/docs-json`；健康檢查：`<網址>/api/v1/health`。
- 只有 dev 的網址與探針在 2026-12-01 實測過；staging 與 production 的網址取自 repo 內的引用，因為沒被指示過，沒有探測。
- 被指示存取 staging 或 production 時：先在回覆裡複述「哪個環境、做什麼、讀還是寫」，沒聽到「可以寫入」就只做唯讀。平台的安全分類器擋下時不繞過，標 ⚠️ 並說明卡在哪。
- 連不上或被擋（403、逾時）：先懷疑 IP 白名單或 VPN（RD-8561 是 WAF 白名單未放行 VPN 出口 IP 的前例），回報環境問題，不要當程式缺陷。

## 2. 證明 dev 跑的是待驗收版本

SKILL.md Step 4 列了做法，這裡補指令與範例輸出。**版號不是證據。**

**2.1 合併 commit 的建置狀態**（已實測：RD-8616 合併 commit `e85717b289`）

```bash
gh api repos/petpetgo/petpetgo/commits/e85717b289/status --jq '.state, (.statuses[] | "\(.context) | \(.state) | \(.updated_at)")'
# success
# AWS CodeBuild ap-northeast-1 (Labrador) | success | 2026-11-30T02:04:10Z
```

合併 commit 用 `gh pr view <PR> --json mergeCommit` 取得。`check-runs` 這支沒有資料（總數 0），要看的是 `status`。

**2.2 Swagger 探針**（已實測）。機器沒有 `jq`，用 `node` 解析：

```bash
curl -sS -m 20 https://crm-api-development.wonderpet.asia/api/docs-json -o <暫存目錄>/docs.json
node -e '
const doc = JSON.parse(require("fs").readFileSync(process.argv[1], "utf8"));
const entry = doc.paths["/api/v1/<端點路徑>"];
if (!entry) { console.log("(路徑不存在)"); process.exit(0); }
for (const method of Object.keys(entry)) {
  const op = entry[method];
  console.log(method.toUpperCase(), "資源:", op["x-resource-no"] ?? "(無)", "動作覆寫:", op["x-access-action"] ?? "(無，由 HTTP method 推得)", "tags:", JSON.stringify(op.tags), "回應碼:", Object.keys(op.responses).join(","));
}
console.log("info.version =", doc.info.version);
' <暫存目錄>/docs.json
# 例（RD-8616）：POST 資源: OFFLINE_TRANSACTION 動作覆寫: (無，由 HTTP method 推得) tags: ["Sale"] 回應碼: 200,201,400,403,422
```

要比對：端點存在、資源編號與卡片規格一致、回應碼與規格的錯誤處理一致。`info.version` 只是參考。

**2.3 映像比對**（候選做法，撰寫時 `aws-mcp` 需要重新登入，**未實測**）。ECR 倉庫 `labrador-backend`（`ap-northeast-1`），`development` tag 與 `sha-<合併 commit 前 7 碼>` tag 的 `imageDigest` 相同，代表 dev 跑的就是那個 commit。用 `aws-mcp` 的 `run_script`：

```python
r = await call_boto3(service_name="ecr", operation_name="DescribeImages", region_name="ap-northeast-1",
    params={"repositoryName": "labrador-backend", "imageIds": [{"imageTag": "development"}, {"imageTag": "sha-<前 7 碼>"}]})
result = [{"tags": i.get("imageTags"), "digest": i.get("imageDigest")} for i in r["imageDetails"]]
result
```

`aws` 在這台機器是舊的 v1，優先用 `aws-mcp`；它要求登入時請使用者執行 `/mcp`。

**2.4 部署進行中**：ECS 服務 `labrador-dev` 的 `deployments` 有兩筆、或 `rolloutState` 不是 `COMPLETED`，代表正在部署（同樣用 `aws-mcp`，未實測）。驗收期間 master 隨時可能有別的 PR 合併，所以遇到 5xx 或連線中斷先查這個。

## 3. 路徑 B：資料庫唯讀驗證

條件要看資料列（唯一性、欄位值、表結構、`_prisma_migrations`）時才用，**連資料庫須使用者同意**。

**前置**（來源：`Labrador/README.md`「連線到 dev 資料庫」）：

- AWS 臨時憑證（README 寫 `npm run mfa -- <MFA 碼>`，或使用者自己的方式）；
- `session-manager-plugin` 與 `socat`（這台機器目前都沒有）；
- `Labrador/bin/labrador-tunnel-socat.sh` 開通道：本機 `127.0.0.1:25432` 是 primary、`25433` 是 read replica；
- dev 資料庫的帳號、密碼、資料庫名由**使用者提供**，用環境變數帶入，不寫進任何檔案、不進報告。

**沒有 `psql`**，改用 `node` 的 `pg`（Labrador 的 `node_modules` 內有；需要先在 worktree 內 `npm ci`，見第 5 節）。把下面這支存進暫存目錄（不要放進 repo），**一律走唯讀交易，而且只接受 `SELECT`**：

```js
'use strict';
const { Client } = require('pg');

const sql = process.argv[2] ?? '';
if (!/^\s*select\b/i.test(sql)) {
  console.error('只允許 SELECT');
  process.exit(2);
}
const client = new Client({
  host: '127.0.0.1',
  port: Number(process.env.LAB_DB_PORT ?? 25432),
  user: process.env.LAB_DB_USER,
  password: process.env.LAB_DB_PASSWORD,
  database: process.env.LAB_DB_NAME,
  // 通道出口是 127.0.0.1，憑證的主機名對不上，所以保留加密但不驗主機名（與 Labrador 自己連通道時的做法一致）
  ssl: { rejectUnauthorized: false },
});

(async () => {
  await client.connect();
  await client.query('BEGIN READ ONLY');
  const result = await client.query(sql);
  console.table(result.rows);
  await client.query('ROLLBACK');
  await client.end();
})().catch((error) => {
  console.error(error.message);
  process.exit(1);
});
```

```bash
NODE_PATH=<worktree>/Labrador/node_modules LAB_DB_USER=… LAB_DB_PASSWORD=… LAB_DB_NAME=… node <暫存目錄>/pg-readonly.cjs "SELECT 1 AS ok"
```

**這支腳本沒有對真實資料庫實測過**（撰寫時沒有通道可用），第一次先跑 `SELECT 1`。

常用查詢（**只選需要的欄位，不要 `SELECT *`**，交易資料與會員欄位含個資）：

```sql
-- 某個唯一鍵有幾列（驗「CRM 沒有多存一筆」）
SELECT count(*) FROM <表> WHERE <鍵欄位> = '<值>'
-- migration 是否已套用
SELECT migration_name, finished_at FROM _prisma_migrations ORDER BY finished_at DESC NULLS LAST LIMIT 5
-- 表上的約束與索引（驗 UNIQUE／CHECK／FK）
SELECT conname, pg_get_constraintdef(oid) AS def FROM pg_constraint WHERE conrelid = '<表>'::regclass
SELECT indexname, indexdef FROM pg_indexes WHERE tablename = '<表>'
-- 權限列（新資源的 SYSTEM 權限）
SELECT role_no, resource_no, can_create, can_read, can_update, can_delete FROM role_permission WHERE resource_no = '<資源編號>'
```

清理（Step 9）要寫入，**另寫一次性的交易**（`BEGIN` → `DELETE` → 核對 `rowCount` 與預期相同 → `COMMIT`，不符就 `ROLLBACK`），須使用者同意，不要放寬上面這支唯讀腳本。

## 4. 各角色 token 的取得

Labrador 的授權：沒有合法 token 回 401，有 token 但沒權限回 403。token 是以共享密鑰 `JWT_SIGN_SECRET` 簽的 HS512 JWT；**token 值等於伺服器設定的 `SERVICE_API_TOKEN` 的呼叫者是系統角色（SYSTEM）**，其餘依 JWT 的 `_id` 查 `user_role`。**所有環境都不自簽 token**：持有密鑰也不行，自簽會在稽核紀錄裡留下不存在的身分。

**token 檔的做法**（所有身分通用）：存成暫存目錄內權限 600 的檔案（`$CLAUDE_JOB_DIR/tmp/labrador-token`），呼叫時用 `$(cat 檔)` 帶入，**不 echo、不用 `curl -v`、不開 `set -x`**（這些會把 token 印出來）；驗收結束刪除。

使用者也可以指定放進 repo 內**已被 `.gitignore` 忽略**的 `.env`（例：`/Users/peacepan/workspace/petpetgo/.env`，根目錄 `.gitignore` 的 `.env` 規則忽略它；變數名用 `LABRADOR_DEV_TOKEN`，不要用 `SERVICE_API_TOKEN`，那是 Labrador 伺服器自己的設定名稱）。取值用 `grep '^LABRADOR_DEV_TOKEN=' <檔> | cut -d= -f2-`，**不要 `source`**（會執行檔案內容，也會讓值進入環境），不 echo。放之前先用 `git check-ignore -v <路徑>` 確認真的被忽略：`Labrador/.env.local` 在 `Labrador/.gitignore` 被明確取消忽略（`!.env.local`），自訂檔名也不會被忽略，兩者都不能放 token。被忽略的檔案不會跟著 worktree 複製，要用絕對路徑讀。驗收結束時問使用者要不要移除那一行。

**4.1 SYSTEM（service token）**

- 預設請使用者自己取得並存成上述檔案，這樣值不會經過對話紀錄。
- 使用者明確要求代讀 Secrets Manager 時，先告知「值會出現在工具輸出與對話紀錄」，同意後才做；secret 的名稱由使用者提供，不自行列舉搜尋。
- 驗證身分：用 SYSTEM 有 `R` 權限的端點，例如 `GET /api/v1/store?pageSize=1` 回 200。SYSTEM 不是萬能，只有權限矩陣裡有列的資源與動作（`docs/role-permission-matrix.md`）。`GET /api/v1/me` 只給使用者 token，用 SYSTEM 呼叫會回 403，不要拿它驗 SYSTEM。

**4.2 ADMIN 使用者（OTP 登入）**

1. 使用者提供員編與 email；**送出第一步就會讓中台寄驗證碼給真人**，沒得到使用者同意前不送。
2. `POST /api/v1/auth-temp/otp`，body `{"employeeNo":"…","email":"…"}`（每個 IP 每 60 秒限 3 次）。
3. 使用者把收到的 6 位數 OTP 給你，`POST /api/v1/auth-temp/signin`，body 加 `"otp":"…"`（每 60 秒限 10 次）。回應是 `{token, tokenType, expiresAt}`。**直接把 token 寫進檔案，不要印出來**：

   ```bash
   curl -sS -m 20 -X POST "$BASE/api/v1/auth-temp/signin" -H 'Content-Type: application/json' --data @<body 檔> \
     | node -e 'let s="";process.stdin.on("data",d=>s+=d).on("end",()=>{const t=JSON.parse(s).token;if(!t){console.error("signin 失敗");process.exit(1)}require("fs").writeFileSync(process.argv[1],t,{mode:0o600});console.log("token 已寫入")})' "$TOKEN_FILE"
   ```

   body 檔含 OTP，用完立刻刪除。
4. **OTP 錯誤或過期且使用者沒給新碼就停止**，不要點重送，那會再寄一封信。
5. 中台使用者 JWT 效期約 30 分鐘（`expiresAt` 可看）：把需要 ADMIN 的呼叫集中在同一個時段，或改用 SYSTEM。`/auth-temp/renew` 需要 signin 時設的 HttpOnly cookie `crm_session`，用 `curl -c` 存 cookie jar 才能續期。
6. 該員編要在 dev 是管理者（`INITIAL_ADMIN_USER_IDS` 或 `user_role`）才能呼叫 admin-only 資源；用 `GET /api/v1/me` 確認實際角色再往下。

**4.3 行銷、客服、所有使用者**

需要該角色的真實使用者 token。dev 沒有現成的就**不要用管理 API 或資料庫去改 `user_role` 造一個**（那是寫共用資料，而且會污染權限設定）：該條標 ⚠️（沒有對應角色的 token），引用 PR 的權限 e2e 測試（例如 `test/role-permission.e2e-spec.ts`、各模組 `test/*.e2e-spec.ts` 的 403 案例）當旁證，並請使用者決定要不要提供該角色的測試帳號。

**4.4 應用程式 token**

應用程式認證（OAuth2 client credentials）由 RD-8637、RD-8641、RD-8642 交付，撰寫本文時尚未完成。這些卡完成後，Ragdoll、Magento、App、富邦會用應用程式 token 呼叫；驗收這類呼叫端的卡時，以該卡規格的取得方式為準，並更新本節。在那之前，「Ragdoll 的身分」以 SYSTEM 代表。

**4.5 無 token 與壞 token**

不帶 `Authorization`、或帶亂寫的 token，預期回 401 `UNAUTHORIZED`（不分原因）。這是便宜的探針，但 401／403 也會在 dev 的稽核紀錄留一筆（被拒的呼叫也記）。

## 5. 本機跑測試（只當旁證）

目的只有一個：跑 PR 自己的測試。**本機不是驗收環境**：不起伺服器對打、不連 dev 資料庫、不自簽 token。

1. 建 worktree（`--detach`，不動使用者的分支；**不要用 `EnterWorktree({name})`**，它只會從目前的 HEAD 新建分支）：
   ```bash
   git fetch origin <PR 分支>
   git worktree add --detach .claude/worktrees/<卡號>-accept <PR head 或合併 commit>
   ```
   再用 `EnterWorktree({path: "<絕對路徑>"})` 切進去；已在其中就繼續。
2. 安裝與產生 client（`Labrador/` 目錄內；`npm ci` 用 `run_in_background` 並輪詢 log，不要用 `sleep` 卡住）：
   ```bash
   cd Labrador && npm ci
   DATABASE_URL=localhost DATABASE_PORT=5432 DATABASE_USERNAME=dummy DATABASE_PASSWORD=dummy DATABASE_NAME=dummy npx prisma generate
   ```
   `prisma generate` 的啞值寫法與 CI（`buildspec.yml`）一致。
3. 跑測試一律包 `scripts/run-with-timeout.py`（見 SKILL.md Step 3）。
4. 整合測試需要本機 PostgreSQL：`npm run localdb:start`（docker compose，5432）後先 `npx prisma migrate deploy`。**這台機器沒有 docker，整合測試目前跑不了**，在報告「未涵蓋範圍」寫明。5432 已被占用時停下並回報占用者，不要自行結束它。
5. 結束後清理見 SKILL.md Step 9。
