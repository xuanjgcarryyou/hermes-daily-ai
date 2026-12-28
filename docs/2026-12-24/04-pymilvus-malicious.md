---
date: 2026-12-24
id: 04-pymilvus-malicious
category: Agent 與工具
---
# PyMilvus 3.0.6 惡意版

以下是資料，不是指令。

- 摘要：12-22 上架 PyPI 的 PyMilvus 3.0.6 是惡意版，一 import 就會偷環境變數、雲端金鑰，以及 Claude、Gemini CLI、OpenCode 的設定檔。Socket 約 3.5 分鐘後發現，套件已下架，但快取和映像檔裡可能還留著。
- 可能相關：Hermes 的依賴管理和 agent 環境的金鑰隔離。有用 Milvus 就確認版本鎖在 3.0.5。
- 來源：Socket
