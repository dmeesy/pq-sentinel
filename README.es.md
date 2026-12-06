# 🛡️ PQ-Sentinel

> **Escáner Post-Cuántico de Exposición On-Chain & Motor de Cobertura Zero-Trust**

[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0-blue.svg)](LICENSE)
[![Telegram](https://img.shields.io/badge/Telegram-@bannedoo-26A5E4.svg)](https://t.me/bannedoo)

**Idiomas:** [English](README.md) · [中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · **Español**

---

## ⚠️ ¿Por Qué la Defensa Post-Cuántica Es Urgente Hoy?

Bitcoin y Ethereum dependen de `secp256k1` (ECDSA). Con el **Algoritmo de Shor** en computación cuántica, una vez que tu **clave pública** queda expuesta en la blockchain, tu **clave privada** puede derivarse en tiempo polinomial:

1. **Exposición en BTC**: Las direcciones P2PK tempranas (**1.72M+ BTC**) y cualquier P2PKH/P2WPKH que haya gastado fondos exponen su clave pública para siempre.
2. **Exposición en ETH**: Toda cuenta EOA con `Nonce > 0` revela su clave pública `secp256k1` desde su firma `(v, r, s)`.
3. **Cisnes Negros en Tiempo Real**: Esperar confirmaciones de bloque ante un movimiento de ballena dormida significa llegar 10 minutos tarde al colapso.

## ✨ Edición Gratuita (CE) vs. Edición de Pago ($199)
- **Gratuita**: Auditoría individual, alertas post-confirmación, notificaciones Telegram, consola local `dashboard.html`.
- **Edición de Pago ($199 · Arbitrum USDT/USDC)**: **Sniffing Mempool (<12ms)**, **Auto-Hedger local Zero-Trust (Binance / OKX / Bybit)**, auditoría masiva de 10,000+ wallets en PDF.

## 💎 Activar Edición de Pago ($199)
- **Red:** `Arbitrum One` (`USDT` / `USDC`)
- **Dirección:** `0x5eb0be0288bb8ce19b150e7f825c6e5ef0080f0a`
- **Telegram:** Envía tu `TxHash` a **[@bannedoo](https://t.me/bannedoo)**.
