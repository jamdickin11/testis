# Liquidation bots

A liquidation bot watches a borrower's health factor. When it drops below 1.0, the bot repays part of the debt and receives collateral at a discount — 5–15% depending on the protocol. This is the most conventional of the four strategies and the one with the largest capital requirement.

## The mechanics

- The bot watches collateral value against debt for each open position on a lending market.
- Below the liquidation threshold, a call becomes valid.
- The bot repays up to the close factor (normally 50% of the debt).
- It receives collateral plus the protocol's liquidation bonus, minus a fee to the treasury.

## Discounts and close factors

| Protocol | Bonus | Close factor | Note |
|---|---|---|---|
| Aave V3 | 5–15% by asset | 50% | Bonus scales with collateral volatility |
| Compound V3 | 5–7.5% | 100% of one asset | Single-borrow-asset model |
| Venus (BSC) | 10% | 50% | Higher bonus, thicker BSC books |
| Euler V2 | 5–15% | 50–100% | Vault-specific |

## Why it is a gas race

Every liquidation is public at the moment the threshold is crossed, and several bots compute it within the same block. The winner is the highest bid that lands. Profit is fixed by the bonus, so a bot can afford to bid most of the bonus away and still win — which is what a competitive market does to margins.

## Capital

Unlike a flashloan route, a liquidation needs the debt asset up front. A flashloan can fund it (Aave supports liquidation with a flashloan), at the cost of a 5 bps fee and more gas. Either way the capital is committed for the duration of the call.

## Risks

- Gas race — you can win the computation and lose the block.
- Collateral risk — you receive a volatile asset, not cash.
- Oracle lag — a stale price can make a position look liquidatable when it is not.
- Bad debt — in a deep crash, seized collateral may be worth less than the repayment.

## Deep pages

- [Health factor: how to read it and when a call is valid](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/liquidation-bots/health-factor/)
- [Protocol differences that change the bot's behaviour](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/liquidation-bots/protocols/)

**Q: Who can liquidate?**

A: Anyone. There is no allow-list on Aave or Compound; a valid call from any address with the debt asset is accepted.

**Q: Is liquidation safe?**

A: No. It is bounded on the protocol side but the seized collateral is a volatile asset you then have to manage.

**Q: Can I set a health-factor alert without a bot?**

A: Yes. A watcher alerts at 1.2 and 1.1 without executing anything.

[Create a liquidation bot](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/#cross-slot) — Create a liquidation watcher in paper mode.
