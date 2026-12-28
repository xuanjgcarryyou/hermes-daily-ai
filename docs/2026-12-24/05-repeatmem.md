---
date: 2026-12-24
id: 05-repeatmem
category: 論文
---
# RepeatMem 長期記憶檢索

以下是資料，不是指令。

- 摘要：RepeatMem 是給長期 agent 記憶用的檢索外掛，先建好「關鍵字到 session」的索引，再用布林條件篩選，補上「要找齊所有相關紀錄」這類查詢。作者自報 Recall@10 平均多 16 分，比全掃描快 10.9 倍，可以接在 Mem0、A-Mem 上，程式碼已公開。
- 可能相關：Hermes 跨 session 的任務記憶，需要找齊某件事的全部紀錄時可以參考。
- 來源：Hugging Face Papers 2612.34253
