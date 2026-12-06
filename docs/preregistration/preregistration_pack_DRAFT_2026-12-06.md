# Pre-registration Pack (DRAFT, not frozen)

**Thesis:** *Explainable AI for Machine Learning Asset Pricing in an Emerging Market: Evidence from the Indonesia Stock Exchange*
**Student:** Aksa, Business Analytics, BINUS University
**Draft version:** v0.1, prepared 6 December 2026
**Status:** NOT FROZEN. This document only counts as a pre-registration once you (1) resolve every item marked **[CONFIRM]**, (2) date it, and (3) store a copy you cannot silently edit (OSF private registration, or an emailed PDF to your supervisor) **before any model is fitted on the test period**.

**Legend**
- **[CONFIRMED]**: decided by the student (design file, 21 Oct 2026).
- **[CONFIRM]**: a proposed default (mostly from the 14 Oct mock-panel review). Not adopted until you accept or change it.
- **[OPEN]**: depends on a data check still to be run.

---

## Part A. Study frame

| Item | Pre-registered value | Status |
|---|---|---|
| Market and universe | All IDX common stocks, delisted included; LQ45 and KOMPAS100 as liquid sub-universes from each index's launch date | [CONFIRMED] |
| Data source | LSEG/Refinitiv Datastream + Worldscope | [CONFIRMED] |
| Frequency and target | Monthly; next-month excess return | [CONFIRMED] |
| Risk-free rate | 1-month SBI, spliced with the BI Rate (from 5 Jul 2005) and BI7DRR (from 19 Aug 2016), from BI SEKI; splice dates documented; no robustness series | [CONFIRMED] |
| Monthly conversion of the risk-free rate | Annual rate / 12 (simple) | [CONFIRM] |
| Training start | Earliest real (non-padded) data point; provisional 10 Aug 1977 | [OPEN]: padding check |
| Out-of-sample test start | January 2002 | [CONFIRMED] |
| AFC 1997–98 | Inside training only; used as a training-regime experiment (RQ3) | [CONFIRMED] |
| Sharia labels | Official DES from December 2007, point-in-time, semi-annual; no retroactive screen | [CONFIRMED] |
| KOMPAS100 launch date | 13 Jul 2007 or 10 Aug 2007 | [OPEN] |

### A.1 Data cleaning rules
| Rule | Pre-registered value | Status |
|---|---|---|
| Padded rows | Remove pre-IPO repeated values and post-delisting repeated prices | [CONFIRMED] in principle; detection rule [CONFIRM]: "a row is padding if price and volume are unchanged and volume is zero/missing, from the series start until the first change" |
| Delisting return | −30% for performance-related delistings; 0% otherwise when no final return is available | [CONFIRM] |
| Extreme returns | Monthly return > 300% that reverses within one month → missing | [CONFIRM] |
| Trading activity | Stock-month kept only with ≥ 10 trading days | [CONFIRM] |
| Price floor | Drop stock-months with price at the regulatory floor (Rp 50) | [CONFIRM] |
| Pre-Sep 1997 prices | Use local-board quotes; record any foreign-board series found | [CONFIRM] |
| Winsorisation | Features: 0.1/99.9% computed inside each training window only | [CONFIRM] |

### A.2 Features
| Item | Pre-registered value | Status |
|---|---|---|
| Characteristic list | **To be listed by name before freezing** (about 20–40 characteristics in the groups of Part C) | [CONFIRM]: list required |
| Reporting lags | Annual fundamentals ≥ 6 months after fiscal year-end; quarterly ≥ 4 months; market data ≤ 1 month | [CONFIRM] |
| Normalisation | Monthly cross-sectional rank mapped to [−1, 1] | [CONFIRM] |
| Missing values | Set to 0 after ranking (cross-sectional median); add a missing indicator when > 30% missing | [CONFIRM] |
| Correlation grouping | Group features with |Spearman ρ| ≥ 0.7 in the training window (hierarchical clustering); groups fixed per refit | [CONFIRM]: threshold |

---

## Part B. Models, validation and forecast evaluation (RQ1)

| Item | Pre-registered value | Status |
|---|---|---|
| Black-box models (8) | RF, Extra Trees, XGBoost, LightGBM, CatBoost, NN1, NN2, NN3 (GKX-style) | [CONFIRMED] |
| Glass-box models (3) | OLS, Elastic Net, EBM | [CONFIRMED] |
| Validation scheme | Walk-forward, expanding training window, tuning only inside each training window | [CONFIRMED] |
| Validation block | Fixed 24-month block at the end of each training window, rolled forward | [CONFIRM] |
| Refit frequency | Annual, each January | [CONFIRM] |
| Embargo | 1 month between training/validation and test | [CONFIRM] |
| Hyperparameter grids | **To be listed per model before freezing** (small grids + early stopping) | [CONFIRM]: grids required |
| Seeds | 10 per stochastic model per refit | [CONFIRMED] |
| Primary metric | Pooled out-of-sample R² against a **zero** forecast, denominator not demeaned (GKX) | [CONFIRM] |
| Secondary metrics | Monthly cross-sectional R²; Spearman rank IC (mean, t-stat, hit rate); R² vs historical mean labelled as robustness | [CONFIRM] |
| Reporting | All 11 models side by side, by size group | [CONFIRMED] |
| Formal test (one) | Best overall model vs best glass-box model, "best" chosen on **validation** performance. Diebold–Mariano (GKX-modified, cross-sectional mean loss differential, Newey–West SEs); Clark–West if the pair is nested | [CONFIRMED] |
| Significance level | 5%, two-sided | [CONFIRM] |
| Negative R² | A negative out-of-sample R² is a valid finding and will be reported as such | [CONFIRM] |

---

## Part C. Theory-check table (RQ2)

Adopted "as drafted" on 21 Oct [CONFIRMED]. Sign prior = expected direction of the ALE slope / mean SHAP dependence. Importance prior = expected rank band in the full sample. (F) = pre-2021 source, Bab 2 only. **Source status is updated after the fact-check (see the fact-check report).**

| Group (example variable) | Sign prior | Importance prior | RQ4 size/liquidity | RQ4 Sharia (Dec 2007+) | Confidence | Key sources |
|---|---|---|---|---|---|---|
| Value (B/M, E/P, CF/P) | + | High | Present in both | Similar | High | Li et al. 2023; Li, Wei & Zhang 2026 (value = CF/P in their 4-factor model); Sutrisno & Ekaputra 2016 (F); Ekaputra & Sutrisno 2020 (F) ⚑1 |
| Size (log market cap) | − | Medium–high | Driven by small/illiquid | Similar | Medium | Li et al. 2023; Miswanto & Putri 2023 ⚑2 |
| Profitability / quality (ROE, GP/A) | + | Medium | — | Lower in Sharia | Medium | Li et al. 2023; Foye & Valentinčič 2020 (F); Sunarsih & Sholihati 2023 ⚑3 |
| Investment / asset growth | − | Low | — | — | Low | Li et al. 2023; Foye & Valentinčič 2020 (F) |
| Momentum (12-1) | + or ≈0 | Low | Stronger in large/liquid | — | Medium | Li et al. 2023; Nanda 2021; Negara & Wibowo 2022 (proceedings); Hameed & Kusnadi 2002 (F) |
| Short-term reversal (1m) | − | Medium–high | Stronger in small/illiquid | — | Medium | Kusmayadi et al. 2024; Li et al. 2023; Nanda et al. 2026 ⚑4 |
| Long-term reversal (36-13) | − | Low | Small stocks | — | Low | **No supporting source** ⚑5 |
| Illiquidity (Amihud, zero-return days) | + | Medium | Higher in small/illiquid | — | Medium | Li et al. 2023; Leippold et al. 2022 (China); Butt et al. 2022 ⚑6 |
| Turnover | − | Medium–high | — | — | Low–medium | Hanauer & Kalsbach 2023 |
| Volatility / IVOL / MAX | − | Medium–high | Stronger in small/illiquid | — | Medium | Hanauer & Kalsbach 2023; Julianto & Ekaputra 2020 (F; MAX −1.6%/month, 2013–18) |
| Beta | ≈0 | Low | — | — | Medium | Li et al. 2023 |
| 52-week high | + | Medium–high | — | — | Low–medium | Hanauer & Kalsbach 2023 |
| Leverage | ≈0 | Low | — | Compressed by Sharia screen | Low | Li et al. 2023 |
| Dividend yield | + | Low–medium | — | — | Low | Li et al. 2023 |

**Fact-check flags (6 Dec 2026). Priors are unchanged; decide each one yourself** [CONFIRM]:
- ⚑1 The two Ekaputra–Sutrisno papers disagree: HML is redundant in 2016 but not in 2020.
- ⚑2 Miswanto & Putri: only 26 LQ45 stocks, 2015–2020. This is weak support for size (−).
- ⚑3 Sunarsih & Sholihati find **no** profitability effect (Sharia portfolios). This is null evidence against the row. Keep it as contrary evidence or drop it.
- ⚑4 Nanda et al. (2026) is **overnight** reversal from intraday data, not 1-month reversal. Supporting colour only.
- ⚑5 Miswanto & Putri test 6/12-month reversal, not 36-13. The row has no Indonesian source; decide whether to keep it (prior from theory only, confidence Low) or drop it.
- ⚑6 Butt et al. cover 20 emerging markets; Indonesia is not confirmed in the abstract. Treat it as emerging-market evidence until the full text is checked.
- Dharani et al. (2024) (Sharia factor +) and Rifqi (2016, F; Sharia performance cost, identification to confirm) inform only the Sharia column. Pre-register *which factors differ*, not a return direction.

**Importance-rank order to pre-register** [CONFIRM]: translate the bands into one ordered list of groups (ties allowed within a band), e.g. High → Medium–high → Medium → Low–medium → Low.

### C.1 Scoring rule [CONFIRMED with the table; details CONFIRM]
- **Sign score** per group: 1 if the bootstrap CI of the ALE/mean-SHAP slope excludes 0 with the predicted sign; 1 if the prior is ≈0 and the CI includes 0; 0 otherwise.
- **Importance score:** Spearman ρ between the pre-registered order and the realised grouped importance ranks (TreeSHAP/DeepSHAP mean |SHAP| and grouped permutation importance, reported separately), with bootstrap CI and a permutation null.
- **RQ4 heterogeneity score:** 1 if the predicted direction of the importance shift between subgroups is observed.
- **Theory-consistency rate:** share of groups scoring 1, reported per model and per XAI method.
- **Language rule:** results are described as "the model relies on / is associated with", never causal.

---

## Part D. XAI and agreement/stability (RQ2, RQ3)

| Item | Pre-registered value | Status |
|---|---|---|
| Glass-box explanations | OLS coefficients, Elastic Net coefficients, EBM shape functions | [CONFIRMED] |
| SHAP | Interventional TreeSHAP (trees; exact only in the interventional form, per Chen et al., 2023), background = random sample of the training window, size [CONFIRM: 1,000]; DeepSHAP (NN1–NN3) | [CONFIRMED] / size [CONFIRM] |
| Grouped permutation importance | n_repeats ≥ 10, on the test period | [CONFIRMED] |
| R²-drop importance | Refit without the feature group (refit-based; called **LOCO** / dropped-variable importance in Hooker et al., 2021, which does not use the term "LOOM") | [CONFIRMED] method; rename [CONFIRM] |
| ALE | Quantile bins [CONFIRM: 20], bootstrap confidence bands, only data-supported intervals interpreted | [CONFIRMED] / bins [CONFIRM] |
| Interactions | SHAP interaction values (trees); Friedman H-statistic (NNs) | [CONFIRMED] |
| Secondary (appendix) | LIME (repeated runs [CONFIRM: 10]); native Gini/gain importance, flagged as biased | [CONFIRMED] |
| Agreement statistics | Spearman ρ, Kendall τ_b, top-k overlap (k = 5, 10), sign agreement | [CONFIRMED] |
| Comparison axes | Across methods, models, refits, seeds, regimes | [CONFIRMED] |
| Inference | Block bootstrap CIs (≥ 500 draws, block length [CONFIRM: 12 months]); label-permutation null (10,000 shuffles); chance baseline k/(2p−k); Kendall's W across seeds and refits | [CONFIRMED] / block length [CONFIRM] |
| EBM vs ALE comparison | Common grid (ALE bin edges), centred curves, Spearman across grid points, frequency-weighted normalised L2, slope-sign agreement; described as the author's own construction | [CONFIRM] |
| Low-performance refits | Explanations from refit-years with OOS R² < 0 **or** rank IC ≤ 0 are flagged and reported separately; agreement statistics reported with and without them | [CONFIRM] |
| Multiple testing (RQ2/RQ3) | Holm correction within each family (one family per RQ × statistic); the single RQ1 test needs none | [CONFIRM] |

### D.1 Regimes (RQ3)
| Item | Pre-registered value | Status |
|---|---|---|
| Model | Hidden Markov Model | [CONFIRMED] |
| Inputs | Monthly market return, market realised volatility, IDR/USD change | [CONFIRMED] |
| Number of states | 2, with 3 as robustness, chosen before seeing test-period XAI results | [CONFIRM] |
| Estimation | Fitted on training data only at each refit (no look-ahead); regime of a test month = filtered (not smoothed) probability > 0.5 | [CONFIRM] |
| Named crises | 2008, 2013, 2020 alongside HMM regimes | [CONFIRMED] |
| AFC experiment | Compare explanation stability for refits with vs without 1997–98 in training | [CONFIRMED] |

---

## Part E. Subgroups (RQ4)

| Item | Pre-registered value | Status |
|---|---|---|
| Size/liquidity split | Large/liquid vs small/illiquid, by monthly cross-sectional median of market cap [CONFIRM: or terciles] and Amihud illiquidity | [CONFIRMED] split / cut-off [CONFIRM] |
| Sharia split | DES-listed vs non-DES, from December 2007 | [CONFIRMED] |

---

## Part F. Portfolios (RQ5)

| Item | Pre-registered value | Status |
|---|---|---|
| Sort | Stock-level sorts on model predictions, monthly rebalancing | [CONFIRMED] |
| Quintiles vs terciles | Quintiles in the full universe; terciles in LQ45/KOMPAS100 | [CONFIRM] |
| Weighting | Value-weighted with caps at the 80th percentile as headline; equal-weighted as robustness | [CONFIRM] |
| Returns | Gross only; transaction costs noted as a limitation | [CONFIRMED] |
| Metrics | Mean return, Newey–West t-stat, Sharpe ratio | [CONFIRMED] |
| Alpha models | CAPM, FF3, Carhart, FF5 + momentum, q-factor, Indonesian four-factor | [CONFIRMED] |
| Factor construction | Own data, NYSE-style breakpoints only | [CONFIRMED] |
| Note (flag, not a change) | Li, Wei & Zhang (2026) publish their Indonesian four-factor returns (Mendeley Data; idnfactors.online), and the JKP global factor data include Indonesia ("idn"). These could serve as a cross-check on your own factors | [CONFIRM]: use as cross-check or not |
| Thin-leg rule | ≥ 5 stocks per leg every month; months failing the rule are [CONFIRM: dropped and counted] | [CONFIRMED] rule / handling [CONFIRM] |
| Long leg | Reported separately (short selling largely infeasible) | [CONFIRM] |

---

## Part G. Compute fallback (pre-registered)

[CONFIRMED] If the one-refit pilot shows the full plan is infeasible: (1) fewer NN seeds; (2) drop NN2. [CONFIRM] Threshold that triggers the fallback: projected total compute > [CONFIRM: X] hours on the available machine.

---

## Part H. Deviations log

Any change after freezing is logged here with date, reason, and whether it was made before or after seeing test-period results.

| Date | Change | Reason | Before/after test results |
|---|---|---|---|
| | | | |

---

## Checklist before freezing

- [ ] Padding check done; training start fixed
- [ ] KOMPAS100 launch date fixed
- [ ] Characteristic list written out by name
- [ ] Hyperparameter grids written out per model
- [ ] Every [CONFIRM] item accepted or changed
- [ ] Theory-table sources pass the fact-check
- [ ] Supervisor has seen the document
- [ ] Dated copy stored where it cannot be silently edited
