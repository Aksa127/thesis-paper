# Thesis Design: Confirmed Version (21 October 2026)

**Student:** Aksa, Business Analytics, BINUS University
**Title (working, kept):** *Explainable AI for Machine Learning Asset Pricing in an Emerging Market: Evidence from the Indonesia Stock Exchange*
**Status:** Every item below was confirmed with the student on 21 Oct 2026. This file supersedes the 14 and 21 Oct handovers wherever they differ. The full handover (`claude/handover_thesis_session_2026-10-21.md`) stays as the detailed record (data facts, panel review, citation corrections, theory table).

---

## 1. The research in one sentence

This thesis tests whether machine learning can predict Indonesian stock returns, and whether explainable AI can reliably show why.

---

## 2. Data and sample

| Element | Confirmed decision |
|---|---|
| Market | Indonesia only. All IDX common stocks, **delisted included** (no survivorship bias) |
| Source | Refinitiv/LSEG Datastream + Worldscope |
| Frequency, target | Monthly; next-month **excess** return |
| Go/no-go count | **Run; failed** (fewer than 100 stocks/month with prices and fundamentals in 1990–96) |
| Main design | **Fallback design is now main.** The 1997–98 Asian Financial Crisis (AFC) sits **inside training** |
| Training start | **Provisional: from the earliest data point, 10 Aug 1977**, after removing padded rows. Student will decide after running the padding check. Only ~1 firm was listed in 1977 and ~24 in 1988, so early training months are very thin; tree models and NNs are hurt most (Choi, Jiang & Zhang, 2025). Report the monthly stock count in Bab 4. Portfolio sorts and factor construction are unaffected: they run only in the test period (2002+, ~300 stocks), using the ≥5-stocks-per-leg rule (Jensen, Kelly & Pedersen, 2023) |
| Padding check | **Student will check** whether pre-listing rows are Datastream padding (repeated values before a stock's real IPO). Padded rows must be removed; if most pre-1990 rows are padding, the effective training start moves to when real data begins |
| Out-of-sample test start | **January 2002** |
| Out-of-sample crises | 2008, 2013, 2020 |
| AFC role | **Training-regime experiment** in RQ3: compare explanation stability for refits with and without 1997–98 in training. "Predicting the AFC" is **removed** from title and Background |
| Validation | Walk-forward, expanding window, periodic refit, tuning only inside each training window |
| Risk-free rate | **1-month SBI (Sertifikat Bank Indonesia), spliced with the BI Rate (from 5 Jul 2005) and BI7DRR (from 19 Aug 2016)**, from BI SEKI, with splice dates documented. Changed from the 10-year bond on 21 Oct: no 10-year yield series exists for the 1990s (tradable FR bonds from 1999–2002; CEIC monthly series from Oct 2008). **No robustness series** (confirmed 21 Oct); be ready to explain the splice verbally |
| Sharia labels (RQ4) | **Official DES from December 2007 only**, point-in-time, semi-annual. No retroactive screen |
| LQ45 / KOMPAS100 | Liquid sub-universe from each index's launch date |

---

## 3. Models

| Role | Models |
|---|---|
| **Black box (8 fitted models)** | Random Forest, Extra Trees, XGBoost, LightGBM, CatBoost, **NN1, NN2, NN3** (GKX-style, 1–3 hidden layers) |
| **Glass box (3)** | OLS, Elastic Net, EBM |
| **Unsupervised (supporting)** | **HMM** regime clustering for RQ3, on monthly market return, market realised volatility and IDR/USD change |
| **Factor models (RQ5 alpha only)** | CAPM, FF3, Carhart, FF5 + momentum, q-factor, Indonesian four-factor. **Built from own data with NYSE-style breakpoints only** |
| **Removed** | Ensemble (dropped 21 Oct); semi-supervised learning and reinforcement learning (future work in Bab 5) |

Scope decision: the student **keeps the full 21 Oct expansion** (against the panel's advice to trim). Compute is the main practical risk.

---

## 4. XAI methods

**Glass box (read directly):** OLS coefficients; **Elastic Net coefficients** (added); EBM shape functions.

**Post-hoc, on all 8 black boxes:**
1. Correlation grouping (pre-step)
2. SHAP: exact interventional TreeSHAP for tree models; **DeepSHAP** (approximate) for NN1–NN3
3. Grouped permutation importance (n_repeats ≥ 10)
4. R²-drop importance by **refitting without the feature group (LOOM)**
5. ALE (with bins and confidence bands)
6. Interactions: SHAP interaction values for trees; **Friedman H-statistic** for NN1–NN3

**Secondary (appendix):** LIME (repeated runs); native Gini/gain importance (flagged as biased).

**Agreement and stability (RQ3):** Spearman ρ, Kendall τ, top-k overlap (k = 5, 10), sign agreement; across methods, models, refits, seeds and regimes. **10 seeds** per stochastic model per refit. **Inference (full panel set):** block-bootstrap CIs (≥500 draws), label-permutation null (10,000 shuffles), chance baseline k/(2p−k), Kendall's W across seeds and refits.

**Pre-registered compute fallback** (if the pilot is too slow): (1) fewer NN seeds; (2) drop NN2.

---

## 5. Research questions (approved)

- **RQ1.** Do tree ensembles (Random Forest, Extra Trees, XGBoost, LightGBM, CatBoost) and neural networks (NN1–NN3) predict next-month excess returns of Indonesian stocks better out-of-sample than linear (OLS), regularised-linear (Elastic Net) and interpretable-by-design (EBM) benchmarks?
- **RQ2.** Which firm characteristics drive these models' predictions, how do their effects behave (direction, shape and interactions), and how consistent are they with pre-registered theoretical expectations?
- **RQ3.** How far do XAI methods agree on these drivers, measured with formal agreement statistics, and how stable are the drivers across models, walk-forward refits, random seeds and market regimes (GMM/HMM-identified regimes plus the 2008, 2013 and 2020 crises, and with or without 1997–98 in training)? Do they match the EBM shape functions?
- **RQ4.** Do predictive performance and the identified drivers differ between large/liquid and small/illiquid stocks, and between Sharia-compliant and non-Sharia stocks (from December 2007)?
- **RQ5 (core).** Do long-short portfolios formed by sorting stocks on model predictions earn economically meaningful returns (Sharpe ratio, before transaction costs) and alpha against the CAPM, Fama-French three- and five-factor, Carhart, q-factor and Indonesian four-factor models, in the full universe and the LQ45/KOMPAS100 sub-universe?

---

## 6. How each RQ is evaluated

| RQ | Evaluation |
|---|---|
| RQ1 | **All 11 models reported side by side** (out-of-sample R², rank IC). **One formal test:** best overall model vs best glass-box model, with "best" chosen on **validation** performance (not test). Diebold–Mariano, or Clark–West if nested |
| RQ2 | **Theory-check table adopted as drafted** (sign prior + importance prior per characteristic group; size-conditional momentum). Dated and saved before any model runs. Score: theory-consistency rate |
| RQ3 | Agreement statistics above, across methods, models, refits, seeds and regimes; AFC in/out-of-training experiment |
| RQ4 | Size/liquidity split; Sharia split from Dec 2007 |
| RQ5 | **Stock-level quintile/tercile long-short sorts**; Sharpe ratio; alpha vs six factor models. **Gross returns only**; transaction costs noted as a limitation |

---

## 7. Gap claim (approved, include EBM sentence)

> Multi-method XAI has been applied to stock-return prediction in Korea (Kang et al., 2025) and the United States (Goswami & Uddin, 2026), but Indonesian studies remain confined to a handful of large stocks, price or short-horizon targets and a single explanation method (Indra et al., 2025; Raissa et al., 2025; Santoso et al., 2026; Debora & Sapanji, 2026). To our knowledge, no study has applied complementary XAI methods to the full, survivorship-free cross-section of Indonesian stocks. More broadly, no study of cross-sectional return prediction reports formal agreement statistics for feature-attribution rankings across walk-forward refits. Existing work tracks attributions descriptively (Goulet Coulombe et al., 2025; Han et al., 2026), or measures explanation stability in other financial tasks such as credit scoring (Ballegeer et al., 2025; Chan et al., 2026). No asset-pricing study we found uses an interpretable-by-design model such as the Explainable Boosting Machine as a benchmark for black-box models.

Translate into Indonesian for Bab 1. Preprints and working papers must never be the only support for a claim.

---

## 8. Writing rules

- Thesis text in **Indonesian**, technical terms in **English**. Planning material in English.
- APA 7th. Markdown drafts; SVG for Kerangka Pikir.
- **Recency rule:** pre-2021 sources **only in Bab 2**. **Bab 3 cites 2021+ only** (confirmed): original method papers (FF3, Carhart, q-factor, LightGBM, CatBoost, Extra Trees, Elastic Net, SHAP, Clark–West, GKX) go in Bab 2; Bab 3 uses 2021+ methods sources.
- Write "the model relies on" / "is associated with", never causal language.
- Section-by-section edits; flag inconsistencies, don't resolve them silently.

---

## 9. Inconsistencies flagged (not resolved)

1. ~~Risk-free rate vs training period.~~ **Resolved 21 Oct:** switched to spliced 1-month SBI.
2. ~~Training start date.~~ **Resolved 21 Oct:** from 10 Aug 1977, after removing padded rows.
6. **1977 data vs market history (open).** The student reports "many stocks with fundamentals" from 10 Aug 1977, but only ~1 firm was listed in 1977 and ~24 in 1988 (World Bank). Likely explanation: Datastream padding. Unresolved until the padding check is done.
7. **Factor breakpoints vs thin legs.** NYSE-style breakpoints make the "big" legs small in a small market; check the ≥5-stocks-per-leg rule month by month in the test period, especially for the q-factor's 2×3×3 sort.
3. **Neural networks vs old scope line.** Decision 3 ("deep learning out of scope") and the "Not deep learning" line in Ruang Lingkup must be removed.
4. **Panel scope advice vs expansion.** Keeping 11 models + full XAI + LOOM refits + RQ5 core goes against panel advice M-4. Discuss with the supervisor.
5. **Project memory** still says "Goswami & Uddin (2025)" (should be 2026) and "sample period will include the AFC; frequency undecided". The AFC is now in training only; frequency is monthly.

---

## 10. Still open (not yet confirmed)

1. Bab 1 drafting: on hold (student chose "not yet" on 21 Oct)
2. KOMPAS100 launch date (13 Jul vs 10 Aug 2007)
3. BINUS access to Compustat Global as a cross-check
4. Garuda/SINTA search log
5. Update the 13 Oct review report (still mentions India/Vietnam). The 14 Oct panel review will **not** be saved; the 21 Oct handover holds its key content

---

## 11. Next steps

1. Run the padding check (3–5 stocks: first changing price vs real IPO date); strip padded rows. Pull the 1-month SBI, BI Rate and BI7DRR series from BI SEKI and document the splice dates.
2. Date and save the theory-check table and the pre-registration document (tests, seeds, compute fallback, regime spec) **before any model runs**.
3. Draft the one-page supervisor decision memo: failed count → fallback main design, test from 2002, model expansion, RQ5 core, factor models, gross-only portfolios, spliced SBI risk-free rate.
4. Draft Bab 1 in Indonesian using the approved RQs and gap paragraph (2021+ citations only). Update the Kerangka Pikir: glass-box branch, post-hoc branch (8 black boxes), regime clustering → RQ3, factor models → RQ5.
5. Build the data pipeline and run a **pilot timing on one refit** with all models and full XAI (including DeepSHAP, H-statistic and LOOM).
