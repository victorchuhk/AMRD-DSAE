# AMRD-DSAE v1.0: design considerations

This document records why the model is built the way it is, what was tried and rejected, and how each choice held up against the v1.0 evidence. The structure of the system is in [ARCHITECTURE.md](ARCHITECTURE.md).

Sources: the narrative cells of the executed notebook, the engine documentation written for the earlier V7 build, and the v1.0 results. Where V7 documentation and the v1.0 notebook differ, the v1.0 notebook is followed.

## 1. Design principles

| Principle | What it means in the model |
|---|---|
| No look-ahead | The regime known at month-end T drives the allocation held in month T+1; all weights are lagged one month; macro series are lagged to their publication dates; scalers and HMMs are fitted on training slices only |
| Explainable by construction | Every allocation traces to a macro indicator, a strategy signal and a risk control. The rules engine is kept as the economic anchor |
| Rules as the anchor, HMM as refinement | The HMM may confirm or adjust borderline labels but is not allowed to replace macro logic |
| Frozen structural parameters | A "constitutional" set of parameters is held fixed across all out-of-sample folds, so folds cannot be tuned one by one |
| Switchable changes with rules set beforehand | Each change since V7 is a switch, with an adopt or not-adopt rule written before its result was seen |
| Report what is found | Results below the project's own targets are reported as such, and decisions made by the project owner are labelled as owner decisions |

## 2. Problem framing

**Four regimes from a 2 x 2 grid.** Inflation (high or low) crossed with growth (strong or weak):

| | Low inflation | High inflation |
|---|---|---|
| Strong growth | Goldilocks | Reflation |
| Weak growth | Slowdown | Stagflation |

**Monthly frequency.** Macro series arrive monthly, so the regime signal is monthly. Monthly rebalancing also keeps turnover and costs manageable for an ETF allocator. The consequence, discussed in section 10, is a small sample (about 224 in-sample months).

**Objective.** Risk-adjusted outperformance versus a fully invested equity benchmark (better Sharpe, Calmar and drawdown), not raw return. The v1.0 evidence does not show that objective being met (section 9).

## 3. Universe

Ten long-only ETFs chosen to span the four regimes: GLD (gold), XLE (energy), DBA (agriculture), VNQ (REITs), XLP (staples), XLU (utilities), TIP (TIPS), BIL (T-bills, the cash buffer), TLT (20-year Treasuries) and QQQ (growth equity). SPY is the benchmark and is not held.

Design points:

- **Fixed universe.** The same ten ETFs are tradable in every regime; the regime changes the mix, not the set. This keeps data stable and turnover low.
- **TLT and QQQ were added in the strategy build** so that flight-to-safety and growth exposure exist.
- **A static reference weight table** (`REGIME_WEIGHTS`) assigns hand-set ratios per regime. It drives the early regime-only portfolio. In the production path the regime instead selects strategy blend weights.
- **Cash is a regime-aware asset.** BIL is the landing place for the drawdown stop and the vol overlay.

## 4. Regime detection

### 4.1 Rules engine (macro prior)

A month is "high inflation" if year-on-year CPI is at least 3.0%, annualised 3-month CPI is at least 3.0%, or the 10-year breakeven (T10YIE) is at least 2.75%. It is "weak growth" if the 3-month change in unemployment is at least 0.30 percentage points. The four combinations give the four labels. A real-policy-rate threshold (0.50) is computed but deliberately not used in the label, since adding a tight-policy condition was removed during calibration.

Rationale: deterministic, inspectable, and anchored in observable macro data.

### 4.2 GaussianHMM overlay

| Setting | Value | Reason (as recorded) |
|---|---|---|
| States | 3 | A 4-state model was over-parameterised for 10 ETFs and 22 features (43.6% agreement with the rules, one state dominating) |
| Starts | 30 random initialisations, best likelihood kept | A single start collapsed in early versions |
| Covariance | full | Captures cross-feature dependence |
| `min_covar` | 1e-2 | Raised from 1e-4 to prevent state collapse in short training windows |
| Scaling | `StandardScaler`, fitted on training data only | Needed for walk-forward reuse and to avoid leakage |
| Refits | Warm-started from the previous fit | Keeps state identities stable |
| Decoding | Forward-filtered (causal) | Viterbi uses future observations inside the test slice (finding N7) |

The 22 features combine macro series (inflation, unemployment change, breakeven, policy rate) with faster market signals: realised volatility of the ETF basket, a volatility-regime flag, cross-asset spreads (gold vs energy, TIPS vs cash, defensive spread), multi-horizon returns and rolling correlations.

HMM states are mapped to regimes using each state's average inflation, growth and policy profile, with the mapping derived from the training slice only.

### 4.3 Blending

Up to seven prioritised override rules reconcile the rules label and the HMM label (the reflation-cooling rule was disabled after it pushed labels back to Goldilocks), among them: volatility escalation fires the HMM stress state, both-agree confirmations, protection of the rules-based stagflation label, and a 0.10 unemployment-change condition for demoting Goldilocks to Slowdown. The intent is "rules = macro common sense, HMM = market-sensitive filter".

### 4.4 Why an HMM and not a GMM

A Gaussian mixture model was compared with the HMM (Step 11.1). Adjusted Rand index between the two label sets was 0.719, so they broadly agree. Monthly switching rates were similar (GMM 14.1%, HMM 15.5%). The HMM was kept because it models persistence between months and its dominant state has an economic reading, while the GMM's dominant cluster is an artefact of ignoring time order. Information criteria could not be compared between the two (different likelihoods).

## 5. Strategy library

Six sleeves, each with regime-conditional behaviour:

| Sleeve | Mechanism | Regime-conditional element |
|---|---|---|
| TSMOM | Each ETF versus its own past return | Lookback 12 months in Goldilocks, 3 in Reflation, 12 in Slowdown and Stagflation (the last two are convention: too few months to optimise) |
| CSMOM | Rank the ETFs, hold the top few | Weight by regime |
| MR | Z-score versus rolling mean, enter on oversold | Regime-specific z-score lookback and threshold: 6-month and -1.0 in Goldilocks, 3-month and -1.0 in Reflation, 6-month and -1.5 in Slowdown and Stagflation. The regime-conditional design was adopted after the Step 23.1 investigation |
| DEF | Volatility-triggered rotation to TLT, GLD and BIL | Dominant in Slowdown (50%) and Stagflation (45%) |
| CARRY | TIPS versus long Treasury spread as an inflation signal | Large in Slowdown and Stagflation (30%) |
| BRK | Rolling 6-month high breakout with a 2% minimum | Reflation (20%) |

A seventh volatility strategy was folded into DEF: in a long-only ETF portfolio both reduce to the same vol-triggered defensive rotation.

Blend weights per regime (`STRATEGY_BLEND_WEIGHTS`):

| Regime | TSMOM | CSMOM | MR | DEF | CARRY | BRK |
|---|---|---|---|---|---|---|
| Goldilocks | 30% | 25% | 15% | 5% | 20% | 5% |
| Reflation | 30% | 25% | 5% | 5% | 15% | 20% |
| Slowdown | 5% | 5% | 5% | 50% | 30% | 5% |
| Stagflation | 5% | 0% | 15% | 45% | 30% | 5% |

These weights are hand-set from the strategy-architecture reasoning, not estimated.

## 6. Allocation

| Method | Description | Result in the build |
|---|---|---|
| Blend | Fixed regime blend weights | Baseline |
| Risk parity | SLSQP minimises dispersion of risk contribution across strategy return streams | Lower volatility and drawdown |
| Kelly | Half-Kelly (`f = 0.5 mu / sigma^2`), estimated from the prior 12 months, capped at 0.25 per strategy | Higher return, higher drawdown |
| **Combined** (production) | Risk parity sets the mix; Kelly sets the total deployment scalar (0 to 100%, no leverage) | Best in-sample Sharpe in the build |

Guards: estimation uses only data strictly before each month; before 6 months of history the engine falls back to the equal-weight blend; allocation works on strategy return streams, not raw ETFs.

In v1.0 the "blend" method scored higher out of sample (0.474) than "combined" (0.405). It was recorded as a shadow candidate and not adopted, because choosing it after seeing the out-of-sample result on the same window would be a post-hoc selection.

## 7. Risk overlay

Order of application, with parameters:

| Order | Control | Parameter | Intent |
|---|---|---|---|
| 1 | Volatility overlay | Target 13% annualised | Scale exposure to a risk budget |
| 2 | Transition buffer | 50% new / 50% prior weights in the month after a regime change | Reduce whipsaw at borderline transitions |
| 3 | Concentration cap | 35% per ETF (BIL exempt), excess to BIL | Prevent single-asset blow-up |
| 4 | Turnover budget | 50% monthly one-way | **Off** in all out-of-sample runs (owner and faculty decision); the cap's drag was measured instead (about 0.015 Sharpe at per-ETF costs) |
| 5 | Drawdown stop | Exit at -15%, re-enter at -7.5%; state carried across folds | Hard loss limit |
| 6 | Regime VaR limits | 95% in Goldilocks and Reflation, 97.5% in Slowdown, 99% in Stagflation | Graduated soft control |

Smoothing is applied before capping, and capping before stopping, to avoid dampening the same change twice. VaR and expected shortfall (historical simulation, 36-month window) are reported as diagnostics.

Evidence at v1.0: the controls lower the Sharpe ratio (ablation 0.4046 to 0.3832 to 0.3688 as controls are added), so they are justified as drawdown protection, not as return enhancement. The drawdown stop was never triggered out of sample.

## 8. Transaction costs

One-way cost per ETF leg at 10 bps: `cost = turnover x 10 / 10,000`, with turnover as the sum of absolute weight changes. A verification step confirmed the identity holds exactly for every month (no double-counting of buy and sell). A per-ETF cost schedule is used as an assumed sensitivity, not as desk data. The break-even cost for the v1.0 result is about 46 bps flat.

## 9. Validation design

| Choice | Reason |
|---|---|
| Expanding-window walk-forward with 2-year test folds | Mimics periodic refitting; only past data used in each fold |
| 3-month embargo before each test window | Limits leakage from overlapping features (purging idea from financial machine-learning practice) |
| Causal decoding and 36-month warm-up | A desk would see only filtered states, and every test month needs a label |
| Drawdown state carried across folds | A real portfolio does not reset its drawdown at a fold boundary |
| WF-Fixed is primary; WF-Adaptive is conditional | The adaptive variant is run only if drift triggers cluster near known breaks; in v1.0 it was not run (gate 50% < 70%) |
| Strict fold rule | The "5 of 6 folds positive" criterion is scaled to all retained folds (5 of 5). v1.0 gives 4 of 5 and is reported as failed |
| One Sharpe definition | Arithmetic mean over standard deviation times the square root of 12, risk-free rate 0. Geometric Sharpe is reported separately; excess Sharpe over cash is a secondary metric |
| Benchmarks on the same universe and costs | SPY, volatility-matched SPY, 60/40, equal-weight, risk parity (BIL excluded) |
| Monte Carlo with 6-month blocks, 1,000 paths | Block resampling preserves regime autocorrelation that i.i.d. resampling destroys |
| Label perturbation limited to adjacent regimes at 10% | Misclassifications occur at regime borders; 10% is the gate (an owner decision), 1% is the seed-noise calibration |
| Shuffled-label control | Distinguishes robustness to label error from labels carrying no information |
| Sensitivity sweeps | Threshold grid, HMM state count, costs, lookback, blend weights |

The perturbation, grid and blend tests run the production fold pipeline (finding N11), so their baselines match the headline result.

## 10. Lessons from the build history

| Stage | Problem found | Fix |
|---|---|---|
| Early HMM | One state held 81% of months and 0.45% of labels were overridden; the HMM was effectively dead code | Scaling, 30 starts, 22 features including faster market signals, recalibrated thresholds, `min_covar` raised |
| Scaling | A per-call z-score refitted on the full sample | `StandardScaler` object stored and reused per fold |
| T10YIE data | A fallback replaced the breakeven with a flat real yield when no FRED key was set (N1) | FRED key required; no silent fallback |
| Macro timing | CPI and unemployment used before their publication dates (N2) | One-month release lag; out-of-sample Sharpe 0.485 to 0.405 |
| HMM decoding | Viterbi labels used future observations within the test slice (N7) | Forward-filtered decoding |
| Unlabelled months | 17 test months had no HMM label (N8) | 36-month feature warm-up; common-window Sharpe 0.532 to 0.405 |
| Test harness drift | Perturbation, grid and blend tests did not run the production pipeline (N11) | They now call `_run_fold_pipeline` and print a matching baseline |
| Metric drift | Sharpe computed two ways (N10) | One definition everywhere |

The pattern: each correction lowered the reported result, and the reported figure moved from about 0.63 in the earlier build to 0.405.

## 11. How the choices held up (v1.0 evidence)

| Design choice | Evidence | Assessment |
|---|---|---|
| Walk-forward with release lag, warm-up, embargo, causal decoding | Corrections found and quantified; harness checks match | Appropriate |
| Fixed ETF universe, monthly, long-only, with costs | Implementable; break-even about 46 bps | Appropriate, though the 5 bps cost-ceiling gate fails |
| Rules plus HMM | 0 label overrides out of sample; 2, 3 and 4 states give identical results; every refit policy gives 0.4046; shuffled labels score as well as real labels in 83% of 100 trials | The HMM adds no demonstrated value out of sample; with 22 features, full covariance and about 200 observations it is over-parameterised |
| Regime-conditional strategy blend | Blend without the regime stage scored 0.474 against 0.405 | Regime stage not shown to add value |
| Hand-set regime weight tables | Slowdown and Stagflation have 6 and 1 out-of-sample months; two regimes cannot be estimated | Untested priors |
| Risk overlay | Lowers Sharpe; stop never triggered | Insurance, not return |
| Benchmark standing | SPY 0.833, equal-weight 0.667, 60/40 0.618, risk parity 0.597, against 0.405 | The strategy trails simple alternatives net of costs |
| Statistical power | 115 out-of-sample months; Sharpe standard error about 0.3 | Gates cannot separate small differences; several (state count, legacy absolute gate, grid judged on level) cannot discriminate |
| Tuned parameters | Thresholds, lookbacks, targets and stops were set through repeated analysis of one dataset | The out-of-sample window is not an untouched holdout; 0.405 is probably still optimistic |

The strongest outcomes of the build are the validation discipline and the disclosure of limits. The model design itself is not shown to meet the project's objective.

## 12. Constitutional parameters (v1.0)

| Parameter | Value |
|---|---|
| HMM states, starts, `min_covar` | 3, 30, 1e-2 |
| Rules thresholds | CPI y/y 3.0, CPI 3-month annualised 3.0, T10YIE 2.75, unemployment 3-month change 0.30 |
| Vol target | 13% |
| Transaction cost | 10 bps one-way per ETF leg |
| Kelly | fraction 0.5, cap 0.25 |
| Drawdown stop and re-entry | -15%, -7.5% |
| Concentration cap | 35% |
| Turnover budget | off (50% monthly if enabled) |
| Walk-forward | minimum-training rule enforced; warm-up 36 months; embargo 3 months |
| Drift monitors | CUSUM window 24 months, minimum trigger spacing 6; Mahalanobis OOD at the fold's 95th training percentile for 3 consecutive months |
| Monte Carlo | 1,000 paths, 6-month blocks |
| Perturbation | 500 iterations, 10% gate rate |
| Macro release lag | 1 month on CPI and unemployment |
