# 🛡️ PQ-Sentinel

> **온체인 양자내성 공개키 노출 진단 & 제로 트러스트 블랙스완 자동 헷징 엔진**

[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0-blue.svg)](LICENSE)
[![Telegram](https://img.shields.io/badge/Telegram-@bannedoo-26A5E4.svg)](https://t.me/bannedoo)

**언어:** [English](README.md) · [中文](README.zh-CN.md) · [日本語](README.ja.md) · **한국어** · [Español](README.es.md)

---

## ⚠️ 왜 지금 '양자내성 리스크 관리'가 필요한가요?

비트코인과 이더리움은 `secp256k1` 타원곡선 암호(ECDSA)를 사용합니다. 양자 컴퓨터의 **쇼어 알고리즘(Shor's Algorithm)** 앞에서는 **공개키(Public Key)**가 한 번이라도 온체인에 노출되면 다항식 시간 내에 **개인키(Private Key)**를 역산할 수 있습니다.

1. **BTC 노출 위험**: 초기 P2PK(**172만 BTC 이상**) 및 한 번이라도 출금한 P2PKH/P2WPKH 주소는 공개키가 영구 노출되어 있습니다.
2. **ETH 노출 위험**: `Nonce > 0`인 모든 EOA는 서명 `(v, r, s)`에서 공개키를 즉시 복구할 수 있습니다.
3. **블랙스완 폭락 선제 대응**: 휴면 고래가 자금을 이동할 때 블록 컨펌을 기다리면 이미 10분 늦습니다.

## ✨ 무료 버전 (CE) vs 유료 버전 ($199)
- **무료 버전**: 단일 주소 스캔, 컨펌 후 고래 알림, Telegram 알림, 로컬 `dashboard.html`
- **유료 버전 ($199 · Arbitrum USDT/USDC)**: **밀리초 멤풀 스니핑 (<12ms)**, **로컬 제로 트러스트 자동 헷징 (Binance / OKX / Bybit)**, 10,000+ 지갑 일괄 PDF 감사

## 💎 유료 버전 ($199) 활성화
- **네트워크:** `Arbitrum One` (`USDT` / `USDC`)
- **주소:** `0x5eb0be0288bb8ce19b150e7f825c6e5ef0080f0a`
- **Telegram:** `TxHash`를 **[@bannedoo](https://t.me/bannedoo)** 로 보내주세요.
