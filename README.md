# Solana DEX Strategy Backtester (no survivorship bias)

Backtest momentum, trend and mean-reversion strategies on real Solana
liquidity pools, with fees and slippage, and with the pools that died still
in the universe, so the results are not cherry-picked from survivors.

Built Dec 2026 for the **Long Tail hackathon** (Superteam x CoinGecko),
**Trading & Financial Markets track**, by Jingning Zhou.

Live demo: *(link added at submission)*
Submission: Superteam Earn listing
"Long Tail: Trading and Financial Markets with CoinGecko Data"

## What it does

- Pick a Solana liquidity pool (or a token market series), pick a strategy
  (SMA crossover, momentum, RSI mean-reversion), set fees and slippage, and
  the app fetches real pool OHLCV candles and runs the backtest in the
  browser.
- Shows: equity curve vs buy-and-hold, total return, max drawdown, Sharpe
  ratio, win rate, number of trades, and a fee/slippage impact breakdown
  (gross return minus fees minus slippage minus compounding drag, which
  reconciles exactly to the net return).
- Risk is visible: a drawdown (underwater) chart, a per-trade return
  distribution, and a note that past performance does not predict future
  results.
- The pool universe lists pools that have since died or gone illiquid
  (Poppy, down 77% in a day; mmrich, about $1.75 of daily volume left)
  right next to the winners, with a clear label that the backtest includes
  dead pools. A "Universe check" button runs the same strategy on every
  series with real history and shows the average next to the best, so you
  can see what the strategy would have returned if you had not known in
  advance which pool would win.
- Every score, label, status flag and trading signal on the page is computed
  by this app and is labeled as the app's own calculation, not a CoinGecko
  field. Nothing here is investment advice.

## How CoinGecko API is used

Data by CoinGecko API. The app uses the CoinGecko onchain API (network id
`solana`) as its primary data source:

- `GET /onchain/networks/solana/trending_pools` and
  `GET /onchain/networks/solana/new_pools` for the pool universe (pool
  addresses, token addresses, prices, reserves in USD, 24h volume, 24h
  price change). These endpoints are available on every plan.
- `GET /onchain/networks/solana/pools/{pool}/ohlcv/{timeframe}` for daily
  pool candles. This endpoint returns 401 without a key on the public API,
  so the app tries it first when a key is set, then falls back to
  GeckoTerminal (CoinGecko's DEX terminal, same onchain data, no key needed),
  then to the built-in snapshot (complete daily candles, Sep 10 – Dec 7,
  2026).
- `GET /coins/{id}/market_chart` for the SOL and BONK token market series
  used as snapshot series.

The demo runs with no key: the pool list loads from the public API
(`https://api.coingecko.com/api/v3`, no key, rate-limited) and candles come
from GeckoTerminal or the built-in snapshot. With a Pro key, the app uses
the Pro base URL (`https://pro-api.coingecko.com/api/v3`) and sends the
`x-cg-pro-api-key` header; with a Demo key it uses the public base URL and
the `x-cg-demo-api-key` header. The key is entered in the app's settings,
stored only in the browser's localStorage, and never sent anywhere except
CoinGecko.

Note: the onchain `search` endpoint and the `megafilter` parameter are not
used. The search endpoint requires a key and the megafilter is Analyst-only;
the app does not depend on either.

## How Solana is used

Everything is real Solana onchain data:

- Real pool addresses (e.g. CATE/SOL on PumpSwap,
  `HMzvsEEmtzHhvZNw9uwbaG85HCTmFnkbhzUx16cy7ca3`), real token mint
  addresses (CATE, STONK, CLAUDIA, PsyopAnime, Poppy, mmrich, wrapped SOL
  `So11111111111111111111111111111111111111112`, BONK
  `DezXAZ8z7PnrnRJjz3wXBoRgixCa6xjnB7YaB1pPB263`), real pool reserves and
  liquidity in USD, real 24h volumes.
- Every pool address links to its Solscan page, and every token mint links
  to its Solscan token page.
- The backtest runs on real pool OHLCV candles from the Solana network
  (via the CoinGecko onchain API / GeckoTerminal), not on synthetic data.

## Backtest rules (so the numbers can be checked)

- Daily candles. Signals are computed from closes up to a bar and executed
  at the next bar's open, so there is no look-ahead.
- Long-only, fully invested, no leverage, no shorting.
- Fee per side (default 0.25%) and slippage per side (default 0.10%) are
  charged on every entry and exit. Buys execute at open x (1 + slippage),
  sells at open x (1 - slippage).
- Equity is marked to the close every day. Max drawdown is the worst
  peak-to-trough fall of the equity curve. Sharpe is the mean daily equity
  return divided by its sample standard deviation, times sqrt(365).
  Win rate is winning round trips divided by completed round trips.
  Open positions are never force-closed: a position still open at the last
  bar is marked to the last close and reported as open, and win rate is
  computed only over completed round trips (shown as "—" when there are
  none).
- Buy-and-hold uses the same fees and slippage (buy at the first open, sell
  at the last close), so the comparison is fair.
- The fee-impact breakdown runs the same strategy twice, once with zero
  fees and once with fees, so gross return minus fees minus slippage minus
  compounding drag equals the net return exactly.

## Setup

No build step. The app is a single self-contained `index.html` (no
dependencies, no CDN libraries; charts are hand-rolled canvas).

```bash
# open it directly
open index.html

# or serve it
python3 -m http.server 8000
# then open http://localhost:8000
```

Optional: copy `.env.example` to `.env` and paste a CoinGecko API key if
you want live onchain candles without the GeckoTerminal fallback. The app
itself reads the key from its settings panel (stored in localStorage), not
from `.env`; the `.env` file is only a documented place to keep the key for
the full version. Never commit a real key.

## Files

- `index.html` — the whole app (HTML, CSS, JS, embedded snapshot data).
- `README.md` — this file.
- `.env.example` — placeholder for a CoinGecko API key.
- `screenshots/` — screenshots of the finished app running with real data.

## Snapshot data (frozen Dec 7, 2026 — complete daily candles only)

The embedded snapshot is real data fetched Dec 8, 2026, frozen at the last
complete day:

- CATE/SOL (PumpSwap pool
  `HMzvsEEmtzHhvZNw9uwbaG85HCTmFnkbhzUx16cy7ca3`): 89 daily OHLCV candles,
  Sep 10 – Dec 7, 2026, from GeckoTerminal.
- SOL/USD: 89 daily closes, Sep 10 – Dec 7, 2026, from the CoinGecko
  market_chart API.
- BONK/USD: 89 daily closes, Sep 10 – Dec 7, 2026, from the CoinGecko
  market_chart API.

The Dec 8, 2026 candle is deliberately excluded: it was still forming when
the snapshot was fetched, so different fetch times gave different values
for it (that is what made the live demo and the repo disagree). Only
complete days are in the snapshot, so the numbers are reproducible.

The curated pool universe (CATE, STONK, CLAUDIA, PsyopAnime, Poppy,
mmrich) is the real trending/new pools list from the CoinGecko onchain API
on Dec 8, 2026, with the prices, reserves, volumes and 24h changes returned
by that API. Those are Dec 8 point-in-time values; only the candle series
are frozen at Dec 7.

## Verification

The backtest engine was tested in Node before the app shipped:

- Hand-checked synthetic series: one SMA trade, final equity $916.67 on
  $1,000 (expected exactly), max drawdown -15.38% (expected exactly),
  fees $19.08 at 1% per side (expected exactly).
- SMA and RSI unit checks (SMA window, RSI = 100 on an all-up series).
- Real snapshot backtests on all three series and all three strategies,
  with the fee/slippage waterfall reconciling exactly to the net return.
- Data integrity: 89 bars per series, chronological, no missing or
  non-finite values, first and last closes match the API anchors.
- Default view (CATE/SOL, RSI 14 mean-reversion, buy below 30, sell above
  70, $10,000, 0.25% fee and 0.10% slippage per side), verified
  independently in Python against the app's own engine and against the
  live demo: total return +2.31% (exact +2.3145%), final equity
  $10,231.45, max drawdown -19.98%, Sharpe 0.53, 0 completed trades with
  1 open position (entered Nov 14, 2026 at $0.01786, marked to the Dec 7
  close $0.018319; value $10,231.45, unrealised P&L (value minus cost
  basis) +$256.45, +2.57%), win rate —. Buy-and-hold -66.83% (final
  $3,316.58). Fee breakdown: gross +2.67%, fees -0.25% (fees paid
  $25.00), slippage -0.10% (slippage cost $9.97), compounding drag
  +0.01%, net +2.31%. The live demo and the repo file report identical
  values: both use the same frozen 89-bar snapshot (the artifact's
  embedded snapshot was replaced with the repo's exact values, max
  difference 0 across all three series), the same fee-waterfall
  attribution (fees paid and slippage cost over starting capital,
  compounding drag as the residual), and the same open-position
  convention (open positions marked to market, never force-closed;
  unrealised P&L is value minus cost basis). Cross-checks matched with
  zero difference: CATE momentum -29.26% / $7,073.54, SOL RSI -36.17% /
  $6,382.76, BONK RSI -11.04% / $8,895.83, CATE SMA $10,000.00. Verified
  Dec 8, 2026, including a rendered-page check of the live artifact's
  default view.
- Mobile: at a 390px viewport the pool-universe table renders as stacked
  cards, so the 24h column and every row's action stay visible with no
  horizontal scrolling. Desktop table layout is unchanged.

## Disclaimer

Past performance does not predict future results. Memecoin pools can lose
most of their value in days, and thin pools can become impossible to exit.
This is a hackathon demo, not investment advice.
