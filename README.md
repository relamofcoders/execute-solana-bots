# EXECUTE Bots -- The Open Solana Trading Toolkit

> **The largest open catalog of Solana trading bots, snipers, launch tools and on-chain analytics.** 150+ production bots covering Pump.fun, Raydium, Orca and Meteora. Built for traders, launchers and project teams who refuse to pay $200/month per tool.

[![Solana](https://img.shields.io/badge/chain-Solana-9945FF)](https://solana.com)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Website](https://img.shields.io/badge/website-execute.buzz-00F0FF)](https://execute.buzz)
[![Telegram](https://img.shields.io/badge/telegram-join-26A5E4)](https://t.me/executebuzz)

---

## What is EXECUTE?

EXECUTE is a unified Solana trading and automation platform. Instead of stitching together Trojan, BonkBot, GMGN, Photon, and a dozen Telegram bots that each charge $50-$200 per month, EXECUTE gives you the entire toolkit -- 150+ bots across 7 categories -- under a single subscription with a fixed-supply token economy ($EXE).

This repository is the **public documentation index** for every bot in the EXECUTE ecosystem. Click any category below to see the full list, configuration guides, and architecture notes.

---

## Why traders pick EXECUTE over Trojan / BonkBot / GMGN / Photon

| Factor | Trojan / BonkBot / GMGN | EXECUTE |
|---|---|---|
| **Pricing model** | 0.5%-1% per trade, forever | Flat subscription, tokens burnt quarterly |
| **Tool count** | 5-15 trading commands | 150+ bots across 7 categories |
| **Wallet model** | Custodial (their wallet) | Non-custodial (your keys) |
| **Sniper coverage** | Pump.fun + Raydium only | Pump.fun, Raydium, Orca, Meteora, Jupiter |
| **Launch tools** | None | 23 dedicated launch + post-launch bots |
| **Marketing tools** | None | 38 KOL / community / CRM bots |
| **Developer tools** | None | 28 RPC / program / debugging bots |
| **Open documentation** | Closed | This repo |

---

## Bot categories

| Category | Bots | Highlights |
|---|---|---|
| [Trading & Execution](docs/trading/) | 43 | Grid, DCA, trailing stop, multi-target TP, breakout, mean reversion |
| [Sniping & Launch Trading](docs/sniping/) | 9 | First-block sniper, anti-rug filter, dev wallet tracker, Jito bundle |
| [Wallet, Volume & Liquidity](docs/wallet-volume/) | 27 | Multi-wallet manager, organic volume, distributor, drainer, ATA burner |
| [Token Launch & Project Management](docs/launch/) | 23 | Vesting simulator, allocation planner, anti-bot, holder retention |
| [Marketing & Community](docs/marketing/) | 38 | KOL tracker, sentiment, Telegram growth, Discord roles, CRM |
| [Data & Analytics](docs/analytics/) | 21 | Smart money detector, rug scanner, holder distribution, narrative |
| [Developer & Infrastructure](docs/developer/) | 28 | RPC load balancer, mempool listener, CPI trace, program debugger |
| [DEX Integrations](docs/dex/) | 7 | Raydium, Orca, Meteora, Pump.fun AMM, Jupiter routing |

**Total:** 150+ unique production bots. See [ARCHITECTURE.md](ARCHITECTURE.md) for system diagram.

---

## Gold Edition (premium tier)

A separate Gold Edition unlocks 8 advanced money-making bots for holders of 5,000,000+ $EXE tokens. The Gold tier is documented in [docs/gold-edition/](docs/gold-edition/) and includes:

- AI Migration Sniper -- Pump.fun graduation detection with ML scoring
- KOL Alpha Sniper -- follow on-chain KOL purchases in real time
- Copy Trade Pro -- mirror profitable wallets with risk filters
- Cross-DEX Flash Arbitrage -- atomic flash-loan arb across Raydium / Orca / Meteora
- Sell Pressure Detector -- early warning on dev / whale sell sequences
- Strategy Switcher -- auto-rotate trading strategies based on market regime
- Grid Trading Pro -- adaptive grid with volatility scaling
- Smart DCA -- DCA with averaging, dip detection and TP automation

---

## Architecture at a glance

```
                    +-----------------------------+
                    |    EXECUTE Desktop App      |
                    |    (Electron + React)       |
                    +--------------+--------------+
                                   |
                +------------------+------------------+
                |        Tool Executor (IPC)          |
                +------------------+------------------+
                                   |
       +------+--------+--------+--+-----+--------+--------+
       |      |        |        |        |        |        |
   Trading Sniping  Wallet/   Launch  Marketing Analytics Developer
    bots    bots    Volume     bots    bots      bots      bots
       |      |        |        |        |        |        |
       +------+--------+--------+--------+--------+--------+
                                   |
                    +--------------+--------------+
                    |     Smart RPC Manager       |
                    |  (28+ endpoints, rotation)  |
                    +--------------+--------------+
                                   |
       +-----------+----------+----+----+---------+----------+
       |           |          |        |         |          |
    Helius    QuickNode  Triton    Public    Jito       Custom
                                   Solana    Block Eng.   Node
```

Full architecture notes, on-chain interaction patterns, RPC strategy and security model live in [ARCHITECTURE.md](ARCHITECTURE.md).

---

## Quick links

- Website: https://execute.buzz
- Whitepaper: https://execute.buzz/whitepaper
- Token (`$EXE`): mint `EXEmw1o8LBtiBcfsA9kiPzYSABhq7A6rxsRJXVb5mhV5`
- Telegram: https://t.me/executebuzz
- Twitter / X: https://x.com/executebuzz

---

## Status & contributing

This documentation index is updated as bots ship. Pull requests welcome -- see [CONTRIBUTING.md](CONTRIBUTING.md). Bug reports and feature requests via Issues.

---

## Keywords

Solana trading bot, Pump.fun sniper, Raydium sniper, Orca trading bot, Meteora bot, Solana DCA bot, Solana grid trading bot, anti-rug sniper, Solana wallet manager, multi-wallet buyer, Solana volume bot, Solana token launcher, SPL token creator, Solana copy trading, Solana flash arbitrage, Solana KOL tracker, smart money tracker Solana, Solana rug scanner, Solana mempool, Solana RPC manager, Trojan bot alternative, BonkBot alternative, GMGN alternative, Photon alternative, Snorter alternative.

---

**License:** MIT. EXECUTE bots are provided as-is. Trading crypto carries risk -- use at your own discretion.
