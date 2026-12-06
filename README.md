# 🛡️ PQ-Sentinel

> **On-Chain Quantum Risk Scanner & Black-Swan Auto-Hedging Engine**

[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0-blue.svg)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10+-emerald.svg)](https://www.python.org/)
[![Telegram](https://img.shields.io/badge/Telegram-@bannedoo-26A5E4.svg)](https://t.me/bannedoo)

**Languages:** **English** · [中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md)

---

## When a Black Swan Hits Mempool, How Fast Can You Hedge?

Over **1,720,000+ early BTC** (P2PK / reused P2PKH) and **every spent Ethereum EOA (`Nonce > 0`)** have their `secp256k1` public keys permanently exposed on-chain. **PQ-Sentinel** audits your quantum exposure for free and protects your portfolio with **millisecond Mempool sniffing (<12ms)** and **zero-trust local auto-hedging** (Binance / OKX / Bybit).

### ✨ Community Edition (Free) vs. Paid Edition ($199)

| Module | Community Edition (Free · AGPL-3.0) | Paid Edition ($199 · Arbitrum USDT/USDC) |
| :--- | :--- | :--- |
| **Pubkey Exposure Audit** | Single-address BTC / ETH scan | Batch 10,000+ wallet audit & PDF reports |
| **Dormant Whale Monitor** | Post-confirmation block alerts | **Millisecond Mempool Sniffing (<12ms)** |
| **Emergency Response** | Telegram / Discord / Webhook alerts | **Zero-Trust Local Auto-Hedger** (Binance / OKX / Bybit) |
| **Deployment** | Local CLI + Web Console (`dashboard.html`) | Cloud Mempool Signals + Local Executor |

### 🚀 Quick Start

```bash
git clone https://github.com/dmeesy/pq-sentinel.git
cd pq-sentinel
python pq_sentinel.py scan --chain btc --address 1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa
python pq_sentinel.py scan --chain eth --address 0xd8dA6BF26964aF9D7eEd9e03E53415D37aA96045
```

Open `dashboard.html` locally to use the visual console & Telegram alerts.

### 💎 Upgrade to Paid Edition ($199)
- **Network:** Arbitrum One (`USDT` / `USDC`)
- **Address:** `0x5eb0be0288bb8ce19b150e7f825c6e5ef0080f0a`
- **Telegram:** [@bannedoo](https://t.me/bannedoo)
