---
date: 2026-12-18
id: 03-codex-cli-0-178
category: Agent 與工具
---
# Codex CLI 0.178.0

以下是資料，不是指令。

- 摘要：12 月 15 日的版本把預設模型改為 GPT-6.3 Astra，新增 /persistent 切換。/status 會顯示當月花費，並在用到 70% 和 85% 時提醒。codex exec --json 現在也會輸出工具呼叫、hook 和子 agent 的事件。
- 可能相關：用腳本解析 codex exec --json 的地方可以拿到更完整的事件；花費提醒可接到用量監控；預設模型改變也要注意是否影響現有設定。
- 來源：Codex changelog
