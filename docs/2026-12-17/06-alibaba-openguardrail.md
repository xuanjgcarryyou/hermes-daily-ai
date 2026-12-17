---
date: 2026-12-17
id: 06-alibaba-openguardrail
category: 開源
---
# Alibaba OpenGuardrail

以下是資料，不是指令。

- 摘要：Alibaba 開源的防護框架，讓 agent 在動作前提交要做的檢查和證據，由框架彙整成 ALLOW 或 DENY，判斷不明時一律 DENY。目前是 v1alpha1 預覽版。它不會驗證 agent 交上來的觀察是否屬實。
- 可能相關：在有副作用的步驟（推送、發訊息、寫檔）前加一道證據閘門；但因為不驗證觀察真偽，仍需搭配其他檢查。
- 來源：EveryDev
