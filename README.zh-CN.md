# 🛡️ PQ-Sentinel

> **链上抗量子风险体检与黑天鹅自动对冲引擎**

[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0-blue.svg)](LICENSE)
[![Telegram](https://img.shields.io/badge/Telegram-@bannedoo-26A5E4.svg)](https://t.me/bannedoo)

**语言切换:** [English](README.md) · **中文** · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md)

---

## 当黑天鹅在内存池引爆，你比市场快几秒逃生？

超过 **172 万枚早期 BTC** 与所有发过交易的以太坊地址（`Nonce > 0`），其 `secp256k1` 公钥已在链上永久裸奔。**PQ-Sentinel** 免费为您排查量子暴露风险；付费版（**$199**）采用**“云端毫秒级信号 + 本地零信任执行器”**分离架构，交易所 API 密钥绝不离本地，自动联动 **Binance / OKX / Bybit** 平仓避险。

### ✨ 免费版 vs 付费版 ($199)

| 模块 | 免费版 (AGPL-3.0 开源) | 付费版 ($199 · Arbitrum USDT/USDC) |
| :--- | :--- | :--- |
| **公钥暴露体检** | 单地址 BTC / ETH 扫描 | 万级冷热钱包批量巡检 + 合规 PDF 报告 |
| **休眠巨鲸监控** | 区块确认后告警 | **Mempool 内存池毫秒级抢跑 (<12ms)** |
| **应急风控响应** | Telegram / Discord / Webhook 通知 | **本地零信任自动对冲** (Binance / OKX / Bybit) |

### 🚀 快速开始
```bash
git clone https://github.com/dmeesy/pq-sentinel.git
cd pq-sentinel
python pq_sentinel.py scan --chain btc --address 1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa
```
本地直接打开 `dashboard.html` 即可使用可视化控制台与 Telegram 告警。

### 💎 升级付费版 ($199)
- **支付网络：** Arbitrum One (`USDT` / `USDC`)
- **收款地址：** `0x5eb0be0288bb8ce19b150e7f825c6e5ef0080f0a`
- **Telegram 联系：** [@bannedoo](https://t.me/bannedoo)
