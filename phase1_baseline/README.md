# Phase 1: baseline, release v1.0 (frozen)

The reportable run of AMRD-DSAE. The notebook is not evolved further. Project overview, results and limitations are in the [repository README](../README.md).

v1.0 was built and executed as internal build V8.3. See [`docs/DISCLOSURES.md`](docs/DISCLOSURES.md) for the version map.

## Contents

| Path | What it is |
|---|---|
| `AMRD-DSAE-v1.0.ipynb` | Executed notebook: 129 code cells, 0 errors, run on 16 Dec 2026 |
| `macro_data_cache_2026-12-16.parquet` | Dated macro snapshot used by the run |
| `macro_data_cache.parquet` | Working cache the notebook reads and rewrites |
| `V81_closure_evidence.json` | Evidence per open item, written by the notebook (file name kept from the V8.1 build; the code writes this exact name) |
| `docs/DISCLOSURES.md` | Change log, decisions, owner decisions and limits |
| `docs/DEPLOYMENT_PLAN.md` | Paper-trading plan (plan only; no deployment code exists) |
| `reports/health_check.html` | Results dashboard; open in a browser |

## Run it

1. Create the environment from `../requirements-pinned.txt` (Python 3.13.9).
2. Set `FRED_API_KEY` in your shell. The notebook stops if it is missing.
3. Start Jupyter from this folder so the notebook finds the cache and writes its evidence file here.
4. Run all cells.

The notebook's data step uses `force_refresh=True` and the end date runs to today, so a new run re-downloads data and will differ from the 16 December 2026 figures. The inputs of the published run are in the dated snapshot.

## Headline figures

Out-of-sample, WF-Fixed, 115 months, net of 10 bps: Sharpe 0.405, annual return 2.01%, maximum drawdown -8.04%, 4 of 5 folds positive. Benchmarks on the same period: SPY 0.833, equal-weight 0.667, 60/40 0.618, risk parity 0.597.
