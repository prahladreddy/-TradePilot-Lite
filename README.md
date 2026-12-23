# TradePilot Lite

An installable Android-friendly PWA for **paper trading only**. It simulates a simple grid strategy for Tata Silver ETF with ₹1,00,000 virtual capital, a ₹50,000 maximum deployment budget and ₹50,000 protected reserve.

## Run locally
Open `index.html` in a browser for a basic local preview. PWA installation and offline caching require HTTPS (or localhost).

## Install on Android
1. Host the contents of this folder on an HTTPS static host (for example GitHub Pages or Netlify).
2. Open the HTTPS URL in Chrome on Android.
3. Use Chrome menu → **Install app** or **Add to Home screen**.

## Simulation behaviour
- Start runs a simulated random-walk price every 2.5 seconds while the page is active.
- A buy is simulated when price falls by the configured grid percentage from the last grid anchor.
- A sell is simulated when price rises by the configured grid percentage from the last anchor and paper holdings exist.
- Whole units only. The engine reserves at least ₹50,000 of cash and limits open cost-basis exposure to ₹50,000.
- Trades, settings and balances persist in browser local storage.
- Default demo reference price is ₹360.00; this is not a live quote or a claim about current market price.
- Fees/slippage are illustrative assumptions only, not m.Stock's actual charges.

## Important limitations
This build does not connect to m.Stock or any market-data provider and cannot place live orders. Auto mode is a local simulation, not a 24/7 service. Android may suspend browser activity in the background, and closing the app stops simulated ticks. Do not use simulated results to infer future returns.
