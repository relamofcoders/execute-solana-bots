# Contributing to EXECUTE Bots Docs

Thanks for considering a contribution. This repository is the public documentation index for the EXECUTE bot ecosystem.

## What we accept

- New per-bot documentation pages (`docs/<category>/<bot>.md`).
- Corrections and clarifications to existing pages.
- Architecture diagrams, configuration examples, and benchmarks.
- Translations of category index pages.

## What we don't accept here

- Source code for proprietary bots (the Smart RPC Manager, Gold Edition implementations, and the Tool Executor live in closed repos).
- Trading signals, alpha calls, or market predictions.
- Affiliate / referral spam.

## Page template

Every per-bot page must include the YAML frontmatter block for SEO:

```markdown
---
title: "<Bot Name>: <one-line value prop> | EXECUTE"
description: "<140-160 character description with primary keyword>"
keywords: <comma-separated keywords>
---

# <Bot Name>

## What it does

## Configuration

## Use cases

## Risks & limitations

[Back to category](README.md)
```

## Style

- No emojis in code, docs, or examples (project-wide preference).
- Plain ASCII tables for comparisons.
- Configuration examples as JSON code blocks.
- One concept per page; link out for related content.
- Don't oversell -- prefer accurate / dry / technical tone.

## PR checklist

- [ ] Page has SEO frontmatter
- [ ] Page is linked from its category README
- [ ] No emojis
- [ ] Configuration example is valid JSON
- [ ] Internal links use relative paths

## Reporting issues

Open an issue with a clear title (e.g. "Anti-Rug Sniper: configuration example missing tip_lamports"). Include reproduction steps where relevant.
