---
title: "Solana Rug Scanner: 20+ On-Chain Risk Signals | EXECUTE"
description: "On-chain Solana rug scanner with 20+ risk signals: mint authority, freeze authority, holder concentration, LP lock, dev wallet history, mixer detection, mint abuse history."
keywords: solana rug scanner, rug check solana, on-chain risk score, mint authority check, lp lock validator, dev wallet rug history
---

# Rug Probability Scorer

On-chain risk score for any Solana token. Aggregates 20+ signals into a single 0-100 score plus a per-signal breakdown for explainability.

## Signals (non-exhaustive)

- Mint authority status
- Freeze authority status
- Update authority status
- Top-10 holder concentration
- Top-1 holder share
- Dev wallet funding chain (CEX hop count, mixer flag)
- Dev wallet rug history (other tokens this wallet launched and what happened)
- LP lock status across known lockers
- LP lock duration remaining
- Pool reserve floor
- Liquidity withdrawal events (count, recency)
- Sell pressure score (first N seconds / minutes)
- Holder velocity (in vs out)
- Volume / liquidity ratio
- Buy / sell ratio sustainability
- Insider allocation ratio
- Pre-mine signal
- Suspicious mint events
- Backdoor pattern in associated programs
- Compliance flags

## API

```js
import { scoreToken } from "execute-rug-scanner";

const result = await scoreToken({
  mint: "EXEmw1o8LBtiBcfsA9kiPzYSABhq7A6rxsRJXVb5mhV5",
  rpc: rpcManager,
});

// result.score: 0-100 (higher = safer)
// result.signals: per-signal breakdown
// result.recommendation: "safe" | "caution" | "danger"
```

## Use cases

- Pre-trade safety check before sniping.
- Filtering token feeds in analytics dashboards.
- Continuous monitoring of held positions; alert on score deterioration.
- Pre-launch self-check for project teams.

[Back to category](README.md)
