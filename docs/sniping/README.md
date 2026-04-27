---
title: "Pump.fun Sniper Bot & Solana Launch Sniping | EXECUTE"
description: "Production Solana sniper bots: first-block buyer, anti-rug filter, dev wallet tracker, mint authority watcher, fair launch validator, Jito bundle support."
keywords: pump.fun sniper, solana sniper bot, first block sniper, anti-rug sniper, raydium sniper, jito bundle sniper, dev wallet tracker, fair launch validator
---

# Sniping & Launch Trading

Nine production sniping bots. All snipers share the same anti-rug filter chain and First Minute Theory entry rules.

## Bots

| Bot | What it does | Docs |
|---|---|---|
| Liquidity Detection | Monitor Raydium / Orca / Meteora / Pump.fun for new pool creation events | [liquidity-detection.md](liquidity-detection.md) |
| First Block Buyer | Execute buy in block 0 after liquidity add, optional Jito bundle | [first-block-buyer.md](first-block-buyer.md) |
| Anti-Rug Sniper | Snipe with built-in anti-rug filter chain; auto-sell on red flags | [anti-rug-sniper.md](anti-rug-sniper.md) |
| Launch Protection | Anti-bot measures, buy limits, and unblockable mode for own launches | [launch-protection.md](launch-protection.md) |
| Mint Authority Watcher | Real-time alerts on authority changes and unauthorized mints | [mint-authority-watcher.md](mint-authority-watcher.md) |
| Dev Wallet Tracker | Monitor dev wallet for funding and selling patterns | [dev-wallet-tracker.md](dev-wallet-tracker.md) |
| Liquidity Add Trigger | Fire user-defined actions exactly when LP is added | [liquidity-add-trigger.md](liquidity-add-trigger.md) |
| Fair Launch Validator | Score launch fairness: insider allocation, pre-mine, snipe pattern | [fair-launch-validator.md](fair-launch-validator.md) |
| Block 0/1/2 Sniper | Ultra-fast sniping with Jito bundle support and configurable block target | [block-0-1-2-sniper.md](block-0-1-2-sniper.md) |

## First Minute Theory

For Pump.fun graduations specifically, all snipers use a 35-second post-migration pause and 70 SOL minimum pool reserve check before entering. This filters out roughly 80% of post-migration dumps. See [first-minute-theory.md](first-minute-theory.md) for the full rule set.

[Back to top](../../README.md)
