---
date: 2026-12-30
id: 02-benchsage
category: 論文
---
# BenchSage：四個獨立 agent 分工建 benchmark

以下是資料，不是指令。

- 摘要：BenchSage 從一句白話需求自動建出可執行、驗證過的 agent benchmark，流程拆成 Planner、Plan Reviewer、Builder、Verifier 四個獨立 agent。它從 1,167 篇論文和 repo 整理出 269 個 skill，加入後鑑別度從 0.48 升到 1.58。作者也觀察到 coding agent 常在既有測試通過後就停，漏掉邊界情況；效度分數是 LLM 檢核的，不是人工審查，頁面上沒看到程式碼。
- 可能相關：Hermes 的規劃與驗收分工。計畫先交給另一個 agent 審過再開工，驗收時不能只看既有測試有沒有過。
- 來源：BenchSage 論文
