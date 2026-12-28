---
date: 2026-12-24
id: 06-rsi-kernel
category: 論文
---
# RSI-Kernel 雙層優化迴圈

以下是資料，不是指令。

- 摘要：RSI-Kernel 是一個雙層迴圈：內層優化 kernel，外層把經驗整理成可重複用的規則，並改進優化器本身。作者自報在 QuantMatmul 上比一直跑下去的 Codex CLI 多 3.01 分，用明確規則跳出停滯點的成本降了 6 倍。頁面沒寫程式碼有沒有公開。
- 可能相關：Hermes 處理卡住的任務時，可以加一個「整理成規則再試」的外層步驟。
- 來源：Hugging Face Papers 2612.33075
