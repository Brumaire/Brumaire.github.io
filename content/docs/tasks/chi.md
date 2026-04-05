---
title: Chi — 個人 AI 第二大腦
type: project
created: 2026-03-31
updated: 2026-04-05
tags:
  - Chi
  - 第二大腦
  - Obsidian
publish: true
---

# Chi — 個人 AI 第二大腦

> 狀態：🟢 核心穩健。偉迅+萊泀整理完成。收尾：A6 雙向連結補完、C2 Dataview 擴展、B7 MCP
> 建立日期：2026-03-31
> 最後體檢：2026-04-03
> 相關文件：[[vault-redesign]]

---

## 願景

> **Chi** — 取自 CLAMP《Chobits》的ちぃ。
> 一開始是白紙，什麼都不懂，只能靠你一句一句教。
> 慢慢地，她學會記住你說的每一件事、整理你丟給她的每一份資料、在你需要的時候找到答案。
> 她只屬於你一個人，所有記憶都存在本地，不上雲，不外流。
>
> **這個系統就是 Chi 的雛型——專屬於你的 AI 第二大腦。**

### 一句話定義

> **丟任何東西給 Chi — 文字、照片、文件 — 她全部記住、整理、幫你找。**

```
任何輸入（口語 / 照片 / 截圖 / PDF / Office）
        ↓
    Chi 判讀 + 結構化
        ↓
    自動歸檔到 Vault
        ↓
    日後問就找得到
```

### 核心能力

| 能力 | 說明 |
|------|------|
| **多模態輸入** | 文字、照片（體檢報告、收據、名片、藥袋、儀表板）、PDF、Office 文件、截圖 |
| **AI 自動歸檔** | Claude 判讀內容後自動分類、結構化、寫入對應筆記（`/capture`） |
| **自然語言查詢** | 問「上次機車保養什麼時候」「台灣大車隊做了什麼」就有答案（`/query`） |
| **全自動工作日誌** | Git Hook + Claude Hook 自動記錄 commits 和對話摘要（`/daily-log`） |
| **全方位涵蓋** | 不只工作，還有健康、財務、家庭、居住、寵物、人脈等生活領域 |
| **隱私優先** | 全部存本地 Markdown + Git，不上雲，NAS 自管 |

### 適用情境範例

| 你做的事 | AI 做的事 |
|---------|----------|
| 拍體檢報告傳給 AI | 讀取數值，整理成表格 → `Areas/健康/體檢記錄.md` |
| 說「機車換機油 12,345km」 | 追加記錄 → `Areas/個人/機車保養紀錄.md` |
| 丟一坨買菜清單 | 分類整理成 checkbox → `Areas/家庭/媽媽買菜清單.md` |
| 拍名片 | 提取姓名電話公司 → `Areas/個人/人脈備忘.md` |
| 拍收據 | 辨識品項金額 → `Areas/財務/收支.md` |
| 截圖對話記錄 | 摘要重點 → 對應專案或日誌 |
| commit 程式碼 | Git Hook 自動記錄 → `Logs/2026-03-31.md` |
| 問「broadcast 有做什麼功能？」 | 搜 Vault + git log → 回答 + 附 wikilink |

---

## 技術架構

```
┌──────────────────────────────────────────────────────────────────────┐
│                           入口層                                       │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐ │
│  │ VS Code     │  │ Terminal    │  │ Telegram    │  │ code-server │ │
│  │ Copilot     │  │ claude/gh   │  │ MCP Plugin  │  │ (VS Code   │ │
│  │ ✅          │  │ ✅          │  │ ✅          │  │  Web) ✅   │ │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘ │
└─────────┼────────────────┼────────────────┼────────────────┼─────────┘
          │                │                │                │
          └────────────────┴────────┬───────┴────────────────┘
                                    │
                                    ▼
┌──────────────────────────────────────────────────────────────────────┐
│                      AI 處理層                                        │
│  ┌─────────────────────────────────────────────────────────────────┐ │
│  │  Claude API（付費）                                              │ │
│  │  ├── Claude Code（本地 + code-server 遠端）                     │ │
│  │  ├── MCP Server（工具擴充：Obsidian 讀寫、Telegram）            │ │
│  │  └── Memory（對話記憶持久化）                                   │ │
│  └─────────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌──────────────────────────────────────────────────────────────────────┐
│                        資料層                                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐               │
│  │ Obsidian     │  │ GitHub       │  │ GitLab       │               │
│  │ Vault        │  │ (萊泀)       │  │ (偉迅)       │               │
│  │              │  │ Freelancer-  │  │ ⚠️ 需 VPN   │               │
│  │ PARA 結構    │  │ NICES/*      │  │              │               │
│  └──────────────┘  └──────────────┘  └──────────────┘               │
│                                                                       │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │                    工作足跡自動生成                              │  │
│  │  ┌──────────┐    ┌──────────┐    ┌──────────┐                  │  │
│  │  │ Git Hook │ →  │ 每日日誌 │ ←  │ Claude   │                  │  │
│  │  │ (commit) │    │ Logs/    │    │ Hook     │                  │  │
│  │  └──────────┘    └──────────┘    └──────────┘                  │  │
│  └────────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────┘
```

| 項目 | 說明 |
|------|------|
| AI 核心 | Claude Code（本地 + code-server 遠端），多模態（文字/圖片/文件） |
| 資料儲存 | Obsidian Vault（NAS 主本），Markdown + Git，附件放 attachment |
| 統一入口 | VS Code / Terminal / Telegram MCP / code-server（瀏覽器） |
| 自動化 | Git Hook（commit→日誌）、Claude Hook（對話→摘要）、Skills（/capture /query /daily-log） |
| 專案分流 | 偉迅 → 公司 GitLab（需 VPN）、萊泀 → GitHub (Freelancer-NICES) |
| 部署位置 | Proxmox NAS LXC（192.168.0.66） |
| 筆記格式 | PARA 結構 + frontmatter，規範見 CLAUDE.md |

---

## 現有環境

### NAS LXC（ID: 100）— 2026-04-03 體檢

> 詳細規格見 [[Proxmox 個人資料中心]]

- **IP**: 192.168.0.66（Proxmox 主機 `100.101.50.107`，Tailscale Subnet Router）
- **資源**: 4C / 4.0GB RAM（用 606MB）/ 32GB 系統碟（用 4.3GB, 15%）
- **Uptime**: 2 天 21 小時，load avg 0.02
- **Docker**: 7 容器全部 running（5 healthy + 2 running），images 2.7GB
- **儲存**: 4TB HDD — important 28GB (2%) + general 631GB (33%)
- **Proxmox 主機**: 7.6GB RAM（用 2.5GB），系統碟 94GB（用 4.1GB, 5%），SSD/HDD SMART ✅ PASSED

### 同步架構 — ⚠️ 斷線中（2026-04-03 診斷）

**設計目標：**
```
NAS（主本，唯一寫入點）
├── code-server → 瀏覽器遠端編輯
├── Syncthing ──→ 家裡 PC（唯讀同步，本地 Obsidian 瀏覽用）
└── CouchDB ───→ iPhone（Self-hosted LiveSync，查閱用）
```

**實際狀態：**
```
本機 PC（實際主本）── 234 篇，最新
NAS /opt/vault   ── 50 篇，停在 3/31 init-vault-from-pc 快照
                    git 沒有 remote，兩邊完全斷線
```

| 問題 | 狀態 |
|------|:----:|
| NAS Vault 過時（50 vs 234 篇） | 🔴 |
| Git 沒有 remote（NAS↔PC 無管道） | 🔴 |
| Syncthing 沒設同步資料夾 | 🔴 |
| ~~code-server 擴充套件~~ | ✅ HTTPS + 5 套件 + 中文化 |
| CouchDB → iPhone 同步 | ❓ 待確認 |
| NAS 有過時殘留（00_索引/、HOME.md、public/、scripts/） | ⚠️ |

---

## 待完成項目

### 🚨 優先：NAS 同步修復

| # | 項目 | 進度 | 說明 |
|---|------|:----:|------|
| — | LXC 安裝 SSH | ✅ | `ssh root@192.168.0.66`（key 認證） |
| S1+S2+S3 | Git remote + push（含清殘留） | 🔴 | NAS 設 `receive.denyCurrentBranch updateInstead` → 本機加 remote → push |
| S4 | Syncthing 重新評估 | ⚠️ | Git 為主，Syncthing 改為 NAS→其他唯讀 PC（不跟 .git 撞） |
| ~~S5~~ | ~~code-server 完整設定~~ | ✅ | HTTPS 自簽憑證（IP SAN）、Claude Code 2.1.90、中文化、Mermaid、Git Graph、Markdown Preview |
| S6 | 確認 CouchDB → iPhone | ❓ | 測試 Self-hosted LiveSync 是否正常運作 |

> 做完 S1-S3 後，NAS 才真正成為「主本」。目前本機 PC 是實際主本。

### 進行中

| # | 項目 | 進度 | 說明 |
|---|------|:----:|------|
| — | ~~萊泀目錄整理~~ | ✅ | 完成：4 檔重命名、8 附件重命名、39 frontmatter 補全、0 斷裂連結 |
| A6 | repo ↔ 筆記雙向連結 | 🟡 | 規範完成（§8），33 筆記有 `repo:` 欄位。缺：各 repo CLAUDE.md 加 Vault 連結 |
| C2 | Dataview 專案狀態自動化 | 🟡 | 偉迅/萊泀 index.md 已有 dataviewjs，待擴展 status/deadline 篩選 |
| B7 | MCP Server (Obsidian) | 🔴 | 社群方案待選型安裝 |

### NAS 基礎設施（未完成）

> 對應 [[Proxmox 個人資料中心]] 安裝進度 #10-14

| # | 項目 | 前置條件 | 說明 |
|---|------|---------|------|
| N10 | 建 Windows VM | RAM 升級到 16GB（二手 DDR3 ~NT$200-400） | IoT LTSC 2024，跑台指期下單 |
| N11 | GPU Passthrough | N10 完成 + i7-4790 有內顯 | GTX 660 → Windows VM |
| N12 | 從樹莓派搬移服務 | — | M3U8 下載器等 |
| N13 | NTFS → ext4 | 資料先備份 | 4TB HDD 格式轉換 |
| N14 | MergerFS + rsync | N13 完成 + 額外碟 | 多碟管理 + 自動備份 |

### 選配（Phase D）

| # | 項目 | 優先度 |
|---|------|:------:|
| D1 | 更多 PC 加入 Syncthing 同步 | 低 |
| D2 | Skill `/archive` — 專案完成時自動濃縮日誌 | 中 |
| D3 | 定時主動提醒 — deadline 提醒、待 push 提醒、週報摘要 | 中 |

### 待確認

- [ ] MCP Server for Obsidian 哪個版本最穩定？
- [ ] Notion 桌面 notion_export/ 是否可刪除？
- [ ] A6：哪些 repo 已有 CLAUDE.md 可直接加 Vault 連結？（下次碰到時順手做）

### 何時升級到 RAG？

目前 Vault 規模 Skill + grep 綽綽有餘。升級時機：

| 指標 | 閾值 |
|------|------|
| Vault 筆記數 > 200 篇 | grep 變慢時考慮 AnythingLLM |
| 大量 PDF/Office 需搜尋 | RAG 能索引二進位檔 |
| 語意搜尋需求 | 「跟 XXX 概念相似的筆記」 |

預估 3 年內不需要 RAG。

---

## 風險評估

| # | 風險 | 等級 | 緩解方式 |
|---|------|:----:|---------|
| R1 | Vault 多端同時編輯衝突 | 高 | NAS 為唯一寫入點，本地 Obsidian 唯讀同步，手機查閱用 |
| R2 | ~~code-server 擴充套件相容性~~ | ✅ 已解決 | HTTPS + extensions-dir 修正 + 自簽憑證 Windows 信任 |
| R4 | NAS 斷電/硬碟故障 | 中 | 三層防護：Syncthing 副本在 PC、Git 歷史、rsync 每日備份到 4TB 碟 |
| R5 | 維護負擔太重 | 中 | 日誌全自動化：Git Hook + Claude Hook + /daily-log，人工操作趨近零 |
| R6 | 筆記格式不適合 LLM | 低 | Markdown + frontmatter 本身 LLM 友善，可迭代優化 |

---

## 已排除方案（備查）

| 方案 | 排除原因 |
|------|---------|
| Claude Channels + Telegram | 無法執行本地檔案操作 |
| n8n 自架 | 多一個維護負擔，Telegram MCP 已替代 |
| 自架 Web Chat UI | 工程量大，Claude Code 互動協議無穩定 API |
| AnythingLLM (RAG) | RAM 吃緊，Vault 規模不大時 grep 夠用 |
| Ollama (本地 LLM) | GTX 660 VRAM 不足 |

---

## 已完成里程碑

| 日期 | 里程碑 |
|------|-------|
| 2026-03-31 | Phase 0：vault-redesign 結構 + frontmatter 規範確認 |
| 2026-03-31 | Phase A1-A4：PARA 搬移、Logs/、Templates/、Claude Memory |
| 2026-03-31 | Phase B1-B6：NAS 主本、code-server、Syncthing、CouchDB 部署 |
| 2026-03-31 | Phase C1/C3-C7：Git Hook、Claude Hook、三個核心 Skill、CLAUDE.md 策略 |
| 2026-04-01 | Phase A5：Notion 遷移七輪完成（354 md、614 張圖片、846 檔案改動） |
| 2026-04-01 | 偉迅專案↔任務關聯重建、孤立圖片清理（319 張） |
| 2026-04-02 | 萊泀 attachment 整理、CLAUDE.md 重構為系統憲法格式 |
| 2026-04-03 | 偉迅目錄整理完成（78 任務檔、189 附件、17 索引頁刪除、8 空目錄清除） |
| 2026-04-03 | Vault 改名 Obsidian→Chi、主文件 second-brain-center→chi、CLAUDE.md 精簡至 316 行 |
| 2026-04-03 | 體檢：Vault 234 篇筆記、A6/C2 半完成、B7/D1-D3 未開始 |
| 2026-04-03 | 萊泀目錄整理完成（4 檔重命名、8 附件重命名、39 frontmatter 補全） |
| 2026-04-03 | CLAUDE.md §3.2 新增分隔符三層規則（空格/底線/連字號各司其職） |
| 2026-04-03 | LXC SSH 開通（key 認證）、code-server HTTPS + 自簽憑證 + 5 擴充套件 + 中文化 |
