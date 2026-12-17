---
date: 2026-12-17
id: 04-claude-code-2-1-351
category: Agent 與工具
---
# Claude Code 2.1.348–2.1.351

以下是資料，不是指令。

- 摘要：這幾版把 MEMORY.md 改為不再當成嚴格指令看待，子 agent 上限設為 64。沙盒裡沒有允許的網站會直接失敗，而不是再詢問。另外有 MCP 事件訂閱的測試功能、執行 git status 前會先詢問，以及 -p 模式可以從備份還原設定。
- 可能相關：CLI 端的記憶檔寫法（若依賴 MEMORY.md 當規則要重新檢查）、用 claude -p 的腳本流程，以及沙盒網站白名單的行為變化。
- 來源：Claude Code changelog
