# Risk disclosure

Last updated 2026-12-03.

A bot is software trading volatile assets with real money. Every strategy below can lose, and some of the losses are not bounded the way marketing implies.

> Not advice. Nothing on this site is investment, tax or legal advice. Paper results do not predict live results.

## Market risk

Prices move against every strategy. A sandwich that lands can still lose if the exit is front-run. An arb route that lands can lose if the second leg fills below the quote. A liquidation can seize collateral worth less than the repayment in a crash.

## Gas risk

Gas is spent on landed hits and, on some chains, on simulation. Spikes can turn a profitable hour into a losing one. A gas ceiling limits the bid but not the number of attempts.

## Competition risk

MEV is a race. For any victim or spread there are other bots computing it in the same block. You can be outbid consistently and never know why if you do not read the outbid rate.

## Smart-contract risk

- A router bug can misprice or revert a leg.
- An AMM upgrade can change the maths your guard assumes.
- A bridge can delay, censor or lose a cross-chain leg.
- A lending protocol can change its parameters without notice.

## Oracle and liquidation risk

Health factors come from oracles that can lag. A position can be liquidatable at the true price while looking healthy on-chain, and a call can revert after a bounce. Seized collateral is a volatile asset you then hold.

## Cross-chain risk

A cross-chain route cannot revert as a whole. One leg can land and the other fail, leaving you long an asset on the wrong chain.

## Operational risk

- A dead RPC parks a bot mid-race.
- An expired approval pauses execution.
- A stolen device can start and stop bots and burn gas within your ceiling.

## What is bounded

Flashloan routes revert whole, so a failed route costs nothing on-chain. Bundles are atomic, so a sandwich cannot land half. Exact-amount approvals bound what a bug can draw.

## Before you go live

- [Paper for a week first](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/guides/run-your-first-paper-bot/)
- [Set a ceiling you can afford](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/guides/set-a-gas-ceiling/)
- [Security model](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/security/)
