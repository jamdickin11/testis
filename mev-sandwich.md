# MEV sandwich bots

A sandwich bot buys immediately before a large pending swap and sells immediately after it. The victim's own price impact pays the bot. Profit is measured in basis points of the victim's trade, so gas and latency decide whether a hit is worth taking.

## The three transactions

- Front-run. The bot buys the base asset in the same pool, pushing the price up.
- Victim. The pending swap lands at the worse price — the slippage they signed for.
- Back-run. The bot sells at the raised price and keeps the difference, minus fees and gas.

All three are normally submitted as one bundle so they land in the same block and in that order. If any leg fails, the whole bundle reverts and nothing is spent.

## What decides a win

| Factor | Effect | Typical |
|---|---|---|
| Victim size | Sets the ceiling on extracted value | 0.5–3% of pool depth |
| Slippage tolerance | The victim's own limit; your ceiling | 10–50 bps |
| Your gas bid | Decides whether you beat other searchers | Median × 1.2–2.0 |
| Latency to block builder | The other half of the race | Sub-200 ms |
| Pool fee tier | A cost on both legs | 5–30 bps each leg |

## Gas maths

Two swaps against the victim's route cost 180k–260k gas on a simple pair. On Ethereum at 40 gwei that is 0.007–0.010 ETH, roughly $25–$35 at $3,400 ETH. A victim swapping $4,000 with 30 bps tolerance offers at most about $12 of extractable value, so the hit only works if the bid stays low. On BSC the same hit costs about $0.05, which is why sandwiching is viable at much smaller sizes there.

## The outbid rate is the real number

Sandwiches are public knowledge. For any given victim, several searchers compute the same opportunity. The winner is whoever bids highest and lands first. Over a week of paper running you will see the rate at which a bot would have been outbid — that rate, not the gross profit, is what to plan around.

## Setting one up

1. **Paper the pool** — Pick one pair with steady flow and run the bot in paper mode for a week. Export the ledger.
2. **Check the outbid rate** — If more than about half of the hits were outbid, the pool is too contested for your latency.
3. **Set the gas ceiling** — Start at chain median ×1.2. Raising it costs money on every hit, winning or not.
4. **Turn paper off with a profit floor** — A floor of $1.00 keeps the bot out of hits where gas eats the gain.

## Deep pages

- [How a sandwich executes, step by step](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/mev-sandwich/how-it-works/)
- [Bundles, private relays and why public mempool bots lose](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/mev-sandwich/bundles-and-relays/)
- [Protecting your own swaps from being sandwiched](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/mev-sandwich/sandwich-defense/)

## Common questions

**Q: Is sandwiching harmful?**

A: It removes value from the victim's swap, but the victim still gets the swap at a price inside the tolerance they set. It is not theft; it is a cost the victim already accepted.

**Q: Which pairs get sandwiched most?**

A: High-flow pairs with a wide slippage tolerance — mid-cap tokens on router aggregators. Stable pairs have tiny moves and rarely pay.

**Q: Can I sandwich my own swap?**

A: Yes, and it is often rational to. You pay your own gas but avoid a stranger taking the value.

**Q: Does ArbAI need a node?**

A: It needs a low-latency RPC for reads. Private bundle submission goes through the relay, not the node.

[Create a sandwich bot](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/#cross-slot) — Open the creator and set a sandwich bot in paper mode.
