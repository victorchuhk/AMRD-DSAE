# AMRD-DSAE: Adaptive Market Regime Detection and Dynamic Strategy Allocation Engine

A monthly macro regime-switching allocator over ten ETFs, built as an EPAT Batch 69 capstone project in Python and Jupyter. It classifies the macro environment into four regimes, blends six strategy sleeves to suit the regime, sizes them with risk parity and half-Kelly, applies a risk overlay, and tests the result with walk-forward validation and robustness checks.

| Phase | Folder | Release | Status |
|---|---|---|---|
| 1. Baseline | [`phase1_baseline/`](phase1_baseline/) | **v1.0** | Closed and frozen |

Later phases will be added as separate folders.

Repository: <https://github.com/victorchuhk/AMRD-DSAE>. The frozen baseline is the `v1.0` tag. The final project report is in [`report/`](report/AMRD-DSAE_Final_Project_Report_v1.0.docx).

> **Research only. Not investment advice.** The v1.0 evidence does not support trading real capital. See [Results](#results), [Discussion](#discussion-expected-outcomes-versus-what-was-delivered) and [Limitations](#limitations).

## Contents

1. [Strategy idea](#strategy-idea)
2. [Motivation](#motivation)
3. [Dataset](#dataset)
4. [Methodology](#methodology)
5. [Architecture and design](#architecture-and-design)
6. [Implementation](#implementation)
7. [Testing and validation](#testing-and-validation)
8. [Results](#results)
9. [Discussion: expected outcomes versus what was delivered](#discussion-expected-outcomes-versus-what-was-delivered)
10. [Limitations](#limitations)
11. [Repository layout](#repository-layout)
12. [Quick start](#quick-start)
13. [Versioning](#versioning)
14. [Data, licence and disclaimer](#data-licence-and-disclaimer)

## Strategy idea

The project builds a systematic multi-strategy framework that adjusts capital allocation to the prevailing market regime. Its premise is that markets are non-stationary and move between distinct states, so a portfolio that stays the same in every state is a compromise.

The idea has four parts:

1. **Regime detection.** A statistical model (a Hidden Markov Model, compared against a Gaussian Mixture Model) infers the regime from market-derived and macro features.
2. **A strategy library.** Complementary sleeves are activated by regime: momentum for trending conditions, mean reversion for range-bound conditions, and volatility-aware defensive positioning for stress.
3. **Risk-based allocation.** Capital is split across sleeves by risk parity and a constrained (half) Kelly scalar.
4. **A risk overlay.** Value-at-Risk and expected shortfall diagnostics, drawdown controls, concentration limits and regime-specific limits, with transaction costs included.

**As delivered in v1.0.** The original idea described trending, mean-reverting and stress regimes on daily data. The engine built is a monthly **macro** version. Regimes come from a 2 x 2 grid of inflation and growth (Goldilocks, Reflation, Slowdown, Stagflation), anchored by a macro rules engine and refined by a 3-state GaussianHMM. The six sleeves are time-series momentum, cross-sectional momentum, mean reversion, defensive rotation, carry and breakout. Section [Limitations](#limitations) explains what this change cost.

## Motivation

- **Strategies break when conditions change.** Many strategies work in a narrow set of conditions and fail when volatility clusters, correlations shift or liquidity deteriorates. A common weakness of basic quant models is the implicit assumption that the market environment is stable.
- **Regime awareness.** Modelling the state explicitly is meant to make a strategy more resilient, not just more profitable.
- **Dynamic allocation.** Static allocation is suboptimal when the environment changes. Multi-strategy hedge funds and risk-managed systematic desks routinely adjust exposure to market state, volatility and cross-asset signals.
- **A bridge from theory to practice.** The project connects financial econometrics, risk management, portfolio construction and computational finance from the EPAT curriculum to the design of a production-style allocation system.

## Dataset

| Data | Source | Use |
|---|---|---|
| Daily ETF prices, resampled to month-end (GLD, XLE, DBA, VNQ, XLP, XLU, TIP, BIL, TLT, QQQ) and SPY as benchmark | Yahoo Finance (`yfinance`) | Returns, strategy signals, features, benchmark |
| Inflation and growth: CPI, unemployment rate, Fed funds rate | FRED (CSV) | Rules engine and HMM features |
| 10-year breakeven inflation | ^TNX (Yahoo Finance) minus DFII10 (FRED API, needs a free key) | Inflation threshold and features |
| VIX and VIX3M | Yahoo Finance | Optional volatility gate (off in v1.0) |
| Derived features | Computed | Realised volatility of the ETF basket, cross-asset spreads, rolling correlations, multi-horizon returns, return dispersion |

All series are cleaned, aligned and combined into one monthly time-series structure. CPI and unemployment are shifted one month to their publication dates so no result uses data before it existed. Prices are downloaded at run time and are not stored. The macro series are cached to Parquet.

The original idea also listed foreign-exchange series, intraday data and explicit liquidity measures. These are not used in v1.0.

## Methodology

The workflow follows the plan in the project idea, with each step as built:

| Step | Plan | As implemented in v1.0 |
|---|---|---|
| 1. Data and features | Collect and preprocess market, volatility and cross-asset data; engineer state variables | Monthly ETF and macro data with release lag; 22 HMM features (volatility, spreads, momentum, correlations, macro) |
| 2. Regime estimation | Estimate regimes with HMM or GMM; check stability and transition probabilities | Rules engine plus 3-state GaussianHMM (30 starts, scaler fitted on training data only); blending function; GMM compared at Step 11.1; transition matrix and state stability diagnostics |
| 3. Strategy rules | Map each regime to a strategy sleeve with trading rules | Six sleeves with regime-conditional parameters and blend weights |
| 4. Allocation | Risk-based sizing with portfolio constraints | Risk parity (SLSQP) across sleeve return streams plus half-Kelly scalar capped at 0.25; 35% concentration cap |
| 5. Backtesting | Rolling or walk-forward validation to limit look-ahead | Expanding-window walk-forward with 3-month embargo, causal decoding and one-month trade lag; one-way 10 bps cost per ETF leg |
| 6. Risk and performance | VaR, expected shortfall, drawdown, Sharpe, Sortino, Calmar, regime attribution | Historical VaR and ES, drawdown stop and regime VaR limits; Sharpe, Calmar and drawdown reported with regime and fold attribution (Sortino is computed in the performance helpers but is not in the headline results) |
| 7. Robustness | Monte Carlo and sensitivity to regime misclassification | Block bootstrap, label perturbation, shuffled-label control, threshold grid, state-count, cost, lookback and blend sweeps |

## Architecture and design

```
Yahoo Finance + FRED --> month-end data (macro lagged to publication dates)
        --> regime detection: rules engine + 3-state GaussianHMM --> blended regime label
        --> six strategy sleeves, regime-conditional blend
        --> allocation: risk parity + half-Kelly
        --> risk overlay --> costed backtest
        --> walk-forward validation --> drift monitors --> robustness tests --> evidence
```

Design principles: no look-ahead, explainable by construction, rules as the anchor with the HMM as refinement, frozen structural parameters across all out-of-sample folds, and every change switchable with its adopt rule set beforehand.

- Full structure, component map and walk-forward mechanics: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)
- Choices, rejected alternatives, lessons and how each choice held up: [docs/DESIGN_CONSIDERATIONS.md](docs/DESIGN_CONSIDERATIONS.md)

## Implementation

- One executed Jupyter notebook, [`AMRD-DSAE-v1.0.ipynb`](phase1_baseline/AMRD-DSAE-v1.0.ipynb), with 129 code cells and a single configuration block.
- Python 3.13.9. hmmlearn for the HMM, scikit-learn for scaling and the GMM comparison, scipy for the risk-parity optimiser, pandas and numpy for the pipeline. Pinned and annotated in [`requirements-pinned.txt`](requirements-pinned.txt).
- Data: ETF prices at run time; macro series cached with a 30-day refresh rule and a dated snapshot. A missing FRED key stops the run; there is no silent fallback.
- Costs: 10 bps one-way per ETF leg, with an audit that confirms no double-counting.
- Reproducibility: switchable closure changes, run provenance, an evidence file written by the notebook, and a disclosure register.

## Testing and validation

The project has no unit-test suite; validation is built into the notebook.

| Area | What is tested |
|---|---|
| Walk-forward | Expanding window, five retained folds (test years 2015 to 2024), 3-month embargo, causal HMM decoding, 36-month feature warm-up, drawdown state carried across folds |
| Drift detection | CUSUM regime-drift monitor, Mahalanobis out-of-distribution fallback, cluster legitimacy gate |
| Monte Carlo | Block bootstrap, 1,000 paths, 6-month blocks |
| Label robustness | 10% adjacent-regime label perturbation (500 iterations), label-sensitivity sweep and a shuffled-label control |
| Sensitivity | Threshold grid, HMM state count, transaction cost, allocation lookback, blend weights |
| Benchmarks | SPY, volatility-matched SPY, 60/40, equal-weight and risk parity on the same universe and costs, plus break-even cost |
| Closure studies | Nine open items from the earlier build, each with an adopt rule set before the result was seen |
| Harness consistency | Perturbation, grid and blend tests run the production pipeline and print a baseline that matches it |

## Results

Out-of-sample, WF-Fixed, February 2015 to December 2024 (115 months), net of 10 bps:

| Metric | v1.0 |
|---|---|
| Sharpe (arithmetic, rf = 0) | 0.405 (geometric 0.382) |
| Annual return | 2.01% |
| Maximum drawdown | -8.04% |
| Folds with positive Sharpe | 4 of 5 (the strict rule requires 5 of 5: failed) |
| Sharpe above cash (excess) | 0.097 |

| Benchmark (same period) | Sharpe |
|---|---|
| SPY | 0.833 |
| Equal-weight, same 10 ETFs | 0.667 |
| 60/40 SPY/TLT | 0.618 |
| Risk parity (BIL excluded) | 0.597 |
| **AMRD-DSAE v1.0** | **0.405** |

Other findings:

- The HMM never changes a final label out of sample (0 overrides). Results are identical for 2, 3 and 4 states and for every refit policy, and shuffled labels score as well as real labels in 83% of 100 trials.
- The risk overlay lowers the Sharpe ratio; the -15% drawdown stop was never triggered.
- Monte Carlo: the 5th-percentile Sharpe is -0.007 (gate failed); the 5th-percentile maximum drawdown is -16.3% (gate passed).
- Break-even transaction cost is about 46 bps; the 5 bps cost-ceiling gate fails.
- Gate tally in the dashboard: 4 pass, 1 borderline, 4 fail. Several gates cannot discriminate and are labelled as such.
- Two of the four regimes have almost no out-of-sample evidence (Slowdown 6 months, Stagflation 1 month).

## Discussion: expected outcomes versus what was delivered

The project idea set six expected outcomes. This table compares each with v1.0.

| Expected outcome | Delivered | Discussion |
|---|---|---|
| A Python research and backtesting framework integrating EPAT concepts | Yes: one executed notebook with data, features, regimes, strategies, allocation, risk overlay, backtest and validation | Covers econometrics, risk management, portfolio construction and computational finance. It is a notebook, not a package: shared state, no tests |
| A regime classification engine with interpretable state outputs | Yes: four named regimes from transparent macro rules, refined by an HMM | Interpretability holds. Out of sample, the final label equals the rules label because the HMM never overrides it, so the engine is effectively rules-based |
| A backtesting framework for dynamic strategy switching | Yes: walk-forward with costs, embargo, causal decoding and carried drawdown state | The framework is sound and found several errors that inflated earlier results (release lag, unlabelled months, forward-looking decoding). Correcting them lowered the headline Sharpe from about 0.63 to 0.405 |
| Performance analytics: Sharpe, Sortino, maximum drawdown, regime attribution | Mostly: Sharpe, Calmar, drawdown, VaR and expected shortfall, regime and fold attribution | Sortino is computed in the helpers but not in the headline tables. Attribution is limited for Slowdown and Stagflation (6 and 1 out-of-sample months) |
| Robustness through Monte Carlo and sensitivity analysis | Yes: block bootstrap, label perturbation, shuffled labels, five sensitivity sweeps | The tests show the result is insensitive to label error, but the shuffled-label control shows that is because the labels carry little information, not because the model is robust |
| A final report on methodology, results, limitations and extensions | The [final project report](report/AMRD-DSAE_Final_Project_Report_v1.0.docx), this README, the two documents in `docs/`, the disclosure register and the dashboard | The limits are stated openly, including decisions that were the owner's rather than established by evidence |

**What the results say about the central idea.** The idea predicted that explicit regime modelling and dynamic allocation would make a multi-strategy portfolio more resilient. v1.0 supports the risk side only: the maximum drawdown of -8.04% is shallow and the drawdown stop was never needed. It does not support the return side: after costs the strategy trails equal-weight, 60/40, risk parity and SPY on Sharpe, and the regime layer is not shown to add value. The best use of v1.0 is as a validated measurement harness and an honest negative result.

**Extensions named in the idea.** Reinforcement or online learning, paper trading through a broker API and live monitoring were out of scope. Explicit transaction cost modelling was listed as an extension but is included. A paper-trading plan exists in [`phase1_baseline/docs/DEPLOYMENT_PLAN.md`](phase1_baseline/docs/DEPLOYMENT_PLAN.md); no deployment code has been written.

## Limitations

- **Performance.** The strategy trails every simple benchmark net of costs; regime-awareness is not shown to add value.
- **HMM.** With 22 features, full covariance and about 200 observations the HMM is over-parameterised, and it has no demonstrated effect out of sample.
- **Change from the original idea.** The idea called for market-state regimes on daily data. The delivered engine uses macro regimes on monthly data, which reduced the sample to about 224 in-sample and 115 out-of-sample months and left two regimes with almost no evidence.
- **Statistical power.** The Sharpe standard error is about 0.3, so small differences cannot be resolved and some gates cannot discriminate.
- **Not an untouched holdout.** Thresholds, gates and the fold rule were set or changed after earlier results on the same period, so 0.405 is probably still optimistic.
- **Hand-set weights.** The regime blend weights and reference weight tables are hand-set priors, not estimates.
- **Data.** Macro data are latest-vintage values, not point-in-time. The cost schedule is assumed, not desk data. The data end date runs to today, so a rerun differs from the published figures.
- **Code.** A single notebook with shared state, no package and no tests.

The full list, including decisions made by the project owner rather than established by evidence, is in [`phase1_baseline/docs/DISCLOSURES.md`](phase1_baseline/docs/DISCLOSURES.md).

## Repository layout

```
README.md
LICENSE
requirements-pinned.txt            pinned, annotated environment
.gitignore
docs/
  ARCHITECTURE.md                  system structure and walk-forward design
  DESIGN_CONSIDERATIONS.md         design choices, lessons and evidence
  PROJECT_IDEA.docx                the approved project idea (post mentor discussion)
report/
  AMRD-DSAE_Final_Project_Report_v1.0.docx   final project report for mentor review
  figures/                         figures used in the report
phase1_baseline/                   Phase 1, release v1.0 (frozen)
  README.md
  AMRD-DSAE-v1.0.ipynb             executed notebook
  macro_data_cache*.parquet        macro cache and the dated 16 Dec 2026 snapshot
  V81_closure_evidence.json        evidence file written by the notebook
  docs/DISCLOSURES.md              change log, decisions and limits
  docs/DEPLOYMENT_PLAN.md          paper-trading plan (plan only)
  reports/health_check.html        results dashboard
```

## Quick start

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements-pinned.txt
export FRED_API_KEY="<your own key>"   # required; never commit it
cd phase1_baseline && jupyter lab
```

Open `AMRD-DSAE-v1.0.ipynb` and run all cells. Start Jupyter from `phase1_baseline/` so the notebook finds the cache and writes its evidence file there. Open `reports/health_check.html` in a browser to see the results without running anything.

## Versioning

**v1.0** is the release label for the Phase 1 baseline. It was built and executed as internal build **V8.3**. The labels V1 to V8.2 and V8.1c are earlier internal builds, summarised in [`phase1_baseline/docs/DISCLOSURES.md`](phase1_baseline/docs/DISCLOSURES.md). Two names inside the notebook still carry the internal label: the output file `V81_closure_evidence.json` and the console text printed by some cells.

## Data, licence and disclaimer

- **Copyright.** Copyright (c) 2026 Victor Chu. All rights reserved. EPAT claims no copyright in this work. See [LICENSE](LICENSE).
- Prices come from Yahoo Finance at run time and are not redistributed. Macro data come from FRED; check each provider's terms before redistributing data.
- This is research code from a course project. Past results, including out-of-sample results, do not predict future performance.
