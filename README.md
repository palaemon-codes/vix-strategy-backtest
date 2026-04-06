# India VIX Trading Strategy

A backtest of a mean-reversion strategy on India VIX, built around one idea: the market's implied volatility (computed from live NIFTY options prices) and the official India VIX index should broadly agree — and when they diverge by an unusual amount, one of them tends to snap back.

## What's the trade?

India VIX is derived from a wide basket of NIFTY options, but it's computed using a specific methodology by NSE. We independently compute a **synthetic implied volatility** for each trading day by pulling near-ATM NIFTY option prices from the daily Bhavcopy and backing out IV using Black-Scholes + Brent's root-finding.

The raw numbers don't sit on the same scale (synthetic IV runs ~5% higher on average), so rather than comparing them directly, we normalize each series to its own 20-day rolling Z-score. The spread of those two Z-scores becomes the signal — no extra smoothing layers needed.

- When the gap hits **+1.5σ** → Long VIX (IV will likely come down, or VIX will catch up)
- When it hits **-1.5σ** → Short VIX
- Exit when the gap mean-reverts back through 0.2σ, or stop-loss/take-profit/max-hold is hit

## Data

- **Options data**: NSE F&O Bhavcopy files (daily, ~370 files covering Jan 2023 – Jul 2024). Each file has every F&O instrument traded that day with OHLC and open interest. Download using [jugaad-data](https://github.com/jugaad-py/jugaad-data).
- **India VIX**: Downloaded via `yfinance` (ticker: `^INDIAVIX`).

The `option_data/` folder is excluded from this repo because it's ~1.4 GB. See the download instructions below.

## Getting the data

Install `jugaad-data` and run this to populate `option_data/`:

```python
from jugaad_data.nse import bhavcopy_fo_save
from datetime import date, timedelta
import os

DATA_DIR = 'option_data'
os.makedirs(DATA_DIR, exist_ok=True)

current = date(2023, 1, 1)
end     = date(2024, 7, 5)

while current <= end:
    if current.weekday() < 5:   # skip weekends
        try:
            bhavcopy_fo_save(current, DATA_DIR)
        except:
            pass
    current += timedelta(days=1)
```

## Setup

```bash
pip install -r requirements.txt
jupyter notebook VIX_Strategy.ipynb
```

## Project structure

```
├── VIX_Strategy.ipynb    # main notebook
├── option_data/          # NSE F&O Bhavcopies (not in repo, download separately)
├── charts/               # generated plots
├── results/              # trade_log.csv, equity_curve.csv, synthetic_iv.csv
└── requirements.txt
```

## How it works

The notebook is split into these steps:

1. **IV functions** — Black-Scholes pricing and IV inversion via Brent's method
2. **Build IV dataset** — processes each daily Bhavcopy, filters NIFTY options to 15–45 DTE monthly expiry, keeps near-ATM strikes (85%–115% moneyness), computes winsorized mean of call and put IVs
3. **Merge + normalize** — downloads India VIX via yfinance, joins with IV data, applies rolling Z-score to both series
4. **Backtest** — the `VIXStrategy` class runs through daily signals and manages position entries/exits with stop-loss, take-profit, and max holding period
5. **Optimization** — grid search over entry/exit thresholds and risk parameters
6. **Charts** — equity curve, drawdown, signal visualization, IV smile, monthly returns heatmap

## Results summary

Tested on NSE data from Jan 2023 to Jul 2024:

| Metric | Value |
|--------|-------|
| Total Return | ~22.5% |
| Sharpe Ratio | ~1.25 |
| Max Drawdown | ~-8.6% |
| Win Rate | ~67% |
| Profit Factor | ~1.93 |
| Avg Trade Duration | ~4 days |

The key thing that made this work: using a single normalization layer (Z-score the spread directly) instead of double Z-scoring. The extra smoothing was eating the signal — it was converting 100+ tradeable setups into fewer than 20, and losing most of the good ones.
| Win Rate | ~45–60% |

Numbers vary depending on the data period and parameters. Run the notebook to get the exact figures for your dataset.

## Limitations

- **VIX futures liquidity**: India VIX futures are thinly traded in practice. The backtest assumes you can execute at VIX level × 75 multiplier, which isn't always realistic.
- **Roll costs**: Monthly futures roll costs aren't modeled.
- **IV methodology gap**: NSE uses a wider strike range for VIX than what we compute here, so the normalization is doing real work.
- **Short period**: 18 months of data isn't enough to draw strong conclusions. The longer you run this, the more meaningful the results.
