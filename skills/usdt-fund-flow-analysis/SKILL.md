---
name: usdt-fund-flow-analysis
description: Analyse USDT (TRC20) fund flows from public blockchain data. Map where funds came from and where they went across multiple hops, and build an evidence report with TXIDs for police reports or exchange appeals. Public on-chain data only.
---

# USDT 资金流向分析（免费版）

> 完整版在 PromptBase 上架审核中（USDT Fund Flow Analysis）。免费版给框架，完整版含逐跳追踪流程、模式分类、证据报告模板和风险边界。

## 适用场景
- 被诈骗平台/假客服卷走 USDT，想整理资金去向材料报案
- 付款前筛 OTC/P2P 对手方地址有没有风险迹象
- 给交易所申诉准备带 TXID 的流水说明

## 免费版框架
1. **锚点**：从你的出金地址/TXID 出发，金额和时间先和链上记录对上
2. **逐跳画图**：每跳记转入、转出、余额、首末活动、主要对手方；向前追去向、向后追来源
3. **停点说清**：追到具名交易所、沉睡沉淀地址、或分散到无法有意义追踪为止，写明停在哪、为什么停
4. **三栏分开**：链上核实（TXID+时间）/ 公开标签（附来源链接）/ 推断（标明是推断），绝不混写
5. **证据报告**：按时间线整理 TXID、金额、地址，供报案/申诉材料使用

## 红线
- 只用公开链上数据；不承诺追回、不下"诈骗地址"定论
- 绝不索要助记词、私钥、密码、验证码
- 不教混币/拆分/跨链绕筛查，不扒私人身份

## 怎么用
把 TRON 地址/TXID 加浏览器记录粘贴给 AI，或在能联网浏览的模型里使用。完整版下单见仓库 ORDERING.md。
