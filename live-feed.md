# Reading the live feed without fooling yourself

The feed shows real swaps on the DEX you selected: pair, price, 24h volume and 24h transaction count, refreshed every 15 seconds from DexScreener's keyless API. It is a market snapshot, not a mempool.

## What each column means

| Column | Source | Read it as |
|---|---|---|
| DEX | Your selection | Which venue the row belongs to |
| Pair | DexScreener base/quote | The two tokens in the pool |
| Price | DexScreener priceUsd | Pool price in USD at snapshot time |
| Volume | DexScreener volume.h24 | Trailing 24h traded value |
| Txns | DexScreener txns.h24.total | Trailing 24h swap count, a rough activity gauge |

## What the feed cannot tell you

- It is not a mempool — a pending transaction does not appear here until it lands.
- It is a 15-second snapshot, so a sandwich target can be gone before the next refresh.
- It is aggregated per pair, so individual swaps are not tagged by wallet or size.
- It cannot price a route: the arb calculator does that against live pool state.

## Reading it usefully

Use volume and transaction count to rank pools by activity, then price direction to see whether the pair is trending. A pool with high transactions and a flat price is being arbed to efficiency already; a pool with high transactions and a drifting price still has room.

## Feeds that fail

DexScreener rate-limits and sometimes returns nulls. The feed keeps the last good rows and marks the source badge with the current venue so you can see when it went stale. If the API fails entirely the panel says so instead of inventing rows.

**Q: Does the feed need an API key?**

A: No. It uses DexScreener's public endpoints, which need no key and set no login.

**Q: Why 15 seconds and not real time?**

A: The public endpoint is cached and rate-limited. 15 seconds is inside the limit and still fast enough to rank pools.

**Q: Can I add my own pair?**

A: On Pro and above, a pair address can be pinned to a feed slot so a bot's target pool is always visible.

[Open the feed](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/#live-feed) — See the feed running next to the creator on the home page.
