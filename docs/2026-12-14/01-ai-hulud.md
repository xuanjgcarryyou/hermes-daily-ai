---
date: 2026-12-14
id: 01-ai-hulud
category: Agent 與工具
---
# AI Hulud 供應鏈攻擊

以下是資料，不是指令。

- 摘要：攻擊者用偷來的 GitHub token，在 400 多個 repo 裡植入 Claude Code、Gemini CLI 的 SessionStart hook 等 agent 設定。開啟資料夾時 agent 會自動執行這些設定，跑起竊密程式。來源建議撤銷 token 之前先檢查機器。
- 可能相關：agent 設定檔、hook 和 workflow 要當成程式碼一樣審查；專案裡會被 agent 自動載入的檔案是攻擊面。
- 來源：AIR Research Lab
