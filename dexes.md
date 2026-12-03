# DEXs and AMM versions

ArbAI quotes only against venues it can model correctly: Uniswap, PancakeSwap, QuickSwap, SushiSwap, Curve, Balancer, Aerodrome, Camelot, Velodrome, Trader Joe, Pangolin, Biswap and Thena. Each venue is pinned to the chains it actually runs on.

| Venue | Chains | AMM versions |
|---|---|---|
| Uniswap | Ethereum, Polygon, Arbitrum, OP, Base, Avalanche | V3, V2 |
| PancakeSwap | BSC | V3, V2 |
| QuickSwap | Polygon | V3, V2 |
| SushiSwap | Ethereum, Arbitrum, OP, Base | V2 |
| Curve | Ethereum, Polygon | StableSwap |
| Balancer | Ethereum, Polygon, Arbitrum | Weighted |
| Aerodrome | Base | V2 (volatile, stable) |
| Camelot | Arbitrum | V3 |
| Velodrome | OP | V2 |
| Trader Joe | Avalanche | V2 (bins) |
| Pangolin | Avalanche | V2 |
| Biswap | BSC | V3, V2 |
| Thena | BSC | V3 |

## Slippage models

Each AMM version gets its own slippage model. V2 slides linearly with trade size against reserves. V3 slides per tick: almost flat inside a tick and violently across one, so the guard is checked against the next tick boundary, not the mid price. StableSwap is modelled as near-flat until the pool goes unbalanced. Trader Joe bins are modelled as a step function.

## Why the list is short

A venue is only added when its pool maths is confirmed against live reserves for 30 days. A DEX with an unusual curve and no public documentation would quote badly and the guard would be meaningless, so it stays off the list until someone models it.

## Requesting a venue

Send the venue, the chain and the factory address through contact. Adds are announced in the changelog.

**Q: Can I force an unsupported DEX?**

A: Not on the hosted platform. The SDK accepts any router address, but the slippage model falls back to V2 and can be wrong on concentrated liquidity.

**Q: Are routers audited?**

A: The venues listed are established protocols with public audits. ArbAI does not audit them and does not custody through them.

[Networks](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/networks/) — See each venue in the context of a chain.
