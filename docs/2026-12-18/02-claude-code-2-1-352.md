---
date: 2026-12-18
id: 02-claude-code-2-1-352
category: Agent 與工具
---
# Claude Code 2.1.352

以下是資料，不是指令。

- 摘要：這版讓 MCP 工具可以依單一參數的值設定 deny 或 ask 規則，並修正 claude -p 只回傳最後一段輸出的錯誤。另外新增 OTEL_LOG_TOOL_NAMES 設定和 /code-review --stack。走代理的設定需要比對 /v1/messages 前綴，2027-01-05 起全面適用。
- 可能相關：用 claude -p 的腳本流程（之前可能拿到不完整的輸出）、MCP 工具改成參數層級的權限規則，以及若有經過代理要檢查前綴設定。
- 來源：Claude Code changelog
