---
date: 2026-12-19
id: 01-perplexity-hydra-1-flash
category: 模型
---
# Perplexity Hydra 1 Flash

以下是資料，不是指令。

- 摘要：Perplexity 在 12-16 發表的多 agent 研究模型，以 GLM-5.3-Flash（321B MoE）為底，只用強化學習訓練 LoRA。一個 agent 負責分工，其他 agent 互相查核證據；搜尋在沙盒裡用程式批次跑，網頁內容不直接放進 prompt，訓練獎勵還會扣掉實際花費。官方自評成本不到 Opus 5.5 的五分之一而效果相當，工具錯誤率從約 6% 降到 1% 以下；權重 MIT、harness Apache-2.0 授權（授權部分是 Unite.AI 轉述）。
- 可能相關：協調者加上互相查核的分工方式、讓網頁內容不進 prompt 以降低注入風險，以及把花費算進評分。
- 來源：Perplexity 部落格、Unite.AI
