# TradePilot Lite

An Android-friendly installable PWA for **paper trading only**. It simulates paired ETF grid cycles with isolated range ledgers and local browser persistence.

## Current engine behaviour

- Configurable equilibrium, grid step, upper/lower levels, range budget, inventory split and estimated per-order fees.
- Upper pairs: initial inventory is sold at each PS level, bought back at the paired PB level, then sold again on the next PS crossing.
- Lower pairs: NB buys on a downward crossing and NS sells on the next upward crossing; the pair rearms for another cycle.
- Whole-unit sizing. Initial inventory is divided across upper levels; reserve cash is divided across lower levels.
- The calculator uses the same budget-based whole-unit sizing as the execution engine and reports the conservative smaller-leg cycle estimate.
- Portfolio equity includes cash, unsold initial inventory and open cycle holdings.
- Initial purchase fees are allocated proportionally as inventory is sold, preventing duplicate or omitted fee accounting.
- Upper-boundary exit liquidates remaining positions and returns range cash to free capital.
- A lower-boundary breach liquidates the old range at the simulated breach price, releases remaining capital and marks the range SILENT. At its configured silent trigger, a new range is funded using available free capital (up to the previous range budget). If losses leave too little capital to fund even one initial unit, rollover waits rather than creating an invalid range.
- Trade ledger and settings persist in browser local storage.

## Run and install

Open `index.html` for a local preview. For PWA installation and offline caching, host on HTTPS (GitHub Pages is configured for this repository), open the site in Chrome on Android, then choose **Install app** or **Add to Home screen**.

## Limitations

- Paper simulation only: no broker connection, order routing or live NSE/ETF market feed.
- Simulated price ticks are random and are not market data or evidence of strategy performance.
- Orders fill at configured grid prices; real liquidity, partial fills, bid–ask spread and slippage are not simulated.
- Brokerage and other charges are user-entered estimates. Statutory fees, GST, exchange charges, taxes and ETF-specific STT are not automatically calculated.
- Browser background suspension can pause the simulation. This is not a 24/7 server-side trading service.
- Do not use this build to place real orders or infer future returns.
