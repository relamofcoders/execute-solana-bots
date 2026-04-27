---
title: "Solana KOL Tracker: Real-Time KOL On-Chain Attribution | EXECUTE"
description: "Real-time Solana KOL tracker with wallet-to-Twitter mapping, fake engagement detector, campaign ROI analyzer, and on-chain attribution from KOL post to buy."
keywords: kol tracker solana, kol alpha sniper, wallet twitter mapper, fake engagement detector, kol roi crypto, on-chain attribution
---

# KOL Performance Tracker

Track crypto KOLs (Key Opinion Leaders) with real on-chain attribution. Maps Twitter / X handles to Solana wallets, watches for buys after posts, and reports campaign ROI from impressions through to actual on-chain action.

## What it tracks

- Mapped wallets per KOL (multi-wallet support).
- Buys / sells made by each KOL across all tokens.
- Buys made by KOL followers within configurable post-shill windows.
- ROI per campaign / per KOL post.
- Fake-engagement score (bot followers, RT-pod patterns).

## Use cases

- Project teams: which KOLs deliver real on-chain conversions, not just impressions.
- Traders: KOL Alpha Sniper (Gold Edition) auto-buys when a tracked KOL buys.
- Investors: filter shill noise from real high-conviction posts.

## Configuration

```json
{
  "kols": [
    { "handle": "@example", "wallets": ["<addr1>", "<addr2>"] }
  ],
  "post_shill_window_minutes": 60,
  "min_kol_buy_size_sol": 0.5,
  "alerts": {
    "telegram_bot_token": "env:TELEGRAM_BOT_TOKEN",
    "channel_id": "@yourchannel"
  }
}
```

[Back to category](README.md)
