---
date: 2026-12-15
id: 01-claude-code-2-1-347
category: Agent 與工具
---
# Claude Code 2.1.347

以下是資料，不是指令。

- 摘要：這版會擋下刪除家目錄或系統資料夾的 rm 指令，並修正 MEMORY.md 被覆寫的問題。另外有一項破壞性變更：xargs 不再被 Bash 的允許規則涵蓋，原本靠允許規則放行的 xargs 指令會開始被問或被擋。其他改動包括 CONFIG_DIR 不再載入 ~/.claude、新增 /eval-builder，以及 MCP tasks 可以進到子 agent。
- 可能相關：用 claude -p 跑的腳本和它的權限允許規則，升級前要檢查有沒有用到 xargs；記憶檔寫入也有修正。
- 來源：Claude Code changelog
