# Trading algorithms and trade-support research

[![CI](https://github.com/mrofail33/trading-algorithms/actions/workflows/ci.yml/badge.svg)](https://github.com/mrofail33/trading-algorithms/actions/workflows/ci.yml)

## What it is

This repo has two parts:

- **Three Pine Script trading tools for TradingView:** two strategies and one indicator, written with AI assistance and published for technical review.
- **A Python reconciliation prototype:** it matches synthetic trade executions against clearing records, flags every break, and calculates FIFO profit and loss.

No profitability, live trading or production execution is claimed.

### Contents

| Source | Strategy and implemented features |
| --- | --- |
| [ICT Institutional Flow Scalper v3](pine/ict_institutional_flow_scalper_v3.pine) | Pine v6 strategy: repeated liquidity levels/sweeps, fair value gaps, order blocks, multi-timeframe bias, confluence scoring, session windows, stop/break-even parameters, daily trade/loss controls, and dashboard. |
| [Bot Signal Suite](pine/bot_signal_suite.pine) | Pine v5 indicator: opening-range breakouts, VWAP pullbacks, ICT sweep/FVG setups, volume/RSI/EMA filters, signal grades, charted trade plans, historical outcome study, and JSON webhook alerts. |
| [MNQ VWAP Mean Reversion](pine/mnq_vwap_mean_reversion.pine) | Pine v6 strategy: session VWAP stretches, reversal/RSI filters, A+/B grading, optional higher-timeframe exhaustion, ATR stops, dollar-risk sizing, daily signal/loss limits, session exits, and commission/slippage assumptions. Saved in TradingView under the name MNQ Validated Trend Pullback; this filename follows the actual strategy title. |

| Python | What it does |
| --- | --- |
| [Trade reconciliation](reconciliation) | Standard-library Python. Matches executions to clearing by execution ID and flags missing, clearing-only and field-mismatched records. Duplicated IDs and nonfinite numbers are quarantined, never overwritten. Calculates FIFO P&L with multipliers and fee allocation. All data is synthetic. |

## Screenshots

Pending. The chart screenshots haven't been captured yet; the list of what to capture is in [`docs/screenshots`](docs/screenshots/README.md).

## Run it

**Pine scripts.** Copy a complete `.pine` file into a new TradingView Pine Editor script, save it, compile it, and evaluate it in a simulated environment.

- The Bot Signal Suite is an indicator with its own outcome study, not a Strategy Tester strategy.
- No webhook endpoint or broker integration is supplied, and the webhook secret defaults to empty.

**Reconciliation.** You need Python 3.10+; there are no dependencies.

```bash
cd reconciliation
python demo.py
```

The demo generates 2,000 synthetic executions and 2,010 clearing rows with 90 planted breaks. It writes CSV, JSON and SQLite reports to `reconciliation/reports/`.

## Test it

```bash
cd reconciliation
python -m unittest -v
```

There are 30 tests. They cover:

- Hand-calculated stock and option round trips.
- Fee proration and FIFO lot order.
- Short covers, reversals and partial closes.
- Account and contract isolation.
- Every comparison field, and the tolerance boundaries.
- Duplicate quarantine, and invalid or empty input.
- That the planted breaks are found exactly.

CI runs the tests and the demo on Python 3.10 and 3.13. The full test output and the demo's counts, each traced back to how the data was built, are in the [reconciliation README](reconciliation/README.md#test-output).

The Pine scripts have no automated tests. Static review is done, and the source was recovered from the owner's saved Pine Editor on October 20, 2026. Nobody has independently re-run compilation of all three published snapshots, and no return or win-rate claim is made.

## Limitations

- Historical OHLC bars cannot establish intrabar fill order, queue priority, latency, liquidity, or live execution quality. Commission/slippage inputs are assumptions.
- Higher-timeframe values can change before their bars close; lookahead_off alone does not establish non-repainting behavior.
- The indicator's historical plan study can evaluate the signal bar without modeling a later entry fill. If targets and stops are touched on the same bar, its outcome ordering is an approximation. Treat dashboard outcomes as research diagnostics.
- The original ICT script adds the last closed loss on every subsequent bar while that loss remains the most recent trade. Its loss counter therefore needs a new-closed-trade guard and unit conversion review before the daily-loss limit can be trusted. Original code is preserved here; no claim is made that this issue was fixed.
- The ICT NFP block is a date/day-of-week heuristic, not an economic-calendar feed. Some day/session calculations depend on exchange-time conventions. Inspect sessions and resets for each instrument/timeframe.
- Names such as institutional flow and liquidity describe price-pattern heuristics, not direct order-book data. Bookmap experience is separate from these Pine implementations.
- Dollar-risk sizing does not guarantee a loss cap because of gaps, slippage, fees, and minimum contract size. No out-of-sample study or live deployment has been verified.
- The reconciliation tool is a synthetic prototype. Its own limits are listed in the [reconciliation README](reconciliation/README.md#limits).

## Next

- Capture the chart screenshots listed in [`docs/screenshots`](docs/screenshots/README.md).
- Recompile all three published snapshots in TradingView and record the date and Pine version.
- Fix the ICT script's daily-loss counter by adding a new-closed-trade guard. Add it as a separate commit, so the original stays readable in history.
- Run a dated out-of-sample period for each strategy before any performance figure is stated.

## Provenance

Original scripts were developed with AI assistance and recovered with the owner's authorization to publish on GitHub. The reconciliation tool was also built with AI assistance. No private trading records or credentials are included.

## License

[MIT](LICENSE)
