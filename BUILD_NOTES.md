# Repo Build Notes (internal -- not for public push)

## What this repo is

`execute-bots-docs` -- the public open-source documentation index for every bot in the EXECUTE platform. Designed to rank in Google for high-intent Solana trading queries (`solana trading bot`, `pump.fun sniper`, `solana grid bot`, `kol tracker`, `rug scanner solana`, etc.) and become the canonical reference everyone links to.

## Why a separate public repo

1. **SEO juice via GitHub.** GitHub repos rank well on Google for technical / dev queries. Star count + fork count + commit activity are positive signals.
2. **Trust signal.** "These guys document 150+ bots openly" beats "trust us, we have lots of features."
3. **Decouples docs from product code.** No risk of leaking proprietary bot internals.
4. **Community contributions.** Translators and tutorial writers can PR without touching the main monorepo.

## Current state (April 26, 2026)

Built locally at `e:\updates_new_folders\02_EXECUTE\execute-bots-docs\`. **Not yet pushed to GitHub.**

```
execute-bots-docs/
  README.md                           Polished SEO homepage
  ARCHITECTURE.md                     System diagram + threat model
  CONTRIBUTING.md                     PR rules + page template
  LICENSE                             MIT
  .gitignore
  .github/
    dependabot.yml
    mlc-config.json                   Markdown link checker config
    workflows/lint.yml                Markdown lint + link check on PRs
  docs/
    trading/README.md                 43 bots, full table + flagship pages
      grid-trading.md                 (flagship)
      dca-automation.md               (flagship)
    sniping/README.md                 9 bots
      anti-rug-sniper.md              (flagship -- big SEO target)
    wallet-volume/README.md           27 bots
      multi-wallet-manager.md         (flagship)
    launch/README.md                  23 bots
    marketing/README.md               38 bots
      kol-performance-tracker.md      (flagship)
    analytics/README.md               21 bots
      rug-probability-scorer.md       (flagship -- big SEO target)
    developer/README.md               28 bots
    dex/README.md                     7 bots
    gold-edition/README.md            8 premium bots (5M+ EXE gated)
```

**Stats:**
- 12 polished public pages
- ~6 flagship per-bot pages with deep content (the SEO targets)
- Frontmatter + keywords on every page
- Comparison tables vs Trojan / BonkBot / GMGN / Photon (good for "X alternative" queries)

## What's still stub

The 130+ remaining per-bot pages are listed in their category README tables but don't yet have individual pages. Two options:

**Option A -- Lazy expansion (recommended):** ship as-is. Each category README links to per-bot pages with anchor links to richer content within the README. Add full per-bot pages as users / search engines actually demand them. Quality > quantity for Google.

**Option B -- Bulk generation:** auto-generate stubs from `tool-descriptions.ts` after running the merge audit (TIER 2 #2). Risk: 100+ thin pages can hurt SEO ("doorway pages" penalty). NOT recommended.

## SEO checklist (still TODO before going public)

- [ ] Decide repo owner: `execute-labs` org on GitHub vs personal.
- [ ] Push to `https://github.com/execute-labs/execute-bots-docs` (suggested).
- [ ] Add repo description: "Open documentation for 150+ Solana trading, sniping, launch, analytics and marketing bots. Pump.fun, Raydium, Orca, Meteora, Jupiter."
- [ ] Add repo topics: `solana`, `trading-bot`, `pump-fun`, `sniper`, `raydium`, `orca`, `meteora`, `defi`, `crypto-trading`, `solana-tools`.
- [ ] Pin the repo on the org profile.
- [ ] Add link to repo from `execute.buzz` footer + dedicated docs landing page.
- [ ] Submit to GitHub awesome-lists (`awesome-solana`, `awesome-defi`, `awesome-trading-bots`).
- [ ] Cross-link from GitBook (`docs/gitbook/`) -- "Open documentation index on GitHub: ..."
- [ ] Submit sitemap to Google Search Console.

## Outbound linking strategy

To rank well, the repo needs inbound links. Plan:
- Pin tweets linking to the repo from `@executebuzz`.
- Telegram channel pin.
- BitcoinTalk ANN thread mention.
- Cross-post on r/solana, r/CryptoCurrency, r/algotrading (be careful with rules).
- Dev.to / Hashnode articles linking to specific bot pages.

## Maintenance

- Each new bot ships with a PR to this repo (page + entry in category README).
- The lint workflow catches broken markdown and dead links.
- Dependabot keeps the link-check action up to date.

## Related work

- The full unified tool catalog (with merge candidates and dead-weight list) lives in `02_EXECUTE/TOOL_MERGE_AUDIT_APR26.md`.
- The website's tool descriptions source-of-truth is `website/client/src/data/tool-descriptions.ts`.
- The desktop app executor map is `desktop-app/src/main/tool-executor.ts`.

When the merge audit is approved by the user and the canonical tool list is finalized, this repo's category READMEs and flagship pages should be aligned with that final list before public push.
