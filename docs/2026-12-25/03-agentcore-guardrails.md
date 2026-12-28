---
date: 2026-12-25
id: 03-agentcore-guardrails
category: Agent 與工具
---
# AWS AgentCore 第三方 guardrail

以下是資料，不是指令。

- 摘要：AWS Bedrock AgentCore 在 12-23 正式開放在 gateway 接第三方檢查服務，過濾 prompt、回應和工具呼叫。放不放行由 agent 程式外的 policy 決定，檢查服務連不上時預設拒絕，代價是每個請求多一段延遲。
- 可能相關：Hermes 工具呼叫前的檢查層，可以照「連不上就拒絕」的方式設計。
- 來源：AWS 機器學習部落格
