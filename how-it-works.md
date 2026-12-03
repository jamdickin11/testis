# How it works

Five stages, and the second one is the one people skip. Paper, then simulate, then execute — a bot that never ran a paper week is a bot flying on confidence.

1. **Connect a wallet** — Read-only at first. Address and chain only; no signature or allowance yet.
2. **Configure the bot** — Chain, DEX, AMM, strategy, gas ceiling, slippage guard. Paper mode is on by default.
3. **Paper it** — Real blocks, no broadcast. The ledger fills with attempts, reverts and outbids.
4. **Simulate a window** — Replay 2,000 blocks and read the ratios. This is the decision point.
5. **Execute with guards** — Paper off, profit floor set. The bot runs within its ceiling and breaker.

## The pipeline under a landed hit

- Candidate detection — a victim above the size threshold, or a spread above the floor.
- Route quote — pool state at the latest block, slippage from the AMM's model.
- Cost check — gas at the live price, fees on both legs, loan fee.
- Guard check — ceiling, slippage, value.
- Submission — plain transaction or a bundle to a relay.
- Ledger row — landed, outbid or reverted, with the cost.

## Where a hit fails

Most fail before submission: the cost check kills them. Of those submitted, some are outbid and some revert at execution when the pool moved. The ledger separates the three so the ratios stay meaningful.

## Accounting

Every row carries gross, gas and net. Scale's fee is computed from the net of landed rows only.

## What the guards protect

| Guard | Protects against |
|---|---|
| Gas ceiling | Bidding above what a hit is worth |
| Slippage guard | Filling a leg at a worse price than modelled |
| Profit floor | Waiting gas on trivial victims |
| Revert breaker | Burning RPC after a regime change |
| Route allow-list | Quoting a pool you have not vetted |

[Paper mode](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/guides/run-your-first-paper-bot/) — Start with the paper-mode guide.
