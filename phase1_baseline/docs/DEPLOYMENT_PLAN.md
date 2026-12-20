# AMRD-DSAE deployment plan (paper trading first)

Status: plan only. No deployment code has been written. Every phase below needs the owner's decisions listed at the end before work starts.

## Gate logic

The evidence supports a paper-trading stage, not live capital. Move to live capital only if the paper-trading exit criteria in Phase 4 are met.

## Phases

| Phase | Deliverable | Exit criterion |
|---|---|---|
| 0. Freeze and reproduce | Run v1.0 end to end. Freeze the dated macro snapshot written by Step 3 (`macro_data_cache_YYYY-MM-DD.parquet`). Record `RUN_PROVENANCE`. Rerun on the same snapshot with `force_refresh=False` and confirm identical results | Two runs on the same snapshot give identical headline numbers |
| 1. Package | Move the library cells (functions only) into an importable package with a config file, tests and a pinned environment (`requirements-pinned.txt`). The notebook then only orchestrates | Notebook results unchanged after the move (regression test on the frozen snapshot) |
| 2. Monthly signal job | One script: refresh data, apply release lags, fit or load HMM, decode causally, produce target weights and a provenance record. Output is a file, not orders | Signal reproduces the backtest weights for the last 12 backtest months |
| 3. Execution and monitoring | Broker client (see N6), order generation from target weights, a kill switch, drawdown stop already in the strategy, alerts for data failures and state collapse | A dry run places no orders and logs the orders it would place |
| 4. Paper trading | At least 6 months of paper trading, with measured slippage and fills against the assumed per-ETF cost schedule, and slowdown-regime weights watched or capped | Realised cost within the 10 bps reference; no unexplained label or weight differences from the research code |

## Specific items

- **N2 release lag:** implemented in v1.0 (`MACRO_RELEASE_LAG_MONTHS`). In a diagnostic run it lowered the OOS Sharpe from 0.485 to 0.405.
- **N3 point-in-time data:** not implemented. Needs FRED real-time vintages (ALFRED) to measure first-print versus revised values. Required before live capital.
- **N4 reproducibility:** v1.0 adds a cache max-age rule (30 days), a dated snapshot on every download, and a provenance record. The data end date still runs to today, so freeze the snapshot for reporting.
- **N5 baselines:** v1.0 adds equal-weight and inverse-vol rows on the same ETFs, net of costs. The regime layer adds value only if it beats them.
- **N6 broker client:** `ib_insync` appears no longer maintained, and a community fork (`ib_async`) exists. Verify the current status before choosing. Pick the client when Phase 3 starts.

## Decisions needed from the owner before Phase 1

1. Broker, and paper account availability.
2. Where the monthly job runs (laptop, VPS, cloud scheduler).
3. Paper-trading capital size and the minimum period (6 months proposed).
4. Whether the production signal uses the latest-vintage data or only first prints (needs N3).
