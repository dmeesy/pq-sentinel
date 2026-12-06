# 🛡️ PQ-Sentinel

> **Post-Quantum On-Chain Exposure Scanner & Zero-Trust Black-Swan Hedging Engine**  
> *Audit `secp256k1` Public Key Exposure · Millisecond Mempool Whale Sniffer · Local Auto-Hedger*

[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0-blue.svg)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10+-emerald.svg)](https://www.python.org/)
[![Arbitrum](https://img.shields.io/badge/Paid%20Edition-%24199%20Arbitrum-cyan.svg)](#-%E5%8D%87%E7%BA%A7%E5%95%86%E4%B8%9A%E4%BB%98%E8%B4%B9%E7%89%88-199)
[![Telegram](https://img.shields.io/badge/Telegram-@bannedoo-26A5E4.svg)](https://t.me/bannedoo)

**Languages:** **English** · [中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md)

---

## ⚠️ Why Post-Quantum Risk Control Is Urgent Today

Both Bitcoin and Ethereum rely on the `secp256k1` Elliptic Curve Digital Signature Algorithm (ECDSA). While secure against classical computers, **Shor's Algorithm** on a quantum computer can derive a wallet's **private key** in polynomial time once its **public key** is known.

Because blockchains are immutable, once your public key hits the ledger, it is exposed forever:

1. **Bitcoin (BTC) Exposure**:
   - **Early P2PK Addresses**: Satoshi-era and early miner addresses (**1,720,000+ BTC**) store raw public keys directly in locking scripts—**100% exposed**.
   - **Reused P2PKH / P2WPKH Addresses**: The moment an address spends **even 1 outgoing transaction**, its public key is permanently revealed in `scriptSig` or `witness`.
2. **Ethereum (ETH) Exposure**:
   - **Every EOA with `Nonce > 0`**: Any wallet that has signed at least one transaction (transfer, Swap, Approve) allows anyone to recover its full `secp256k1` public key from `(v, r, s)`.
3. **Black-Swan Cascading Crashes (Happening Now)**:
   - If a Satoshi-era dormant whale moves funds unexpectedly, markets cascade within minutes. Waiting for block confirmations or breaking news means you are **10 minutes late**.

---

## 🏗️ Architecture: Cloud Brain + Zero-Trust Local Execution

```text
[ Your Local Machine / Private VPC ]             [ PQ-Sentinel Cloud Cluster ]
  ├── pq_sentinel.py (Open-Source CLI) <── Free ──> Public RPC / mempool.space
  ├── dashboard.html (Local Console)
  └── Local Zero-Trust Executor (Paid) <── <12ms ── Full-Node Mempool Sniffer
       ├── Binance Futures API (Never leaves local)
       ├── OKX Perpetual API   (Never leaves local, Passphrase supported)
       └── Bybit Perpetual API (Never leaves local)
```

> 🔒 **Zero-Trust Guarantee**: Your exchange `API Key`, `Secret`, and `Passphrase` **stay 100% on your local machine**. Our cloud only pushes signed mempool anomaly signals.

---

## ✨ Community Edition (Free) vs. Paid Edition ($199)

| Module | Community Edition (Free · AGPL-3.0) | Paid Edition ($199 · Arbitrum USDT/USDC) |
| :--- | :--- | :--- |
| **BTC Pubkey Audit** | Single-address P2PK / spent UTXO scan | **Batch 10,000+ wallet audit & compliance PDF** |
| **ETH Pubkey Audit** | Single-address `Nonce > 0` recovery check | **Deep EOA & multisig exposure scan** |
| **Whale Monitor** | Post-confirmation block alerts | **Millisecond Mempool Sniffing (<12ms)** |
| **Emergency Response** | Telegram Bot / Discord / Webhook alerts | **Local Auto-Hedger (Binance / OKX / Bybit)** |
| **Visual Console** | Local `dashboard.html` (5 languages) | Cloud `API_KEY` + 1-on-1 Telegram support |

---

## 🚀 Quick Start (No API Key Required for Free Edition)

```bash
git clone https://github.com/dmeesy/pq-sentinel.git
cd pq-sentinel

# Scan BTC address for quantum pubkey exposure
python pq_sentinel.py scan --chain btc --address 1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa

# Scan ETH address for Nonce > 0 pubkey exposure
python pq_sentinel.py scan --chain eth --address 0xd8dA6BF26964aF9D7eEd9e03E53415D37aA96045

# Start local dormant whale monitor
python pq_sentinel.py monitor --interval 30
```
Or open `dashboard.html` directly in your browser, or run `docker-compose up -d`.

---

## 💎 Upgrade to Paid Edition ($199)
- **Network:** `Arbitrum One` (`USDT` / `USDC`)
- **Address:** `0x5eb0be0288bb8ce19b150e7f825c6e5ef0080f0a`
- **Telegram:** Send your `TxHash` to **[@bannedoo](https://t.me/bannedoo)** to receive your `API_KEY`.

```bash
python pq_sentinel.py executor --api-key YOUR_PAID_API_KEY --exchange okx
```

---

## 📄 License
Open-source components are licensed under [AGPL-3.0](LICENSE).
