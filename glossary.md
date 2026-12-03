# Glossary

One definition per term, in the sense this site means it. If a term is used loosely elsewhere, the strict meaning is the one applied in the docs and the bot creator.

## Trading and MEV

- **MEV**: Maximal extractable value: profit available to whoever controls transaction ordering in a block.
- **Front-run**: A transaction placed before a known pending transaction to move the price it will pay.
- **Back-run**: A transaction placed immediately after a known one to capture the price it moved.
- **Sandwich**: A front-run and a back-run around the same victim swap, capturing the slippage the victim would have paid.
- **Victim**: The transaction being front-run. The sandwich trades against it, not alongside it.
- **Bundle**: An ordered group of transactions submitted together so they land in the same block, all or nothing.
- **Searcher**: The operator that builds bundles. ArbAI users are searchers, competing on latency and bid.
- **Relay**: A service that forwards bundles straight to block builders, skipping the public mempool.
- **Revert**: A transaction that fails after execution and costs gas while changing no state.

## Arbitrage and lending

| Term | Meaning |
|---|---|
| Arbitrage | Buying on one venue and selling on another for a price difference. |
| Triangle | A three-leg route (A→B→A) that returns to the start asset. |
| Flashloan | An uncollateralised loan inside one transaction, repaid before it ends or the whole call reverts. |
| Liquidation | Closing an under-collateralised borrowing position for a protocol bonus. |
| Health factor | Collateral value ÷ debt value, weighted by liquidation thresholds. Below 1 the position is liquidatable. |
| Close factor | The share of a borrower's debt one liquidation call may repay. |
| Bonus | The protocol-set reward paid to a liquidator, taken from the seized collateral. |
| Bad debt | Debt left uncovered after a liquidation in a deep price gap. |
| Slippage | The difference between expected and executed price on a swap. |
| Price impact | How far your own order moves the pool price. |

## Gas and units

- **Gas**: The unit of computational work. Price × units = what you pay.
- **Gas ceiling**: The maximum gas price a bot will pay for a hit; above it, it skips.
- **Gwei**: A billionth of the native token; the usual gas-price unit.
- **bps**: Basis points: one hundredth of a percent. 100 bps = 1%.
- **Profit floor**: The minimum net (after gas) a bot accepts before it fires.
- **Outbid rate**: How often another searcher won the same victim. Lower is better.

## Platform terms

- **Paper mode**: Replays real blocks, records intended actions, broadcasts nothing.
- **Session key**: A scoped signing key the browser holds so the wallet need not approve every hit.
- **Non-custody**: Funds stay in your wallet; ArbAI never holds them.
- **Agent**: A goal-driven loop that searches, scores and executes candidate routes.
- **Ledger**: The per-bot record of every row, paper or live, exportable as CSV.

> Strict meanings matter. A bot configured against a loose meaning of "profit" will fire on gross and eat the gas.

[Docs glossary](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/docs/glossary/) — See the terms used in context in the developer docs.
