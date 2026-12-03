# Security and custody

ArbAI never holds your funds. Execution is signed by your wallet, approvals are exact-amount by default, and the dashboard stores only a session reference in your browser.

## What lives where

| Data | Where | Who can read it |
|---|---|---|
| Wallet address | Browser + server session | You |
| Bot configuration | Server, keyed to the address | You |
| Session token | localStorage, this browser only | You (and anyone on the device) |
| Private keys | Nowhere — never leave the wallet | Your wallet |
| Ledger | Server, exportable CSV | You |

## Approvals

A bot needs an allowance to swap. ArbAI requests an exact-amount approval per execution rather than an infinite one, so a bug in a router cannot drain a balance through a stale allowance. If you prefer infinite approvals for gas saving, that is a per-wallet switch.

## Session keys

On Pro and above you can issue a scoped session key: one address, one chain, one gas ceiling, an expiry. The key can execute but cannot withdraw. Revoke it by expiry, or immediately from the dashboard.

## Relay and bundles

Sandwich and time-sensitive arb hits go out through a private relay as a bundle, so a public mempool bot cannot copy the bid and out-gas you. Bundles are atomic: both legs land or neither does.

## What a compromised dashboard can do

- Start and stop bots.
- Change guards within your approval scope.
- Burn gas up to the ceiling you set.

It cannot move tokens out of the wallet, and it cannot raise an allowance beyond an exact-amount approval you sign.

## Reporting a problem

Security reports go to the address in /.well-known/security.txt. Include the affected URL, the wallet if relevant, and the block number. We do not ask for a seed phrase.

**Q: Is the site custodial in any way?**

A: No. There is no ArbAI deposit address and no internal balance. You fund the bot from your own wallet and gas comes from it too.

**Q: What if my laptop is stolen?**

A: Revoke session keys and approvals from any device. The dashboard session alone cannot move funds.

**Q: Do you store wallet signatures?**

A: Only the session reference and the address. Signatures are verified and discarded.

[Risk disclosure](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/risk/) — Read the risk disclosure before going live.
