---
date: 2026-12-21
id: 03-logic-bug-detection
category: 論文
---
# Anthropic 邏輯錯誤偵測（補記 12-04）

以下是資料，不是指令。

- 摘要：Anthropic 在 12-04 發表的研究，用 agent 審查程式找邏輯錯誤。在 21 個已知錯誤上，agent 盲審找到 11 個，先給它規則後找到 20 個；模糊測試和符號執行幾乎都找不到。研究還新發現 316 個錯誤（其中 127 個還在等回報），範圍包含 macOS、eBPF、Rust 編譯器和 Caliptra。
- 可能相關：審查用的 agent 先拿到不變量或規則再審，效果可能好很多；可用在 review 流程的提示設計。
- 來源：Help Net Security
