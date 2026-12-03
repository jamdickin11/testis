# Documentation

ArbAI exposes a JSON API over HTTPS for bot lifecycle, simulation and ledger reads. Authentication is a scoped API key; an SDK wraps it for TypeScript. Every endpoint is idempotent where it matters and returns a request id.

- [Quickstart](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/docs/quickstart/) — Create a key, create a bot, simulate it and read the ledger in under ten minutes.
- [REST API](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/docs/api/) — The resource map: bots, routes, simulation, ledger, keys. Status codes and error shapes.
- [SDK](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/docs/sdk/) — The TypeScript client: install, auth, bot lifecycle, agent strategies.
- [Webhooks](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/docs/webhooks/) — Event types, signature verification and at-least-once delivery.
- [Glossary](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/docs/glossary/) — Terms used across the platform, defined once.

## Base URL and versioning

```
https://ai-mev-arbitrage.example.com/api/v1
```
The version is in the path. Anything may change inside v1 but breaking changes get a new version with 30 days' notice in the changelog.

## Authentication

Send Authorization: Bearer &lt;key&gt;. Keys are scoped: a key can be read-only, can execute, or can administer. Create keys in the dashboard; they are shown once.

## Rate limits

| Plan | Read | Write |
|---|---|---|
| Free | 60/min | 10/min |
| Pro | 600/min | 120/min |
| Scale | 3,000/min | 600/min |

A 429 carries Retry-After in seconds. Read limits and write limits are counted separately.

## Errors

```
{
  "error": {
    "code": "bot_not_found",
    "message": "No bot with that id on this account",
    "request_id": "req_01HX..."
  }
}
```
Codes are stable strings, not prose. The request id is in the response header and in the log; quote it in support.

## Idempotency

POST requests that create or execute accept Idempotency-Key. A repeated key returns the original response for 24 hours.

## Environments

There is one environment. Simulation is a parameter on the bot, not a separate host.

[Quickstart](https://ai-mev-arbitrage.example.comhttps://ai-mev-arbitrage.example.com/docs/quickstart/) — Start with the quickstart.
