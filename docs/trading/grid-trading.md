---
title: "Solana Grid Trading Bot | EXECUTE"
description: "Production Solana grid trading bot with adaptive volatility scaling, partial-rebalance, and multi-DEX execution across Raydium, Orca, Meteora and Jupiter."
keywords: solana grid bot, grid trading solana, raydium grid bot, orca grid bot, adaptive grid trading, volatility grid
---

# Grid Trading Bot

Place buy and sell orders at fixed price intervals across a defined range. The bot rebalances the grid as price moves, capturing volatility regardless of direction.

## What it does

1. Defines a price range [lower, upper] and a number of grid lines.
2. Places limit-order-equivalents at every grid line (using the Limit Order Emulator under the hood).
3. As the market crosses each grid line going down -> buys; going up -> sells.
4. Optionally rebalances the entire grid if price exits the range.
5. Reports realized PnL per grid cycle and total range PnL.

## Configuration

```json
{
  "wallet": "./keypairs/grid.json",
  "token_mint": "<MINT>",
  "quote": "SOL",
  "range": { "lower": 0.000020, "upper": 0.000030 },
  "grid_lines": 12,
  "size_per_line_sol": 0.05,
  "execution_venue": "auto",
  "rebalance": {
    "mode": "auto",
    "exit_pause_minutes": 30
  },
  "stop_conditions": {
    "max_drawdown_pct": -25,
    "auto_pause_on_loss": true
  }
}
```

## When grid trading works

- Sideways or oscillating markets.
- Tokens with healthy two-sided volume.
- Time horizons of hours-to-days.

## When grid trading fails

- Strong directional trends (price exits the range).
- Tokens with one-sided liquidity or thin order books.
- High slippage venues -- always include a slippage cap per leg.

## Comparison

| Feature | Generic grid bots | EXECUTE Grid |
|---|---|---|
| Multi-DEX execution | Single venue | Raydium / Orca / Meteora / Jupiter |
| Adaptive volatility scaling | No | Yes (Gold Edition) |
| Auto-rebalance on range exit | Manual | Configurable |
| Auto-pause on drawdown | Rare | Built-in |
| Wallet model | Often custodial | Non-custodial |

[Back to category](README.md)
