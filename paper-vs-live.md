# Paper vs live

Paper mode is not a demo toy: it replays real blocks and records what the bot would have done. Live mode signs and submits. The difference is in what each can and cannot measure.

|  | Paper | Live |
|---|---|---|
| Broadcast | None | Signed and submitted |
| Data | Real blocks, replayed | Real blocks, current |
| Measures | Detection, quoting, guard behaviour, outbid rate | Everything, plus landing and gas paid |
| Misses | MEV on your own submission, relay inclusion, real latency | — |
| Cost | Zero | Gas on landed hits |
| Reversible | Always | No — landed transactions are final |

## What paper cannot tell you

- Whether you win the race against a real searcher on the same victim.
- Whether the relay includes your bid.
- How your own RPC latency behaves under load.
- What a landed transaction costs when gas spikes mid-block.

## When the switch is justified

- A week of paper with a positive net.
- Outbid rate under 50% on a sandwich bot, or a route that lands at a reasonable rate.
- Net at least twice gas on the landed rows.
- A profit floor above gas plus fees, and a ceiling you can afford.

## Going back

Paper can be turned back on at any time; a live bot keeps its ledger and continues in paper on the next block. The ledger marks which rows were live.

> Paper is the default for a reason. Every new bot starts in paper mode. The switch is one field and it is the only irreversible one.

[Paper guide](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/guides/run-your-first-paper-bot/) — Run the first-week procedure.
