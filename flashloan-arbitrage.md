# Flashloan arbitrage bots

A flashloan arbitrage bot borrows a large amount inside one transaction, buys on a cheap venue, sells on a dear one, repays the loan plus fee, and keeps the difference. If the route is not profitable at execution, the transaction reverts and no debt is taken on.

## Why it is the lowest-risk strategy on paper

- No collateral — the loan is repaid inside the same transaction or it never existed.
- Atomic — a bad route reverts instead of leaving you long.
- Size is limited by the pool, not by your balance.
- Profit and loss are both bounded by the transaction.

## Where the risk actually sits

| Risk | Mechanism | Mitigation |
|---|---|---|
| Loan fee | 0.05–0.09% on most sources | Model it in the route, never assume zero |
| Gas on revert | Rejected routes are still simulated on RPC | Profit floor and a revert breaker |
| Slippage on exit | The second leg moves against you | Slippage guard, exit-first sizing |
| Sandwich on the exit | A searcher front-runs your sell | Private relay for large routes |
| Router bug | Approval or callback error | Exact-amount approvals, audited routers |

## Route maths

A route is profitable when the sell price exceeds the buy price by more than the loan fee, the pool fees on both legs, the gas and the slippage. The bot solves for size where marginal profit equals marginal cost — usually well under the pool's maximum, because slippage grows faster than price advantage.

## Gas bands

A three-hop route costs 320k–520k gas: three swaps plus the loan open and close. At 40 gwei on Ethereum that is $40–$65, so a route must clear roughly $90 gross before it is worth taking. On Polygon or Base the same route is under $2, which is why small triangles are viable there and not on Ethereum.

## Setting one up safely

1. **Pick a triangle** — Three tokens, two or three venues, all with real depth. The bot scores the triangle continuously.
2. **Model the fee** — Set the loan source and its fee in the bot. Do not leave it at zero — the route will look profitable when it is not.
3. **Paper for two weeks** — Watch which routes land and which revert. Export the ledger and check the ratio.
4. **Go live with a floor** — A profit floor above gas plus fees. Raise it when gas spikes.

## Deep pages

- [Loan sources compared: Aave, Balancer, Uniswap, dYdX](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/flashloan-arbitrage/loan-sources/)
- [Atomic revert: why a failed route costs nothing on-chain](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/flashloan-arbitrage/atomic-revert/)

**Q: Do I need capital?**

A: Only gas. The loan is the trading capital and it is never held.

**Q: What is the largest loan?**

A: Whatever the source pool holds and the route can absorb. Most routes size to a fraction of pool depth because slippage limits returns.

**Q: Is flashloan arbitrage still profitable?**

A: In competitive pairs, less so every year. It survives on cross-venue inefficiency, new pools and cheap-gas chains, and it disappears when bots converge on a route.

**Q: Can a flashloan be sandwiched?**

A: Yes, on the exit leg. That is the main way a flashloan bot loses money it did not plan to lose.

[Create an arb bot](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/#cross-slot) — Create an arbitrage bot and paper a triangle.
