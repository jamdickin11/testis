# Networks

Seven EVM chains, each with its own gas model, liquidity shape and lending markets. A bot is scoped to one chain; agents can score routes across chains but each hop executes where the liquidity is.

- [Ethereum](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/networks/ethereum/) — Deepest liquidity in DeFi, the most contested mempool, and the highest gas. Private bundle submission is the norm for sandwich and time-sensitive arbs.
- [BNB Smart Chain](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/networks/bsc/) — Cheap blocks, a large retail flow base and one dominant DEX. Sandwich profit per hit is smaller but gas cost is a fraction of Ethereum's.
- [Polygon PoS](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/networks/polygon/) — Sub-cent gas makes small-triangle arbitrage viable. Liquidation depth on Venus and Aave-v3-Polygon is concentrated in a handful of assets.
- [Arbitrum One](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/networks/arbitrum/) — Sequencer-ordered blocks compress the window for sandwiching, but the L1 data fee makes gas estimation a first-class concern.
- [OP Mainnet](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/networks/optimism/) — Same sequencer trade-off as Arbitrum with thinner books; cross-rollup arbitrage against Base is the more common route than intra-chain sandwiching.
- [Base](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/networks/base/) — Retail-heavy flow and a single dominant ve(3,3) DEX. Aerodrome's volatile pools produce wide spreads that arbitrage agents pick up quickly.
- [Avalanche C-Chain](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/networks/avalanche/) — Fast finality and cheap gas, with liquidity concentrated in AVAX and stablecoin pairs. Trader Joe's bin architecture changes how slippage is modelled.

## Gas is the strategy constraint

| Chain | Native | Units | Approx. native cost | Verdict |
|---|---|---|---|---|
| Ethereum | ETH | 180k–260k | 0.005–0.011 ETH | Only worth it above ~$200 extracted |
| BSC | BNB | 180k–260k | 0.00005–0.0001 BNB | Small hits are viable |
| Polygon PoS | POL | 180k–260k | 0.01–0.03 POL | Small hits are viable |
| Arbitrum One | ETH | 180k–260k | 0.0002–0.0006 ETH incl. L1 fee | L1 data fee dominates |
| OP Mainnet | ETH | 180k–260k | 0.0002–0.0006 ETH incl. L1 fee | Same as Arbitrum |
| Base | ETH | 180k–260k | 0.0002–0.0006 ETH incl. L1 fee | Cheap, competitive |
| Avalanche C | AVAX | 180k–260k | 0.005–0.02 AVAX | Mid-range |

## Chain selection in practice

Start where gas is cheap and competition is thinner: BSC, Polygon or Base. Move to Ethereum when a hit is large enough to carry $20–$60 of gas. Avoid sandwiching on the rollups until you understand the L1 data fee, because it is priced on calldata size, not on compute.

**Q: Can a bot switch chains automatically?**

A: A single bot cannot — nonce and gas accounting would collide. An agent can route across chains with one bot per leg.

**Q: Are testnets supported?**

A: Sepolia and Base Sepolia are available in paper mode only.

[Start with Ethereum](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/networks/ethereum/) — Pick a chain and read its liquidity notes.
