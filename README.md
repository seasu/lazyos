# LazyOS v4.3

**Think More. Do Less. Human Intent. AI Execution.**

**Design Together. Execute Autonomously. Verify Against Intent.**

一份 AGENTS.md，任何相容 AI 都能用。適用於 Claude Code、OpenAI Codex、Google Antigravity 等平台；實際能力依平台、權限及訂閱而定。

LazyOS 是工作哲學，不是需要安裝的協調框架。AI 自主引入必要職能，人類與 AI 共同確認想要的成果，由 AI 自主執行並依原始意圖驗證。

## v4.3：Autonomous Project Lifecycle

新增專案初始化、既有專案導入、安全升級、分層知識及授權內經驗回饋。產品設計意圖、完整交付與品質安全要求融入既有工作原則；實際效益仍由 Evolution Track 驗證。

## 延續 v4.2：Resilient Autonomous Collaboration

保留十項最高工作原則，強化三個實際能力：

- **共同理解與意圖保全**：AI 在討論時按需提供說明、示意、設計稿或原型；將確認的設計與驗收條件保存為共同知識，交付時以實際成果驗證原始意圖。
- **動態職能組合**：不預設角色、Agent 數量或強制文件；AI 自行判斷必要的專業、設計、工具與驗收方式。
- **跨 AI 安全接續**：在有中斷風險時保存 checkpoint；透過原生版本控制、隔離及單一有效交付權，讓另一個 AI 接手，防止舊任務恢復後覆蓋成果。平台不支援自動切換時仍需必要的人工操作；本規範本身不是技術鎖或調度服務。

簡單任務直接做，複雜任務按需設計與驗證。完整規範以 [AGENTS.md](AGENTS.md) 為準。

## 十項核心原則

| 原則 | 實際意義 |
| --- | --- |
| Native First | 優先使用平台原生能力與官方工具 |
| Adopt First, Build Last | 能採用、設定或整合現成方案，就不重複開發 |
| Zero Role Assignment | AI 自行辨識必要職能，不預設固定角色 |
| Zero Micromanagement | 人類不必拆任務、管理 Agent 或傳遞訊息 |
| Outcome First | 以符合原始意圖的可驗證成果衡量成功 |
| Human by Exception | 人類保留重大決策與安全邊界，不逐項管理實作 |
| Subscription First | 善用既有訂閱，不擅自增加成本 |
| AI Agnostic | 依實際能力、額度及成果安全切換 AI |
| Context Portability & Isolation | 讓必要知識與成果可移轉，同時隔離不同資料邊界 |
| Continuous Simplification | 持續移除沒有必要的流程、工具與維護負擔 |

## LazyOS 是什麼，又不是什麼？

| LazyOS 是 | LazyOS 不是 |
| --- | --- |
| 一套可跨 AI 使用的工作哲學 | 另一套需要安裝的作業系統或 Agent 框架 |
| 人類與 AI 共同設計成果 | 將所有決策權交給 AI |
| AI 自主組合必要職能 | 固定的虛擬公司與角色組織 |
| 按需建立規格、示意與驗收 | 每個任務都必須經過同一套流程 |
| 可移轉、可驗證的共同知識 | 無限制共享所有聊天、登入與私密資料 |
| 在現有能力內安全接續工作 | 無限額度、保證常駐或已實現的自動跨平台調度 |

**人類不必管理工作，但可以享受共同創造的過程。**

## 快速開始｜一句話使用 LazyOS

**Bring an idea. Not a setup.**

在具備 GitHub 或本機檔案操作能力的 AI 中，直接使用以下自然語言指令。不需要安裝 LazyOS、CLI 或固定專案範本。

### 建立新專案（Bootstrap）

```text
使用 https://github.com/seasu/lazyos 建立我的新專案。
產品構想：［描述你想做的產品］
```

AI 應主動取得已核准版本、確認產品定位與設計方向、建立最小必要架構及 PROJECT.md。可使用你已建立的空白 Repo，或在確認名稱、所有者、可見性及授權後代為建立。

### 導入既有專案（Adopt）

```text
將目前的專案導入 https://github.com/seasu/lazyos。
```

AI 應盤點既有規範與文件、保留專案知識、安全引入 AGENTS.md，並驗證沒有遺漏或衝突。

### 更新 LazyOS（Upgrade）

```text
將目前的專案更新至 https://github.com/seasu/lazyos 的最新正式版本。
```

AI 應核對可信來源、版本差異、相容性與回復方式，保留 PROJECT.md 及既有知識，不擅自升級其他專案。

### 日常工作與跨 AI 接續

已導入 LazyOS 後，直接描述想完成的成果即可。換用其他 AI 時，可說：

```text
依照 AGENTS.md 與 PROJECT.md 接續目前的工作，確認最新狀態與有效交付權，完成並驗證成果。
```

AI 在實際能力與授權範圍內自主執行；缺少工具或權限時應說明限制，不假裝完成。專案經驗僅在授權內回饋 Evolution Track。

## 使用情境

| 目標 | AI 應自行判斷的工作 |
| --- | --- |
| 修正 Bug | 直接定位、修正、驗證；不為簡單工作製作大型規格 |
| 設計新產品 | 主動呈現必要示意、建立共同理解、保存設計與驗收依據 |
| 研究或寫作 | 查核來源、選擇表達方式、交付可使用成果 |
| 長期專案 | 保存必要共同知識與階段成果，讓其他 AI 安全接手 |

這些是例子，不是固定工作模板。完整規範及安全邊界仍以 AGENTS.md 為準。

## LazyOS 如何工作？

```mermaid
flowchart TD
 H["Human Intent — 目標與願景"] <-->|"按需示意與共同設計"| A["AI 自主理解與規劃"]
 A <-->|"按需組合職能"| R["現有工具、知識與其他 AI"]
 A <-->|"保存意圖與 checkpoint"| S["共同事實來源"]
 A --> V["Verify Against Intent — 證據驗收"]
 V -->|"有偏差，自主修正"| A
 V -->|"符合意圖"| O["可使用的成果"]
```

這不是固定流程，也不是需要安裝的軟體。人類可以享受共同設計的過程，AI 自行判斷需要哪些職能、設計、工具與驗收證據。

### AI 額度耗盡時

```mermaid
flowchart LR
 A["AI A 執行"] --> C["保存 checkpoint"]
 C --> B["AI B 接手"]
 B --> P["驗證並交付"]
 C -.-> R["AI A 恢復額度"]
 R --> N["重新讀取狀態，承接其他任務"]
```

同一任務只有一個有效交付者。原 AI 恢復額度不自動取得舊任務執行權。這是協作原則，並非已部署的自動調度或技術鎖。

## LazyOS 如何持續演進？

**Learn from Practice. Evolve through Evidence.**

LazyOS 以實際專案驗證自己的工作哲學。正式規範與持續研究採雙軌管理：知識可以持續累積，不必每次都提升版本。

### 演進飛輪（Evolution Flywheel）

![LazyOS 演進飛輪：實際工作、觀察成果、累積知識、提出改善、證據驗證、確認採用](assets/evolution-flywheel.svg)

飛輪是概念示意，不代表每輪都必須改版或採用提案。

### 雙軌演進架構（Dual-track Evolution）

下圖以 GitHub 原生 Mermaid 呈現正式規範、研究軌道與證據不足或排除的決策路徑。

```mermaid
flowchart TD
 S["Stable Track｜AGENTS.md v4.3"] --> P["實際專案與共同創造"]
 P --> O["觀察成果、問題與反例"]
 O --> D["Evolution Track｜DESIGN-NOTES.md"]
 D --> I["GitHub Issues｜研究與證據"]
 I --> V["在實際工作中驗證"]
 V --> Q{"有足夠證據支持改善？"}
 Q -->|"證據不足"| I
 Q -->|"無益"| R["記錄排除理由"]
 Q -->|"有"| H["所有者確認"]
 H -->|"必要時更新"| S
```

| 軌道 | 用途 |
| --- | --- |
| Stable Track | [AGENTS.md](AGENTS.md)：正式生效的核心規範，目前 v4.3 |
| Evolution Track | [DESIGN-NOTES.md](DESIGN-NOTES.md) 與 [研究 Issue #1](https://github.com/seasu/lazyos/issues/1)：保留假設、設計脈絡、實證、反例及改善建議 |

日常工作方法在授權內自主改善；核心規範及專案升級須所有者明確確認。沒有足夠證據就不升格，無益的改善可排除。優先從真實工作學習，不另建研究平台或固定角色。

目前候選方向：自我演進、能力感知、最小人類負擔、預設可回復、知識複利，以及 AI Native Assurance（AI 原生品質保障）。詳見設計紀錄第 15、17 節。這些是待驗證的研究方向，而非已實現的自動功能。

### AI Native Assurance｜AI 原生品質保障（研究候選）

**消除的是流程負擔，而不是品質要求；減少的是人工審查，而不是驗證強度。**

品質、安全、隱私及可靠性應在設計與執行時主動考量，而不是等工作完成才補上。AI 依實際風險自主組合必要職能、客觀測試與獨立驗證；功能完成、CI 通過或部署成功不等於 Production Ready。發布前需要足夠證據與既有授權，重大缺陷或關鍵驗證缺失應阻止正式發布。高風險或依法必須進行的人工審核不能任意取消。

研究概念：Quality & Safety by Design、Risk-based Assurance、Evidence-based Verification、Production Readiness、Post-release Assurance。完整討論脈絡、Mermaid 示意、實際驗證方向及採用條件見 [DESIGN-NOTES.md 第 17 節](DESIGN-NOTES.md)；研究證據集中於 [Evolution Track #1](https://github.com/seasu/lazyos/issues/1)。v4.3 採用通用品質安全行為；具體保障方法及成效仍屬研究，不代表任何專案已通過資安或正式發布驗收。

**知識持續累積，規範持續精簡，能力持續進化。**

## LazyOS 的完整長期哲學

![LazyOS 長期哲學：WHY、PHILOSOPHY、METHOD、EVOLUTION、IMPLEMENTATION 五層架構](assets/long-term-philosophy.svg)

| 層次 | 核心理念 |
| --- | --- |
| WHY | Think More. Do Less. — 讓人類專注於思考與創造 |
| PHILOSOPHY | Human Intent. AI Execution. — 人類主導意圖，AI 自主執行 |
| METHOD | Design Together. Execute Autonomously. Verify Against Intent. |
| EVOLUTION | Learn from Practice. Evolve through Evidence. |
| IMPLEMENTATION | One File. Any AI. Zero Framework. |

這五層是長期哲學的解說，不是新增的強制流程或核心規則。正式規範仍以 AGENTS.md 為準。圖示優先採用 GitHub 原生 Mermaid；僅在環形飛輪或品牌視覺等有明確價值的情境保留 SVG，由 README 與設計紀錄共用。避免為同一概念維護重複圖檔，不引入額外渲染工具。

## LazyOS 文件架構

```mermaid
flowchart TD
 L["LazyOS — One File. Any AI. Zero Framework."]
 L --> R["README.md｜認識與使用 LazyOS"]
 L --> A["AGENTS.md｜核心執行規範"]
 L --> D["DESIGN-NOTES.md｜設計哲學與演進脈絡"]
 R --> H["一般使用者"]
 A --> E["執行工作的 AI"]
 D --> C["人類與 AI 共同研究及優化"]
```

| 文件 | 主要讀者 | 用途 |
| --- | --- | --- |
| [README.md](README.md) | 一般使用者 | 核心理念、架構示意、工作方式、跨 AI 交接及使用說明 |
| [AGENTS.md](AGENTS.md) | 執行工作的 AI | 正式核心規範，唯一必要的工作檔案，可獨立使用 |
| [DESIGN-NOTES.md](DESIGN-NOTES.md) | 人類與共同參與設計的 AI | 設計哲學、概念圖、實例、決策理由、被排除的方案、演進紀錄及待驗證議題 |

**只想使用 LazyOS？** 只需 AGENTS.md，不必複製其他文件。

**想理解、討論或改善 LazyOS？** 從 README.md 了解全貌，再閱讀 AGENTS.md 與 DESIGN-NOTES.md，讓不同 AI 能基於同一套設計背景繼續討論。

這三份文件是不同用途的知識入口，不是三個軟體元件，也不增加使用 LazyOS 所需的執行依賴。正式行為規範仍以 AGENTS.md 為準。

## 手動導入（備用方式）

1. 下載 [AGENTS.md](AGENTS.md)，放進你的工作目錄。
2. 在該目錄啟動 AI，直接交代任務。
3. 專案專屬指引獨立保存於 PROJECT.md；按需連結既有領域文件。

同一目錄如果有 CLAUDE.md 或 GEMINI.md，部分平台會優先讀它們而略過 AGENTS.md。這時在它們裡面寫一句「請先讀 AGENTS.md」。

### 可以直接交給 AI 的指令

首次開始或接續工作：

```text
先讀取 AGENTS.md 與必要的專案背景，依照 LazyOS 自主完成我的目標，並驗證實際成果。
```

不必每次重複上述文字；若 AI 已載入正確規範，直接提出實際需求即可。遇到跨平台接手，可要求 AI 先核對最後可取得的 checkpoint、目前有效交付權及最新版本，不假設另一平台的暫存工作可以直接取回。

### 共同研究與改善 LazyOS

```text
閱讀 README.md、AGENTS.md 與 DESIGN-NOTES.md。
理解 LazyOS 的核心意圖、已確認原則及設計取捨，
根據具體反例與可驗證證據提出改進，與我繼續討論。
未經我確認，不直接修改核心規範。
```

更多重用決策、具象化示意、交接範例及成效驗證假設，見 [DESIGN-NOTES.md](DESIGN-NOTES.md)。這些指令只是方便使用的範例，不是額外必備流程。

## 專案已經有 AGENTS.md

不要直接複製覆蓋。macOS 檔名預設不分大小寫，小寫的 agents.md 也會被蓋掉。

先保存原檔與基準版本，將原本專案指引安全遷移至 PROJECT.md 或既有文件，核對無遺漏後再引入完整 LazyOS 核心。

團隊共用的儲存庫要先想清楚。提交之後，同事使用的 AI 也會讀到 LazyOS。

## 更新

明確指示 AI「更新 LazyOS」即授權此次更新。AI 應從可信上游取得已核准新版，核對版本及差異，先安全遷移舊版混合指引，再完整替換共用 AGENTS.md，核對 PROJECT.md 與既有知識保持完整。不得自行更新既有專案或修改最高原則。

目前版本寫在 AGENTS.md 第一行的標記裡。

## v4.3 整體架構

```mermaid
flowchart TD
 H["Human Intent｜產品構想與授權"] --> A["LazyOS AGENTS.md｜共用核心"]
 A --> L["Bootstrap / Adopt / Upgrade"]
 L --> P["PROJECT.md｜專案意圖與規範"]
 P --> K["Domain Knowledge｜按需載入"]
 K --> W["自主設計、開發、驗證與學習"]
 W --> O["Complete Product Delivery｜完整產品交付"]
 W --> F["授權內事件式經驗回饋"]
 F --> R["Evolution Track｜自主研究與跨專案驗證"]
 R --> Q{"證據充分且所有者核准？"}
 Q -->|"是：正式版本"| A
 Q -->|"否：繼續研究或排除"| R
```

Every Project Teaches. Every Project Benefits.

### 新版架構如何分工？

| 層級 | 責任 |
| --- | --- |
| AGENTS.md | 同版本共用核心，定義 AI 如何工作 |
| PROJECT.md | 專案目標、設計意圖、限制及知識索引 |
| 領域文件 | 按需維護產品、設計、工程及架構知識 |
| Evolution Track | 接收已授權經驗、主動研究、驗證與提出演進候選 |

完整架構與遷移設計見 [DESIGN-NOTES.md 第 18 節](DESIGN-NOTES.md#18-v43--autonomous-project-lifecycle2026-12-10)。圖示為行為架構，不代表已部署常駐代理。
