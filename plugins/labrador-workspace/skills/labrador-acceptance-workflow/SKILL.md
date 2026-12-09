---
name: labrador-acceptance-workflow
description: >
  Labrador（CRM 後端：NestJS REST API＋PostgreSQL＋批次 job；Jira 的 CRM 卡片，多數掛在 RD-7301）單一 ticket 的
  驗收標準作業流程。Labrador 沒有畫面、沒有視窗，也沒有現成的資料庫可以直接看，所以這份 SOP 把驗收拆成三個面向：
  HTTP 契約（請求與回應）、資料落地（資料庫與稽核紀錄）、背景作業（job_run 與日誌），並處理 Labrador 特有的問題：
  範圍要看程式碼位置而不是父系 Epic、要先證明 dev 跑的是待驗收的 commit（版號不可靠）、token 與角色權限
  （SYSTEM／ADMIN／其他角色）怎麼取得與哪些不能碰、寫入 dev 會留下無法用 API 刪除的資料與永久稽核紀錄、
  呼叫端（Ragdoll／Magento／中台）常常還沒接線所以要模擬呼叫端。涵蓋讀卡、驗收條件解析、diff-first、
  環境（驗收一律在 dev，staging 與 production 須使用者明確指示）、逐條實測、三態判定、報告、清理，以及
  「預設不留言 Jira」的規則。使用者要驗收 Labrador、CRM 後端、
  「POS 改接 CRM」「Magento 改接 CRM」「CRM API」「offline_transaction」「crm-api-development」等卡片，或說
  「幫我驗收 RD-XXXX」且異動落在 Labrador/ 目錄時，都應使用此 skill，即使沒有明說 Labrador。
---

# Labrador 驗收 SOP

## 適用範圍與定位

- 驗收的是「使用者明確指定的單一 ticket」，不是「給一個 Epic、自動展開所有子卡」。
- 適用於異動落在 `Labrador/` 的 ticket。同一張卡若還含其他專案的部分（NorwegianForest 中台、Ragdoll、Tiffany、Magento），本 SOP 只處理 Labrador 的部分；其餘部分說明後請使用者決定怎麼驗（中台部分可用 `norwegianforest-acceptance-workflow`）。
- 這是「像 QA 一樣操作一次正在跑的系統」，不是寫自動化測試。發現缺陷只回報，不修正原始碼。

## 環境規則（最優先）

**驗收一律在 dev 環境進行，預設就是 dev（`https://crm-api-development.wonderpet.asia`）。** 不需要使用者再說一次，也不需要先問。

- **staging 與 production 只有使用者明確指示才能存取**，指示要寫明哪個環境、要做什麼。使用者沒說的一律不碰，包括「順便看一下 staging 的狀況」。
- 沒有明說「可以寫入」時，staging 與 production 只做唯讀。平台的安全分類器可能直接擋下對 production 的查詢或寫入，這是平台層級的安全政策，不是工具故障；不要換帳號、換工具、換憑證去繞過，標 ⚠️ 並告知使用者卡在哪一步。
- 條件描述的行為在 dev 沒有、也無法在 dev 驗（例如只有其他環境才有的資料量或設定）→ 標 ⚠️ 並說明 dev 為什麼驗不到，不自行改用其他環境。驗收中途發現需要其他環境才驗得到，停下來問使用者，不要自行切換。
- **本機只用來讀碼與跑 PR 自己的自動化測試，不當驗收環境**：不起本機伺服器去對打、不自簽 token。

**為什麼不能直接套用其他專案的 SOP**：

| 面向 | Labrador 的情況 | 因此 |
|---|---|---|
| 驗收對象 | REST API、資料庫表、批次 job；沒有畫面 | 不用 Playwright 或 Electron；證據是回應、資料列、稽核紀錄、`job_run` |
| 範圍判定 | 卡掛在 RD-7301（CRM），但同一個 Epic 也有 Tiffany、NorCat、Ragdoll、Magento、版更卡 | 看程式碼位置，不看父系 Epic |
| 程式碼何時生效 | 合併進 master 後 CodeBuild 自動部署 dev，容器啟動時自動 migrate；PR 未合併 dev 就沒有 | 先證明 dev 跑的是待驗收 commit；未合併就還沒到 dev，無法實機驗收，回報後由使用者決定 |
| 版號 | `package.json` 只在版更卡才升版，dev 與 staging 可以同為 0.10.0 | 版號不是證據 |
| 身分 | 共享密鑰 HS512 JWT：系統（service token）、管理者、其他角色 | 要有明確的 token 策略，絕不自簽 |
| 副作用 | 每個 API 呼叫都留 5 年的稽核紀錄；多數寫入端點沒有刪除；dev 是共用環境 | 寫入要事先規劃、登記殘留 |
| 呼叫端 | Ragdoll、Magento、中台常常還沒接線 | 模擬呼叫端，並在報告標明 |
| CI | 只跑 `typecheck` 與單元測試，e2e 與整合測試不在 CI | 本機補跑 |

## 核心原則（為什麼這樣做）

1. **先證明 dev 跑的是待驗收 commit，再談結果。** 沒部署成功的 dev 跑出來的結果，可能讓人誤以為修復無效或有效。
2. **證據是回應加資料落地，不是「看起來成功」。** 斷言要包含 `errorCode` 與必要欄位，不只狀態碼：400 與 422 的差別是「改了再送」與「不要重送」。
3. **拒絕路徑便宜、成功路徑有殘留。** 400／401／403／422 不寫資料列；成功寫入會留下無法用 API 刪除的資料。所以先驗拒絕路徑，成功路徑逐筆規劃。
4. **不繞過授權模型。** 不自簽 token、不改 `user_role`，因為這會讓稽核紀錄記下不存在的身分；也不碰沒被指示的環境（預設只有 dev）。
5. **驗的是「條件、規格、實作」三者的一致性，不只是逐條打勾。** Labrador 的 API 卡規格通常比驗收條件寬，落差要如實列出。
6. **不寫 Jira、不洩漏 token 與個資。** 這些是使用者的決定，不是 agent 的。

## 授權分界

| 可自行做（不必問） | 須使用者明確同意（開工前一次問完） | 一律不做 |
|---|---|---|
| 唯讀查 Jira、GitHub、wiki；`git show`／`git diff`；對 dev 的免 token 探針（`/api/v1/health`、`/api/docs-json`）；AWS 唯讀的資源描述（ECR、ECS）；本機：用 worktree 讀碼、`npm ci`、跑 PR 自己的單元、e2e 與整合測試（只當旁證，不當驗收環境）；**已取得合法 token 後**對 dev 的 `GET` 讀取 | 取得遠端 token（讀 Secrets Manager、送 OTP 第一步）；帶 token 對 dev 的**寫入**（`POST`／`PATCH`／`DELETE`，含 push 端點）；連資料庫（SSM tunnel，讀或寫）；觸發 job（`bin/jobs-run.sh`、`ecs run-task`）；讀 CloudWatch 日誌內容；Jira 留言與附件；commit／push／開 PR；停掉非自己啟動的行程；staging 或 production 的任何存取（須使用者明確指示，見「環境規則」） | 未經使用者明確指示的 staging 或 production 存取；自簽 token 或使用任何環境的 `JWT_SIGN_SECRET`；把未合併 PR 的 migration 套進共用 dev／staging 資料庫；直接改寫共用資料庫的資料列來造情境（清理自己登記的測試殘留除外，且須同意）；為了讓條件通過而修改原始碼；把 token、完整個資、交易資料全文寫進報告、日誌或檔案；重送 OTP |

## 速覽

| Step | 做什麼 |
|---|---|
| 1 | 範圍界定與讀卡（只需 Jira 與 `gh` 唯讀，不屬於範圍就停） |
| 2 | 解析驗收條件，完整讀規格，整理待驗收清單 |
| 3 | diff-first：讀懂改了什麼、功能是否真的已實作、跑 PR 自己的測試 |
| 4 | 確認環境（預設 dev）、檢查依賴、**證明跑的是待驗收版本** |
| 5 | 決定用哪個身分、怎麼取得 token |
| 6 | 找操作依據、盤點測試資料、規劃副作用，**需要同意的事一次問完** |
| 7 | 實測 |
| 8 | 三態判定與回報（預設不留言 Jira） |
| 9 | 使用者表示驗收完成後清理 |

---

## Step 1：範圍界定與讀卡

Step 1 只需要唯讀查詢，所以先做；不屬於範圍就直接回報並停止，不必先準備任何環境。

1. 呼叫 `getJiraIssue`（`mcp__plugin_atlassian_atlassian__getJiraIssue` 或 `mcp__claude_ai_Atlassian__getJiraIssue` 擇一），cloudId 用 `f338306a-4b54-421e-9209-2e9f451c67f7`，**`view: "evidence"`**：compact 檢視不回自訂欄位與 `parent`。要看的欄位：`description`、`customfield_10030`（驗收條件）、`customfield_10031`（驗收者）、`customfield_10033`（分支名稱）、`customfield_10057`（規格）、`customfield_10058`（參考資料）、`customfield_10266`（討論紀錄）、`issuelinks`。查無此卡或沒有權限 → 停止並回報。
2. **判斷是否屬於 Labrador**（任一成立即可）：
   - 分支欄位含 `/labrador/`（例：`RD-8616-feat/labrador/offline-transaction`）；
   - 對應 PR 的異動檔含 `Labrador/`（`gh pr view <PR> --json files`）；
   - 卡名含 `[Labrador]` 或「Labrador」字樣。

   都不成立 → 停止並回報「看不出這張卡有 Labrador 異動，請確認卡號或改用其他驗收流程」。**注意卡名不一定有 Labrador 字樣**（RD-8616 的卡名是「POS 改接 CRM - …」，只有分支欄位看得出來）。
3. **不以父系 Epic 拒絕。** Labrador 的卡多半掛在 RD-7301（CRM），但這個 Epic 同時有 Tiffany、NorCat、Ragdoll、Magento 與版更卡，父系不能區分專案。記下父系即可；父系不是 RD-7301 時在報告註明，不拒絕。
4. **不是驗收對象**：標 `版更staging` 的版更卡、類型為「故事」的盤點卡。回報後停止。
5. 找 PR 並記下 `state`、`baseRefName`、`headRefName`、`mergeCommit`、是否 draft：
   ```bash
   gh pr list --search "<卡號>" --state all --json number,state,baseRefName,headRefName,mergeCommit,isDraft
   ```
6. 看 `issuelinks`（`blocks`／`is blocked by`／`relates`），找出：**呼叫端卡**（Ragdoll、Magento 送資料的那張）、**下游處理卡**（job 建單的那張）、**前置認證卡**（應用程式認證）。這些未完成不擋流程，但決定了哪些條件要模擬呼叫端，並要寫進報告的「未涵蓋範圍」。
7. 記下驗收者 `customfield_10031`，報告要交給誰。

---

## Step 2：解析驗收條件（`customfield_10030`）

- `evidence` 檢視回 HTML（`<li data-type="task-item">…`），compact 檢視回 markdown（`- [ ] …`），ADF 備用：`taskList`、`bulletList`／`orderedList`、頂層 `paragraph` 三種都要能解析，`hardBreak` 視為條件邊界。
- 每個清單項目是一條獨立條件，**忽略勾選狀態**；`#` 標題是分組不是條件；縮排延續行屬同一條；去除前後空白與零寬字元。
- **解析出 0 條 → 停止並回報**，不從規格自行發明條件編號。
- **仍須完整讀 `description`、規格、參考資料、討論紀錄。** Labrador 的 API 卡規格有固定小節（端點、Request、Response、處理流程、欄位對應、重送行為、錯誤處理、文件、開發自測），內容通常比驗收條件寬：
  - 條件沒單獨列出、但規格有寫的行為（例如「未列舉欄位回 400」「客服角色回 403」「併發只存一筆」）整理成「補充查核」，同樣給三態；
  - 規格與條件互相矛盾、或條件停在舊設計時，獨立列入報告的「條件與現況的落差」，不要悄悄選一邊。
- 整理待驗收清單時：
  1. **拆分含多個斷言的條件**（例如「回應成功」與「建立時間相同」），拆成 a／b 子項各自判定。
  2. 為每一條標驗證類型：HTTP 契約、權限、冪等與併發、資料落地、migration 與表結構、job、文件，對照 `references/verification-methods.md` 決定工具與前置。
  3. 條件寫「請 RD 以 Ragdoll 的身分送…」這類，代表要模擬呼叫端（見 Step 8 判定規則）。

---

## Step 3：diff-first——讀懂被驗收的程式碼

動手前先讀懂實際改了什麼，否則遇到不好重現的情境沒有論證依據。**不必建 worktree**，用 `git show origin/<分支>:<路徑>` 或 `gh pr diff` 讀碼即可（驗收的是遠端分支，你的本機分支常是舊的）。

1. 取得變動：PR 已合併用 `gh pr view <PR> --json files,mergeCommit` 與 `git diff <合併 commit>^1..<合併 commit> --stat`；仍 open 則 `git merge-base origin/<base> origin/<PR 分支>` 算分支點再比對，不要直接對 base 目前狀態跑 diff（master 持續有別的 PR 合進來）。檔案數應與 PR 描述吻合。
2. **Labrador 逐項檢查**：

   | 看什麼 | 在哪裡 | 要確認什麼 |
   |---|---|---|
   | 資料庫變更 | `src/database/prisma/migrations/*/migration.sql`、`schema.prisma` | 表、欄位型別、NOT NULL、UNIQUE、CHECK、FK、索引；新資源的 `role_permission` 權限列有沒有一起寫進這支 migration |
   | 端點 | `src/modules/<模組>/controllers/` | 路徑、`@ApiTags`、`@AccessResource`（與 `@AccessAction`）、`@AuditSnapshot`、有沒有 `@Throttle`（沒有就吃全域預設 60 次／60 秒）、是否掛嚴格驗證 pipe |
   | 驗證與錯誤 | DTO、`models/`、`services/` | 欄位規則、錯誤碼；`DomainValidationError`→400、其餘 `DomainError`→422、`ForbiddenError`→403、找不到→404、衝突→409 |
   | 文件同步 | `docs/role-permission-matrix.md`、`docs/naming-convention.md`、`docs/audit-log.md`、wiki | 規格若有「文件」一節，逐條確認 PR 真的改了 |
   | job | `src/modules/job-runner/job-registry.ts` | job 名稱、併行性宣告、參數 |
3. **逐條確認條件對應的功能在這個 PR 是否真的存在**：端點 grep controller、資料表看 `schema.prisma`、job 看 `job-registry.ts`。找不到的不要硬試，記下證據，Step 8 標 ⚠️（見判定規則）。
4. 對照 PR 描述與程式碼：描述宣稱的行為是否真在程式碼裡，不一致要回報。
5. **跑 PR 自己的測試**作為獨立旁證。CI（`buildspec.yml`）只跑 `npm run typecheck` 與 `npm test`（單元），而且 `release/labrador` 連這兩個都跳過；**e2e 與整合測試不在 CI**，要在本機補跑，這是 Labrador 驗收最容易漏的一步。需要本機 worktree 與 `npm ci`（建立方式見 `references/environments-and-auth.md` 的「本機跑測試」）：
   ```bash
   R=<本 skill 路徑>/scripts/run-with-timeout.py
   python3 -I "$R" 900 300 <log 檔> -- npm test                      # 單元
   python3 -I "$R" 900 300 <log 檔> -- npm run test:e2e              # 不連資料庫，服務層以 mock 取代
   python3 -I "$R" 900 300 <log 檔> -- npm run test:integration      # 需要本機 PostgreSQL，沒有就標「未涵蓋」
   TZ=UTC python3 -I "$R" 900 300 <log 檔> -- npm test               # CI 在 UTC，日期邏輯要用 UTC 多跑一次
   ```
   以 `run_in_background` 執行；**判定一律看 log 的 `Tests:`／`Test Suites:` 摘要與最後一行 `EXIT=… REASON=finished`**，不看結束碼。這台機器沒有 `timeout` 與 `jq`。
6. 讀 PR 新增的 `test/*.e2e-spec.ts` 與 `*.spec.ts` 的 `describe`／`it` 標題，常是最準確的行為說明。
7. 查 wiki：`petpetgo-llm-wiki` 的 `wiki/labrador/`（先 grep `wiki/index.md` 找模組頁）與 repo 的 `Labrador/docs/*`。

---

## Step 4：確認環境、檢查依賴、證明跑的是待驗收版本

### 路徑怎麼選（環境固定是 dev）

| 路徑 | 何時用 | 能驗 | 限制 |
|---|---|---|---|
| **A. dev（黑箱 HTTP）** | PR 已合併進 master（預設） | HTTP 契約、權限（有對應 token 時）、稽核紀錄 | 看不到資料列；多角色 token 難取得 |
| **B. dev ＋ 資料庫唯讀驗證** | 條件要看資料列（唯一性、欄位值、表結構） | A 的全部，加資料落地 | 需要 AWS 憑證、SSM tunnel，須同意 |
| **C. 只有自動化測試** | PR 還沒合併、dev 沒有這份程式碼；或 A／B 都不可行 | 旁證 | 條件全部標 ⚠️（尚未部署到 dev）或「論證」；回報後由使用者決定要等合併還是接受旁證 |

PR 未合併時，dev 沒有這份程式碼，agent 不自行想辦法把它弄上 dev（`bin/force-deploy-development.sh` 會覆蓋共用的 dev，影響所有人，只有使用者明確指示才可執行）。要驗 staging 或 production（PR 已合併進 `staging/labrador`、`release/labrador` 才會到那裡），須使用者明確指示，見「環境規則」。各路徑的前置、步驟與 token 取得見 `references/environments-and-auth.md`。

### 依賴檢查（缺什麼就停止並說明）

| 路徑 | 需要 |
|---|---|
| 全部 | Atlassian MCP（Step 1 已驗證）、`gh`（`gh auth status`）、`curl`、`node`（`>=22`）、`python3`；wiki（`petpetgo-llm-wiki`） |
| B | AWS 憑證（優先用 `aws-mcp`；它需要登入時請使用者執行 `/mcp`）、`session-manager-plugin`、`socat`（`bin/labrador-tunnel-socat.sh` 用）；**沒有 `psql`，改用 `node` 的 `pg`**（見 reference） |
| 跑 PR 的整合測試 | `docker`（或本機 PostgreSQL 17），只給測試用 |

**這台機器的現況（2026-12-01）**：沒有 `docker`、`psql`、`socat`、`session-manager-plugin`，`aws` 是舊的 v1（1.19），沒有 `jq` 與 `timeout`。所以預設路徑是 A；要走 B 或跑整合測試之前先告訴使用者缺什麼，不要自行安裝軟體。

### 證明 dev 跑的是待驗收版本（路徑 A、B）

**版號不是證據**：`package.json` 只在版更卡才升版（RD-8558 把 staging 升到 0.10.0，dev 的 Swagger 也是 0.10.0，與合併的 PR 無關）。依序做：

1. **合併 commit 的建置狀態**（已實測）：
   ```bash
   gh api repos/petpetgo/petpetgo/commits/<合併 commit>/status --jq '.state, (.statuses[] | "\(.context) | \(.state) | \(.updated_at)")'
   ```
   要看到 `AWS CodeBuild ap-northeast-1 (Labrador) | success`。post_build 的 `ecs-deploy` 失敗會讓建置失敗，所以 success 代表部署這一步通過。**建置失敗、或沒有這個狀態 → 這張卡還沒到 dev，停止並回報。**
2. **行為探針**（免 token，已實測）：
   ```bash
   curl -sS -m 20 https://crm-api-development.wonderpet.asia/api/v1/health            # 預期 {"status":"ok"}
   curl -sS -m 20 https://crm-api-development.wonderpet.asia/api/docs-json -o <暫存檔> # 檢查新端點路徑存在、x-resource-no 正確
   ```
   Swagger 有端點、資源編號對，才能說 dev 有這個 PR 的程式碼。容器啟動時會自動 `prisma migrate deploy`，migration 卡住（例如 P3009）會讓部署停在舊版，這一步會抓到。
3. **映像比對**（候選做法，撰寫時 `aws-mcp` 需重新登入，未實測）：ECR 的 `labrador-backend` 倉庫，`development` tag 與 `sha-<合併 commit 前 7 碼>` tag 的 `imageDigest` 相同，代表 dev 跑的就是那個 commit。
4. **dev 是共用環境**：master 隨時有別的 PR 合併、自動重新部署。驗收期間遇到 5xx 或連線中斷，先查是不是正在部署，不要立刻歸為缺陷；收尾前再核對一次建置狀態，確認驗收期間版本沒被覆蓋。
5. 連不上或被擋（403、逾時）→ 先懷疑 IP 白名單或 VPN（RD-8561 的 WAF 白名單前例），回報環境問題，不要當程式缺陷。

---

## Step 5：決定用哪個身分、怎麼取得 token

Labrador 的授權是「全域預設拒絕＋角色權限」：沒有 token 401、有 token 但沒權限 403。**驗收條件常寫「以 X 的身分呼叫」，要先決定哪個角色的 token 對應它。** 完整的取得方式、風險與命令見 `references/environments-and-auth.md`，這裡只列原則：

| 身分 | 在 dev 怎麼取得 |
|---|---|
| **SYSTEM**（service token，程式呼叫端如 Ragdoll、中台 push 用） | 使用者提供，或經同意從 Secrets Manager 讀；存成暫存目錄內權限 600 的檔案，或使用者指定的、已被 `.gitignore` 忽略的 `.env`（做法與 `Labrador/.env.local` 不能放的原因見 reference）；不 echo |
| **ADMIN 使用者** | OTP 登入（`/auth-temp/otp` → `/auth-temp/signin`），**OTP 寄給真人信箱**；中台使用者 JWT 效期約 30 分鐘 |
| **行銷／客服／所有使用者** | 需要該角色的真實使用者 token；沒有就**不要改 `user_role` 去造**，該條標 ⚠️，並引用 PR 的權限 e2e 測試當旁證 |
| **應用程式 token**（OAuth2 client credentials） | 應用程式認證卡（RD-8637／8641／8642）完成後以該卡規格為準；撰寫時尚未完成 |
| **無 token／壞 token** | 直接呼叫即可（預期 401） |

**不可談判的規則**：不自簽 token（即使你拿得到密鑰）；token 值不印出、不進報告、不寫進 repo；OTP 送出第一步前先問，OTP 錯誤或過期且使用者沒給新碼就停，不重送。staging 或 production 的 token，只在使用者明確指示驗那個環境時才取得，規則同上。

---

## Step 6：操作依據、測試資料與副作用規劃

1. **操作依據**（依序，找到能回答「怎麼驗」的就停）：dev 的 Swagger（`/api/docs`，端點的 `x-resource-no`、`x-access-action`）→ 卡的規格（錯誤處理表、重送行為、開發自測）→ `Labrador/docs/*` → wiki → PR 的 e2e 測試。都查過仍找不到 → ⚠️ 無法驗證（找不到操作依據），不憑空猜。
2. **盤點測試資料**：需要什麼資料（門市、會員、單據、哪個狀態）→ 去哪找 → 缺口怎麼辦。
   - 中台 dev 唯讀：`mcp-wonderpet-table-local` 先 `javacat_switch_environment(env: "dev")`，查詢給日期範圍；
   - CRM 既有資料：用有 `R` 權限的 `GET` 端點（例：`GET /api/v1/store`）；
   - 缺口不寫共用資料去造：標 ⚠️，告訴使用者缺什麼資料、能不能由使用者提供。
3. **規劃副作用**：列表寫明「哪個呼叫 → 寫哪張表 → 殘留什麼 → 怎麼清」。
   - 拒絕路徑（400／401／403／422）不寫資料列，只會多一筆稽核紀錄，可以放心驗；
   - 成功路徑每一筆都要有目的，重送與併發用同一個鍵驗，不要多送；
   - **稽核紀錄無法由 API 刪除，保存 5 年**：驗收呼叫會永久留在 dev 的稽核紀錄，所以呼叫要有計畫，不要輪詢、不要大量重試；
   - 測試資料以「`RD<卡號>-ACC-<序號>`」命名，格式受限時盡量沿用格式，並登記殘留清單；
   - **殘留資料可能被日後上線的下游 job 處理**（例如離線交易處理 job 會讀這張表建單），所以清單要寫明「下游上線前須清掉」。
4. **把需要同意的事一次問完**，不要驗到一半才停：取 token 的方式、要寫 dev 的呼叫清單與殘留、是否連資料庫（驗證與清理）、是否觸發 job、是否讀日誌。

---

## Step 7：實測

做法細節（HTTP 模板、資料庫唯讀查詢、稽核對照、job、migration、push 端點、權限矩陣）見 `references/verification-methods.md`。原則：

- **每個呼叫都記**：時間、方法與路徑、身分（角色，不是 token）、回應標頭 `X-Request-Id`、HTTP 狀態、失敗時的 `errorCode`、必要欄位摘要。這是報告的證據欄，也是對照稽核紀錄與日誌的鑰匙。
- **斷言要含 `errorCode` 與必要欄位**，不只狀態碼。
- **先拒絕路徑、後成功路徑。**
- **限流**：預設每個 IP 每 60 秒 60 次（記憶體內計數）；push 與 CRM 寫入端點是每秒 100 次。併發測試前先算請求數，遇到 429 先確認是不是自己打太快，不是缺陷。
- **時間**：回應的 timestamptz 是 UTC（`Z`）；台北是 UTC+8；date-only 欄位是 `YYYY-MM-DD`（台北日）。比對要換算成同一瞬間，不要比字串。
- **個資**：回應可能含會員個資與付款資料；只摘錄必要欄位，不貼完整手機、email、地址、交易資料全文。
- **寫入後立刻讀取可能落後**：若環境有設定 read replica，`GET` 走 replica，剛寫入的資料可能讀不到，等幾秒再讀，不要立刻判 ❌。
- **稽核寫入失敗會讓操作被擋下回 500**（寫入類操作先寫稽核才執行）：遇到 500 先排除稽核問題，再判斷是不是業務缺陷。
- **不可行的情境不要硬湊**：併發壓力、逾時、只有其他環境才有的資料量或設定這類無法或不該在 dev 重現的條件，標 ⚠️ 並引用自動化測試當旁證，不要標 ✅。

---

## Step 8：判定與回報（預設不留言 Jira）

每一條（或每個子項）**只能**是三態之一，不發明「部分通過」：

- ✅ **通過**：實際結果與條件一致，且有證據（回應、資料列、稽核紀錄、日誌）。
- ❌ **不通過**：功能存在但行為與條件不符。
- ⚠️ **無法驗證**：找不到操作依據；需要的環境、token、授權或資料庫存取拿不到；**條件對應的功能在這個 PR 尚未實作**；無法或不該重現的情境。**必須寫明卡在哪、需要誰做什麼才能解開。**

多項條件逐項判定：任一項 ❌ → 整條 ❌；沒有 ❌ 但有項目無法驗證 → 整條 ⚠️，並逐項寫出哪些 ✅、哪些 ⚠️。

**Labrador 特有的判定規則**：

- **PR 尚未部署到 dev**（未合併，或 Step 4 的建置狀態與探針沒過）：條件一律 ⚠️（尚未部署到 dev），自動化測試結果只當旁證另列，不替代實機；由使用者決定等合併或接受旁證。
- **呼叫端尚未接線**：條件寫「以 Ragdoll／Magento／中台的身分送」時，模擬呼叫端驗到的契約算 ✅，但「驗證方式」欄要標「模擬呼叫端」，「未涵蓋範圍」寫明真實呼叫端的整合由後續卡驗。**不得宣稱已與真實呼叫端整合驗證。**
- **下游處理尚未實作**：只驗接收端；條件若要求下游結果 → ⚠️（尚未實作），附證據（grep 結果、`job-registry.ts`、下游卡狀態）。
- **要看資料列的條件但沒有資料庫存取**：回應本身就足以證明的（例：重送回既有紀錄、`createdAt` 相同）判 ✅；必須看資料列才能證明的 → ⚠️，寫明「需要路徑 B」。
- **表結構類條件沒有資料庫存取**：只能以 `migration.sql` 論證加整合測試，判 ⚠️ 並寫明證據等級。
- **文件類條件**（「在某份文件加一列」）：直接讀 PR 檔案內容，證據等級「論證（讀檔）」，內容符合就 ✅。
- **單元測試與 e2e 全綠不等於 ✅**：它證明 mock 環境下的行為；只有測試佐證的條件判 ⚠️ 並說明。
- **條件與現況的落差**不算通過也不算不通過，獨立一節：條件原文、現況、落差、建議處理；決定權在使用者或 PM。PR 描述與程式碼不符也列這裡。

**證據等級**（與三態並列，每條在「驗證方式」欄標明）：

| 等級 | 說明 |
|---|---|
| 實機·dev（可加註「模擬呼叫端」） | 真實 dev 環境與真實部署的程式碼 |
| 自動化測試 | PR 的單元、e2e、整合測試，附 `Tests:`／`Test Suites:` 摘要 |
| 論證 | 讀碼或讀檔，無實機 |

報告骨架與 Jira 留言草稿範本見 `references/report-template.md`。**預設不呼叫任何 Jira 寫入工具**（`addCommentToJiraIssue`、`addOrEditJiraIssueComment`、`editJiraIssue`、`createJiraIssue`、`transitionJiraIssue`、`addWorklogToJiraIssue`、附件上傳）；把表格與草稿回報給使用者，等使用者明確要求才留言。留言草稿寫給 PM 看得懂的業務語言，不要把驗證工作丟回去（不寫「請 PM 補測」），做不到的寫成「未實機驗證＋靠哪些測試覆蓋」。**留言要寫明驗收的 commit**；驗收拉長時，發草稿與收尾前都重新核對一次建置狀態。

---

## Step 9：驗收結束後清理

只在使用者明確表示驗收完成、或要求清理時才做，不要回報完就自動清掉，使用者可能還要複查。

1. **列出殘留清單**（表、紀錄編號、狀態、下游上線前須清掉的標記）交給使用者決定。稽核紀錄無法刪，只需說明。
2. **清資料庫須同意**：只刪自己登記的列；先 `SELECT` 確認筆數與內容、再在交易內 `DELETE`、核對受影響列數與預期相同，才 `COMMIT`。
3. 本機跑測試留下的行程與容器：只用 PID 停止自己啟動的行程，**不用 `pkill` 或名稱樣式**（使用者常在同一台機器跑自己的服務）；整合測試用的 `docker compose` 容器只處理自己起的（容器名固定為 `labrador-postgres`，已被別人占用就不動）。
4. 刪除暫存的 token 檔與請求內容檔；確認沒有 token 殘留在檔案、日誌或報告。
5. 移除自己建的 worktree（`git status --short` 為空、`HEAD` 與 `FETCH_HEAD` 一致才移除；先 `ExitWorktree(keep)`，再在主 checkout 用絕對路徑 `git worktree remove`）。
6. 核對：使用者既有 worktree 的狀態與動手前一致、埠都已釋放。

---

## 檔案索引

| 檔案 | 何時讀 |
|---|---|
| `references/environments-and-auth.md` | Step 4、5：dev 與其他環境的規則、版本證據、資料庫唯讀驗證前置、各角色 token 的取得與風險、本機跑測試 |
| `references/verification-methods.md` | Step 7：HTTP 模板、錯誤碼、權限、冪等與併發、資料庫唯讀查詢、稽核對照、migration、job、push 端點、陷阱 |
| `references/report-template.md` | Step 8：報告骨架與 Jira 留言草稿 |
| `references/worked-example-rd-8616.md` | 驗收離線交易接收端（RD-8616）時，或想看一次完整規劃的樣子 |
| `scripts/run-with-timeout.py` | Step 3 限時執行 `npm test` 與 `npm run test:*` |
