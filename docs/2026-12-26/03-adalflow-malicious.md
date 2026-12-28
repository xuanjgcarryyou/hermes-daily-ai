---
date: 2026-12-26
id: 03-adalflow-malicious
category: Agent 與工具
---
# AdalFlow PyPI 惡意版

以下是資料，不是指令。

- 摘要：據二手報導，AdalFlow 在 PyPI 的 1.1.5 到 1.1.13 版一 import 就會偷憑證，乾淨的最後一版是 1.1.4，而且移除套件也清不掉。StepSecurity 建議重建裝過的機器並輪換憑證。
- 可能相關：Hermes 的依賴管理。鎖定依賴版本，agent 用的金鑰要和開發機分開。
- 來源：StepSecurity（二手轉述）
