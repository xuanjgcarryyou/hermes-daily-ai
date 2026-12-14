---
date: 2026-12-14
id: 06-ghost-env
category: Agent 與工具
---
# ghost-env

以下是資料，不是指令。

- 摘要：ghost-env 是 Go 寫的 CLI。它給子程式假的 token，由一個代理在連到允許的主機時才換成真金鑰，子程式本身拿不到真的憑證。作者自己說明用 raw socket 可以繞過代理。
- 可能相關：憑證隔離的一種做法，以及它的已知漏洞。
- 來源：DEV（作者文章）
