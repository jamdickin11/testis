# Frequently asked questions

The questions that come up most, grouped. Short answers here; the linked page carries the detail.

## Cost and plans

**Q: Is the free plan really free?**

A: Yes, forever, with no card. It includes the creator, the feed, all seven chains read-only and unlimited paper bots.

**Q: What does Pro unlock?**

A: Live execution on three chains, the private relay, session keys and 10 live bots.

**Q: What is the Scale profit fee?**

A: 0.9% of realised profit, computed row by row from the ledger. It is not charged on simulated PnL.

**Q: Do I pay gas on top?**

A: Yes. Gas goes to the chain, not to ArbAI. The gas ceiling caps it per hit.

**Q: Can I change plan mid-month?**

A: Yes. An upgrade is prorated; a downgrade takes effect at the period end.

## Custody and safety

**Q: Does ArbAI hold my funds?**

A: No. Execution is from your own wallet and approvals are exact-amount by default.

**Q: Do you need my seed phrase?**

A: Never. Only a wallet connection.

**Q: What can a stolen device do?**

A: Start and stop bots and burn gas within your ceiling. It cannot move tokens out.

**Q: How do I revoke access?**

A: Revoke the session key and the approval from the wallet page, or let the key expire.

## Strategies

**Q: Which strategy should I start with?**

A: Flashloan arbitrage on a cheap chain — no capital, atomic failure. See the comparison.

**Q: Do I need capital?**

A: For flashloan arbitrage, only gas. Sandwiching needs inventory; liquidation needs the debt asset.

**Q: Are the demo numbers real?**

A: No — the feed is real, the PnL and MEV panels are simulated and labelled.

**Q: Can a bot run unattended?**

A: Yes, with a gas ceiling, profit floor and revert breaker set. Check the ledger weekly.

## Chains and venues

**Q: Which chains are supported?**

A: Seven EVM chains: Ethereum, BSC, Polygon, Arbitrum, OP, Base and Avalanche.

**Q: Why is a DEX missing?**

A: It is only added when its pool maths is confirmed for 30 days. See the venue list.

**Q: Are testnets supported?**

A: Sepolia and Base Sepolia in paper mode only.

**Q: Can a bot span chains?**

A: Not a single bot. An agent can route across chains, one bot per leg.

## Execution

**Q: What is paper mode?**

A: A replay of real blocks with no broadcast. It is the default for a new bot.

**Q: Why did my bot pause?**

A: The revert breaker tripped after five consecutive reverts. Resume it after checking the pool.

**Q: Why no hits at all?**

A: Usually a profit floor above the pool's value, or a gas ceiling under the chain median.

**Q: Can I export the ledger?**

A: Yes, as CSV from the bot page or the API.

## Billing and account

**Q: How do I pay?**

A: Crypto or a hosted checkout. No card is stored.

**Q: Can I get a refund?**

A: Within 14 days of first payment, once per account. See refunds.

**Q: Do you invoice?**

A: Scale can be invoiced monthly on request.

**Q: Can I delete my account?**

A: Yes, by request. Ledger rows are kept 24 months for tax.

## Technical

**Q: Is there an API?**

A: Yes, with scoped keys. Start at the docs.

**Q: Do you have an SDK?**

A: TypeScript only, and a strategy interface for agents.

**Q: What RPC do you use?**

A: A fallback chain of public endpoints, or yours on Pro and above.

**Q: What is the fee model on the API?**

A: Plan limits per key; read and write counted separately.

## Legal

**Q: Is ArbAI regulated?**

A: It is software, not a broker. See risk and legal.

**Q: Is there an entity?**

A: ArbAI Labs, a demo entity on an example domain.

**Q: Where are the terms?**

A: Here.

**Q: How do I report a copyright claim?**

A: Through DMCA.

[Contact](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/contact/) — Something not answered? Write to a named queue.
