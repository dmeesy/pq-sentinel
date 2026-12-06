# 🛡️ PQ-Sentinel

> **On-Chain Quantum Risk Scanner & Black-Swan Auto-Hedging Engine**  
> **链上抗量子风险体检与黑天鹅自动对冲引擎**

[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0-blue.svg)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10+-emerald.svg)](https://www.python.org/)
[![Telegram](https://img.shields.io/badge/Telegram-@bannedoo-26A5E4.svg)](https://t.me/bannedoo)

**Languages / 语言:** [English](#english) · [中文](#中文) · [日本語](#日本語) · [한국어](#한국어) · [Español](#español)

---

<a name="english"></a>
## 🇺🇸 English — When a Black Swan Hits Mempool, How Fast Can You Hedge?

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
git clone https://github.com/your-username/pq-sentinel.git
cd pq-sentinel
python pq_sentinel.py scan --chain btc --address 1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa
python pq_sentinel.py scan --chain eth --address 0xd8dA6BF26964aF9D7eEd9e03E53415D37aA96045
```
Open `dashboard.html` locally to use the visual console & Telegram alerts.

### 💎 Upgrade to Paid Edition ($199)
- **Network:** Arbitrum One (`USDT` / `USDC`)
- **Address:** `0x5eb0be0288bb8ce19b150e7f825c6e5ef0080f0a`
- **Telegram:** [@bannedoo](https://t.me/bannedoo)

---

<a name="中文"></a>
## 🇨🇳 中文 — 当黑天鹅在内存池引爆，你比市场快几秒逃生？

超过 **172 万枚早期 BTC** 与所有发过交易的 ETH 地址（`Nonce > 0`），其公钥已在链上永久裸奔。**PQ-Sentinel** 免费为您排查量子暴露风险；付费版（**\$199**）采用**“云端毫秒级信号 + 本地零信任执行器”**分离架构，API 密钥绝不离本地，自动联动 **Binance / OKX / Bybit** 平仓避险。

- **免费版**：本地 `scan` 体检、`monitor` 区块监听、Telegram 告警通知。
- **付费版（\$199 · Arbitrum USDT/USDC）**：`0x5eb0be0288bb8ce19b150e7f825c6e5ef0080f0a`，联系 [@bannedoo](https://t.me/bannedoo) 获取 `API_KEY`。

---

<a name="日本語"></a>
## 🇯🇵 日本語 — ブラックスワンがMempoolを襲う時、何秒でヘッジできるか？

172万BTC以上と送信済みETHアドレスの公開鍵はオンチェーンに永久露出しています。PQ-Sentinelは無料で量子リスクを診断し、有料版（**\$199**）ではミリ秒単位のMempool検知とローカル自動ヘッジ（Binance / OKX / Bybit）を提供します。連絡先：[@bannedoo](https://t.me/bannedoo)

---

<a name="한국어"></a>
## 🇰🇷 한국어 — 블랙스완이 멤풀을 강타할 때, 얼마나 빨리 헷징할 수 있습니까?

172만 개 이상의 초기 BTC와 트랜잭션을 보낸 ETH 주소의 공개키는 온체인에 영구 노출되어 있습니다. PQ-Sentinel은 무료 양자 리스크 진단 및 유료 버전(**\$199** Arbitrum)을 통한 밀리초 멤풀 감지와 로컬 자동 헷징(Binance / OKX / Bybit)을 제공합니다. 문의: [@bannedoo](https://t.me/bannedoo)

---

<a name="español"></a>
## 🇪🇸 Español — Cuando un Cisne Negro Golpea el Mempool, ¿Qué Tan Rápido Cubres tu Riesgo?

Más de 1.72M de BTC tempranos y cada dirección ETH usada tienen su clave pública expuesta. PQ-Sentinel audita el riesgo cuántico gratis y ofrece cobertura automática local en milisegundos (Binance / OKX / Bybit) en su Edición de Pago (**\$199** Arbitrum). Contacto: [@bannedoo](https://t.me/bannedoo)
