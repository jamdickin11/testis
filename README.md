# ArbAI — static site, Vercel ready

This folder is a complete static site. Everything is plain HTML, CSS, JS and text:
no build step, no server, no secrets.

## Deploy

1. Drag this folder into Vercel (New Project → drag and drop), or run `vercel deploy` from inside it.
2. Framework preset: **Other**. Build command: none. Output directory: this folder.
3. `vercel.json` already sets `cleanUrls`, `trailingSlash`, security headers and long-lived
   caching for `/assets/*`. Leave it in place.

The home page is `index.html`. With `cleanUrls` enabled, Vercel serves every page at its
clean URL (`/pricing/` → `pricing.html`) and the file stays reachable at its `.html` name too.

## Canonical host

The build's canonical host is `https://ai-mev-arbitrage.example.com` (in `site.config.json` as
`domain`). To move the site to a real domain: edit that one value, run `python3 build.py` at the
project root, then deploy the new `dist/`. Canonical tags, sitemaps, `llms.txt`, JSON-LD and
`.md` twins are all derived from it, so one edit keeps them consistent.

## What is in here

- `index.html` — the original landing page, unchanged byte for byte, plus additive sections
  (start-here, chain index, cost index, learning links, trust, machine files), new nav links,
  a skip link and a mobile menu button. Nothing in the original markup, CSS or JS was rewritten.
- 90+ sub-pages: strategies, networks, guides, docs, rankings, pricing, legal, company.
- `assets/` — original `site.css` and `chunk.29.u74y7c52.js` untouched; additive `append.css`,
  `nav.js`, `wallet.js`, `search.js`, `copy.js`. Asset URLs carry a content hash.
- Machine surfaces: `llms.txt`, `llms-full.txt`, `ai.txt`, `pricing.txt`, `agent.json`,
  `openapi.json`, `mcp.json`, `competitors.json`, `robots.txt`, `sitemap.xml`,
  `sitemap_index.xml`, `.well-known/security.txt`, plus a `.md` twin for every page.
- `404.html` and `search.html` — Vercel uses `404.html` as the not-found page automatically.

## Wallet button

`assets/wallet.js` handles the "Connect Wallet" button. It calls `eth_requestAccounts` once,
on click only, and keeps the address in `sessionStorage`. No signature, no network switch and
no funds move.
