# Choose a strategy, then let the bot watch the chain

ArbAI runs four kinds of bot against the same live feed: MEV sandwich, flashloan arbitrage, liquidation and autonomous arbitrage agents. Each one has a different capital profile, a different gas profile and a different failure mode. Pick the one you can actually fund and babysit.

Every strategy below has a full guide, a risk section and a gas table. The short version is in the comparison: sandwiches need speed, flashloans need a route, liquidations need a health factor and agents need a goal.

- [MEV sandwich](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/mev-sandwich/) — Front-run and back-run a large pending swap. Highest competition, fastest infrastructure, profit per hit measured in basis points.
- [Flashloan arbitrage](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/flashloan-arbitrage/) — Borrow inside one transaction, buy low, sell high, repay. No collateral; a bad route simply reverts.
- [Liquidation bots](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/liquidation-bots/) — Watch Aave, Compound and Venus health factors and close positions the block they cross the threshold.
- [Autonomous agents](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/arbitrage-agents/) — Goal-driven agents that score triangular and cross-chain routes, then execute the best net of gas.

## How the four compare

| Strategy | Capital | Risk | Gas per hit | Skill floor |
|---|---|---|---|---|
| MEV sandwich | Medium — inventory for both legs | Medium, outbid often | 180k–260k | Low, presets do the work |
| Flashloan arbitrage | Low — loan is uncollateralized | Low, atomic revert | 320k–520k | Low–medium, route choice matters |
| Liquidation | High — repay the debt yourself | Low, fixed discount | 220k–400k | Medium, protocol parameters |
| Arbitrage agents | Low–medium | Low per trade, medium in aggregate | 250k–700k | Low, goal prompts |

## Same controls for every strategy

Whichever strategy you pick, the bot creator asks for the same six things: chain, DEX, AMM version, strategy, gas ceiling and slippage guard. That keeps the mental model small and means a bot you learn on one chain transfers to another without relearning the dashboard.

- Gas ceiling in gwei — the bot never bids above it.
- Slippage guard in basis points — a sandwich or arb that would eat more than this is skipped.
- Route allow-list — restrict a bot to pairs you have vetted.
- Pause on N reverts — the bot parks itself instead of burning RPC quota.
- Paper mode — run a live strategy with zero broadcast for a week first.
- Profit floor in USD — ignore opportunities below the point where gas wins.

## Which strategy fits you

Pick liquidation if you hold stablecoins and want a fixed discount on seized collateral. Pick flashloan arbitrage if you want to start with almost no capital and accept that most routes fail. Pick sandwiches if you already run low-latency infrastructure and can afford to lose races. Pick agents if you would rather describe an outcome than tune three parameters.

> Simulated first, always. Every number in the dashboard demo is simulated. Real execution needs Pro or Scale, your own wallet, and your own gas budget.

## Common questions

**Q: Can one wallet run several strategies at once?**

A: Yes. Bots are independent: each has its own gas ceiling, slippage guard and pause rule, and their profits and gas are accounted separately. Scale lifts the bot count cap.

**Q: Do strategies share liquidity?**

A: No. Each bot trades the pools you give it. Two bots on the same pool can bid against each other; the simulator shows the overlap before you launch.

**Q: Is any strategy risk-free?**

A: None of them. Flashloan arbitrage is the closest to a bounded loss — a failed route reverts — but gas on the failed attempt is still spent off-chain, and a sandwich can be outbid for the same reason.

[Compare strategies](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/compare/) — Open the comparison table and line the strategies up side by side.
