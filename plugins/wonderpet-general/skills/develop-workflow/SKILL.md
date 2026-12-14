---
name: develop-workflow
description: 專案通用的功能開發工作流程。當使用者要在 petpetgo 任一子專案實作新功能、優化或一般修正（不是線上緊急修正），或說「走開發流程」「develop workflow」「照流程做這張卡」，且該子專案沒有專屬的 develop-workflow、或使用者指定走通用流程時使用。線上緊急修正改用 wonderpet-general:hotfix-workflow；Ragdoll、Utonagan 另有專屬流程，使用者指定時以專屬流程為準；實機驗收是各專案獨立的驗收流程，不在本流程內。
---

# 通用開發工作流程

## 禁止使用的技能

以下技能與本工作流程衝突，**MUST NOT** 呼叫：

- `superpowers:subagent-driven-development`（本流程自帶 Subagent 發派）
- `superpowers:executing-plans`（同上）

本流程使用 `superpowers:brainstorming` 蒐集需求，再使用 `superpowers:writing-plans` 擬定 Plan，Plan 完成後控制權回歸本流程的 [PLAN] 階段。

---

## 專案設定（Step 0，每次開始前必做）

先確定本次動到哪些子專案，為**每個子專案各填一份**下表。之後所有步驟提到「專案設定」都是指這張表。

| 欄位 | 內容 |
|---|---|
| 代碼庫名稱 | 顯示用，寫在 commit 前綴、PR 標題、Chat 標題（例：`NorwegianForest`）。分支名用全小寫版本，下文寫作 `{代碼庫小寫}`（例：`norwegianforest`） |
| Base 分支 | PR 的目標分支。使用者沒說、也無法從專案慣例確認時，**MUST** 詢問，不自行猜 |
| RD agent | 負責實作的 subagent |
| QA agent | 負責單元與整合測試的 subagent |
| E2E agent | 沒有 → 此專案**無 E2E**：Plan 不寫 E2E test cases，跳過 Step 9（即使 `package.json` 有 e2e 腳本也一樣，使用者另行要求才加入） |
| KM agent | 沒有 → 跳過 Step 11 |
| 提交前全套檢查 | 該子專案 `package.json` 的 `npm run` 腳本，不直接呼叫 `npx vitest`／`mocha`／`playwright` |
| 測試品質規範 | 專案的 test-quality skill；沒有就用 Step 6 的通用三條 |
| 專案規則檔 | 用 `Glob` 找 `<子專案>/.claude/rules/*.md`、`<子專案>/CLAUDE.md`、`AGENTS.md`，發派 RD／QA 時附上路徑 |
| Chat webhook 環境變數 | `<代碼庫大寫>_CHAT_WEBHOOK_URL`（例：`NORWEGIANFOREST_CHAT_WEBHOOK_URL`） |

**已知專案對照**（快照，以實際可用的 agent 清單與 `package.json` 為準）：

| 子專案 | RD | QA | E2E | KM | 提交前全套檢查 | 測試品質規範 |
|---|---|---|---|---|---|---|
| Ragdoll | `ragdoll-workspace:ragdoll-electron-rd`、`ragdoll-next-rd` | `ragdoll-electron-qa`、`ragdoll-next-qa` | `ragdoll-e2e-qa` | `ragdoll-knowledge-manager` | `npm run test:electron`、`npm run test:next` | `ragdoll-workspace:ragdoll-test-quality` |
| Utonagan | `utonagan-workspace:utonagan-rd` | `utonagan-qa` | 無 | 無（合併後另行處理） | `npm run test`、`npm run tscheck`、`npm run lint` | `utonagan-workspace:utonagan-test-quality` |
| NorwegianForest | `norwegianforest-workspace:norwegianforest-table-rd` | `norwegianforest-table-qa` | 無 | 無 | `npm run test`、`npm run tscheck`、`npm run lint` | 無 |
| 其他（Maltese、Labrador、Abyssinian、JavaCat 等） | `general-purpose` | `general-purpose` | 無 | 無 | 讀該子專案 `package.json` 的 scripts：`test*`（不含 e2e）、`tscheck`、`lint` | 無 |

**沒有專屬 RD／QA agent 的子專案**：改發 `general-purpose`，但 RD 與 QA **MUST** 是兩個獨立的 subagent，並把角色限制寫進 prompt：RD 只改實作、不寫也不改測試；QA 只寫測試、不改實作。Orchestrator 仍然不得自行實作。

---

## Subagent 邊界規則（MUST 遵守）

以下工作 **MUST** 由指定 subagent 執行，Orchestrator **MUST NOT** 自行接手或代為完成：

| 工作 | 唯一執行者 |
|---|---|
| Plan 審查（Step 2.5） | `wonderpet-general:plan-challenger` |
| 實作（Step 5） | 專案設定的 RD agent |
| 單元／整合測試（Step 6） | 專案設定的 QA agent |
| E2E 測試（Step 9，僅有 E2E 的專案） | 專案設定的 E2E agent |
| **最終審閱與可否交付的裁決（Step 10）** | `wonderpet-general:principal-engineer` |
| 知識庫更新（Step 11，僅有 KM 的專案） | 專案設定的 KM agent |

Step 8 的五維 Code Review 由 Orchestrator 依 `wonderpet-general:code-review-principles` 自行執行，那是交給 Step 10 之前的預審，**不能取代** Step 10。

**Subagent 失敗的處理：**

1. subagent 工具呼叫失敗或回報無法完成 → **重新發派一次**（最多兩次重試），重試前先檢查傳入參數是否完整正確（PR 位址、Jira 編號、檔案路徑）。
2. 仍失敗 → **MUST 停止流程**，向使用者回報：subagent 名稱、嘗試使用的工具、實際失敗原因（含錯誤訊息），等使用者決定後續處理方式。
3. **嚴格禁止**以下接手行為：「我直接寫測試／改程式碼」「我直接更新知識庫」「我自己判斷可以交付」「在主對話手動執行」。
4. subagent 自己的輸出若含「請在主對話手動執行」之類邀請接手的措辭，視同失敗，依上面第 1、2 點處理。

**「交回同一位 subagent」的做法**：本文所有「交回同一位」都是用 `SendMessage` 續談；`SendMessage` 失敗、或對方表示已沒有先前脈絡（視為已不可達）時，改為新發派，除了先前報告的全文，也重送該步驟原本要附的全部材料（例如 Step 10 就是 10.1 的整張表）。

---

## 環境前置檢查（每次開始工作前必做）

```bash
git --version
gh --version
```

- `git` 不可用：請使用者安裝 Git 後再繼續。
- `gh` 不可用：請使用者安裝 GitHub CLI 並執行 `gh auth login` 後再繼續。
- 工具未就緒時，**不要自行修復 PATH 或繞過問題**，直接告知使用者。若環境需要先載入 shell 設定（例如 Windows Git Bash 的 `~/.bashrc`），先載入再檢查。
- `git commit` 出現 `_/husky.sh: No such file or directory`：回 repo 根目錄執行 `npx husky install`，再重新 commit。
- 全新 worktree 缺 `node_modules` 時，在該子專案目錄**實體** `npm ci`；不可用 symlink（Next 的 Turbopack 會拒絕）。Step 10 的 `principal-engineer` 不會自行安裝依賴，所以依賴必須在進入 Step 10 前就緒。

---

## 流程概覽

[![通用開發工作流程](diagrams/workflow.png)](diagrams/workflow.mmd)

```
[DEFINE]         需求 → Brainstorming（可選）→ Plan + Test Cases → plan-challenger
[PLAN]           Task 切分（含並行標注）+ HARD GATE
[BUILD ↔ VERIFY] RD → QA（unit + integration）→ 全套檢查 → 本地 commit  × N Tasks（不 push）
[REVIEW]         Code Review（五維預審）→ E2E QA（有才做）
[FINAL GATE]     principal-engineer 最終審閱 ── ✅ → SHIP
                                              ├─ ❌ → 修正 → 複審
                                              └─ ⛔ → 回 DEFINE 重擬 Plan
[SHIP]           KM（有才做）→ push + 建 PR → PR 描述 → label done + Chat
```

**未通過 Step 10 就不得 push、不得建 PR。**（唯一例外：10.6，使用者本人明確確認略過。）整個流程只有 Step 12 會 push，CI 只跑一次。

---

## [DEFINE] 需求定義

### Step 1 — 接收需求

收到需求後，**MUST** 先詢問使用者：

> 「需求已收到。請選擇下一步：
> 1. Brainstorming — 先討論實作細節與不確定點，再進入 Plan 撰寫
> 2. 直接寫 Plan — 跳過 brainstorming，直接進入 Plan 撰寫」

- 選 1 → 呼叫 `superpowers:brainstorming`，完成後進入 Step 2
- 選 2 → 直接進入 Step 2

即使規格看起來完整（含 Jira ticket、驗收條件、功能描述），仍可能存在需要討論的實作決策。**不得自行判斷跳過，必須詢問使用者。**

> 從 Step 10 的 ⛔ 回到 Step 2 時，**不重問**這一題。

### Step 2 — 擬定 Plan + Test Cases

呼叫 `superpowers:writing-plans` 產出 Plan。完成後由 Orchestrator 依 Plan 補上 test cases，最終格式：

```
## Plan

### Task 1：{描述}
- Unit Tests：
  - [ ] {函式／元件名稱}：Given {前置狀態} / When {觸發操作} / Then {預期業務結果}
- Integration Tests：
  - [ ] {跨哪些模組}：Given {前置狀態} / When {觸發操作} / Then {預期業務結果}

### Task 2：...

## E2E Test Cases（僅專案設定有 E2E agent 時才寫；所有 Task 完成後才執行）
- [ ] {完整使用者流程場景}
```

Unit 與 Integration 是每個專案都要有的兩層；E2E 只在專案設定有 E2E agent 時才寫，沒有就整段省略，不要硬湊。

**Test Case 品質 HARD GATE**

每條 Unit／Integration test case **MUST** 能回答：「若移除這條測試，哪個需求的變化會無法被偵測到？」回答不出來的 test case 不得寫入 Task。

| 層級 | 寫的條件 | 不寫的條件 |
|---|---|---|
| Unit | 邏輯有分支、計算、轉換，可獨立驗證 | 純轉發、無邏輯的 passthrough |
| Integration | 跨模組、跨層的互動，Unit 無法覆蓋 | Unit 已能完整驗證的範圍 |
| E2E | 使用者可見的完整流程（每條流程只寫一個） | 內部模組細節，Integration 已覆蓋的 |

> **writing-plans 流程覆寫（MUST 遵守）**
> `writing-plans` 儲存 Plan 後會詢問「Subagent-Driven 或 Inline Execution？」。在本流程中，**MUST 跳過此問題，不得詢問使用者，立即進入 Step 2.5**。

> Plan 與 spec 文件（`docs/superpowers/` 底下）只是工作文件，**不 commit、不進 PR**。

**⛔ HARD GATE — writing-plans 完成後，唯一的下一步是 Step 2.5，不得跳過。**

### Step 2.5 — HARD GATE：plan-challenger 審查

`writing-plans` 儲存 Plan 完成後**自動觸發**，不需使用者確認。將 Plan + Test Cases 一起交給 `wonderpet-general:plan-challenger`：

- **通過** → 進入 [PLAN]
- **不通過** → 回 Step 2 修正；修完用 `SendMessage` 交回**同一位** plan-challenger 複審

送審請求 **MUST** 附上：使用者已拍板的決定、前一輪的阻擋項與修法；並限定「照字面實作會出錯、資料遺失、或無法驗收」才算阻擋，避免審查無限發散。**Plan 通過後只要又有任何異動，異動的部分也必須再送審一次**，通過才能往下。

---

## [PLAN] 任務規劃

### Step 3 — 切分 Task

每個 Task 的標準格式：

```
Task N：{描述}  [可與 Task M 並行 / 需等待 Task X 完成]
  負責 Agent：{專案設定的 RD agent，若並行可多個實例}
  修改範圍：{涉及的檔案或模組，供並行衝突判斷}
  Unit Tests：
    - [ ] {函式／元件}：{驗證什麼}
  Integration Tests：
    - [ ] {跨哪些模組}：{驗證什麼}
```

同一 agent 類型可同時發派多個實例，前提是各實例的修改範圍無檔案交集。

**HARD GATE — Task 完整性檢核**

每個 Task 進入 [BUILD] 前，**MUST** 確認：

| 檢查項目 | 說明 |
|---|---|
| 有明確的負責 Agent | 至少指定一個 RD subagent |
| 有 Unit 或 Integration test cases | 兩者至少一項；若都沒有，必須說明理由 |
| Task 範圍可在單一 session 完成 | 過大的 Task 必須進一步切分 |
| 每個 Task 對應到 Spec 至少一個驗收條件 | 不得有無對應需求的 Task |
| 並行標注安全 | 並行的 Task 修改範圍無檔案交集 |

**MUST** 從 Step 3 開始到 Step 10 前，不再與使用者互動，全程自主執行。**唯一例外**：subagent 失敗需回報（見邊界規則）、Step 4 缺少 Jira 票號時的詢問、Step 10 的「待決定項」、plan-challenger 與 principal-engineer 結論衝突時的裁定、回圈上限（見 Step 10）。使用者主動插話時可以回應，但不得因此跳過任何 Step 或 HARD GATE（Step 10 的略過只依 10.6 處理）。

---

## [BUILD ↔ VERIFY] 實作與驗收

每個 Task（或並行批次）依序執行以下步驟。

### Step 4 — Git 初始化（第一個 Task 才執行）

若使用者尚未提供 Jira Ticket 編號，**MUST** 詢問後再繼續。分支**明確從 `origin/{Base 分支}` 切出**，不從目前所在的分支切，因為目前分支可能已混入別的工作，會讓 PR 夾帶不相干的 commit：

```bash
git fetch origin {Base 分支}
git checkout -b RD-{ticket}-feature/{代碼庫小寫}/{描述} origin/{Base 分支}
```

接著驗證分支點。下面兩個指令**分開執行**，各自讀輸出後比對，不要串成一行；兩者輸出必須相同，不同就先修正再繼續：

```bash
git merge-base HEAD origin/{Base 分支}
```

```bash
git rev-parse origin/{Base 分支}
```

> **MUST NOT** 在此階段執行 `git push` 或 `gh pr create`。每次 push 都會觸發 CI/CD，逐 Task push 會浪費資源。push 與建 PR 統一延後到 Step 12，且必須先通過 Step 10（10.6 例外）。

### Step 5 — 發派 RD Subagent

發派專案設定的 RD agent。多個可並行的 Task，在同一則訊息發派多個實例。**MUST NOT** 使用與專案設定不符的 agent 執行 RD 任務。

發派時 **MUST** 提供：

- Task 描述與修改範圍
- 對應的 Unit／Integration test cases
- 專案規則檔路徑
- **Plan 檔案的絕對路徑 + 該 Task 對應的「起始行號–結束行號」**（例：`/path/to/plan.md` L42–L78）

**⛔ Plan 行號交付 HARD GATE（MUST 遵守）**

| 規則 | 說明 |
|---|---|
| **MUST 指定 Plan 檔案具體行號範圍** | 例：「請實作 `/path/to/plan.md` 的 L42–L78（Task 3）」，subagent 必須直接讀取該範圍作為實作依據 |
| **MUST NOT 以 Orchestrator 自身對 Plan 的理解轉述任務** | 不得用「我整理過的需求摘要」「依我理解 Plan 是要做 X」替代 Plan 原文 |
| **MUST NOT 省略或改寫 Plan 內容** | Plan 段落較長也要完整交付；補充說明可附加，但不得取代原文 |
| **MUST 在訊息中明確指引 subagent 讀取行號** | 例：「請先用 Read 讀取上述行號範圍，再開始實作」 |

> 設計理由：Plan 是 [DEFINE] 階段經 plan-challenger 審查通過的權威文件，Orchestrator 的轉述會引入詮釋誤差與資訊遺失。此規則同樣適用於 Step 6、Step 9 與 10.3 轉交修正等所有需要參照 Plan 內容的 subagent 發派；例外只有兩種：Step 10 送審（principal-engineer 需要看全部 Task，附整份 Plan 的絕對路徑即可），以及 10.3 轉交的發現對不到單一 Task 時（同樣附整份 Plan 的路徑）。

### Step 6 — QA 驗收（unit + integration）

發派專案設定的 QA agent，同樣附上 Plan 路徑與行號範圍，以及 RD 回報的函式／元件清單。Task 同時涉及多個 QA agent 時可並行發派。

**QA 失敗的處理：**

1. QA 回報詳細錯誤訊息與失敗原因
2. 將錯誤資訊轉交修正：原因是實作錯誤 → 對應 RD subagent；是測試本身寫錯 → QA subagent 自己修正測試
3. 直接重發 QA subagent 驗證（**不需重走 Step 5**）
4. 重複直到全部通過

**測試品質 HARD GATE**

依專案設定的測試品質規範判斷；沒有專案規範時用下面三條。出現任一情況即為**不通過**，這是測試本身的缺陷，由 QA 重寫該測試（視同 QA 失敗，重走上方流程）：

| 不通過條件 | 判斷方式 |
|---|---|
| Mock-then-query | 測試使用 mock 資料，且 assertion 只驗證同一份 mock 資料的查詢結果 |
| 缺少業務行為說明 | 測試無法對應 Given/When/Then 的 Then 結果 |
| 零業務保護價值 | 移除該測試後，沒有任何需求的回歸無法被偵測 |

**QA 全部通過後才可進入 Step 7。**

### Step 7 — 全套檢查通過後，本地 commit（不 push）

執行專案設定的「提交前全套檢查」，**全部通過**才能 commit：

- 前景執行並設定逾時，不丟背景（背景跑測試卡住時不會有人發現）。
- 專案規則檔要求格式化時，只對**本次修改的檔案**執行，版本用 repo 鎖定的那一版，不要用裸 `npx prettier`，也不要格式化整個專案。
- 檢查失敗 → 錯誤資訊轉交對應 RD／QA 修正，不由 Orchestrator 動手。

```bash
git add <相關檔案>
git commit -m "[{代碼庫}] {清楚描述此 Task 的變更}"
```

`git add` 只加本次相關檔案，**不得**加入 `docs/superpowers/`。**MUST NOT** 執行 `git push`。

commit 完成後繼續下一個 Task（回 Step 5），或在所有 Task 完成後進入 Step 8。

---

## [REVIEW] 預審

所有 Task 完成後進入此階段。

### Step 8 — Code Review（五維預審）

使用 `wonderpet-general:code-review-principles`：

| 維度 | 檢查重點 |
|---|---|
| 正確性 | 邏輯正確、資料完整性、Breaking Change |
| 可讀性 | 命名清晰、函式長度合理、非直覺決策有說明 |
| 架構 | 模組邊界清晰、依賴方向正確、無過度設計 |
| 安全 | 注入防護、敏感資料、權限邊界 |
| 效能 | N+1、索引、記憶體、全量掃描 |

| 風險等級 | 處理方式 |
|---|---|
| 高、中風險 | **MUST** 回對應 Task 的 [BUILD ↔ VERIFY] 修正（含 Step 7 全套檢查與本地 commit），修正後重回 Step 8 |
| 低風險 | 列入改善建議，不阻擋進入下一步 |

### Step 9 — E2E QA（僅專案設定有 E2E agent 時執行）

發派專案設定的 E2E agent，執行 [DEFINE] 階段定義的 E2E test cases。專案無 E2E 就直接進入 Step 10。

- **通過** → 進入 Step 10
- **失敗** → 定位失敗的 Task：原因是實作錯誤 → 轉交對應 RD 修正；是 E2E 測試本身寫錯 → 轉交 E2E agent 修正。修正後重走 [BUILD ↔ VERIFY] 該 Task，再回 Step 9

---

## [FINAL GATE] 最終審閱

### Step 10 — HARD GATE：principal-engineer 最終審閱

所有功能與測試（含 Step 9）都完成後**自動觸發**，不需使用者確認。

**⛔ 未取得 ✅ 通過，不得 `git push`、不得 `gh pr create`、不得進入 [SHIP]。**（唯一例外：10.6，使用者本人明確確認略過。）可不可以交付由 `wonderpet-general:principal-engineer` 裁決，Orchestrator 不得自行判斷。

#### 10.1 送審

前景發派 `wonderpet-general:principal-engineer`，prompt **只放事實材料**：

| 材料 | 內容 |
|---|---|
| 審查範圍 | 工作區絕對路徑、base（`origin/{Base 分支}`）、範圍 `origin/{Base 分支}...HEAD` |
| 規格原文 | Jira 的驗收條件與規格欄位**逐字貼上**（欄位對照見 `wonderpet-general:jira-overview`）；沒有 Jira 卡就貼使用者的需求原文。不轉述、不摘要 |
| Plan | Plan 檔案的絕對路徑（含全部 Task 與 test cases），請它自行讀取 |
| 專案規則檔 | 專案設定的規則檔路徑 |

**不要**附上 Orchestrator 或實作者對品質的評語（例如「已通過 QA」「已自我審查」）：principal-engineer 只採信自己讀到、跑到的證據，附上評語只會污染審閱。

#### 10.2 裁決與處理

| 裁決 | Orchestrator 要做 |
|---|---|
| ✅ 通過 | 進入 [SHIP]（Step 11） |
| ❌ 需修正 | 見 10.3 |
| ⛔ 推翻 | 見 10.4：回到 Plan，重走 plan-challenger |
| 報告含「待決定項」 | **停止流程**，把待決定項原文（問誰、選項與後果、推薦）交給使用者，**不得**由 Orchestrator 自行選擇。取得使用者決定後，用 `SendMessage` 把使用者的決定原文交回**同一位** principal-engineer，請它依決定更新裁決與方案，再依更新後的裁決處理（同一份報告含 ⛔ 時，就是先處理待決定項，才進入 10.4） |

報告欄位名稱（「修正清單」「發現」「位置」「修完驗證」「推翻裁決」「可原樣保留」「待決定項」）以 `wonderpet-general:principal-engineer` 的輸出格式為準，本文引用的就是那份報告的段落。報告若因待決定項更新過，10.3、10.4 一律使用**最新版**。

#### 10.3 ❌ 需修正

1. 把報告的「修正清單」與「發現」**原文逐字**轉交負責的 subagent：「位置」落在測試檔的項目交 QA，其餘交 RD。發派方式與 Step 5／6 相同（附專案規則檔路徑；Plan 路徑與行號取該發現所涉檔案對應的 Task，對不到單一 Task 時附整份 Plan 的路徑；用 `general-purpose` 時並附角色限制），再加上報告原文。同一項發現同時涉及實作檔與測試檔時，整項原文同時交給 RD 與 QA（各自只動自己負責的檔案，順序見第 3 點），整項的「修完驗證」在 QA 修完後才跑。**不得**摘要、改寫、自行增減項目，並要求它逐項照「修正」套用、跑完每項的「修完驗證」。
2. subagent 發現修正碼無法套用（符號不存在、型別不符等）時，只能回報原因與證據，**不得**自行另想方案；Orchestrator 把證據用 `SendMessage` 交給同一位 principal-engineer 重新評估。
3. 執行順序：先 RD 修實作，再 QA 修測試並重新驗證（Step 6；順序固定、不並行，因為測試要對照修好的實作）→ 全套檢查與本地 commit（Step 7）→ 有 E2E 的專案重跑 Step 9。不重跑 Step 8，複審由 principal-engineer 負責。
4. 用 `SendMessage` 交回**同一位** principal-engineer 複審，只說明這是第幾輪複審，不附任何對修正品質的評語（它會自行逐項重新確認）。
5. 回到 10.2 依新裁決處理。

#### 10.4 ⛔ 推翻（最壞情況：回到 Plan）

推翻表示實作的結果不可接受，局部或整體都一樣處理：

1. **不 push、不建 PR。** 已完成的本地 commit 保留，作廢的程式碼之後以新 commit 移除或改寫，**不用** `git reset --hard`、`git rebase` 等改寫歷史的方式。
2. **回 Step 2**（不重問 Step 1），用 `superpowers:writing-plans` 修訂 Plan。輸入是報告中「推翻裁決」一節的**原文**（報告有待決定項時，用 principal-engineer 依使用者決定更新後的版本）。Plan 要涵蓋：被推翻範圍的替代方案、受影響 Task 的 test cases（含報告指出無效的測試）；報告列在「可原樣保留」的範圍不重做，Plan 內只以一行註記保留。
3. **重走 Step 2.5 plan-challenger**（HARD GATE；優先用 `SendMessage` 交回原本那位）。送審請求附上推翻裁決原文，並說明 plan-challenger 評估的是「修訂後的 Plan 是否可行、是否確實解決被推翻的問題」。若 plan-challenger 認為 principal-engineer 的替代方案本身有缺陷，**兩邊結論並陳給使用者裁定**，Orchestrator 不自行選邊。
4. 通過後走 Step 3 → Step 7，**只針對被推翻的範圍**切 Task 與實作（Step 4 不重做，沿用既有分支）。
5. 完成後 Step 8 → Step 9 → Step 10 **全部重跑**；用 `SendMessage` 交回同一位 principal-engineer，並明示上一輪是 ⛔，請它確認被推翻的範圍真的已依替代方案重做，而不是改寫成相似的樣子。

#### 10.5 回圈上限

| 情況 | 處理 |
|---|---|
| 收到第 3 次 ❌ 裁決（每次 ⛔ 之後重新計數） | **立即停止流程**，不再進行下一輪修正，向使用者回報三輪報告與未解決項目 |
| 同一張需求第 2 次被 ⛔ | **停止流程**，向使用者回報兩份推翻裁決。第二次被推翻通常代表需求或規格本身有問題，由使用者決定是否調整方向 |

待決定項的往返由使用者主導，不計入上限；報告被更新後，以更新後的最終裁決計一次（例如 ⛔ 更新為 ❌，算一次 ❌）。

#### 10.6 使用者要求略過 Step 10

略過與否由使用者本人決定，Orchestrator 自己不得以任何理由略過，這是 Step 10 唯一的例外。使用者要求略過時：先用一兩句說明這個關卡擋的是什麼（未經審閱的成果一旦 push 就會觸發 CI，被推翻時等於白跑），請使用者**明確確認一次**。使用者在聽完說明之後，以文字清楚表示要略過才算確認，「先 push 再說」之類的含糊回應不算。審閱進行中（已有 ❌ 或 ⛔ 裁決、有待決定項、或已修正但尚未經 principal-engineer 複審確認）時，說明中要把這些尚未解決的項目逐項列給使用者。確認後才可略過 Step 10 直接進入 [SHIP]，並在最終回報註明「Step 10 經使用者指示略過」，同時列出略過時仍未解決的項目。使用者沒有明確確認，就繼續走 Step 10。

#### 不得跳過 Step 10 的藉口

| 想法 | 事實 |
|---|---|
| 「改動很小，不用最終審閱」 | 沒有「小到免審」的例外；範圍小，審閱也快 |
| 「QA 全過、Code Review 也沒高風險」 | Step 8 是預審，不能取代 Step 10；測試全過只證明做對了測試寫的事 |
| 「只是 ❌，我修完就 push，不用複審」 | 修正本身可能引入新問題，❌ 之後必須複審到 ✅ |
| 「⛔ 太嚴苛，我先照報告改一改」 | 推翻就是回 Plan；直接動手改會繞過 plan-challenger |
| 「principal-engineer 的結論我覺得不對，我自己判斷」 | 不同意只能拿證據（程式碼、實跑輸出）請它重新評估，不能自行改判 |

---

## [SHIP] 交付

### Step 11 — 知識庫更新（僅專案設定有 KM agent 時執行）

前景等待 KM agent 完成整體知識庫更新。專案無 KM agent 就跳過，**不得**由 Orchestrator 補寫，並在最終回報註明「知識庫未更新」。

發派時提供：

- 所有 Task 的變更摘要
- 完整修改檔案清單（`git diff origin/{Base 分支}...HEAD --name-only`）
- 完整 Spec／Plan 內容
- **ADR 指示**：若本次實作涉及架構層面的決策（溝通方式選擇、狀態管理策略、資料庫 schema 設計等），**MUST** 同步產出一份輕量 ADR 寫入知識庫；沒有架構決策就不產出。格式：
  ```
  ## ADR-{編號}：{決策標題}
  **日期：** YYYY-MM-DD / **狀態：** 已採用
  ### 決策：{做了什麼決定}
  ### 原因：{考量了哪些替代方案，為何選此方案}
  ### 影響：{對未來開發的影響}
  ```

**驗收 KM 是否真的完成工作：**

- 完成回報 **MUST** 列出實際更新的檔案路徑
- Orchestrator **MUST** 用 `git status` 或 `git diff` 確認這些檔案確實有變更
- 回報的檔案沒有對應的 git 變更，或 diff 出現**文件以外的程式碼檔** → 視同 subagent 失敗，套用邊界規則處理。**MUST NOT** 由 Orchestrator 自行 Read／Write 補完。

完成後本地 commit（**不 push**）：

```bash
git add <知識庫文件>
git commit -m "[{代碼庫}] docs: 更新知識庫文件"
```

### Step 12 — 一次性 Push 並建立 PR

這是整個流程**唯一**的 push，CI/CD 此時才會首次觸發：

```bash
git push -u origin RD-{ticket}-feature/{代碼庫小寫}/{描述}
gh pr create --base {Base 分支} --title "[{代碼庫}][RD-{ticket}] {簡短描述}" --body "WIP，等待 PR 描述更新"
gh pr edit --add-label "working"
```

### Step 13 — 更新 PR 描述

呼叫 `wonderpet-general:github-update-pr-summary`，**僅執行**「依範本更新 PR body」：

1. 偵測 PR 是否含 NorwegianForest 資料夾變更 → 選對應範本
2. 從分支名稱解析 ticket 編號
3. 填入實作摘要後更新 PR body

此 skill **不會發送 chat、不會改 label、不會建立 PR**，所以 Step 14 必須照常執行。

### Step 14 — 完成通知（label + chat，兩件事都要處理）

**(1) 更新 PR label：**

```bash
gh pr edit --remove-label "working" --add-label "done"
```

**(2) 發送 Google Chat 摘要：**

標題 `【{代碼庫} 開發摘要】`，內容包含：本次實作的功能說明、Task 清單與完成狀態、PR 連結、Jira Ticket 連結。

webhook 網址**只從專案設定的環境變數讀取**，不得寫進任何檔案、指令或對話。**環境變數未設定時略過此項，並在最終回報註明「Chat 未發送：{環境變數名稱} 未設定」**，這不算流程失敗，也不要向使用者追問網址。

含中文的訊息**不可用 `curl` 傳送**（會產生亂碼），**MUST 使用 Node.js**（把 `<環境變數名稱>` 與摘要內容換成實際值）：

```bash
node -e "
const https = require('https');
const raw = process.env['<環境變數名稱>'];
if (!raw) { console.log('Chat 未發送：<環境變數名稱> 未設定'); process.exit(0); }
const url = new URL(raw);
const body = JSON.stringify({ text: '【<代碼庫> 開發摘要】\n\n<條列式摘要內容>' });
const req = https.request({ hostname: url.hostname, path: url.pathname + url.search, method: 'POST', headers: { 'Content-Type': 'application/json; charset=utf-8' } }, res => {
  console.log('Chat 已發送，狀態碼：' + res.statusCode);
});
req.write(body);
req.end();
"
```

### 最終回報

流程結束時向使用者回報：PR 連結、Task 完成狀態、Step 10 的歷程（例如「第 1 輪 ❌ 3 項 → 第 2 輪 ✅」或「⛔ 一次後重做」），以及**被跳過的項目與原因**（無 E2E、無 KM、Chat 未發送等）。

---

## Subagent 對照表

| Subagent | 角色 | 時機 |
|---|---|---|
| 專案設定的 RD agent | 實作 | Step 5、10.3、10.4 |
| 專案設定的 QA agent | 單元與整合測試 | Step 6、10.3 |
| 專案設定的 E2E agent | E2E 測試（有才有） | Step 9 |
| 專案設定的 KM agent | 知識庫更新（有才有） | Step 11 |
| `wonderpet-general:plan-challenger` | 審查 Plan 的可行性與合理性 | Step 2.5、10.4 |
| `wonderpet-general:principal-engineer` | 審查實作結果、裁決可否交付、可推翻實作 | Step 10 |

---

## 分支與提交命名

```
RD-{jira-ticket}-feature/{代碼庫小寫}/{30個字以內的描述}
```

- `{jira-ticket}`：Jira Ticket 編號，使用者未提供時必須詢問。
- `{代碼庫小寫}`：專案代號全小寫（例：`norwegianforest`）。分支名含專案代號可能觸發該專案的 CodeBuild，所以只有真的動到該子專案才放。
- `{描述}`：以連字號分隔的**英文**短描述，不用中文（會觸發 GitHub 的隱藏字元警告）。
- Commit 前綴 `[{代碼庫}]`；PR 標題 `[{代碼庫}][RD-{ticket}] {簡述}`。
- commit 訊息、PR 描述提到**別人的 PR** 時寫純文字，不寫 `#編號`（會在對方的 PR 時間軸以你的名義留下引用紀錄）。

**範例：**

- `RD-1234-feature/norwegianforest/transfer-order-status`
- `RD-1234-feature/maltese/discount-calculator-fix`
