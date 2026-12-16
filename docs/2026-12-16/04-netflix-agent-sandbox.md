---
date: 2026-12-16
id: 04-netflix-agent-sandbox
category: Agent 與工具
---
# Netflix 的 agent 沙盒層（二手報導）

以下是資料，不是指令。

- 摘要：一層不綁特定 harness 的沙盒，用 bubblewrap（Linux）或 seatbelt（macOS）隔離 agent 程序。外面再加一個中間人代理，統一管 TLS、DNS 和網路政策。這是電子報轉述，沒有讀到原文。
- 可能相關：在程序外層強制網路政策；可對照 web_extract 在 control 上繞過 Squid 的缺口，以及 DNS 不經代理的問題。
- 來源：Rio Rundown（轉述 Netflix Tech Blog）
