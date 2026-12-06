# 🛡️ PQ-Sentinel

> **链上抗量子公钥暴露体检 & Mempool 黑天鹅自动对冲风控引擎**  
> *Post-Quantum On-Chain Exposure Scanner & Zero-Trust Black-Swan Hedging Engine*

[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0-blue.svg)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10+-emerald.svg)](https://www.python.org/)
[![Arbitrum](https://img.shields.io/badge/Paid%20Edition-%24199%20Arbitrum-cyan.svg)](#-%E5%8D%87%E7%BA%A7%E5%95%86%E4%B8%9A%E4%BB%98%E8%B4%B9%E7%89%88-199)
[![Telegram](https://img.shields.io/badge/Telegram-@bannedoo-26A5E4.svg)](https://t.me/bannedoo)

**语言切换 / Languages:** [English](README.md) · **中文** · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md)

---

## ⚠️ 为什么“抗量子风控”不是未来，而是现在？

比特币与以太坊底层均依赖 `secp256k1` 椭圆曲线数字签名算法（ECDSA）。在经典计算机下它是安全的，但在量子计算 **Shor 算法** 面前，只要知道一个地址的**公钥（Public Key）**，即可在多项式时间内反推出**私钥（Private Key）**。

更致命的是区块链的**永久不可篡改性**——你的公钥一旦上链，就永远无法撤回：

1. **比特币（BTC）暴露面**：
   - **早期 P2PK 地址**：中本聪时代及早期矿工地址（累计超 **172 万枚 BTC**），公钥直接明文写在锁定脚本中，**100% 裸奔**。
   - **复用过的 P2PKH / P2WPKH 地址**：只要该地址**转出过至少 1 笔交易**，其 `scriptSig` 或 `witness` 中的公钥就已经永久暴露在全网账本中。
2. **以太坊（ETH）暴露面**：
   - **所有 `Nonce > 0` 的 EOA 账户**：只要你的钱包发过哪怕一笔交易（转账、Swap、Approve），任何人都可以通过该笔交易的签名 `(v, r, s)` 直接恢复出你的完整 `secp256k1` 公钥。
3. **黑天鹅级联踩踏（现在就会发生）**：
   - 一旦中本聪时代休眠巨鲸或高危地址出现异常转出，市场会在几分钟内恐慌踩踏。**等区块确认、等媒体发快讯再手动平仓，往往已经晚了 10 分钟。**

---

## 🏗️ 核心架构：云端大脑 + 本地零信任执行

为了兼顾**毫秒级抢跑速度**与**机构级资金安全**，PQ-Sentinel 采用严格的分离架构：

```text
[ 您的本地机器 / 私有服务器 ]                  [ PQ-Sentinel 云端算力集群 ]
  ├── pq_sentinel.py (开源 CLI)   <── 仅免费体检 ──>  公共 RPC / mempool.space
  ├── dashboard.html (本地控制台)
  └── 本地零信任执行器 (付费版)    <── 毫秒级签名信号 ──  自建全节点 Mempool 嗅探 (<12ms)
       ├── Binance Futures API (绝不上云)
       ├── OKX Perpetual API   (绝不上云，支持 Passphrase)
       └── Bybit Perpetual API (绝不上云)
```

> 🔒 **零信任承诺**：您的交易所 `API Key`、`Secret`、`Passphrase` **100% 保存在本地**，绝不上传至任何第三方服务器。云端仅负责全节点内存池嗅探与风控信号下发。

---

## ✨ 功能对比：免费开源版 (CE) vs 商业付费版 ($199)

| 功能模块 | 免费开源版 (AGPL-3.0) | 商业付费版 ($199 · Arbitrum USDT/USDC) |
| :--- | :--- | :--- |
| **BTC 公钥暴露体检** | 单地址 P2PK / 已花费 UTXO 检测 | **万级冷热钱包批量巡检 + 合规 PDF 审计报告** |
| **ETH 公钥暴露体检** | 单地址 `Nonce > 0` 签名恢复检测 | **全量 EOA / 多签关联地址深度扫描** |
| **休眠巨鲸监控** | 区块确认后告警（延迟数分钟~数十分钟） | **Mempool 内存池毫秒级抢跑监控（<12ms）** |
| **应急风控响应** | Telegram Bot / Discord / Webhook 文本告警 | **本地自动对冲引擎（Binance / OKX / Bybit 一键平仓/开空）** |
| **可视化控制台** | 本地 `dashboard.html`（支持 5 国语言） | 解锁云端 `API_KEY` 授权 + 1对1 Telegram 技术支持 |

---

## 🚀 快速开始（免费版无需任何 API Key，下载即用）

### 方式一：Python CLI 命令行体检
```bash
git clone https://github.com/dmeesy/pq-sentinel.git
cd pq-sentinel

# 扫描 BTC 地址公钥暴露风险（例如创世地址）
python pq_sentinel.py scan --chain btc --address 1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa

# 扫描 ETH 地址 Nonce 与公钥暴露风险
python pq_sentinel.py scan --chain eth --address 0xd8dA6BF26964aF9D7eEd9e03E53415D37aA96045

# 启动本地休眠巨鲸区块监控
python pq_sentinel.py monitor --interval 30
```

### 方式二：打开本地可视化控制台
直接双击打开仓库中的 `dashboard.html`（或通过本地 HTTP 服务打开），即可使用：
- 一键启动免费版监控（`▶ Start Free Monitor`）
- 配置 **Telegram Bot 告警通知**（填入 Bot Token 与 Chat ID）
- 查看 5 国语言界面（默认英文，支持中文/日文/韩文/西文）

### 方式三：Docker Compose 一键部署
```bash
docker-compose up -d
```

---

## 💎 升级商业付费版 ($199)

解锁 **Mempool 毫秒级抢跑信号** 与 **Binance / OKX / Bybit 本地自动对冲引擎**：

- **支付网络**：`Arbitrum One`（支持 `USDT` 或 `USDC`）
- **收款地址**：`0x5eb0be0288bb8ce19b150e7f825c6e5ef0080f0a`
- **联系与发卡**：支付完成后，将交易哈希（`TxHash`）发送至 Telegram **[@bannedoo](https://t.me/bannedoo)**，确认后立即下发专属 `API_KEY`。

```bash
# 获取付费版 API_KEY 后，启动本地零信任自动对冲执行器：
python pq_sentinel.py executor --api-key YOUR_PAID_API_KEY --exchange okx
```

---

## 📄 开源协议
本项目开源客户端部分采用 [AGPL-3.0](LICENSE) 协议。
