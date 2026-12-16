---
name: ragdoll-user-manual
description: Ragdoll POS（寵物店 POS，Next.js + Electron）的終端使用者操作手冊。當需要回答「這個按鈕在哪、點了會怎樣、為什麼被擋、正確操作順序是什麼」這類操作問題，或作為實機驗收時判斷「正確操作方式」的依據時使用。涵蓋 `/checkout`（一般商品與美容兩種模式的結帳入口、小計守門、加購與贈品彈窗、促銷結算對話框、會員登入、交易暫結、未付款銷售、銷售查詢與退換貨、外送匯入、功能選單）、`/summary`（結帳摘要／付款確認，含現金、信用卡、One 碼、大哥付、宜睿、消費券、PandaGo、外送付款）、`/salon-summary`（美容付款確認）、`/customer-display`（顧客顯示二顯）、`/print-preview`（列印預覽）。關鍵字：結帳、小計、促銷結算、加購贈品、付款、刷卡、大哥付、One 碼、宜睿、發票、載具、開帳關帳、暫結、退換貨、外送匯入、二顯、data-testid。
---

# Ragdoll POS 使用手冊

## 怎麼用這本手冊

- 每個入口一個 `entries/<入口>/`，底下 `AGENT.md` 是該入口的總指引（入口資訊、版面、
  限制、業務流程索引），`references/` 是各操作流程的逐步說明。
- 每篇 reference 開頭的引用塊記載**來源與驗證狀態**：哪些是 runtime 驗證過的、哪些只依
  原始碼。驗收時先看這個標註，再決定要不要在實機上補確認。
- 操作說明的粒度是「**畫面 + data-testid + 守門 + toast 文字**」，不是資料層。業務規則的
  權威來源是 `ragdoll-project-knowledge`（見下方分工）。

## 系統概覽

Ragdoll 是寵物店 POS 系統的下一代版本（Next.js + Electron），實際路由如下
（依 `next/app` 目錄下的 `page.tsx` 實查得出）：

| 入口 | 路由 | 涵蓋狀態 |
|------|------|---------|
| 首頁 | `/` | ✅ 已撰寫（極簡導航頁；桌面版開機直接載入 `/checkout`，`/` 只能手動輸入網址抵達。⚠️ 全文僅依原始碼撰寫） |
| 結帳 | `/checkout` | ✅ 已撰寫（2026-12-16 更新：主頁面 + 結帳流程各站 + 功能選單 + 其他對話框子系統。⚠️ 僅依原始碼＋知識庫＋E2E Page Object） |
| 結帳摘要／付款確認 | `/summary` | ✅ 已撰寫（2026-12-16 更新。2026-09-30 曾 runtime 驗證現金付款、完成結帳等主線；刷卡機、One 碼、大哥付、宜睿等需外部設備的分支僅依原始碼） |
| 美容結帳摘要／美容付款確認 | `/salon-summary` | ✅ 已撰寫（重用 `/summary` 的付款元件，本章記錄美容專屬畫面與差異。⚠️ 2026-12-16 更新未 runtime 驗證） |
| 顧客顯示螢幕 | `/customer-display` | ✅ 已撰寫（五個 phase，含 2026-12-16 補列的 `CHECKOUT_MEMBER`。⚠️ 僅依原始碼撰寫） |
| 列印預覽 | `/print-preview` | ✅ 已撰寫（兩個合法觸發入口：外送單明細列印、客訂收據列印。⚠️ 僅依原始碼撰寫） |

**注意**：`sidemenu`（`next/app/sidemenu/`）不是獨立路由，底下沒有 `page.tsx`；
`pos-menu-drawer` 是渲染在 `/checkout` 內的功能選單抽屜，其操作說明收在
`entries/checkout/` 底下，不是獨立入口。

## 結帳流程全景（先讀這個再找對應章節）

一筆銷售從登入到上傳的完整路徑，以及每一站的手冊出處：

```
① 銷售員登入            → entries/checkout/references/01-boot-up-and-login.md
② 開帳                  → entries/checkout/references/02-open-register.md
③ 掃描加入商品          → entries/checkout/references/03-search-and-add-items.md
   （會員登入為選填）    → entries/checkout/references/08-member-login.md
④ 按「小計」→ 守門鏈    → entries/checkout/references/04-checkout-and-payment.md
⑤ 加購與贈品彈窗        → entries/checkout/references/06-addon-gift-dialog.md
⑥ 促銷結算對話框        → entries/checkout/references/07-promotion-summary-dialog.md
⑦ 付款（/summary）      → entries/summary/AGENT.md
⑧ 完成結帳 → 背景上傳   → entries/summary/references/05-invoice-delivery-mark-and-complete.md
```

**美容模式**從 ③ 開始分岔：

```
③' 切美容模式 → 新增/修改服務 → 小計（9 項前置檢查）
                          → entries/checkout/references/11-salon-mode.md
⑥' 美容結帳優惠彙整對話框（另有「後付款」）
                          → entries/checkout/references/12-salon-promotion-summary-dialog.md
⑦' 美容付款頁（/salon-summary）
                          → entries/salon-summary/AGENT.md
```

**兩個容易誤判的點**：

- ⑤「加購與贈品」彈窗在小計後**固定出現**；⑥「促銷結算對話框」**依促銷與折抵設定而定**，
  沒有出現時直接進付款頁。
- 平台帶入的外送單（`platform_imported`）小計後改開「外送揀貨數量檢查」彈窗，完成後
  **跳過 ⑤** 直接進 ⑥。

## 各入口索引

### 結帳入口（`/checkout`）

- Agent 指引：`entries/checkout/AGENT.md`

| 流程 | 參考檔案 |
|------|---------|
| 開機與銷售員登入／登出 | `entries/checkout/references/01-boot-up-and-login.md` |
| 開帳與關帳 | `entries/checkout/references/02-open-register.md` |
| 搜尋與加入商品 | `entries/checkout/references/03-search-and-add-items.md` |
| 小計與結帳送出（守門鏈） | `entries/checkout/references/04-checkout-and-payment.md` |
| 功能選單按鈕總覽 | `entries/checkout/references/05-pos-menu-drawer-overview.md` |
| 加購與贈品彈窗 | `entries/checkout/references/06-addon-gift-dialog.md` |
| 促銷結算對話框 → `/summary` | `entries/checkout/references/07-promotion-summary-dialog.md` |
| 會員登入與會員權益 | `entries/checkout/references/08-member-login.md` |
| 交易暫結與復原 | `entries/checkout/references/09-suspend-transaction.md` |
| 商品資訊彈窗、變價與時價定價 | `entries/checkout/references/10-item-info-and-price.md` |
| 美容模式結帳 | `entries/checkout/references/11-salon-mode.md` |
| 美容促銷結算對話框 → `/salon-summary` | `entries/checkout/references/12-salon-promotion-summary-dialog.md` |
| 未付款銷售帶入與取消 | `entries/checkout/references/13-unpaid-sales.md` |
| 銷售查詢與退換貨 | `entries/checkout/references/14-sales-query-and-return.md` |
| 外送匯入與外送相關檢查 | `entries/checkout/references/15-delivery-import.md` |
| 報表、專櫃、客訂、截角、分批取等 | `entries/checkout/references/16-other-dialogs.md` |

### 結帳摘要／付款確認（`/summary`）

- Agent 指引：`entries/summary/AGENT.md`
- 流程索引見該檔案的「業務流程索引」表格

### 美容結帳摘要／美容付款確認（`/salon-summary`）

- Agent 指引：`entries/salon-summary/AGENT.md`（付款區與 `/summary` 共用，先讀 `entries/summary/`）

### 首頁（`/`）

- Agent 指引：`entries/home/AGENT.md`

### 顧客顯示二顯螢幕（`/customer-display`）

- Agent 指引：`entries/customer-display/AGENT.md`

### 列印預覽（`/print-preview`）

- Agent 指引：`entries/print-preview/AGENT.md`

## 撰寫慣例（新增或修改條目時遵守）

1. **每篇 reference 開頭必有來源引用塊**：列原始碼路徑、知識庫路徑、E2E Page Object，
   以及 runtime 驗證狀態（驗證過哪些、哪些只依原始碼）。
2. **data-testid 與中文按鈕文字都要列**：驗收時兩者是定位畫面的依據。
3. **守門與提示要寫成表格**：順序、觸發條件、不通過時的行為（toast 原文）。
4. **更正舊描述時保留對照**：用「⚠️ 2026-12-16 更正：舊版寫…，現況是…」的格式，
   讓讀過舊版的人知道哪裡變了。
5. **業務規則不重複維護**：手冊只寫操作路徑與畫面，規則細節連回
   `ragdoll-project-knowledge`。

## 待補範圍

2026-12-16 更新後，`/checkout` 的對話框子系統已全數至少寫到「操作層級」。仍待補的：

- **runtime 驗證**：本次更新全部僅依原始碼＋知識庫＋E2E Page Object。下次有 Ragdoll dev
  環境啟動的 session 時，優先補驗：促銷結算對話框右欄五區塊、加購與贈品彈窗、
  大哥付分期付款、信用卡與 One 碼的「無法確認」面板、客顯 `MemberScreen`。
- **深度不足的地方**：`14-sales-query-and-return.md`（退貨流程的退款操作細節）、
  `16-other-dialogs.md`（報表與專櫃管理的欄位層級）目前只到操作層級，
  必要時再往下挖一層。

## 與 `ragdoll-project-knowledge` 的分工

本手冊只記錄「**操作路徑與畫面**」，業務規則／限制的權威來源是同專案的
`ragdoll-project-knowledge` skill（`Ragdoll/.claude/skills/ragdoll-project-knowledge/`），
本手冊不重複維護規則細節。

對照表：

| 想知道 | 去哪裡 |
|---|---|
| 這個按鈕在哪、testid 是什麼、點了會怎樣 | 本手冊 |
| 小計之後的守門順序與 toast 文字 | 本手冊 |
| 為什麼這條規則這樣設計、計算器順序、Store 結構 | `ragdoll-project-knowledge/references/modules/` |
| 結帳流程的完整呼叫鏈（含 IPC 與 Store） | `ragdoll-project-knowledge/references/workflows/checkout-flow.md` |
| 某個決策的取捨與背景 | `ragdoll-project-knowledge/references/decisions/` |