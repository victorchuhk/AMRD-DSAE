# AMRD-DSAE v1.0: architecture

This document describes how the Phase 1 baseline is built: its data flow, components, validation structure and reproducibility mechanisms. The reasoning behind the choices is in [DESIGN_CONSIDERATIONS.md](DESIGN_CONSIDERATIONS.md). Figures quoted here come from the executed notebook `phase1_baseline/AMRD-DSAE-v1.0.ipynb`.

**Naming.** The notebook calls its major parts "Phases 1 to 5" and "Layers 0 to 16". To avoid confusion with the repository's project phases, this document calls the notebook's phases **engine stages** and keeps the notebook's "Layer" and "Step" numbers, so every component can be found in the notebook by its step number.

## 1. What the system does

AMRD-DSAE is a monthly, long-only allocator over ten ETFs. At each month-end it:

1. classifies the macro environment into one of four regimes (Goldilocks, Reflation, Slowdown, Stagflation);
2. selects a blend of six strategy sleeves suited to that regime;
3. sizes the blend with risk parity and a half-Kelly scalar;
4. passes the result through a risk overlay;
5. trades the next month, after costs.

The regime known at month-end T is used for the allocation held in month T+1.

## 2. System context

```
 Yahoo Finance (yfinance)                FRED
 ETF prices, SPY, ^TNX, VIX, VIX3M       CPIAUCSL, UNRATE, FEDFUNDS (CSV)
            |                            DFII10 (API, needs FRED_API_KEY)
            |                                     |
            |                       macro_data_cache.parquet
            |                       + dated snapshot (30-day max age)
            v                                     v
        +-----------------------  Jupyter notebook  -----------------------+
        |  AMRD-DSAE-v1.0.ipynb  (129 code cells, one shared configuration) |
        +--------------------------------+---------------------------------+
                                         |
          V81_closure_evidence.json   docs/DISCLOSURES.md   reports/health_check.html
          (evidence, written by run)  (decisions, limits)   (dashboard of results)
```

Prices are downloaded at run time and not stored. The macro series are cached to Parquet so a run can be repeated on the same inputs.

## 3. Processing pipeline

```
DATA (Layer 0)         download -> month-end resample -> monthly returns
   |                   release lag: CPI and unemployment shifted 1 month (N2)
   v
REGIME DETECTION (Layer 1)
   rules engine (macro thresholds)  --+
   GaussianHMM, 22 features, 3 states --+--> blending function --> final regime label
   |
   v
STRATEGY LIBRARY (Layer 3)    TSMOM, CSMOM, MR, DEF, CARRY, BRK
   regime-conditional blend weights  -> raw strategy weights per ETF
   |
   v
ALLOCATION (Layer 4)          risk parity across strategy streams (SLSQP)
   half-Kelly scalar (cap 0.25)        -> "combined" weights
   |
   v
RISK OVERLAY (Layer 5)        vol target 13% -> transition buffer -> concentration cap 35%
   -> drawdown stop -15% (re-entry -7.5%) -> regime VaR limits   (turnover budget off)
   |
   v
BACKTEST (Layers 2, 6)        weights lagged one month; one-way per-ETF cost, 10 bps
   |
   v
VALIDATION (Layers 11-14)     walk-forward folds -> drift monitors -> robustness tests -> OOS analytics
   |
   v
EVIDENCE (Layer 16)           closure studies, benchmarks, disclosure register
```

## 4. Component map

| Layer | Steps | Main functions | Role |
|---|---|---|---|
| 0 Infrastructure | 1, config, 2, 3 | `BacktestResults`, `download_etf_prices`, `download_macro_data`, `download_vix_data` | Constants, result container, data download and caching |
| 1 Classification | 4 to 11 | `build_macro_features`, `classify_rule_regime`, `build_hmm_features_v3`, `fit_gaussian_hmm_v2`, `map_hmm_states_to_regimes_v2`, `combine_rule_and_hmm_regimes_v3`, `build_regime_table_with_hmm_v3` | Macro features, rules regime, HMM regime, blended final regime |
| 2 Portfolio infrastructure | 12 to 15, 34 | `build_monthly_weights_from_regime`, `apply_volatility_overlay`, `backtest_regime_strategy`, `build_performance_summary`, `compute_equal_weight_benchmark` | Weights from labels, vol scaling, backtest and cost engine, performance metrics |
| 3 Strategy library | 21 to 27 | `compute_tsmom_weights`, `compute_csmom_weights`, `compute_mean_reversion_weights`, `compute_def_weights`, `compute_carry_weights`, `compute_brk_weights`, `build_strategy_weights` | Six strategy sleeves and the regime blender |
| 4 Allocation | 29 to 29.4 | `compute_risk_parity_strategy_weights`, `compute_kelly_strategy_weights`, `compute_combined_allocation`, `build_strategy_weights_v5` | Risk parity, half-Kelly, combined allocation |
| 5 Risk overlay | 30 to 33 | `compute_rolling_var_es`, `apply_drawdown_stop`, `apply_concentration_cap`, `apply_turnover_budget`, `apply_regime_transition_buffer`, `apply_regime_var_limits`, `tag_stress_periods` | Risk controls and diagnostics |
| 6 Run module | 16, 17 | `run_dynamic_regime_model_with_hmm` | In-sample end-to-end run |
| 7 Parameter validation | 23.1, 29.5, 29.6, 31.3 | `run_mr_investigation`, `compare_allocation_methods` | Choice of mean-reversion parameters, allocation method, cap audit |
| 8 Model diagnostics | 11.1, 17.1, 20 | `compare_gmm_vs_hmm` | GMM vs HMM, feature audit, transition matrix |
| 9 Performance reporting | 14.1, 18, 19, 28, 34.1 | | Cost audit, SPY comparison, charts, attribution |
| 11 Walk-forward engine | 35 to 35.4 | `run_walk_forward_backtest`, `_fit_fold_model`, `_run_fold_pipeline`, `run_wf_fixed`, `stitch_oos_returns`, `run_event_anchored_wf` | Out-of-sample folds and stitched OOS series |
| 12 Drift detection | 36 to 36.3 | `run_cusum_all_folds`, `run_mahalanobis_all_folds`, `compute_oos_alignment_rate`, `run_wf_adaptive` | CUSUM and Mahalanobis monitors, cluster gate, adaptive variant |
| 13 Robustness | 37 to 38.4 | `run_mc_robustness_test`, `run_label_perturbation_test`, `run_threshold_sensitivity_grid`, `run_hmm_state_sweep`, `run_tc_sweep`, `run_lookback_sweep`, `run_blend_weight_sensitivity` | Monte Carlo, label perturbation, sensitivity sweeps |
| 14 OOS analytics | 39 to 39.2 | `compute_oos_attribution`, `compare_fold_designs`, `print_final_performance_summary` | Attribution, split-design comparison, scorecard |
| 15 Closure helpers | 34.9 | `active_fold_boundaries`, `train_end_with_embargo`, `predict_filtered`, `decode_states`, `fit_gaussian_hmm_warm`, `compute_vol_gate`, `apply_vol_gate` | Embargo, causal decoding, warm-start HMM, optional vol gate |
| 16 Closure evidence | 16.1 to 16.8 | `run_closure_ablation`, `run_refit_policy_study`, `run_turnover_cost_study`, `detection_lag`, `calibrate_perturb_rate`, `run_retrospective_slowdown_oos` | Evidence for each open item, benchmarks, disclosure register |

Layers 0 to 10 run on the full dataset and are **in-sample**. Layers 11 to 15 are **out-of-sample**. Layer 16 evaluates the closure of earlier open items.

## 5. Walk-forward architecture

The production out-of-sample series is **WF-Fixed**. For each fold the engine:

1. fits the scaler and the HMM on the training slice only (`_fit_fold_model`), and derives the state-to-regime mapping from that slice only;
2. drops the last 3 months of training data before the test window (embargo);
3. builds test-window HMM features with a 36-month warm-up of earlier data, so every test month has a label (N8);
4. decodes states causally with the forward-filtered state, not Viterbi (N7);
5. runs the same pipeline on the test slice (`_run_fold_pipeline`): blended regime, strategy weights, allocation, risk overlay, costs;
6. carries the drawdown-stop state into the next fold instead of resetting it.

Five folds are retained, with 2-year test windows: 2015 to 2016, 2017 to 2018, 2019 to 2020, 2021 to 2022 (flagged out-of-distribution) and 2023 to 2024. The first calendar fold is dropped because its training window is below the minimum. A parallel **event-anchored** variant uses fold boundaries aligned to macro episodes as a split-design diagnostic.

The robustness tests (perturbation, threshold grid, blend weights) reuse `_run_fold_pipeline` through its `regime_labels_override` and `blend_weights` arguments. Each prints an unperturbed baseline that must equal the production result.

## 6. Reproducibility mechanisms

| Mechanism | Detail |
|---|---|
| Single configuration | All structural constants are defined once in the configuration cell and passed explicitly into functions |
| Switchable closure changes | Each change since V7 has a switch (for example `WF_EMBARGO_MONTHS`, `WF_WARM_START_HMM`, `WF_CAUSAL_DECODE`, `WF_LABEL_WARMUP`, `MACRO_RELEASE_LAG_MONTHS`), so its effect can be reproduced or removed |
| Data cache | Macro series cached to `macro_data_cache.parquet`; refreshed if older than 30 days; a dated snapshot is written on every download |
| Provenance | `RUN_PROVENANCE` records the run inputs; the notebook writes `V81_closure_evidence.json` |
| No silent fallback | A missing `FRED_API_KEY` stops the run; the breakeven proxy exists only for smoke tests and is marked non-reportable |
| Seeds | HMM starts use a base seed plus an index; the seed-flip rate in v1.0 is 0.00% |
| Environment | `requirements-pinned.txt`, verified against the interpreter recorded in the notebook |

## 7. Code organisation and its limits

The system is one executed Jupyter notebook with 129 code cells and shared global state. This was chosen so every step shows its output next to its code for review. The cost is that:

- functions read module-level globals in places, so cell order matters;
- there is no package, no unit-test suite and no continuous integration, so regression checks are the notebook's own baselines;
- the notebook must be run top to bottom.

The notebook's data step re-downloads data and the end date runs to today, so a rerun on a later date produces different figures than the 16 December 2026 run.

## 8. Outputs

| Output | Produced by | Purpose |
|---|---|---|
| Notebook outputs | Every step | Primary evidence |
| `V81_closure_evidence.json` | Layer 16 | Machine-readable evidence per open item (file name kept from the V8.1 build) |
| Disclosure register | Step 16.8 and `docs/DISCLOSURES.md` | What the result is, what it is not, and which decisions were the owner's |
| `reports/health_check.html` | Built from the executed outputs | Dashboard for review |

## 9. Repository layout

```
README.md
requirements-pinned.txt
docs/ARCHITECTURE.md            this document
docs/DESIGN_CONSIDERATIONS.md   design choices and their reasons
docs/PROJECT_IDEA.docx          the approved project idea (post mentor discussion)
report/                         final project report (.docx) and its figures
phase1_baseline/                the v1.0 notebook, data cache, evidence, dashboard, disclosures
```
