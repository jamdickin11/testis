# Changelog

Dated record of what changed. Newest first. Anything that alters a default or a guard is called out because it changes live bot behaviour.

- **2026-12-03**: Site rebuilt: 5 missing legal pages, 7 chain pages, guides, docs, machine files, sitemap index, search, mobile menu.
- **2026-11-30**: Relay failover and queue replay. Guard default for slippage lowered to 30 bps on new bots.
- **2026-11-22**: Agent route scorer now scores cross-chain hops; Scale only.
- **2026-11-18**: Feed back-off raised to 15 s after rate-limit incidents.
- **2026-11-12**: Session-key support, per-wallet approval switch, CSV ledger export.
- **2026-10-29**: Avalanche C-Chain added; Trader Joe V2 slippage model.
- **2026-10-14**: Revert breaker default 5, exposed per bot.

## How to read a changelog entry

Guard and default changes are marked; a default change applies to new bots only unless it says otherwise. API entries carry the version. Anything marked breaking gets 30 days before removal.

> Defaults change behaviour. If you tuned a guard, pin it before a default changes — pinned values are never overwritten.

## Subscribing

The changelog also exists as plain text at /changelog.md for feeds and for agents that diff pages.

[Status](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/status/) — Check current component state.
