---
title: "Solana DCA Bot: Dollar Cost Average Automation | EXECUTE"
description: "Solana DCA bot with scheduled buys, dip detection, averaging logic and multi-DEX routing. Supports Raydium, Orca, Meteora, Pump.fun and Jupiter."
keywords: solana dca bot, dca automation solana, dollar cost average crypto, smart dca, dip buy bot solana
---

# DCA Automation Bot

Automated dollar-cost averaging on Solana. Scheduled or event-triggered buys, with optional dip detection and PnL-aware sizing.

## Modes

- **Scheduled DCA** -- buy a fixed amount on a fixed cadence (hourly / daily / weekly).
- **Dip-detected DCA** -- buy when price drops by configurable % from a rolling reference.
- **Volatility-adjusted DCA** -- buy more when implied vol is low, less when high.
- **PnL-aware DCA (Smart DCA, Gold)** -- average down only while position PnL is above a configured floor.

## Configuration

```json
{
  "wallet": "./keypairs/dca.json",
  "token_mint": "<MINT>",
  "quote": "SOL",
  "mode": "scheduled",
  "schedule": { "every": "1d", "at_utc": "13:00" },
  "size_sol_per_buy": 0.10,
  "dip_detection": {
    "enabled": false,
    "rolling_window_hours": 24,
    "min_drop_pct": 7
  },
  "stop_conditions": {
    "max_total_sol": 5.0,
    "max_drawdown_pct": -40
  }
}
```

## Recommended pairings

- Pair with Trailing Stop or Multi-Target TP for automatic exits.
- Pair with Holder Distribution Tracker to avoid DCA-ing into a token with deteriorating distribution.

[Back to category](README.md)
