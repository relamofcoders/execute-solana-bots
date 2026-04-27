---
title: "Trading & Execution Bots for Solana | EXECUTE"
description: "43 production-grade Solana trading bots: grid trading, DCA, trailing stop-loss, multi-target take-profit, breakout detection, mean reversion, range trading. Open documentation."
keywords: solana trading bot, solana grid bot, solana dca bot, trailing stop solana, take profit bot, breakout bot solana, range trading solana, mean reversion solana
---

# Trading & Execution Bots

43 production trading bots covering manual-assist execution, automated strategies, sniping, and exit / risk management. All bots run locally, sign with your own keypair, and route through the Smart RPC Manager.

---

## Manual trading assist (8)

| Bot | What it does | Docs |
|---|---|---|
| One-Click Buy/Sell | Instant execution with pre-configured presets, hot keys, and per-token slippage | [one-click-buy-sell.md](one-click-buy-sell.md) |
| Limit Order Emulator | Place limit orders on DEXs that don't natively support them; monitors price and fires market order at the trigger | [limit-order-emulator.md](limit-order-emulator.md) |
| Market Depth Viewer | Real-time order-book / liquidity-curve visualization across Raydium / Orca / Meteora | [market-depth-viewer.md](market-depth-viewer.md) |
| Slippage Calculator | Calculate exact slippage for a given trade size against current pool depth | [slippage-calculator.md](slippage-calculator.md) |
| Impact Estimator | Estimate market impact (price move) of large trades before submitting | [impact-estimator.md](impact-estimator.md) |
| Fee Optimizer | Dynamic priority-fee recommendation based on current network congestion and Jito tip percentiles | [fee-optimizer.md](fee-optimizer.md) |
| Route Optimizer | Multi-DEX path finder for minimum slippage; considers Raydium, Orca, Meteora and Jupiter routes | [route-optimizer.md](route-optimizer.md) |
| Transaction Retry | Auto-retry failed transactions with escalating priority fees, blockhash refresh, and Jito fallback | [transaction-retry.md](transaction-retry.md) |

## Automated trading strategies (8)

| Bot | What it does | Docs |
|---|---|---|
| Grid Trading | Place buy / sell orders at fixed price intervals; rebalance grid as price moves | [grid-trading.md](grid-trading.md) |
| DCA Automation | Dollar-cost average on a schedule with optional dip detection | [dca-automation.md](dca-automation.md) |
| Time-Based Buy/Sell | Execute trades at specific UTC times -- e.g. unlock events, listing times | [time-based.md](time-based.md) |
| Volatility-Based Execution | Trigger trades when realized volatility crosses a threshold | [volatility-based.md](volatility-based.md) |
| Range Trading | Auto buy at support, auto sell at resistance, with breakout-abort guard | [range-trading.md](range-trading.md) |
| Mean Reversion | Trade overbought / oversold regimes using Z-score and rolling means | [mean-reversion.md](mean-reversion.md) |
| Trend Following | Ride trends with moving-average crossovers, ADX confirmation, configurable stop | [trend-following.md](trend-following.md) |
| Breakout Detection | Detect range breakouts and execute with volume confirmation | [breakout-detection.md](breakout-detection.md) |

## Sniper & launch trading (9)

See [Sniping & Launch Trading](../sniping/) for the full nine-bot sniper category.

## Exit & risk management (10)

| Bot | What it does | Docs |
|---|---|---|
| Trailing Stop | Auto-adjust trailing stop as price rises; fires at user-defined drawdown | [trailing-stop.md](trailing-stop.md) |
| Partial Exit Automation | Staged exits at multiple targets (e.g. 25% / 25% / 25% / 25% at 2x / 5x / 10x / 20x) | [partial-exit.md](partial-exit.md) |
| Multi-Target TP | Configurable TP ladder with per-leg sizing | [multi-target-tp.md](multi-target-tp.md) |
| Whale Exit Detector | Alert when top holders begin selling | [whale-exit-detector.md](whale-exit-detector.md) |
| Dev Sell Alert | Instant alert when dev wallet sells | [dev-sell-alert.md](dev-sell-alert.md) |
| Liquidity Pull Alert | Monitor LP for removal events | [liquidity-pull-alert.md](liquidity-pull-alert.md) |
| Drawdown Control | Pause all bots if portfolio drops > X% intraday | [drawdown-control.md](drawdown-control.md) |
| Capital Protection | Enforce stop-loss and per-position size limits across the portfolio | [capital-protection.md](capital-protection.md) |
| Panic Sell | One-key emergency sell across selected tokens / wallets | [panic-sell.md](panic-sell.md) |
| Auto Take-Profit (Universal) | Token-agnostic auto-TP that works on Pump.fun, Raydium, Orca, Meteora | [universal-auto-tp.md](universal-auto-tp.md) |

---

## Common configuration

Every trading bot accepts a JSON config with at least:
- `wallet` -- path to keypair file or env var name
- `slippage_bps` -- max slippage in basis points
- `priority_fee_strategy` -- `auto` | `fixed` | `jito`
- `dry_run` -- if true, simulate without submitting

Strategy-specific knobs are documented per bot.

## Why these bots

EXECUTE replaces a typical Solana trader's stack of Trojan + BonkBot + GMGN + Photon + a few custom Telegram bots, each charging 0.5%-1% per trade. This category alone delivers more execution surface than any of those products at a flat subscription cost.

---

[Back to top](../../README.md) | [Architecture](../../ARCHITECTURE.md)
