# AMRD-DSAE v1.0 (Phase 1 baseline): change log, decisions and disclosures

**Version labels.** v1.0 is the release label for the Phase 1 baseline. Internally it was built and executed as **V8.3**. The labels V1 to V8.2 and V8.1c are earlier internal builds, kept in this file as the audit trail; their notebooks are not part of this repository. Where the text below says V8.3 it means v1.0.

Status: v1.0 is the reportable run and is frozen. Figures from earlier builds are marked as such. Every v1.0 figure must be taken from the executed notebook (Step 16.7, Step 16.8 and `V81_closure_evidence.json`), not from this file.

## 00. What V8.3 changes against V8.2 (test harnesses and commentary only; no strategy change)

| Ref | Change | Evidence |
|---|---|---|
| H1 | Threshold-grid test now runs the production fold pipeline with the perturbed labels | V8.2: calibrated grid point 0.527 against production 0.4046 (harness drift). V8.3 smoke run: 0.4046, difference +0.0000 |
| H2 | Blend-weight sensitivity now runs the production pipeline and prints its own unperturbed blend baseline | Baseline 0.4737 equals the Step 38.5 blend rerun exactly |
| T1 | Commentary that contradicted the numbers is now computed or removed | Cost-sweep text (engine Sharpe at 10 bps, Calmar against SPY), Step 37.2 gate text, grid text, Mahalanobis agreement wording, Monte Carlo and event-anchored notes |
| T2 | Allocation comparison no longer says "consider for V8" | Blend is recorded as a shadow-evaluation candidate, not adopted (post-hoc, same OOS window) |
| R | Register lines renumbered, WF-Adaptive skip stated | Line 16 (harness consistency), line 17 (WF-Adaptive skipped) |

The headline numbers do not change from V8.2: Sharpe 0.4046 (arithmetic), return 2.01%, max drawdown −8.04%, 4 of 5 folds positive.
Threshold-grid and blend-sensitivity numbers in V8.3 supersede those in V8.2, which were produced by drifted harnesses.

## 0. What V8.2 changes against V8.1c (read first)

| Ref | Change | Effect on the result |
|---|---|---|
| **N2** | CPI and unemployment lagged one month to their publication dates (`MACRO_RELEASE_LAG_MONTHS = 1`) | V8.1c overstated the result. Diagnostic (n_init 30): Sharpe 0.485 → 0.405, max DD −6.1% → −8.0%, annual return 2.3% → 2.0% |
| N4 | Macro cache max age 30 days, dated snapshot on each download, provenance line | Reproducibility, no result change |
| Mahal | Step 36.1 test features built with warm-up | Negligible for the headline (WF-Adaptive only) |
| N5 | Equal-weight, inverse-vol (ex-BIL) and BIL cash rows in Step 16.5c | Shows whether the regime layer beats static baselines |

Expectation for the full V8.2 run: Sharpe about 0.40 arithmetic. Confirm against the executed notebook. The 0.70 and 4% targets are not met.

## 1. How to read the headline result

| Item | Statement |
|---|---|
| Sharpe definition | One definition throughout: arithmetic `mean/std × √12`. Annualised return / vol is reported separately as `cagr_vol` |
| Targets | The 0.70 Sharpe target and 0.65 gate are read against the arithmetic definition |
| V8.1 result (superseded) | Sharpe 0.579 arithmetic / 0.563 geometric, 115-month OOS. It was inflated by 17 unlabelled test months (see N8) |
| V8.1c (audit trail, no release lag) | About 0.485 arithmetic / 0.465 geometric. Overstated by the missing publication lag |
| V8.2 expectation | About 0.405 arithmetic / 0.382 geometric from a diagnostic run (n_init 30). Confirm against the full run |
| Overall verdict | The Sharpe ≥ 0.70 and annual return ≥ 4% targets are not met. Do not describe them as passed |

## 2. Changes made in V8.1 / V8.1c

| Ref | Change | Effect |
|---|---|---|
| R-I | Minimum training window 7 → 10 years, enforced | Fold 1 is skipped, 5 folds remain |
| R-II | Adaptive refits driven by CUSUM only | The V8.1 "fixed vs adaptive" gap was a labelling artefact |
| R-III | Vol-conditional gate evaluated | Not adopted (lowered Sharpe) |
| R-IV | Warm-start HMM | No OOS effect |
| R-V / N7 | 3-month embargo, causal (filtered) decoding | Small cost |
| R-VI | 2000–04 retrospective test | Partial: very few Slowdown months |
| R-VII | Turnover-cap cost study | Uses an assumed per-ETF cost schedule |
| R-VIII | NBER detection lag | Partial: COVID only |
| R-IX | PERTURB_RATE 0.10 is the gate | Owner decision (see 3) |
| N1 | FRED-key-less run now stops | Prevents a silently wrong T10YIE |
| N8 | Label warm-up | Removes 17 unlabelled early-fold months. Lowers the headline Sharpe |
| N10 | One Sharpe definition | Removes the 0.465 vs 0.485 inconsistency |
| N11 | Perturbation harness runs the production fold pipeline | Its unperturbed run now equals production |
| 16.5b | Label-sensitivity sweep and shuffled-label control | Informational. Tests whether labels carry information |
| 16.5c | Risk-matched benchmarks and break-even cost | Vol-matched SPY, 60/40 SPY/TLT, and the flat cost at which Sharpe reaches zero |
| 16.8 | Disclosure register | Printed from the run itself |
| N13 | Stale V7 numbers in narrative cells marked as superseded | Text only, no computed value changed |

## 3. Decisions made by the project owner (no faculty review)

| Decision | Choice | Rationale | Caveat |
|---|---|---|---|
| PERTURB_RATE gate | 0.10 adjacent-regime flips, degradation ≤ 0.10 vs the harness's own unperturbed run. 0.01 is shown as seed-noise calibration only | The measured seed-flip rate (≈0%) reflects HMM seed noise, not live label error. The HMM is inert OOS | Limit fixed before the run. A negative degradation means the gate cannot fail, and it must be read with Step 16.5b |
| Positive-fold rule | Option A: strict. The original "5 of 6" is scaled to ALL retained folds (5 of 5) | Model integrity over a looser reading | V8.1 gave 4 of 5, so the rule is expected to FAIL. Report it as failed |
| Cost schedule | Per-ETF costs are an assumption | No desk TCA available | Treat flat-cost Sharpes as the safer reference |
| `RULES_T10YIE_THR` | Kept at 2.75 | Owner choice | |
| HMM role (B6) | Describe the system as a rules-based allocator with the HMM as a monitoring/diagnostic layer | 0 OOS label overrides; a rules-only run gives the same result | Do not claim the HMM adds out-of-sample value |
| Headline vs targets (B7) | Report the Sharpe ≥ 0.70 and return ≥ 4% targets as NOT met, shown next to risk-matched benchmarks | Honest comparison for a ~5% vol strategy | No retuning to pass a target |
| Costs (B8) | Keep the 5–30 bps sweep, disclose the per-ETF schedule as assumed, add break-even cost; measure real slippage in paper trading | No desk TCA available | Absolute net figure unverified |
| R-VI / R-VIII (B9) | Closed as partial and disclosed. Treat the Slowdown allocation as untested out of sample | Extending the evidence is high effort and low payoff | Monitor or cap slowdown weights in paper trading |

## 4. Limitations to state in the report

1. **Not an untouched holdout.** The HMM diagonal limit, PERTURB_RATE, several gates and the fold rule were set or changed after earlier results on the same OOS window. Version history V1 → V8.1c used the same data to guide design.
2. **HMM role.** Out-of-sample, the final label equals the rules label (0 true overrides in V8.1). The OOS result is effectively a rules-based result. The HMM adds no demonstrated value out of sample.
3. **Label informativeness.** A passing perturbation gate means robustness only if the labels carry information. Step 16.5b tests this against shuffled labels. Quote its verdict.
4. **Low statistical power.** 5 folds of about 24 months each. The annualised Sharpe standard error for one fold is about 0.7. The positive-fold count and the Sharpe level have wide error bars.
5. **Evidence partially open.** R-VI (few Slowdown months) and R-VIII (COVID only) do not support a general claim. The scorecard now marks them as partial.
6. **Costs.** Net performance depends on an assumed cost model.
7. **Live-trading gap.** Macro data in a backtest are revised values. Live labels will use first-release data. The size of that effect has not been measured. A real-time vintage comparison (FRED/ALFRED) is a go-live checklist item.
8. **Relative performance.** Smoke-run figures (to be confirmed by the full run): the strategy earned about 2.3% a year at about 5% volatility, against about 4.1% for SPY scaled to the same volatility and about 6.5% for a 60/40 SPY/TLT portfolio. The Sharpe of the strategy (about 0.49) is below both SPY (0.83) and 60/40 (0.62). On this evidence the strategy does not beat simple alternatives.
9. **Cost headroom.** In the smoke run the net Sharpe reached zero at about 52 bps flat one-way cost (about 5 times the 10 bps reference). This is a headroom figure, not a claim about actual costs.
10. **Production gate.** The evidence supports a paper-trading stage, not live capital. Open before go-live: the first-release (vintage) data effect, measured slippage, and performance against buy-and-hold.

## 5. Open items not addressed in code

- Mahalanobis/OOD features (Step 36.1) have no label warm-up. Impact not assessed.
- Macro-cache max-age rule, deployment refactor, N2–N6 items: not started.
- Dashboard `v8_1_health_check.html` documents the V8.1 run and must be rebuilt from V8.1c outputs.
- Claude Doc §1.4 statuses are stale.

## 6. Findings made while building V8.2

| Finding | Evidence (diagnostic runs, n_init 30) | Consequence |
|---|---|---|
| **N2: no release lag on CPI and unemployment.** The macro features use month-end CPI and UNRATE values that were published during the following month | Lagging CPIAUCSL and UNRATE by one month: OOS Sharpe 0.485 → 0.405 (geometric 0.465 → 0.382), max DD −6.1% → −8.0%, ann. return 2.3% → 2.0%, Fold 4 Sharpe 0.80 → 0.53. Labels barely change | **V8.1c overstates the OOS result by about 0.08 Sharpe.** V8.2 applies the lag by default and is the reportable result |
| Mahalanobis features without warm-up (Step 36.1) | OOD flag months identical in Folds 2 to 5, including the OOD Fold 5 (13 months, first flag 2021-12). Fold 6: 22 flagged months with warm-up against 19 without, first flag 2023-03 against 2023-06 | Negligible for the headline. It feeds WF-Adaptive only. Fixed in V8.2 |
| Histogram `bins` error | `n_bins = min(50, n_iter // 8)` is 0 when `n_iter` is 3 and 50 at 500 | Only appears with fewer than 8 iterations |
| Inverse-vol benchmark first draft | BIL (T-bills) absorbed the book and gave Sharpe 1.79 | Risk-parity row now excludes BIL |
| Inverse-vol baseline and cash | The risk-parity row excludes BIL. A separate BIL buy-and-hold row shows the cash return | Compare the strategy with cash as well as with the static baselines |

## 7. Limitations that remain in V8.2

- Latest-vintage (revised) macro data are still used (N3). The release lag removes the timing look-ahead but not the revision effect.
- The one-month lag is an assumption about publication timing.
- Rule thresholds were set on unlagged data and were not re-tuned, by design.
