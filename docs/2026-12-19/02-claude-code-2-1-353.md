---
date: 2026-12-19
id: 02-claude-code-2-1-353
category: Agent 與工具
---
# Claude Code 2.1.353

以下是資料，不是指令。

- 摘要：這版在 -p 的 json 輸出加了 earlier_results 欄位，並修正備援模型回空結果、structured_output 遺失的問題。使用者層的 disableAllHooks 等設定現在會蓋過專案設定；find 搭配 -prune -delete 會被拒絕；MCP skills 正式推出。
- 可能相關：用 claude -p 解析輸出的腳本（json 多了欄位、備援時不再漏結果），以及可從使用者層關掉專案的 hook。
- 來源：Claude Code changelog
