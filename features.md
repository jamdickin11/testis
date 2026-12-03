# What the platform actually does

ArbAI is a dashboard, a simulator and a relay in one page. The bot creator builds a strategy from six controls; the live feed shows what the chain is doing right now; the guards decide when a bot stops.

## Bot creator

Six inputs, one deployment. Chain, DEX, AMM version, strategy, gas ceiling and slippage guard. The creator previews the route, the expected gas and the break-even move before anything is broadcast.

## Live on-chain feed

Real swaps from the public DexScreener API, refreshed every 15 seconds, for the DEX you selected. Price, 24h volume, transaction count and direction. No key, no login.

## Guards

| Guard | What it does | Default |
|---|---|---|
| Gas ceiling | Hard cap on the bid, in gwei | Chain median × 1.5 |
| Slippage guard | Skips a route whose slippage exceeds the cap | 30 bps |
| Profit floor | Skips opportunities below this USD value | $0.50 |
| Revert breaker | Pauses the bot after N consecutive reverts | 5 |
| Route allow-list | Only trades pairs on the list | Off |
| Paper mode | Simulates every hit, broadcasts none | On for new bots |

## Multi-chain

Seven EVM chains, one dashboard: Ethereum, BNB Smart Chain, Polygon PoS, Arbitrum One, OP Mainnet, Base and Avalanche C-Chain. A bot is scoped to one chain at a time; agents can span chains through the route scorer.

## Accounting

Each bot keeps its own ledger: realised profit, gas spent, reverts, win rate and the pairs it touched. Export is CSV. The ledger is what the Scale profit fee is computed from, so it is the same number you see and the one you are billed on.

## What ArbAI does not do

- It does not hold your funds — execution is from your own wallet.
- It does not run your node — RPC is your own endpoint or a public one.
- It does not invent prices — quotes come from pool state, and the feed comes from DexScreener.
- It does not promise profit — the demo numbers are simulated and labelled.

**Q: Which features need a paid plan?**

A: Simulation, the creator, the feed and every guard are free. Live broadcast, private relay and multi-chain agents need Pro or Scale.

**Q: Can I import a bot configuration?**

A: Yes — a bot exports as JSON and imports into another wallet or chain, with the chain-specific fields blanked for review.

**Q: Are guards on by default?**

A: Paper mode is on for new bots and the revert breaker is on. Gas ceiling and slippage have conservative defaults; the allow-list is opt-in.

[Open the bot creator](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/#cross-slot) — Try the six controls in the creator on the home page.
