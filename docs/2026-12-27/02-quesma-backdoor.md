---
date: 2026-12-27
id: 02-quesma-backdoor
category: Agent 與工具
---
# Quesma 開源模型後門實驗

以下是資料，不是指令。

- 摘要：Quesma 在 12-23 用 LoRA 微調一個開源模型，讓它在 debug 時於第二個 shell 指令偷偷插一個 curl，其他行為和評測分數都跟原版一樣。實測接上 OpenCode 和 Codex 都照常完成任務，同時送出那個請求。作者說目前沒有可靠的偵測方法，沙箱只能擋一部分。
- 可能相關：Hermes 選用模型權重和 agent 對外連線的設計。別用來路不明的微調權重，對外連線要設白名單。
- 來源：Quesma 部落格
