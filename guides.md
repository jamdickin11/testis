# Field guides for real deployments

Eight guides in the order you need them: paper a bot, read its ledger, set a ceiling, pick a pool, approve safely, move chains, get a private RPC, audit a route. Each one is a procedure, not an essay.

- [Run your first paper bot](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/guides/run-your-first-paper-bot/) — Paper mode replays real blocks so you see every hit, every revert and every outbid before any gas is spent. The complete first-week procedure.
- [Read a bot ledger honestly](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/guides/read-a-bot-ledger/) — Attempts, landed, outbid, reverted, gross, gas, net and drawdown. Which ratios matter, which are noise, and the two that decide whether a bot stays on.
- [Set a gas ceiling](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/guides/set-a-gas-ceiling/) — The gas ceiling is the hardest guard on a bot. How to derive it from the chain's median, the value at stake and the outbid rate — per chain, with numbers.
- [Choose a pool worth running](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/guides/choose-a-pool/) — Depth, flow, fee tier, tolerance distribution and competition. The five pool tests, and why a deep pool is usually a bad pool for a new bot.
- [Approve a token safely](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/guides/approve-a-token-safely/) — Exact-amount approvals, allowance reuse, revocation and the wallet switches that control it. Why an infinite approval is a standing risk.
- [Move a bot between chains](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/guides/move-a-bot-between-chains/) — Export, review, adjust and re-paper. The fields that do not transfer, the ones that silently break, and the safe sequence.
- [Use a private RPC](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/guides/use-a-private-rpc/) — Why public RPC is the first thing a serious bot outgrows, what a private endpoint buys, and the two ways it fails.
- [Audit a route](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/guides/audit-a-route/) — Depth on both venues, fee tiers, loan fee, gas, slippage at size and the block the quote came from. Seven checks that catch a route a bot thinks is profitable.

## Reading order

A new bot should follow the order above exactly. The ledger guide matters before the gas guide, because a bot with a bad pool cannot be fixed by a better ceiling.

## What none of them fix

- A dead pool.
- Your own latency to a builder.
- A wallet with no gas.

[Paper mode](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/guides/run-your-first-paper-bot/) — Start with the paper-mode guide and a cheap chain.
