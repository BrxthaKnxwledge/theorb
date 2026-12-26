# The Orb — BTC 15-Minute Analyzer

Paper-only end-price forecaster. It predicts where the 15-minute window
ends (median end price + 50%/80% cones + exact UP/DOWN %), market-blind:
the contract ask is only ever the price to beat, never an input.

## Deploy (GitHub Pages repo: theorb)
Publish the contents of `www/` at the repo root:
- `index.html` — the whole app (live spot websockets, candles, tape,
  forecast, gauges, record; updates every 250ms while visible)
- `orb.png` — icon
- `manifest.webmanifest` — installable app shell
- `sw.js` — offline shell; live feeds are never cached

Expected URL: https://brxthaknxwledge.github.io/theorb/

## Market feed (exact Kalshi target — required)
The target is always the exact Kalshi `floor_strike` for the current
window, never estimated. The app defaults to
`https://orb-market-proxy.marquezmcd1.workers.dev`; deploy
`orb-market-proxy-worker.js` as that Cloudflare Worker. Without the feed
the Orb waits and shows no target or call. Ask / fair / max / EV and
divergence come from the same feed; the forecast never uses the ask.

## Honesty rules built in
- Paper only. No orders, no funds, no guaranteed calls.
- Exact % always shown; coin flips are called coin flips.
- Headline record is the server settlement record (canonical, owner
  direction 2026-12-25): recorded server-side every window at minute 1
  (started 2026-12-25 6:45:57 PM ET), graded on official settlement,
  shown with R/W %, pending, $5 book, streak, recent server windows,
  start time, and feed updated/STALE. The device record + Dec 25 Space
  import (9R/1W seed) is preserved as a labeled secondary archive —
  never merged into, rewritten into, or backfilled into the canonical
  record, and never the headline.
- Stale feed = DELAYED label and never LOCKED.
- News context is SHADOW only: macro releases / options expiry / weekly
  close, sentiment extremes, ETF context, and liquidations score a
  risk downgrade (−2/−5/−9 pts toward 50%, floor 50.5%) that is shown
  and logged per window for evidence but NOT applied to the live %,
  side, state, forecast, or paper call. The score takes no side input,
  so it can never pick or flip a direction. Unavailable feeds (ETF
  flows have no free live feed connected) score 0 and say so.
