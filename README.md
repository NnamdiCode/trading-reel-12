# TRADING-REEL-NEW

A 9:16 vertical futures replay simulator with two separate market paths:

- **Crypto:** the existing Binance spot path remains unchanged.
- **Stocks:** a live **top-30 traded company-stock-perp** catalog from Binance
  Futures, with 48 hours of 15-minute futures candles.

Both paths feed the same 48h chart planner and recording engine, so patterns,
record length, PNL values and candle timing stay synchronized.

> **Simulation disclosure:** the loaded 15-minute OHLC is real Binance market
> data. The entry and every Studio value are manual. The replay price path, PNL,
> and chart rendering are a simulation shown under the **SIM** badge. This is
> not a live account, a record of real trading, or financial advice. Keep the SIM
> badge and disclosure in every published clip.

**Build:** `2026-11-27E`  
**Cache query:** `v=20261127e`  
**Recording length:** 10–600 seconds  
**Source data:** 192 completed 15-minute candles (48 hours) per selected market  
**Visible chart window:** 96 candles at a time

---

## Stock perps

- The Studio now contains a separate **Top 30 traded stocks · Binance perps**
  panel.
- The ranking is fetched live from Binance Futures:
  - `/fapi/v1/exchangeInfo`
  - `/fapi/v1/ticker/24hr`
  - Binance's public product catalog for clean company names and fund-wrapper
    classification.
- Eligible contracts are active USDⓈ-M `TRADIFI_PERPETUAL` contracts whose
  underlying type is in Binance's equity family (`EQUITY`, `HK_EQUITY`,
  `KR_EQUITY`, `CN_EQUITY`, `TW_EQUITY`).
- The list is ranked by the official **24h quote volume** and limited to the top
  30.
- ETF, ETN and leveraged/inverse wrappers are excluded, so the top-30 list is
  **company stocks** rather than ETFs.
- The 30 stock tickers are added to:
  - the Studio stock panel,
  - the ticker datalist,
  - the on-device ticker picker sheet.
- Selecting a stock switches that profile to the futures market and loads its
  **past 48 hours of completed 15m candles** from
  `fapi.binance.com/fapi/v1/klines` (192 expected).
- Selecting a crypto ticker still uses the existing
  `api.binance.com/api/v3/klines` spot path. Existing crypto configs, movers and
  candle logic are untouched.
- The stock list refreshes hourly alongside the existing top-movers list.

---

## 48h / 15m chart planner

```
Crypto selected:
  spot 15m klines → latest 192 completed candles

Stock selected:
  Binance Futures 15m klines → latest 192 completed candles

then the same planner:
  select a real playback window for the requested turn
  use the full 192-candle pool as the chart source
  map real OHLC shapes into:
    manual entry → exact drawdown floor → entry at turn → target
  play the selected pattern across the selected takeSeconds
```

- The chart pool is 192 candles; the deep history seed is 120–156 candles.
- The 214-slot viewport shows 96 candles on the left side, so the chart’s “home”
  area is filled instead of leaving a blank gap behind the price.
- The live candle stays at the 45% boundary and completes inside the selected
  take.
- Each real candle keeps its direction, body/wick proportions and high/low
  structure.
- Mapped candles and the live mark are bounded by the configured floor/target
  envelope so an extreme late segment cannot create a chart-scale outlier.
- Green final close: **high → low → close**.
- Red final close: **low → high → close**.
- The requested turn is mapped exactly; the final PNL and drawdown remain exact.

---

## Quick start

```bash
cd "TRADING-REEL-NEW"
python3 -m http.server 8100
```

Open:

- Studio: <http://127.0.0.1:8100/?studio=1&account=4&v=20261127e>
- Clean recording screen: <http://127.0.0.1:8100/?clean=1&account=4&v=20261127e>

For a phone on the same Wi-Fi, replace `127.0.0.1` with the computer's LAN IP.

### Useful URLs

| URL | Result |
|---|---|
| `/?studio=1&account=4` | Studio for profile 4 |
| `/?studio=0&account=4` | Trading UI without Studio |
| `/?clean=1&account=4` | Recording mode, no Studio |
| `?v=20261127e` | Current cache-busted build |

---

## Daily workflow

1. Open the Studio and type a crypto ticker or choose a stock from the
   **Top 30 traded stocks · Binance perps** panel.
2. The app loads that market's latest 48 hours of 15m candles (192 candles).
3. Set direction, margin mode, leverage, margin and the required manual entry.
4. Set Take length (10–600 s), final PNL target, adverse drawdown, requested
   turn and countdown.
5. Check the preview: source range, pattern, playback/history counts, seconds
   per candle, exact turn, max drawdown, final mark and ROI.
6. Start Android's screen recorder, then press **Start recording**.
7. Record through the target, then stop. Reload to return to the Studio.

Neutral crypto token definitions in `config.js` are not changed. Stock entries
are a separate dynamic catalog fetched from Binance Futures.

---

## Numbers

```
size       = margin × leverage ÷ manual entry
notional   = size × manual entry
long PNL   = size × (mark − entry)
short PNL  = size × (entry − mark)
ROI        = PNL ÷ margin × 100

maxLossPnl  = −(drawdownPct/100) × margin
maxLossMark = entry − drawdownPct/100 × margin/size       (long)
endMark     = entry + targetPnl / size                    (long)
```

The entered margin is exact. Editing Size recalculates margin so the equation
stays true. The target changes only the exit mark; entry and size do not move.

### Exact anchors

- **Start:** manual entry, PNL `0`.
- **Minimum:** exact configured drawdown; never below.
- **Turn:** exact requested second; first positive frame follows.
- **End:** exact entered PNL and calculated ROI.

The chart can display a higher unrealized PNL earlier in the take, like a real
chart; the **final** value is the specified target.

---

## Data

### Crypto
- `https://api.binance.com/api/v3/klines`
- Existing spot/USDT path and existing mover verification are unchanged.

### Stock perps
- `https://fapi.binance.com/fapi/v1/klines`
- `https://fapi.binance.com/fapi/v1/exchangeInfo`
- `https://fapi.binance.com/fapi/v1/ticker/24hr`
- Binance product catalog is used for company names and ETF/leveraged-wrapper
  filtering.
- Only completed 15-minute stock candles are kept; 192 are used.
- Stock perps trade continuously in the tested set, so all 15m intervals are
  available.

No account balance, position price, entry, target, margin, drawdown or turn is
read from the API.

---

## Files

```
TRADING-REEL-NEW/
├── index.html
├── styles.css
├── preview.png
├── check-stock-catalog.png
├── check-stock-studio.png
├── check-stock-record.png
├── check-studio-48h.png
├── check-long-48h.png
├── check-short-48h.png
├── check-600-48h.png
├── README.md
├── assets/
│   ├── logo.png
│   └── trade-icon-mask.png
└── js/
    ├── config.js        daily profiles, viewport and defaults
    ├── data.js          spot/futures loaders, stock catalog, movers, CSV
    ├── candle-engine.js fallback OHLC engine
    ├── chart.js         fixed-viewport chart, live tag and white line
    ├── i18n.js          15-language UI dictionary
    └── app.js           48h planner, stock routing, candle mapping, PNL, Studio
```

---

## Verified checks

- **Stock catalog:** 30 company stock perps displayed from 202 eligible
  company/equity contracts; ETFs and leveraged wrappers excluded.
- **Top-30 data:** all 30 returned exactly 192 completed 15m candles with
  `900000 ms` gaps.
- **Market routing:** NVDA requested
  `fapi.binance.com/fapi/v1/klines?...interval=15m`; SENT requested the existing
  `api.binance.com/api/v3/klines?...interval=15m` spot path. Both returned
  192-candle 48h arrays.
- **NVDA stock recording:** 60 playback + 132 history candles, minimum
  `−240.00` (4% of the test margin), final `+5,000.00`, ROI `+83.33%`.
- **NVDA 600s preview:** 38 playback candles at approximately 15.79 s/candle,
  turn `300s`, full 192-candle source.
- **Chart scale:** every mapped playback candle and the live mark stayed inside
  the configured floor/target envelope; the deep history seed used its own
  actual-price offset, so the NVDA chart remains in the normal 145–161 range
  with no outlier candle.
- **Crypto regression:** SENT preview still loads the unchanged spot source.
- **No Stock/ETF config mutation:** stock choices come from the futures catalog,
  not from edits to the existing crypto `coins` list.
- No console or page errors in the final tests.

---

## Notes and limits

- Stock rankings use Binance Futures' official 24h quote volume and refresh
  hourly. Selecting a stock loads its own 48h/15m futures history.
- Manual entry must lie inside the loaded 48h candle range.
- A take can be blocked if the drawdown floor crosses Liq. Price or the target
  produces a non-positive exit price.
- Use a local HTTP/HTTPS server for Binance requests; `file://` will not work.
- Keep **SIM** visible. Include “simulated historical replay, not financial
  advice” in captions.
