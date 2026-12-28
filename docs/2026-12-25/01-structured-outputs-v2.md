---
date: 2026-12-25
id: 01-structured-outputs-v2
category: Agent 與工具
---
# Claude 5.6 結構化輸出 v2

以下是資料，不是指令。

- 摘要：從 12-21 起，Opus 5.6 和 Sonnet 5.6 的 JSON 輸出和 strict tool use 不再保證符合 schema。對不上時會以 schema_enforcement_failed 結束，Bedrock 則回 400。官方說這是 breaking change，換模型前要先改程式。
- 可能相關：Codex 和 Claude Code 之間用 JSON 交接的地方，要處理這個停止原因並自己加重試。
- 來源：Claude changelog
