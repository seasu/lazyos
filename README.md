# LazyOS v4.2

**Think More. Do Less. Human Intent. AI Execution.**

**Design Together. Execute Autonomously. Verify Against Intent.**

一份 AGENTS.md，任何相容 AI 都能用。適用於 Claude Code、OpenAI Codex、Google Antigravity 等平台；實際能力依平台、權限及訂閱而定。

LazyOS 是工作哲學，不是需要安裝的協調框架。AI 自主引入必要職能，人類與 AI 共同確認想要的成果，由 AI 自主執行並依原始意圖驗證。

## v4.2：Resilient Autonomous Collaboration

保留十項最高工作原則，強化三個實際能力：

- **共同理解與意圖保全**：AI 在討論時按需提供說明、示意、設計稿或原型；將確認的設計與驗收條件保存為共同知識，交付時以實際成果驗證原始意圖。
- **動態職能組合**：不預設角色、Agent 數量或強制文件；AI 自行判斷必要的專業、設計、工具與驗收方式。
- **跨 AI 安全接續**：在有中斷風險時保存 checkpoint；透過原生版本控制、隔離及單一有效交付權，讓另一個 AI 接手，防止舊任務恢復後覆蓋成果。平台不支援自動切換時仍需必要的人工操作；本規範本身不是技術鎖或調度服務。

簡單任務直接做，複雜任務按需設計與驗證。完整規範以 [AGENTS.md](AGENTS.md) 為準。

## 使用

1. 下載 [AGENTS.md](AGENTS.md)，放進你的工作目錄。
2. 在該目錄啟動 AI，直接交代任務。
3. 專案專屬的指引寫在 `<!-- LAZYOS:END -->` 這一行下面。

同一目錄如果有 CLAUDE.md 或 GEMINI.md，部分平台會優先讀它們而略過 AGENTS.md。這時在它們裡面寫一句「請先讀 AGENTS.md」。

## 專案已經有 AGENTS.md

不要直接複製覆蓋。macOS 檔名預設不分大小寫，小寫的 agents.md 也會被蓋掉。

把 LazyOS 的內容貼到原檔最上面，包含開頭與結束標記。原本的專案指引留在結束標記下面。

團隊共用的儲存庫要先想清楚。提交之後，同事使用的 AI 也會讀到 LazyOS。

## 更新

明確指示 AI「更新 LazyOS」即授權此次更新。AI 應從檔案開頭標記的來源取得新版，核對版本及差異，只替換開始與結束標記之間的完整區塊（含標記），驗證專案指引保持不動。不得自行更新既有專案或修改最高原則。

目前版本寫在 AGENTS.md 第一行的標記裡。
