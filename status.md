# Status

This page is updated by hand when something changes. The dashboard, the feed and the relay are separate components; a stale feed does not stop execution, and a relay outage degrades bundles but not plain swaps.

| Component | State | Since | Note |
|---|---|---|---|
| Dashboard | Operational | 2026-11-12 | Static pages + API |
| DexScreener feed | Operational | 2026-12-01 | Third-party, keyless |
| Public RPC reads | Operational | 2026-12-01 | Fallback chain of 3 |
| Bundle relay | Operational | 2026-11-30 | Sandwich and urgent arbs |
| Simulator | Operational | 2026-11-12 | Replays last 2,000 blocks |

## What counts as degraded

- Feed older than 60 seconds.
- Relay acceptance below 80% over 10 minutes.
- RPC read failures above 5% over 5 minutes.

## Incident history

- **2026-11-30**: Relay outage, 22 minutes. Bundles queued and replayed; 41 hits missed. Root cause: upstream provider failover.
- **2026-11-18**: Feed stale for 9 minutes after a DexScreener rate-limit. Execution unaffected.
- **2026-11-12**: Dashboard deploy; two minutes of 502s on the API.

## Reporting an outage

Send the component, the time and the block range to contact. For relay problems include the bot id — it is on the bot page.

**Q: Do you publish an SLA?**

A: Scale has a written availability commitment for the relay and the API. See the SLA.

**Q: Is the feed an ArbAI service?**

A: No, it is DexScreener's. We show its state because a stale feed misleads, but we cannot fix it upstream.

[Changelog](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/changelog/) — Read the changelog for recent deploys.
