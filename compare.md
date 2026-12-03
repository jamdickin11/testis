# Compare strategies

The four strategies differ most in where the money has to be and what happens when a hit fails. A flashloan route that fails costs nothing on-chain; a liquidation that fails costs gas and ties up capital.

|  | MEV sandwich | Flashloan arb | Liquidation | Agents |
|---|---|---|---|---|
| Capital needed | Inventory for both legs | Gas only | The debt asset | Gas plus ceiling |
| Loss when a hit fails | Opportunity only | RPC work only | Gas, capital locked | RPC work, unless a leg lands |
| Typical gas | 180k–260k | 320k–520k | 220k–400k | 250k–700k |
| Profit source | Victim slippage | Cross-venue spread | Protocol discount | Route spread |
| Skill floor | Low with presets | Low–medium | Medium | Low, but goals need care |
| Where it works best | High-flow, cheap gas | Cheap gas, real spreads | Deep lending books | Cheap gas, many venues |

## The two comparisons people ask for

- [Sandwich vs flashloan arbitrage](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/compare/sandwich-vs-flashloan/)
- [A managed platform vs a DIY bot](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/compare/managed-vs-diy-bot/)

## How to choose honestly

If you have little capital and cheap gas, flashloan arbitrage or agents. If you hold stables and want a fixed discount, liquidation. If you have infrastructure and can eat races, sandwiches. Most people should paper all four for a week before committing.

## What the comparison hides

- The outbid rate per pool — the same strategy on two pools is two different businesses.
- The RPC quality you have. Latency is worth more than any parameter.
- Your own discipline about the profit floor when gas spikes.

[Strategy hub](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/strategies/) — Open the strategy hub and pick one.
