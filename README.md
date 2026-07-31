# Pairs-Trading-Engine
# Pairs Trading Engine — Built From Scratch

A statistical arbitrage (stat-arb) research notebook that finds two stocks with a
stable long-run price relationship, trades deviations from that relationship, and
validates the strategy honestly on out-of-sample data.

The notebook is self-contained: it pulls market data, does the statistics in Python,
reimplements the hot-path logic in C++ for speed, and finishes with a walk-forward
backtest.

## What it does, phase by phase

| Phase | What happens |
|---|---|
| **0 — Setup** | Imports libraries, sets the two tickers to trade (default `GOOGL` / `META`) and the date range. |
| **1 — Markets & Statistics** | Downloads daily prices (falls back to synthetic data if offline), computes log returns and risk metrics (annualized return/vol, Sharpe, max drawdown), then tests whether the pair is **cointegrated** (i.e., actually mean-reverting and tradeable) using the Augmented Dickey-Fuller (ADF) test. |
| **2 — Hedge Ratio & Signals** | Estimates the hedge ratio (`beta`) two causal (no-lookahead) ways — a rolling OLS regression and a Kalman filter — builds the price spread, converts it to a rolling z-score, and generates LONG / SHORT / EXIT trading signals from z-score thresholds. |
| **3 — C++ Engine** | Rewrites the spread/z-score/signal logic in C++ for production-speed execution, compiles it, runs it on the same data from Python, and cross-checks that the C++ and Python outputs agree numerically. |
| **4 — Backtest** | Splits the data chronologically into train (70%) and test (30%). Tunes entry/exit thresholds using **only** the training period, then applies the frozen thresholds to the untouched test period and reports **only** that out-of-sample result — the only number you should trust. |

## Requirements

- Python 3 with Jupyter
- Python packages: `pandas`, `numpy`, `matplotlib`, `scipy`, `statsmodels`, `yfinance`
  (installed automatically by the first code cell)
- A C++17 compiler (`g++`) for Phase 3 only:
  - **Mac:** `xcode-select --install`
  - **Linux:** `sudo apt install build-essential`
  - **Windows:** MSYS2 + `pacman -S mingw-w64-ucrt-x86_64-gcc`
- If you can't get a compiler working, Phases 1, 2, and 4 still run fine — only
  Phase 3's compile step needs it.

## How to run it

1. Install Jupyter (Anaconda is the easiest route).
2. Open the notebook and run every cell top to bottom (Shift+Enter), in order, the
   first time through.
3. If Phase 1 can't reach the internet or `yfinance` fails, the notebook
   automatically substitutes synthetic (simulated) data so the rest of the pipeline
   still runs end to end — just don't treat those results as real trading evidence.

## Key outputs to look at

- **Cointegration verdict** (Phase 1, cell 14): tells you whether this pair is
  statistically valid to trade at all.
- **Rolling OLS vs. Kalman beta plot** (Phase 2): shows how the hedge ratio drifts
  over time under each method.
- **Z-score plot with entry/exit lines** (Phase 2): visualizes exactly when the
  strategy would enter and exit trades.
- **C++ vs Python cross-check** (Phase 3, cell 30): confirms the fast C++
  implementation is numerically equivalent to the Python reference.
- **Out-of-sample equity curve and Sharpe/PnL/drawdown table** (Phase 4): the only
  performance numbers that should influence any real decision — everything upstream
  is just methodology.

## Customizing

- Change `TICKER_A` / `TICKER_B` / `START_DATE` / `END_DATE` in Phase 0 to test a
  different pair.
- Change `ROLL_WINDOW` (rolling beta lookback), `Z_WINDOW` (z-score lookback), or
  `ENTRY_Z` / `EXIT_Z` / `STOP_Z` (signal thresholds) in Phases 2/4.
- Extend Phase 1's cointegration test across many candidate pairs (e.g., all Nifty 50
  or S&P 500 combinations) to build an automated pair-selection screen.

## Important caveats

- This is a **research/education** notebook, not a production trading system. There's
  no slippage modeling beyond a flat cost-per-trade assumption, no position sizing,
  no risk limits, and no handling of corporate actions, delisting, or short-sale
  constraints.
- Cointegration is estimated in-sample in Phase 1 purely as a screening step; the
  actual hedge ratio used for trading is always estimated causally (rolling/Kalman)
  to avoid lookahead bias.
- Past backtest performance, even done "honestly" with a train/test split, is not a
  guarantee of future results.
