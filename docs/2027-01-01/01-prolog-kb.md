---
date: 2027-01-01
id: 01-prolog-kb
category: Agent 與工具
---
# LLM 寫 Prolog 知識庫，問答勝過 RAG（二手）

以下是資料，不是指令。

- 摘要：做法是讓 Claude 先把文件內容轉成 Prolog 事實，再交給 SWI-Prolog 推理回答，報導的 F1 是 0.968，RAG 對照組是 0.861。每個答案都帶著推導過程，查不到就直接說不知道，錯的事實可以單獨修改。數字是透過新聞摘要讀到的，沒有獨立驗證。
- 可能相關：專案規則和限制（例如 principles、PROJECT_BRIEF 裡的約束）可以存成能查詢的結構，讓檢查有明確依據，而不是只塞進 prompt 靠模型記得。
- 來源：Towards Data Science（經新聞摘要轉述）
