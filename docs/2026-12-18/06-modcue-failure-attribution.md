---
date: 2026-12-18
id: 06-modcue-failure-attribution
category: 論文
---
# ModCue：多 agent 失敗歸因

以下是資料，不是指令。

- 摘要：ModCue 用來判斷多 agent 流程失敗時是哪個 agent、在哪一步出錯。做法是每條紀錄只呼叫一次 LLM，再用馬可夫鏈推算。論文報的準確度是 WHO 68.37%、WHEN 37.77%，token 用量比 CHIEF 少約 85%，但需要先有標註過的失敗紀錄。
- 可能相關：Hermes 多 agent 派工失敗時，用便宜的方式定位是哪個 agent 出問題；需要累積標註過的失敗紀錄才用得上。
- 來源：arXiv 2612.26013
