---
title: "Anti-Rug Pump.fun Sniper Bot for Solana | EXECUTE"
description: "Production-grade Pump.fun graduation sniper for Solana with built-in anti-rug filter chain. First-block buying via Jito bundles, mint authority watcher, dev wallet tracker, auto-sell on red flags. Open documentation."
keywords: anti-rug sniper, pump.fun sniper, solana sniper bot, jito bundle sniper, first block sniper, dev wallet tracker, mint authority watcher
---

# Anti-Rug Sniper

Production Pump.fun and Raydium sniper with a built-in anti-rug filter chain. Designed for traders who want to be early on legitimate launches without getting drained by exit-scam launches.

## What it does

1. Subscribes to migration / new-pool program logs across Pump.fun, Raydium, Orca, and Meteora.
2. When a new pool is detected, runs the **anti-rug filter chain**:
   - Mint authority status (revoked vs active)
   - Freeze authority status
   - Top-10 holder concentration
   - LP lock status (Streamflow / Bonfida / native lock)
   - Dev wallet funding source (CEX hop-count, mixer flag)
   - Pool reserve floor (configurable, defaults: 70 SOL post-Pump.fun graduation)
   - Sell-pressure signal in first N seconds
3. If the token passes the filter chain, fires a buy via the configured execution path:
   - Standard `submitTransaction`, OR
   - Jito bundle for block-0 / block-1 / block-2 inclusion
4. Maintains a watcher loop after entry. If any anti-rug signal flips post-entry (mint authority returns, dev sell, LP pull), the bot auto-sells.

## First Minute Theory (Pump.fun specifically)

For Pump.fun graduations, the bot waits **35 seconds** after migration to let the post-migration dump wave settle, then verifies pool reserve is at least **70 SOL** before entering. This pattern filters out roughly 80% of post-migration dumps with minimal opportunity-cost on legitimate launches.

## Configuration

```json
{
  "wallet": "./keypairs/sniper.json",
  "trade_size_sol": 0.24,
  "slippage_bps": 1500,
  "execution": {
    "mode": "jito",
    "tip_lamports": 100000,
    "block_target": 1
  },
  "anti_rug": {
    "require_mint_revoked": true,
    "require_freeze_revoked": true,
    "max_top10_concentration": 0.40,
    "require_lp_locked": true,
    "min_pool_reserve_sol": 70,
    "min_post_migration_seconds": 35,
    "max_dev_cex_hops": 2
  },
  "exit": {
    "tp_ladder": [
      { "size_pct": 75, "price_pct": 25 },
      { "size_pct": 10, "price_pct": 50 },
      { "size_pct": 15, "price_pct": 100 }
    ],
    "stop_loss_pct": -50,
    "trailing_drawdown_pct": 25
  },
  "post_entry_watch": {
    "auto_sell_on_dev_sell": true,
    "auto_sell_on_lp_pull": true,
    "auto_sell_on_mint_change": true
  }
}
```

## Recommended workflow

1. Start with `dry_run: true` and let the bot record signal logs for 24 hours.
2. Tune the anti-rug thresholds based on your risk appetite.
3. Enable live trading with a small `trade_size_sol`.
4. Pair with the Whale Exit Detector and Dev Sell Alert for additional safety.

## Comparison with Trojan / BonkBot snipers

| Feature | Trojan / BonkBot | Anti-Rug Sniper |
|---|---|---|
| First-block execution | Yes | Yes (Jito bundle) |
| Anti-rug filter chain | Limited | Full chain (7+ signals) |
| First Minute Theory pause | No | Yes |
| Pool reserve floor check | No | Yes (configurable) |
| Auto-sell on dev sell | No | Yes |
| Auto-sell on LP pull | No | Yes |
| Auto-sell on mint authority change | No | Yes |
| Wallet model | Custodial | Non-custodial |
| Cost per trade | 0.5%-1% forever | Subscription |

## Risks & limitations

- Sniping is a high-variance activity. Even with all filters active, expect a meaningful share of losing trades.
- The filter chain is conservative by design; it will skip some legitimate launches.
- Jito bundle execution requires sufficient priority tip; under heavy congestion, tips may need to be raised.
- Pump.fun graduation patterns evolve; the First Minute Theory parameters may need re-tuning.

[Back to category](README.md) | [Architecture](../../ARCHITECTURE.md)
