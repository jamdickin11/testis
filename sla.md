# SLA

This SLA applies to Scale only. It covers the bundle relay and the API — the two components a live bot depends on.

## Commitment

99.5% monthly availability for the relay and 99.9% for the API. Availability is measured per minute from external probes, not from internal metrics.

## Credits

| Availability | Credit |
|---|---|
| Below 99.5% (relay) or 99.9% (API) | 10% of the month's fee |
| Below 99.0% | 25% of the month's fee |
| Below 97.0% | 50% of the month's fee |

## Claiming

Claim within 30 days of the incident with the timestamps and the request ids. Credits are applied to the next invoice, not paid out.

## Excluded

- Chain congestion or an L1 data-fee spike.
- A sequencer or chain outage.
- Third-party feed failure (DexScreener).
- Your RPC provider's failure.
- A bot paused by its own guard or a revoked approval.

- [Status](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/status/)
- [Terms](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/terms/)
