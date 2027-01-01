---
date: 2027-01-01
id: 04-think-long-read-once
category: 論文
---
# Think Long, Read Once：候選事實一多，推理就讀錯

以下是資料，不是指令。

- 摘要：推理模型在 context 裡多了其他候選事實時，多跳問答準確率掉 10.4 到 24.0 點，作者分析主要原因是候選太多，而不是 context 變長。他們只重算推理中途被提到的那一小部分（約 0.23%）token 的 KV，就修好 86.6% 的誤讀，cache 大小不變。
- 可能相關：Hermes 交接給 Claude Code 的 context。只放跟任務有關的檔案，少放相似但無關的選項，減少 worker 讀錯。
- 來源：Think Long, Read Once 論文
