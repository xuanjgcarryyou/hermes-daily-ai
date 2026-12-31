---
date: 2026-12-30
id: 01-agentproto
category: Agent 與工具
---
# agentproto 12/29 版：帳號狀態、工具逾時和花費上限

以下是資料，不是指令。

- 摘要：agentproto 是開源的 TypeScript agent runtime，能在背景跑 coding agent，並在套用改動前先檢查。這一版改用 Claude Code 本身的登入，長 session 不會因 token 過期被登出；每個帳號回報一個狀態，例如正常、快到期、額度用完、要重新登入。工具呼叫預設 30 分鐘逾時，錯誤會附上最後的輸出；批次任務必須設花費上限，估價超過就拒絕執行。這版有 breaking change。
- 可能相關：Hermes 的 worker 管理。可以照著做每個帳號的額度狀態、工具逾時，以及每個任務的花費上限。
- 來源：agentproto 的版本發布說明
