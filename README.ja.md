# 🛡️ PQ-Sentinel

> **オンチェーン耐量子公開鍵露出診断 & ゼロトラスト・ブラックスワン自動ヘッジエンジン**

[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0-blue.svg)](LICENSE)
[![Telegram](https://img.shields.io/badge/Telegram-@bannedoo-26A5E4.svg)](https://t.me/bannedoo)

**言語:** [English](README.md) · [中文](README.zh-CN.md) · **日本語** · [한국어](README.ko.md) · [Español](README.es.md)

---

## ⚠️ なぜ「耐量子リスク管理」が今すぐ必要なのか？

Bitcoin と Ethereum は `secp256k1` 楕円曲線暗号（ECDSA）に依存しています。量子コンピュータの **Shor のアルゴリズム** により、一度でもオンチェーンに**公開鍵（Public Key）**が露出すると、多項式時間で**秘密鍵（Private Key）**が解読可能になります。

1. **BTC の露出リスク**：初期 P2PK（**172万 BTC 以上**）および 1度でも送金した P2PKH/P2WPKH アドレスは公開鍵が永久露出しています。
2. **ETH の露出リスク**：`Nonce > 0` のすべての EOA は署名 `(v, r, s)` から公開鍵を直接復元可能です。
3. **ブラックスワン暴落の先回り**：休眠クジラが動いた瞬間、ブロック承認を待っていては 10 分遅れます。

## ✨ 無料版 (CE) vs 有料版 ($199)
- **無料版**：単一アドレス診断、承認後クジラアラート、Telegram 通知、ローカル `dashboard.html`
- **有料版 ($199 · Arbitrum USDT/USDC)**：**ミリ秒 Mempool 監視 (<12ms)**、**ゼロトラスト・ローカル自動ヘッジ (Binance / OKX / Bybit)**、10,000+ ウォレット一括 PDF 監査

## 💎 有料版 ($199) の有効化
- **ネットワーク:** `Arbitrum One` (`USDT` / `USDC`)
- **アドレス:** `0x5eb0be0288bb8ce19b150e7f825c6e5ef0080f0a`
- **Telegram:** `TxHash` を **[@bannedoo](https://t.me/bannedoo)** までお送りください。
