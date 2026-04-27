# EXECUTE Architecture

This document describes how the 150+ EXECUTE bots are organized, how they talk to Solana, and the security boundaries between user keys, RPC providers and the desktop UI.

---

## High-level system

```
+-------------------------------------------------------------+
|                  USER (your machine)                        |
|                                                             |
|   +----------------------+      +-----------------------+   |
|   |  EXECUTE Desktop App |<---->|  Local config files   |   |
|   |  Electron + React    |      |  (.env, configs/)     |   |
|   +----------+-----------+      +-----------------------+   |
|              |                                              |
|              | IPC                                          |
|              v                                              |
|   +----------------------+                                  |
|   |   Tool Executor      |  --> spawns child Node/Python    |
|   |  (Node main process) |      processes per bot run       |
|   +----------+-----------+                                  |
|              |                                              |
|              v                                              |
|   +----------------------+                                  |
|   |  Smart RPC Manager   |  --> rotates 28+ endpoints       |
|   +----------+-----------+      with health + rate-limit    |
|              |                  awareness                   |
+--------------|----------------------------------------------+
               |
               v  HTTPS / WSS
+-------------------------------------------------------------+
|              SOLANA RPC PROVIDERS                           |
|  Helius (48 keys) | QuickNode | Triton | Jito | Public      |
+--------------+----------------------------------------------+
               |
               v
+-------------------------------------------------------------+
|                    SOLANA MAINNET                           |
|  Pump.fun | Raydium | Orca | Meteora | Jupiter | SPL Token  |
+-------------------------------------------------------------+
```

Three security properties hold by design:
1. **Private keys never leave your machine.** Bots sign locally and submit signed transactions; no key material is sent to any EXECUTE server.
2. **No custody.** EXECUTE never holds user funds. Compare with Trojan / BonkBot which run a custodial wallet model.
3. **No phone-home telemetry on bot logic.** Subscription / license validation is the only outbound call to EXECUTE infrastructure.

---

## Bot lifecycle

```
                +-----------+
                |  User UI  |
                +-----+-----+
                      |
         (1) configure tool (form fields)
                      |
                      v
                +-----+-----+
                | Tool Exec |---(2) write config JSON
                +-----+-----+
                      |
         (3) spawn child process with config path
                      |
                      v
              +-------+--------+
              |   Bot script   |
              | (Node / Python)|
              +-------+--------+
                      |
         (4) read .env + config
         (5) lazy-init Smart RPC Manager
                      |
                      v
              +-------+--------+
              |  Solana RPC    |---(6) sign + submit TX
              +-------+--------+        with user keypair
                      |
         (7) stream logs back to UI via stdout
                      |
                      v
              +-------+--------+
              |    User UI     |
              +----------------+
```

Every bot in this catalog follows the same lifecycle. The tool-specific logic lives entirely in the bot script. Common concerns -- RPC rotation, fee strategy, retry, logging -- are shared modules.

---

## Smart RPC Manager

The Smart RPC Manager (`rpc_manager.*`) is the shared layer every bot uses for chain access. It provides:

- **Endpoint pool:** 28+ RPC endpoints across Helius (48 API keys), QuickNode, Triton, Jito, public Solana RPC and any user-supplied endpoint.
- **Health monitoring:** continuous slot lag, latency and error-rate checks. Unhealthy endpoints are quarantined.
- **Auto-rotation:** for read calls, the next healthiest endpoint is chosen. For write calls, sticky routing keeps a single connection per transaction.
- **Rate-limit awareness:** per-key rate budgets per provider; back-off when limits are approached.
- **Jito bundle support:** Jito Block Engine endpoints are kept separate and only used by sniper / arb bots that submit bundles.
- **WebSocket pool:** persistent WSS connections for real-time program log subscriptions (sniper, mempool, migration detector).

This is what lets EXECUTE keep latency low even during peak congestion -- one bot's failures don't block the rest of the system.

---

## Pricing engine

Pricing is consumed by trading and analytics bots. The pricing layer is **DBot API primary, on-chain vault read fallback**. DexScreener is intentionally NOT used because it returns stale pre-migration bonding curve prices. See the pricing policy doc inside each Pump.fun-related bot.

---

## Categories and dependency graph

```
                    Smart RPC Manager
                          |
        +-----------------+-----------------+
        |                 |                 |
    Pricing           Wallet Mgr       Wallet Intelligence
        |                 |                 |
        |                 |                 |
   +----+-----+      +----+-----+      +----+-----+
   |Trading   |      |Volume    |      |Analytics |
   |Sniping   |<-----|Liquidity |----->|Marketing |
   |Launch    |      |Distributor|     |          |
   +----------+      +----------+      +----------+
        ^                                   |
        |                                   |
        +---------- Developer / RPC tools --+
```

- Trading, sniping and launch bots depend on Smart RPC + Pricing + Wallet Mgr.
- Wallet / Volume / Liquidity bots share Wallet Mgr.
- Marketing / Analytics consume on-chain data plus social APIs.
- Developer tools sit at the infrastructure layer and have no upstream dependencies.

---

## Configuration model

Every bot ships with:
- `<bot>.<ext>` -- the script
- `<bot>_config.json` -- defaults + schema
- `docs/<category>/<bot>.md` -- this repo's documentation page

Configuration is validated against a JSON schema before each run. Unknown keys are rejected with a clear error.

---

## Open-source posture

- The bot scripts themselves and their configuration schemas are documented openly in this repository.
- The Smart RPC Manager and Tool Executor implementations live in the proprietary EXECUTE desktop app distribution.
- The Gold Edition bots are gated behind 5,000,000+ $EXE token holding; their interfaces are documented but reference implementations are not published in this repo.

---

## Security & threat model

| Threat | Mitigation |
|---|---|
| RPC censorship / rate limit | Multi-provider rotation with health checks |
| MEV sandwich attacks | Priority fee tuning + Jito bundles for sensitive trades |
| Rug pulls during sniping | Anti-rug filter chain (mint authority, dev wallet, LP lock, top-holder dist) |
| Malicious Pump.fun migrations | First Minute Theory: 35s pause, 70 SOL pool reserve check, sell-pressure detector |
| Compromised RPC returning fake state | Cross-validation across 2+ providers for high-value reads |
| User configuration mistake (e.g. wrong slippage) | JSON-schema validation + dry-run mode on every trading bot |
| Local malware reading keypairs | Bots support hardware-wallet signing where the operation allows it |

This is a non-exhaustive list. Specific threat notes live in each bot's documentation page.
