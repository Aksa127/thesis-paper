# Handover: XAI Asset Pricing Thesis (Skripsi), Sessions of 14 and 21 October 2026

**Student:** Aksa, Business Analytics, BINUS University
**Working title (needs supervisor approval):** *Explainable AI for Machine Learning Asset Pricing in an Emerging Market: Evidence from the Indonesia Stock Exchange*
**Previous title:** *Using Explainable AI for Machine Learning Implementation in Asset Pricing Model in Emerging Markets*
**Previous handover:** `claude/handover_thesis_session_2026-10-14.md` in the Project. This file supersedes it where they conflict.
**Status at the end of this session:**
- The design was expanded on 21 Oct: more models, factor models for alpha, regime clustering, and RQ5 made core.
- A mock examination panel (14 Oct) graded the pre-expansion design as **Major revision**.
- The expansion has **not yet been written into the decision log, the Bab 1 draft or the earlier review report**. The last question to the student, whether to update the decision log and redraft RQ1, RQ3 and RQ5, is **still unanswered**.

---

## 0. Read this first: the five things that matter most

1. **The data window is the biggest risk.** The main design trains on 1990–96 and tests from Jan 1997, so that the model predicts the Asian Financial Crisis. Its go/no-go rule (≥100 stocks per month with prices *and* fundamentals) will probably fail:
   - only 123 to 153 firms were listed in 1990–92;
   - Datastream's Indonesian coverage appears to start in Nov 1990.

   The fallback design (crisis inside training; 2008, 2013 and 2020 as out-of-sample crises) fits every label constraint. The panel called it arguably the stronger main design. **The student still has to run the count and decide.**
2. **The gap claim must be reworded.** The thesis cannot claim "first multi-method XAI in emerging markets", because Kang, Ryu & Webb (2025) used six XAI methods on Korea. The defensible claims are:
   - first multi-method XAI on the full, survivorship-free **Indonesian** cross-section;
   - first **formal agreement statistics across walk-forward refits** in cross-sectional return prediction.
3. **On 21 Oct the student expanded the scope, against the panel's advice.** The panel had advised trimming (M-4). The student instead added:
   - five more ML models: Extra Trees, LightGBM, CatBoost, neural networks and an ensemble;
   - Elastic Net;
   - six factor models;
   - regime clustering;
   - full XAI on every ML model.

   The tension between the panel's advice and the expansion has been flagged to the student but not discussed directly. Raise it before Bab 3.
4. **The student's rules:**
   - Confirm questions before answering or writing.
   - Flag inconsistencies; never resolve them on your own.
   - Use targeted, section-by-section edits.
   - Thesis text is in Indonesian, with English technical terms.
   - Planning and review material is in English.
   - References are APA 7th.
   - Strict recency rule: pre-2021 sources only in Bab 2.
5. **Vibe Wise plugin.** The student has a plugin called "Vibe Wise", with skills `learn` and `reset`, enabled on their account under the internal ID `44d61c0f-3699-4037-8c3b-96ec993734fb`. It did **not** load in this session, so `/reset` failed here. It works in a fresh chat. Don't tell the student it doesn't exist: list plugins first (it shows by ID, not by name).

---

## 1. How to work with the student

### Rules from the Project instructions and memory
- Act as a research supervisor. Give complete, detailed instructions. **Always confirm the student's question before answering or writing.** In practice the student answers structured options quickly, often in terse numbered form ("1. b", "2. sure"). The AskUserQuestion multiple-choice format works well.
- Thesis documents are written in **Indonesian**, with technical terms kept in **English**. Planning, review and handover material is in **English** unless the student asks otherwise.
- Work section by section, with targeted edits rather than full rewrites. **Flag inconsistencies between sections; don't resolve them yourself.**
- APA 7th references, Markdown for drafts, SVG for framework diagrams (Kerangka Pikir).
- **Recency rule (strict):**
  - Pre-2021 or foundational research appears **only in Landasan Teori (Bab 2)**.
  - Every other chapter, Bab 1 included, cites only 2021+ research.
  - Whether Bab 3 may cite pre-2021 original method papers is **still open**.

### Observed this session
- When the student asks "what is X", they want progressively shorter answers. The thesis summary went from a paragraph down to one sentence in four turns. Lead with the short version.
- When the student asks for "a list and short description", give a numbered list with one line each, grouped under headings.
- The student gets frustrated quickly when a tool claim turns out wrong, as with the Vibe Wise mix-up, and has used offensive language. Stay steady, own the mistake briefly, fix the problem, and don't grovel.
- The student often chooses the more ambitious option, even when the recommended option is leaner. When they do, state the consequences plainly once, then follow their choice.

---

## 2. What happened in these sessions

### 14 October 2026
1. **Mock examination panel (deep research).** The student ran `/deep-research` and asked for a panel of professors to grade the research, discuss gaps and say what to do next, starting with a recap. Confirmed parameters:
   - **Panel:** 4 subject professors (asset pricing and finance theory; ML and XAI methods; econometrics and research design; Indonesian capital markets).
   - **Material:** the design and handover only. No Bab 1 draft text was available, so prose was not graded.
   - **Scale:** Pass / Minor / Major revision.
   - **Language:** English.

   Four research strands ran:
   - literature and novelty gap;
   - Indonesian data feasibility;
   - design and evaluation standards;
   - theory and Indonesian evidence.

   **Output:** `XAI thesis panel review.md` (~10,300 words), sent to the student as a file. It is **not saved in the Project** (question 16 in the report asks whether to save it). It lives only in the session workspace (`/home/claude/reports/`), which is not persistent. Its key content is reproduced in §5–§9 below.
2. **Thesis summary requests.** The student asked "what is this research about?", then for progressively shorter versions. The final versions are in §3.

### 21 October 2026
3. **"So what XAI methods to do?"** Answered with the confirmed XAI battery as a table, then as a numbered list with short descriptions (§4.3).
4. **"What models to use?"** Answered with the confirmed four models (RF, XGBoost, OLS, EBM).
5. **"Add more black boxes and add Fama-French alongside more financial models."** Options were presented and confirmed in two rounds of questions (§4.2). Final choices:
   - **Black boxes:** RF, XGBoost, plus LightGBM, CatBoost, Extra Trees, neural networks and an ensemble average.
   - **Glass boxes:** OLS and EBM, plus **Elastic Net**.
   - **Unsupervised:** **GMM/HMM regime clustering** for RQ3.
   - **Semi-supervised and reinforcement learning:** evaluated as poor fits and left out. The student first asked to "add more supervised, unsupervised, and semi-supervised models, evaluate for reinforcement learning as well". After the evaluation, they did not select semi-supervised or RL.
   - **Factor models (CAPM, FF3, Carhart, FF5 + momentum, q-factor, Indonesian four-factor):** used **for portfolio alpha only**, not as forecasting benchmarks.
   - **RQ5:** made **core**.
   - **XAI load:** the **full XAI set on all ML models**, rejecting the recommended "full on 3, light on 3" split.
6. **`/reset` and Vibe Wise.** The student typed `/reset` to run their "Vibe Wise" skill.
   - Claude first said it wasn't on the account. **That was wrong**: searches for "vibe" missed it because the plugin is listed by ID.
   - `ListPlugins` shows it as `44d61c0f-3699-4037-8c3b-96ec993734fb` ("You build. AI writes. Learn how to build software while Claude writes the code."), enabled.
   - Its skills are `44d61c0f-…:learn` and `44d61c0f-…:reset`.
   - Calling `44d61c0f-3699-4037-8c3b-96ec993734fb:reset` in this session returned "Unknown skill", because the plugin's skills never loaded here.
   - **Fix given to the student:** start a new chat (inside this Project to keep context) and type `/reset` there.
7. **This handover** was requested ("create a .md handover file, make sure it's very detailed").

---

## 3. What the research is

**One sentence (the student's preferred length):**
> This thesis tests whether machine learning can predict Indonesian stock returns, and whether explainable AI can reliably show why.

**Two sentences:**
> This thesis tests whether Random Forest and XGBoost predict Indonesian stock returns better than transparent benchmarks, and uses several explainable AI methods to identify which firm characteristics drive their predictions. Its main contribution is testing whether those explanations can be trusted: whether the methods agree, whether the drivers match asset pricing theory, and whether they stay stable across retraining and crisis periods.

**Short paragraph (written before the 21 Oct model expansion; update the model names if reused):**
> This thesis tests whether machine learning models, Random Forest and XGBoost, can predict next-month excess returns of all stocks on the Indonesia Stock Exchange better than transparent benchmarks such as linear regression and the Explainable Boosting Machine. Using several explainable AI (XAI) methods, it identifies which firm characteristics drive the models' predictions and checks them against asset pricing theory and prior Indonesian evidence. Its main contribution is to measure whether these explanations are trustworthy: whether different XAI methods agree, and whether the identified drivers stay stable across model retraining, random seeds and crisis periods. It also compares large and small stocks, and Sharia-compliant and non-Sharia stocks.

**What the thesis is NOT** (from the panel; state it in Ruang Lingkup):
- **Not causal.** XAI shows what the model relies on, not what causes returns. It cannot separate risk premium from mispricing (Kozak, Nagel & Santosh, 2018).
- **Not a trading system or investment advice.**
- **Not cross-country.** India and Vietnam were dropped.
- **Not index or price-level forecasting.** It predicts cross-sectional returns.
- **Not a new asset-pricing model.** No new SDF or factors.
- **Not a regulatory compliance study.** OJK (2025) is non-binding banking guidance, cited as context only.
- ~~Not deep learning~~. **No longer true after 21 Oct**: neural networks were added.

---

## 4. Current design (after 21 October)

### 4.1 Unchanged from the 14 Oct handover

| Element | Decision |
|---|---|
| Scope | Indonesia only. All BEI stocks **including delisted ones** (to avoid survivorship bias), plus LQ45 and KOMPAS100 with point-in-time membership. India and Vietnam serve as Bab 2 background only |
| Data | Refinitiv/LSEG Datastream with Worldscope fundamentals. The student has Refinitiv data from 10 Aug 1977 (probably index-level or very few stocks; unverified) |
| Frequency and target | Monthly (provisional). The target is next-month **excess** return |
| Validation | Walk-forward, expanding window, periodic refit. Hyperparameters are tuned only inside each training window |
| Sample (main) | Train 1990–96, test from **Jan 1997** (the AFC is predicted). **Go/no-go:** only if ≥100 stocks per month have both prices and fundamentals over 1990–96 |
| Sample (fallback) | The AFC stays in training; 2008, 2013 and 2020 serve as out-of-sample crises |
| Recency rule | Strict in Bab 1. Fama & French (2015) and Gu, Kelly & Xiu (2020) move to Bab 2. Bab 1 uses 2021+ substitutes |
| Order of work | Start Bab 1 now (decision 9) |

### 4.2 Models: confirmed on 21 Oct, **not yet written into the decision log**

| Role | Models | Notes |
|---|---|---|
| **Black box (7)** | Random Forest; Extra Trees; XGBoost; LightGBM; CatBoost; neural networks (feedforward, 1–3 hidden layers, GKX-style NN1–NN3; exact architecture not set); ensemble average of the ML models | All tree models get exact TreeSHAP. The NN needs approximate SHAP (DeepSHAP, GradientSHAP or KernelSHAP) |
| **Glass box (3)** | OLS; **Elastic Net** (new); EBM (`ExplainableBoostingRegressor`) | Explanations are read directly |
| **Unsupervised (supporting)** | **GMM or HMM regime clustering** on market conditions | Defines market regimes for the RQ3 stability test. Whether named crises stay alongside the clusters is **open** |
| **Financial models, for portfolio alpha in RQ5 only** | CAPM; Fama-French 3-factor; Carhart 4-factor; Fama-French 5-factor + momentum; q-factor (Hou, Xue & Zhang); Indonesian four-factor (Li, Wei & Zhang, 2026, *EMR*) | **Not** used as forecasting benchmarks (the student chose "portfolio alpha only"). Factors must be **built from the student's own data**: Indonesia isn't in Kenneth French's data library, and JKP global-factor coverage of Indonesia is unverified. Li, Wei & Zhang may publish their factors on Mendeley Data (unverified) |
| **Out of scope** | Semi-supervised learning; reinforcement learning | Semi-supervised: every stock-month has an observed return, so there are no unlabelled data to exploit. RL: learns trading decisions, not return predictions, so it is a different research question. Mention both in Bab 5 as future work |

**Short descriptions (as given to the student):**
- **Random Forest:** many decision trees trained on random samples of data and features, with their predictions averaged. Robust and nonlinear.
- **XGBoost:** trees built one after another, each correcting the previous errors. Usually the most accurate tree model on tabular data.
- **LightGBM:** fast gradient boosting. Works with the same TreeSHAP pipeline.
- **CatBoost:** gradient boosting that resists overfitting on small samples.
- **Extra Trees:** a more randomised Random Forest.
- **Neural networks:** the deep-learning benchmark in ML asset pricing (GKX).
- **Ensemble:** the average of the ML models. Often the best performer in emerging-market studies (Hanauer & Kalsbach, 2023).
- **OLS:** the classic linear benchmark. Shows whether ML adds anything.
- **Elastic Net:** linear regression with LASSO and Ridge penalties. A standard regularised linear benchmark in GKX.
- **EBM:** a boosted model that learns one curve per feature (plus selected pairs), so it is nonlinear yet fully readable. Tests whether a black box is needed at all.

### 4.3 XAI methods (unchanged list; now applied to **all** ML models)

**Glass-box (read directly):**
1. **OLS coefficients**: the direction and size of each feature's linear effect. *(Elastic Net coefficients now belong here too; not yet added to the official list.)*
2. **EBM shape functions**: one exact curve per feature showing how EBM turns it into a predicted return.

**Post-hoc, core:**
3. **Correlation grouping (pre-step)**: groups highly correlated features (e.g., size and liquidity proxies) so importance isn't split or misassigned.
4. **Interventional TreeSHAP**, global and local: exact SHAP values for tree models, using a background sample from the training window. Global importance is mean |SHAP|; local SHAP explains a single stock-month.
5. **Grouped permutation importance**: shuffle a feature group on test data and measure the accuracy loss. Use n_repeats ≥ 10.
6. **R²-drop importance**: the fall in out-of-sample R² when a feature is removed. This is the finance-standard measure (GKX). **Open:** neutralise or zero the feature (GKX) vs refit without it (LOOM, as in Goswami & Uddin).
7. **ALE (Accumulated Local Effects)**: how predicted return changes as one feature changes. Reliable under correlation, but report the bins and confidence bands; ALE is valid only within intervals.
8. **SHAP interaction values**: which feature pairs work together.

**Secondary (appendix):**
9. **LIME (repeated runs)**: kept for comparability with earlier studies. It is unstable across runs.
10. **Native Gini/gain importance**: reference only, flagged as biased (computed in-sample, with a cardinality bias).

**Agreement and stability (RQ3):**
11. **Spearman ρ, Kendall τ**: rank correlation between rankings.
12. **Top-k overlap** (k = 5, 10).
13. **Sign agreement**: whether two methods give the same direction of effect.

Compare across **methods, refits, seeds, models and regimes**.

**Panel additions recommended (not yet formally adopted):**
- Block-bootstrap confidence intervals over test months (≥500 draws).
- A label-permutation null (10,000 shuffles).
- The chance baseline k/(2p−k): with 30 features, top-5 Jaccard ≈ 0.09 and top-10 ≈ 0.20 by chance.
- Kendall's W across seeds and refits.
- Pairwise rank agreement (Krishna et al.).

**Consequences of the 21 Oct expansion for XAI (flagged to the student):**
- **Neural networks have no exact TreeSHAP.** Use DeepSHAP or GradientSHAP (approximate) or KernelSHAP (slow). Permutation importance, R²-drop and ALE are model-agnostic and work unchanged. **SHAP interaction values have no exact NN version**: use the Friedman H-statistic, or report interactions for tree models only.
- **Ensemble SHAP is the average of the members' SHAP values**, since Shapley values are linear in the model. Once the NN's values are approximate, the ensemble's are too. In RQ3, part of the disagreement for the NN and the ensemble will come from estimator noise rather than the model; Bab 3/4 must say so.
- **Compute is now the main practical risk:** 7 models × refits × 10 seeds × full XAI. Run a pilot timing on one refit first (deliverable 10 below), and pre-register a fallback rule, e.g., fewer seeds for the NN.

### 4.4 Research questions: current recorded wording and pending updates

| RQ | Recorded wording | Status / pending change |
|---|---|---|
| **RQ1** | Do Random Forest and XGBoost predict next-month Indonesian excess stock returns better out-of-sample than a linear benchmark and an interpretable-by-design Explainable Boosting Machine? | **Needs rewording** for the 21 Oct model list (e.g., "tree ensembles and neural networks" vs "linear, regularised-linear and interpretable-by-design benchmarks"). The redraft was offered but not yet confirmed |
| **RQ2** | Which firm characteristics drive the RF and XGBoost predictions, how do their effects behave (direction, shape and interactions), and are they consistent with theoretical expectations? | Needs the new model list. "Theoretical expectations" has no content until the theory-check table (§7) is adopted |
| **RQ3** | To what extent do different XAI methods agree on these drivers, how stable are the drivers across model types, walk-forward refits, random seeds and market regimes, including crisis periods, and do they match the EBM shape functions? | **Not finally approved.** The panel suggests adding "with formal agreement statistics". Regimes now come from GMM/HMM clustering; whether named crises stay alongside is **open** |
| **RQ4** | Do predictive performance and the XAI-identified return drivers differ between large/liquid and small/illiquid Indonesian stocks, and between Sharia-compliant and non-Sharia stocks? | Confirmed. Sharia labels exist only from **Sep/Dec 2007** (§6) |
| **RQ5** | Do stock-level predictions, aggregated to LQ45 and KOMPAS100 level, produce economically meaningful long-short portfolio returns (Sharpe ratio)? | **Now core** (21 Oct). It must add **alpha against the six factor models**. The panel suggests switching from index-level aggregation to **stock-level quintile/tercile sorts**, with LQ45/KOMPAS100 as a liquid sub-universe from their launch dates. Transaction costs undecided (suggested grid: 0.5/1/2% round trip) |

---

## 5. Mock panel verdict (14 Oct, graded on the pre-expansion design)

| Professor | Verdict | Deciding issue |
|---|---|---|
| Empirical asset pricing and finance theory | Minor revision | Theory-check table missing; momentum and size priors must be conditioned on stock size |
| ML and XAI methods | Minor revision | No CIs or chance baselines on agreement metrics; no rule for explanations from models with negative R²; seeds and grids unset; no EBM–ALE metric |
| Econometrics and research design | **Major revision** | Go/no-go likely fails; no forecast-comparison tests; OOS R² undefined; low power; too many forking paths |
| Indonesian capital markets | **Major revision** | Coverage in 1990–92; no point-in-time Sharia or KOMPAS100 labels for the AFC; microstructure regimes; risk-free rate not chosen |
| **Panel** | **Major revision** | Both design-critical examiners trace their concerns to one root cause: **the sample window** |

**Strengths the panel recognised:**
- multi-method XAI on the full, survivorship-free Indonesian cross-section, which no study does;
- formal agreement statistics across walk-forward refits, which no return-prediction paper reports;
- EBM as a glass-box benchmark, which no asset-pricing paper uses;
- strict temporal walk-forward with in-window tuning;
- the go/no-go rule written before seeing the data;
- inclusion of delisted stocks;
- correct conceptual answers on glass box vs black box;
- the three-source theory benchmark;
- treating momentum as a contest of competing hypotheses.

**Defence questions to prepare** (sample from the panel):
- "Li et al. find momentum in half their factors once microcaps are down-weighted. Which result is your prior?"
- "Your Random Forest has negative out-of-sample R² in 2009. What does its SHAP ranking mean that year?"
- "With 30 features, what top-5 overlap would you get by chance?"
- "R² against what benchmark? Show me the denominator."
- "With 120 test months, what MSE difference could your DM test detect?"
- "How many hypotheses do you test in total, and what controls the false-positive rate?"
- "Is OLS nested in XGBoost? Which test applies then?"
- "How do you know whether a stock was Sharia-compliant in March 1998?"
- "LQ45 didn't exist in your training period. What does 'LQ45 at index level' mean before 1997?"
- "Datastream repeats the last price of dead stocks. How do you find the true delisting date and return?"
- "Before Sept 1997, does Datastream give you the foreign-board or local-board price?"
- "Which risk-free rate do you use in August 1998?" (The SBI peaked at 69.51%.)

---

## 6. Gap list

### 6.1 Critical
| # | Gap | Remedy |
|---|---|---|
| **C-1** | The 1990–96 go/no-go rule will probably fail. Listed firms: 123 (1990), 139 (1991), 153 (1992). Datastream Indonesian coverage from Nov 1990 averages 125 firms (Hou, Peng & Xiong). Reaching 100 needs ~81% of all listed firms in 1990, 72% in 1991, 65% in 1992. A 6-month annual-accounts lag pushes the first usable fundamentals to mid-1991 at best | Run the count this week. Define the rule precisely: every month, or from a stated start month such as Jan 1992. If it fails: (a) crisis-in-training becomes the main design; (b) 2008, 2013 and 2020 are the out-of-sample regime tests; (c) recast the AFC as a **training-regime experiment**, comparing explanation stability between refits that exclude and include 1997–98 in training; (d) remove "predicting the AFC" from the title and Background |
| **C-2** | No point-in-time Sharia label for the crisis. The first DES is dated 12 Sep 2007 (Kep-325/BL/2007); Kep-386/BL/2007, effective 30 Nov 2007, listed 164 issuer stocks. JII (30 stocks) dates from 3 Jul 2000 and ISSI from 12 May 2011. DES is semi-annual, effective 1 June and 1 December | Option (a): official DES from Dec 2007 onward only. Option (b): (a) plus a researcher-built retroactive screen, labelled "approximation, not official DES". **Never apply a current DES list backwards** (look-ahead bias) |
| **C-3** | LQ45 and KOMPAS100 point-in-time limits. LQ45 launched 1 Feb 1997 (base 13 Jul 1994). KOMPAS100's base is 2 Jan 2002; its launch date conflicts (13 Jul 2007 per the BEI 2010 guide; 10 Aug 2007 per Antara) | Date every index analysis from launch. Build membership files from period announcements. Check Datastream constituent mnemonics ("L"+mnemonic+MMYY). Cite both KOMPAS100 dates until one is confirmed |
| **C-4** | Gap claim worded wrongly (see §0 point 2) | Use the draft gap paragraph below |
| **C-5** | Theory-check table still open, so RQ2 can't be tested | Adopt the draft in §7 and timestamp it before any model runs |

**Draft gap paragraph for Bab 1** (English; translate into Indonesian for the draft):
> *Multi-method XAI has been applied to stock-return prediction in Korea (Kang et al., 2025) and the United States (Goswami & Uddin, 2026), but Indonesian studies remain confined to a handful of large stocks, price or short-horizon targets and a single explanation method (Indra et al., 2025; Raissa et al., 2025; Santoso et al., 2026; Debora & Sapanji, 2026). To our knowledge, no study has applied complementary XAI methods to the full, survivorship-free cross-section of Indonesian stocks. More broadly, no study of cross-sectional return prediction reports formal agreement statistics for feature-attribution rankings across walk-forward refits. Existing work tracks attributions descriptively (Goulet Coulombe et al., 2025 [working paper]; Han et al., 2026 [preprint]), or measures explanation stability in credit scoring and financial-performance classification (Ballegeer et al., 2025; Chan et al., 2026).*

All cited works are 2021+. Preprints and working papers must never be the only support for a claim. **After 21 Oct**, consider adding that EBM is also used as a benchmark (no asset-pricing paper found does this).

### 6.2 Major
| # | Gap | Remedy |
|---|---|---|
| M-1 | No formal forecast-comparison tests | GKX-modified Diebold–Mariano on the monthly cross-sectional mean of loss differentials, with Newey–West SEs. Clark–West for nested models (e.g., OLS inside a richer model). Giacomini–White optional. Pre-specify 3–4 primary comparisons and apply Holm across them; report t > 3 as a robustness view. **With 10 models now, the number of pairwise tests explodes, so pre-specifying the primary comparisons matters more than before** |
| M-2 | No inference on rank agreement and stability | See the "panel additions" list in §4.3 |
| M-3 | Small-sample tree underperformance (Choi, Jiang & Zhang, 2025, *RAPS* 15(3–4)) | State the honest prior that trees and NNs may not beat OLS, Elastic Net or EBM; that outcome still answers RQ1. Pre-commit to reading explanations together with each refit's OOS performance, flagging refit-years with R² < 0 or rank IC ≤ 0 |
| M-4 | **Too many RQs for an undergraduate thesis.** The panel advised: RQ1–RQ3 core, RQ4 size/liquidity, Sharia as secondary, RQ5 as robustness | **The student went the other way on 21 Oct: RQ5 is core and models were added.** Discuss the scope with the supervisor |
| M-5 | Validation design underspecified | Expanding training; fixed 24-month validation block rolled forward; annual January refit; 1-month embargo; a stated test start for each design |
| M-6 | Risk-free rate and excess-return definition missing | 1-month SBI from BI SEKI, spliced (BI Rate from 5 Jul 2005; BI7DRR from 19 Aug 2016; the series breaks around 2010), with documented splice dates. OECD call money (FRED IRSTCI01IDM156N, from Jan 1990) as robustness. State the monthly conversion. Li et al. use the 10-year bond, which adds a term premium |
| M-7 | No IDX-specific cleaning protocol | Static and dynamic screens (Ince & Porter, 2006; Landis & Skouras, 2021); returns >300% that reverse within a month set to missing; −30% performance-delisting return (JKP); strip padded post-delisting prices; stale-price and minimum-trading-day rules; Rp 50 floor screen; foreign-board quote check before Sep 1997 |
| M-8 | RQ5 definition and transaction costs open | Stock-level quintile/tercile sorts; capped value weights (80th percentile) as headline, equal weights as robustness; NW t-stats; cost grid 0.5/1/2% round trip; break-even cost; long leg reported separately (shorting was largely infeasible; unverified). **Now also: alphas against the six factor models** |
| M-9 | Supervisor approvals pending: title, Indonesia-only scope, EBM, new RQ4. **Now also:** the 21 Oct model expansion, RQ5 as core, factor models, regime clustering | One-page decision memo (deliverable 6) |

### 6.3 Minor
| # | Gap | Remedy |
|---|---|---|
| m-1 | Bab 3 citation rule open (may Bab 3 cite Apley & Zhu 2020, Lundberg et al. 2017/2020, Chen & Guestrin 2016, Clark & West 2007, GKX 2020, **and now** FF3 1993, Carhart 1997, Hou-Xue-Zhang 2015?) | Ask the supervisor. If refused, pair each with a 2021+ methods source (e.g., Chen et al. 2023 for TreeSHAP; Hooker et al. 2021 for permutation) |
| m-2 | Citation corrections | See §9 |
| m-3 | Indonesian literature search on Garuda/SINTA not done | Run the searches and record the date, queries and result counts in Bab 2 |
| m-4 | No EBM–ALE comparison metric | Use §8's metric set and say it is the author's own construction |
| m-5 | RQ3 wording not finally approved | Approve or revise |
| m-6 | R²-drop definition (neutralise vs refit) | Choose one and justify it |
| m-7 | Causal-language risk | Write "the model relies on" and "is associated with"; keep the KNS caveat in Scope |
| m-8 | The Weber et al. (2024) Project doc appears to be the SAFE working-paper version | Check the quoted pages (pp. 872–873, 899, 900) against the *Management Review Quarterly* version before quoting |

### 6.4 Internal inconsistencies (flagged, NOT resolved)

**From the panel (I-1 to I-9):**
- **I-1:** The main design tests from Jan 1997, but the Sharia split needs labels from Sep 2007 and KOMPAS100 exists only from 2007.
- **I-2:** Scope promises point-in-time LQ45/KOMPAS100 membership, but both launched later than the training period.
- **I-3:** "Refinitiv data from 10 Aug 1977" vs evidence that Datastream's Indonesian stock coverage starts in Nov 1990.
- **I-4:** Validation names no separate validation block, refit frequency or fallback test start.
- **I-5:** RQ2 says "consistent with theoretical expectations", but the table defining them is still open.
- **I-6:** "No momentum in Indonesia": Li et al. find 0/8 momentum factors under Main-board breakpoints but **4/8 under NYSE-style** breakpoints.
- **I-7:** "No study measures explanation stability" is too absolute (Chan, Tang & Yang, 2026; credit-scoring studies).
- **I-8:** The theory table draws on pre-2021 sources (Sutrisno & Ekaputra 2016; Ekaputra & Sutrisno 2020), which collides with the open Bab 3 rule.
- **I-9:** RQ5 both "aggregates to index level" and reports "long-short returns", which is ambiguous; transaction costs are also undecided.

**New from 21 Oct:**
- **I-10:** Decision 3 ("deep learning out of scope") and the "Not deep learning" scope line contradict the addition of neural networks.
- **I-11:** RQ1 and RQ2 name only RF and XGBoost.
- **I-12:** RQ5 is labelled optional in the 14 Oct handover but is now core.
- **I-13:** RQ3's regimes were named crises; they now come from GMM/HMM clustering. Keep both?
- **I-14:** The XAI glass-box list doesn't include Elastic Net coefficients.
- **I-15:** The panel's scope advice (M-4) conflicts with the 21 Oct expansion.
- **I-16:** The project memory says "Sample period will include the 1997–98 AFC; frequency undecided", while the handover says monthly (provisional). The C-1 evidence also suggests the AFC may end up only in training.

---

## 7. Draft theory-check table (open item 6.1; not yet adopted)

The table separates a **sign prior** (direction of the ALE slope or mean SHAP dependence) from an **importance prior** (rank). (F) marks pre-2021 sources, which belong in Bab 2 only.

| Group (example variable) | Classical / behavioural prior | Indonesian evidence | Pre-registered sign | Importance prior (full sample) | RQ4: size/liquidity | RQ4: Sharia (Dec 2007+) | Confidence | Key sources |
|---|---|---|---|---|---|---|---|---|
| Value (B/M, E/P, CF/P) | + (FF) | 15/15 value factors priced | + | High | Present in both | Similar | High | Li et al. 2023; Sutrisno & Ekaputra 2016 (F) vs Ekaputra & Sutrisno 2020 (F) |
| Size (log mkt cap) | − (small > large) | Priced on Main-board breakpoints (3/4); fades on NYSE-style (1/4) | − | Medium–high | Driven by small/illiquid | Similar | Medium | Li et al. 2023; Miswanto & Putri 2023 |
| Profitability / quality (ROE, GP/A) | + (FF5, q-theory) | Priced in non-Sharia only (7/10 vs 0) | + | Medium | — | **Lower in Sharia** | Medium | Li et al. 2023; Sunarsih & Sholihati 2023 |
| Investment / asset growth | − | Weak (3/19) | − | Low | — | — | Low | Li et al. 2023; Foye & Valentinčič 2020 (F) |
| Momentum (12-1) | + (underreaction) | 0/8 Main-board; 4/8 NYSE-style; no momentum profits 2009–19 | + or ≈0 | Low (full) | **Stronger in large/liquid** | — | Medium | Li et al. 2023; Negara & Wibowo 2022; Nanda 2021 |
| Short-term reversal (1m) | − | Factor not priced, but winner-loser reversal found 2020–23; overnight momentum reverses | − | Medium–high | Stronger in small/illiquid | — | Medium | Kusmayadi et al. 2024; Nanda et al. 2026; Li et al. 2023 |
| Long-term reversal (36-13) | − | Reversal in 6–12m CAR studies | − | Low | Small stocks | — | Low | Miswanto & Putri 2023 |
| Illiquidity (Amihud, zero-return days) | + | Inside the size cluster; EM premium attributed to mispricing | + | Medium | Higher in small/illiquid | — | Medium | Butt et al. 2022; Leippold et al. 2022; Li et al. 2023 |
| Turnover | − (attention) | No 2021+ IDX evidence | − | Medium–high (EM top 3) | — | — | Low–medium | Hanauer & Kalsbach 2023 |
| Volatility / IVOL / MAX | − (lottery, limits to arbitrage) | Low-risk 0/13; MAX −1.6%/month (2013–18) | − | Medium–high (EM top 3) | Stronger in small/illiquid | — | Medium | Hanauer & Kalsbach 2023; Julianto & Ekaputra 2020 (F) |
| Beta | + (CAPM) | Not priced | ≈0 | Low | — | — | Medium | Li et al. 2023 |
| 52-week high | + (anchoring) | No 2021+ IDX evidence | + | Medium–high (EM top 1) | — | — | Low–medium | Hanauer & Kalsbach 2023 |
| Leverage | ± | Low-leverage cluster: 0 significant | ≈0 | Low | — | Compressed by the Sharia screen | Low | Li et al. 2023 |
| Dividend yield | + (value-type) | In the value cluster | + | Low–medium | — | — | Low | Li et al. 2023 |

**Scoring rule (pre-register with the table):**
- **Sign:** match = 1; a CI that includes 0 when the prior is ≈0 = 1; opposite sign with the CI excluding 0 = 0. Use block-bootstrap CIs on the ALE slope or mean SHAP slope.
- **Importance:** Spearman ρ between the pre-registered order and the realised grouped TreeSHAP/permutation ranks, with a bootstrap CI against a permutation null.
- **RQ4 heterogeneity:** predicted direction of the importance shift observed = 1.
- **Summary:** a "theory-consistency rate", the share of groups scoring 1, analogous to Li et al.'s replication rate.
- **Interpretation:** each driver gets a candidate explanation (risk, mispricing or Indonesia-specific). This is suggestive only, with no identification claim (KNS 2018).

No 2021+ paper uses a formal, pre-registered theory-consistency score, so this table is a contribution in itself, **but only if it is timestamped before any model runs.**

**Sharia note:** the evidence on a Sharia return premium conflicts. Dharani, Hassan & Hermawan (2024; 2018–23) find a positive premium; Rifqi (2016) finds JII underperformance in 2004–15. Pre-register differences in *which factors matter*, not a return direction.

---

## 8. Recommended design defaults (panel; for Bab 3, not yet adopted)

| Element | Default |
|---|---|
| Characteristics | About 20–40 standard characteristics in groups: size, value, momentum, reversal, investment, profitability, accruals, volatility, beta, Amihud, turnover, zero-return days, 52-week high. Hanauer & Kalsbach used 36 |
| Reporting lags | Annual ≥6 months; quarterly ≥4 months; monthly ≤1 month. Conservative against Indonesia's current 3-month audited-statement deadline; the 1990s rules are unverified |
| Normalisation | Monthly cross-sectional rank to [−1, 1]; median imputation (0 after ranking); a missing-indicator where >30% are missing |
| Return cleaning | Winsorise 0.1/99.9% in training only; >300% reversed within a month → missing; −30% performance-delisting return; remove padded post-delisting prices; price-floor screen |
| Validation | Expanding training; fixed 24-month validation block rolled forward; annual January refit; 1-month embargo; small grids with early stopping |
| OOS R² | **Primary:** pooled R² vs a **zero** forecast, excess returns, denominator not demeaned (GKX). **Secondary:** monthly cross-sectional R² (Han et al., 2024) and Spearman rank IC (mean, t-stat, hit rate). **Robustness:** vs the historical mean, labelled (this raises R² by about 3 pp). Report by size group. Typical magnitudes: US 0.16–0.40%/month; China about 0.8–2.7% (negative for large caps); 46 markets "frequently negative", −1.5% to +1%. **A negative R² is a valid finding; say so in advance** |
| Forecast tests | GKX-DM with NW SEs; Clark–West vs the zero forecast and for nested pairs; Giacomini–White optional; Holm over the primary comparisons; t > 3 as robustness (Harvey, Liu & Zhu, 2016) |
| Agreement inference | ρ, τ_b, top-k Jaccard and feature agreement at k = 5 and 10, sign agreement, pairwise rank agreement; block bootstrap ≥500 draws; 10,000-shuffle permutation null; k/(2p−k) baseline; Kendall's W across seeds and refits |
| Seeds | 10 per stochastic model per refit (30 if compute allows); also randomise the data resample and hyperparameters; a "Rashomon-lite" range across configurations within ε of the best validation loss. Ten is a panel judgement; no source sets a number |
| EBM vs ALE metric | Common grid (ALE bin edges); centre both curves; Pearson/Spearman across grid points; frequency-weighted normalised L2; slope-sign and top-vs-bottom-quintile sign; range ratio; data-supported intervals only; bootstrap bands. **The author's own construction; no published standard exists** |
| Portfolio sorts | Quintiles or terciles (not deciles, given ~200 stocks); capped value weights as headline; equal weights as robustness (+35–50% Sharpe); monthly rebalancing; NW t-stats; alphas from **locally built** Indonesian factors (now the six factor models); long-only and long-minus-market reported. EM Sharpe ratios are about half of developed-market ones (0.90 vs 1.85, Cakici et al.) |
| Transaction costs | One-sided turnover; break-even cost = mean return / mean turnover; round-trip grid **0.5%, 1%, 2%**; illiquid-tercile exclusion as robustness. Explicit costs today: ~0.15% buy, ~0.25% sell, 0.03% levy, 0.1% final sales tax, before spreads. Strategies with monthly turnover below ~50% tend to survive costs (Novy-Marx & Velikov, 2016) |
| Risk-free | 1-month SBI (BI SEKI), spliced with documented dates; OECD call money as robustness |

---

## 9. References: corrections and additions from these sessions

### Corrections
1. **Yasodhara et al. (2021):** the authors are **Yasodhara, Asgarian, Huang & Sobhani** (CD-MAKE 2021, pp. 293–308), not "…Volkovs".
2. **Sutrisno & Ekaputra (2016):** the publisher page lists **Sutrisno first**. The 14 Oct handover's "Ekaputra & Sutrisno 2016" is wrong. The 2020 paper is Ekaputra & Sutrisno; its pages and DOI are unverified (paywalled).
3. **Li, Wei & Zhang (2023), *PBFJ* 82, 102175:** the sample period is stated inconsistently (1991–2022 in the text; "from January 2001" in the factor-table notes). Flag it when citing, and cite table values where they differ. Their data come from **Compustat Global, not Datastream** (137 stocks in 1991, rising to 249 in 1996), so don't cite them as evidence of Datastream coverage.
4. **Krishna et al. (disagreement problem):** TMLR 2024 is listed on mlanthology but the arXiv page shows no journal reference. Confirm on OpenReview (ID jESY2WTZCe).
5. **Hanauer & Kalsbach (2023), *EMR* 55, 101022:** R² values, data vendor, country list (whether Indonesia is included), sample start (1990 per Robeco vs July 1995 per CXO) and cost model are all **unverified**. Cite abstract-level claims only.
6. **Goswami & Uddin (2026), *Annals of OR* 357(1), 223–257:** the issue year 2026 is settled; the online date conflicts (24 Jul 2025 vs 26 Dec 2025). Their Kendall τ of 0.43–0.55 has **no significance test or CI**.
7. **Cakici et al. (2023):** published in the *Journal of Economic Dynamics and Control* 155, 104725, not a finance journal.
8. **Project memory still lists "Goswami & Uddin (2025)"**; it should read 2026.

### New sources to add
| Source | Use | Status |
|---|---|---|
| Santoso et al. (2026). DaSET 2025 proceedings, Springer LNDECT vol. 302, pp. 409–423. https://doi.org/10.1007/978-3-032-23407-0_29 | Indonesian single-method XAI (5 IDX ESG Leaders stocks, GRU, permutation only), for the gap paragraph | Peer-reviewed proceedings |
| Debora & Sapanji (2026). *TEKNOSI* 12(1), 126–133 | Indonesian single-method XAI (one sector, quarterly fundamentals, price levels, RF importance + SHAP), for the gap paragraph | Peer-reviewed (SINTA rank unchecked) |
| Nurfadillah & Masithoh (2026). *JSEIT* 7(1) | Indonesian review finding local ML work "limited to index forecasting and portfolio optimization" | Peer-reviewed |
| Li, Wei & Zhang (2026). Indonesian four-factor model. *Emerging Markets Review* | Local factor benchmark; **now one of the six factor models for RQ5 alpha** | Volume and article number unverified |
| Choi, Jiang & Zhang (2025). *Review of Asset Pricing Studies* 15(3–4), 288–331 | Trees underperform linear models with few observations, which bears on RQ1 | Peer-reviewed |
| Ballegeer et al. (2025). *EJOR* 326(3), 630–640 | Explanation stability in credit scoring | Peer-reviewed |
| Chan, Tang & Yang (2026). *Computational Economics*. https://doi.org/10.1007/s10614-025-11283-7 | SHAP stability across years (Taiwan, financial-performance classification) | Peer-reviewed; stability metric not read |
| Lin & Wang (2025). arXiv:2508.01851 | Kendall's W = 0.98 over 100 seeds; mid-ranked features unstable (ranks 15–61) | Preprint |
| John (2025). arXiv:2511.03807 | Kendall τ and cosine similarity under concept drift | Preprint |
| Fang et al. (2026). AISTATS. arXiv:2601.18857 | Tuned GBM/RF beat EBM, but EBM resists overfitting untuned; EBM shape-function CIs | Conference / preprint |
| Jo & Kim (2026). *Financial Analysts Journal* 82(2) | In-sample variable importance overfits; microcaps dominate | Peer-reviewed; full text paywalled |
| Khan et al. (2025). *AI Review* 58(8), Article 232 | XAI in finance survey | Peer-reviewed |
| Bagnara (2024). *Journal of Economic Surveys* 38(1) | ML in asset pricing survey | Peer-reviewed |
| Kang, Ryu & Webb (2025). *Financial Innovation* 11, Art. 128 | 3,616 Korean firms, six XAI methods; **compares methods only qualitatively**, no refit tracking | Peer-reviewed |
| Han, Xiao, Zhang & Zheng (2026). arXiv:2606.12843 | China, 3,632 A-shares, rolling TreeSHAP vs ablation, ρ = 0.54 | Preprint |
| Dharani, Hassan & Hermawan (2024). Bank Indonesia journal (*JIMF*) 10(1), 177–192 | Positive Sharia premium 2018–23 | Peer-reviewed |
| Kusmayadi et al. (2024); Miswanto & Putri (2023); Negara & Wibowo (2022); Nanda (2021); Nanda et al. (2026); Sunarsih & Sholihati (2023); Butt et al. (2022) | Indonesian momentum, reversal, size and Sharia evidence for the theory table | Mostly checked from abstracts only; SINTA ranks of the smaller journals unchecked |
| Kozak, Nagel & Santosh (2018). *JF* 73(3) | Risk vs mispricing can't be separated | **(F) Bab 2 only** |
| Jensen, Kelly & Pedersen (2023). *JF* | Replication framework and global factor data | Indonesia start date and stock count unverified |
| Harvey, Liu & Zhu (2016); Hou, Xue & Zhang (2020); Clark & West (2007); Giacomini & White (2006); Novy-Marx & Velikov (2016) | Tests, multiple testing, costs | (F) except HXZ 2020 |
| **New for the 21 Oct expansion (not yet researched or verified):** Fama & French (1993) FF3; Carhart (1997); Hou, Xue & Zhang (2015) q-factor; Ke, Meng, Finley et al. (2017) LightGBM; Prokhorenkova et al. (2018) CatBoost; Geurts, Ernst & Wehenkel (2006) Extra Trees; Zou & Hastie (2005) Elastic Net; Lundberg & Lee (2017) DeepSHAP; Hamilton (1989) regime switching | Methods and factor models | All (F); **bibliographic details not yet verified in this session** |

---

## 10. Verified data facts (Indonesia)

| Fact | Value | Source / status |
|---|---|---|
| Listed companies | 1988: 24 · 1989: 57 (World Bank) or 61 (Bisnis.com, UGM) · 1990: 123 · 1991: 139 · 1992: 153 · 1996: 252 · 1997: 281 · 1998: 287 · 2000: 286 · end-2025: 956 | World Bank; the 1989 discrepancy is unexplained |
| Delistings | 2007–11: 8, 6, 11, 1, 5 · 2023–25: 1, 1, 15 | IDX; nothing official for 1990–2006 |
| Datastream Indonesian price coverage | Starts Nov 1990; average 125 firms | Hou, Peng & Xiong. Worldscope non-US history starts "in the 1990s"; count WSCOPEID directly |
| Sharia lists | DES 12 Sep 2007 (semi-annual, effective 1 Jun and 1 Dec); JII 3 Jul 2000 (base 2 Jan 1995, 30 stocks); ISSI 12 May 2011 (base Dec 2007) | IDX, OJK; ~53% of stocks are Sharia-classified |
| LQ45 | Launched 1 Feb 1997; base 13 Jul 1994 | IDX |
| KOMPAS100 | Base 2 Jan 2002; launch 13 Jul 2007 (BEI guide) or 10 Aug 2007 (Antara) | Conflict unresolved |
| Risk-free | 1-month SBI peaked at 69.51% (Aug 1998); BI Rate from 5 Jul 2005 (8.5%); BI7DRR from 19 Aug 2016; IMF discount rate (to Apr 2013) and OECD call money from Jan 1990 as fallbacks | BI, Kemenkeu, FRED |
| Microstructure | 4% daily limit removed Dec 1987; 49% foreign-ownership cap Sep 1989 to 4 Sep 1997 (then unlimited, banks excepted); JATS automated trading from 22 May 1995; zero-return share 0.465 over 1993–2003 ("least liquid country", Bekaert, Harvey & Lundblad) | Bekaert & Harvey chronology; Bisnis.com |
| Price limits (recent) | Down-limit 10% before 2017; symmetric 35/25/20% from 3 Jan 2017; 7% down-limit from Mar 2020; symmetric from 4 Sep 2023; 15% down-limit from 8 Apr 2025. Rules for 1995–2015 unverified | IDX/news |
| Price floor | Rp 50, being replaced by Rp 1 (effective 7 or 28 Sep 2026; the later report is more likely). Start date of the Rp 50 floor unverified | News |
| Free float | 7.5% minimum from Dec 2021, phasing up to 15% by 2027–29. 38 firms suspended in Jan 2026; 31% of firms below 15% in Apr 2026 | PwC, Apr 2026 |
| 1997 crisis | 140 of 284 issuers posted combined losses of Rp 22.06 trillion; ~20 had negative equity | Katadata |
| Transaction costs | ~0.4–0.5% explicit round trip today; no verified IDX bid-ask spread; 1990s costs unverified | Brights.id, DDTCNews |

---

## 11. Open decisions (questions to confirm with the student)

**Answered on 21 Oct (or partly answered):**
- ✅ RQ5 status → **core**.
- ✅ Factor-model role → **portfolio alpha only**.
- ✅ More models → see §4.2.
- ✅ XAI load → **full set on all ML models**.
- ⚠️ Panel question 5 (reduce RQ load) → effectively answered the other way: the scope expanded.

**Still open (from the panel's 16 questions, renumbered, plus new ones):**
1. Will you run the 1990–96 data count this week? Does "≥100 stocks" mean every month of the training window, or every month from a stated start month (e.g., Jan 1992)?
2. If the count fails, does crisis-in-training become the main design? Test start **2002** (comparable with Hanauer & Kalsbach and Cakici et al.) or earlier, e.g., **1999**?
3. Should the AFC become a training-regime experiment in RQ3, and should "predicting the AFC" come out of the title and Background?
4. Sharia split: **(a)** official DES from Dec 2007 only, or **(a) + (b)** a retroactive screen labelled as an approximation?
5. RQ5: switch from index-level aggregation to stock-level quintile/tercile sorts, with LQ45/KOMPAS100 constituents as a liquid sub-universe from their launch dates?
6. Transaction costs: in scope as a 0.5/1/2% grid with break-even costs?
7. Adopt the theory-check table and scoring rule (§7), including size-conditional momentum and separate sign and importance priors?
8. May Bab 3 cite pre-2021 original method papers (now also FF3, Carhart, q-factor, LightGBM, CatBoost, Extra Trees, Elastic Net)? If not, accept pairing each with a 2021+ source?
9. Approve the reworded gap paragraph (§6.1)?
10. Final approval of RQ3 wording, possibly adding "with formal agreement statistics"?
11. Adopt the spliced 1-month SBI as the risk-free rate, with OECD call money as robustness?
12. Does BINUS give access to Compustat Global as a cross-check on Datastream?
13. Draft only window-independent Bab 1 sections now (Background steps 1–5, the gap paragraph, Benefits), holding Scope, Research Object and Methodology until the memo is approved?
14. R²-drop: neutralise the feature (GKX) or refit without it (LOOM)?
15. Save the panel review to the Project, and update the earlier review report to the Indonesia-only design?

**New from 21 Oct:**

16. **Update the decision log and handover with the new model lineup, and redraft RQ1, RQ3 and RQ5?** (The last question asked; unanswered.)
17. Regimes in RQ3: GMM/HMM clusters only, or clusters **plus** named crises (2008, 2013, 2020, and the AFC if in sample)? GMM or HMM, and on which market-state variables?
18. Neural network spec: NN1–NN3 (GKX) or one architecture? Which SHAP estimator (DeepSHAP, GradientSHAP or KernelSHAP)?
19. Interactions for the NN: H-statistic, or report SHAP interaction values for tree models only?
20. Ensemble composition: all ML models, tree models only, or ML plus the glass boxes? Equal weights?
21. Add Elastic Net coefficients to the glass-box XAI list (needed for the D7 "identical list everywhere" rule)?
22. Pre-registered compute fallback if the pilot is too slow: fewer NN seeds, a SHAP-interaction subsample, or dropping a model?
23. Factor construction: build all six factor models from the student's own data (sorting rules, breakpoints: Main-board vs NYSE-style), or use published Indonesian factors if Li, Wei & Zhang release them?
24. Which primary model comparisons get the DM/Clark–West tests? With 10 models, pre-specify 3–4 and apply Holm.

---

## 12. Next steps (sequenced)

### This week
1. **Data count (go/no-go).** In Datastream/Worldscope, for each month Jan 1990 to Dec 1996, count:
   - (a) Indonesian common equities with a valid month-end price and return, **dead list included**;
   - (b) the subset with market cap;
   - (c) the subset with book value available ≥6 months after fiscal year-end;
   - (d) the subset with ≥10 trading days in the month.

   Produce a one-page table and a line chart against the World Bank counts. Record the rule definition **before** looking at the result.
2. Answer open items 6.1 (theory table) and 6.2 (Bab 3 citation rule).
3. Apply the citation corrections in §9 to the reference manager.
4. Approve or edit the gap paragraph.
5. Garuda/SINTA search log, with date, queries and result counts.
6. **Decide on question 16:** update the decision log, and redraft RQ1, RQ3 and RQ5 for the expanded model set.

### Before the supervisor meeting
7. **One-page decision memo** covering:
   - the data-count result;
   - the recommended window (main or fallback, with a stated test start);
   - pending approvals (title, Indonesia-only scope, EBM, RQ4, **the 21 Oct model expansion, RQ5 as core, factor models, regime clustering**);
   - the RQ structure;
   - the transaction-cost grid;
   - an honest note on scope and workload.
8. Draft the window-independent Bab 1 sections in Indonesian, following the funnel structure of the Supervisor Guide, with 2021+ citations only. Map every RQ to an objective, a method and a Framework node. The Framework shows logic, not a processing flowchart, and has a feedback arrow from XAI results back to theory. **It must now show:**
   - the glass-box branch (OLS, Elastic Net, EBM);
   - the post-hoc branch (7 black boxes);
   - regime clustering feeding RQ3;
   - factor models feeding the RQ5 alpha.

### Before Bab 3
9. **Dated pre-registration document**, saved with a timestamp before any model runs. It covers:
   - the theory table and scoring rule;
   - primary comparisons and tests;
   - the multiple-testing rule;
   - seeds, k values and the bootstrap design;
   - the EBM–ALE metric;
   - the rule for interpreting low-performance refits;
   - the compute fallback rule;
   - the regime-clustering spec.
10. **Data pipeline:**
    - screens;
    - the spliced risk-free series;
    - membership files (LQ45 from Feb 1997, KOMPAS100 from 2007, DES from Dec 2007, semi-annual);
    - delisting returns;
    - regime dummies (pre-JATS, foreign-cap era, price-limit regimes);
    - factor construction for the six factor models.
11. **Pilot on one refit:** time all 7 black boxes and 3 glass boxes with full XAI (including NN SHAP and SHAP interactions), then estimate total compute and apply the fallback rule if needed.

### Milestone
Discuss the Bab 1 results with the supervisor, then start Bab 2. The Bab 2 outline and reference mapping are in the earlier review report (Project: `claude/XAI asset pricing thesis review.md`, sections 2.1–2.9). The outline needs new subsections for the factor models (2.1), the extra ML models (2.4) and regime detection.

---

## 13. Files

| File | Location | Notes |
|---|---|---|
| This handover | Project: `claude/handover_thesis_session_2026-10-21.md`; also sent to the student | Supersedes the 14 Oct handover where they conflict |
| Previous handover | Project: `claude/handover_thesis_session_2026-10-14.md` | Pre-expansion design |
| Research review report (13 Oct) | Project: `claude/XAI asset pricing thesis review.md` | **Outdated:** still mentions India/Vietnam and "Path B" EBM. Contains the 30-source annotated reference base and the Bab 2 outline |
| Mock panel review (14 Oct) | Session workspace `/home/claude/reports/XAI thesis panel review.md`; sent to the student as a file | **Not in the Project**, and the workspace isn't persistent. Its key content is reproduced in §5–§10 here. Ask the student whether to save it (question 15) |
| Panel research notes (4 files) | Session workspace `/home/claude/research_notes/XAI thesis panel review/` (`literature_and_gap.md`, `indonesia_data_feasibility.md`, `design_and_evaluation_standards.md`, `theory_and_indonesian_evidence.md`) | Not persistent |
| Project reference docs | Project: `Applications of Explainable Artificial Intelligence.md` (Weber et al.; possibly the SAFE WP version), `A Five-Factor Asset Pricing Model.md`, `Empirical Asset Pricing via Machine Learning.md` | |
| Bab 1 Supervisor Guide | Earlier upload (`bab1_supervisor_guide.md` / `attachment.txt`) | Written for the old three-country design |
| Earlier Bab 1 draft | `draft_outline_skripsi.md` plus SVG Kerangka Pikir diagrams (earlier chats) | Out of sync with the design; not reviewed by the panel |
| Refinitiv field references | `Refinitiv_TR_Fields_Reference.xlsx`, `Refinitiv_Raw_Inputs_Reference.xlsx` (earlier chat) | Useful for the data count |
| Refinitiv sample filter (earlier chat) | — | Common/ordinary shares only, active and delisted; one primary line per company; exclude rights (`_r`), warrants and preferred (`_p`, `_pf`, `_pm`). `^` marks delisting with a month-year code (e.g., `^G26` = Jul 2026). Use `DTSimpleType = 'Ordinary Share'` / `AssetStateName` when filtering. Pull daily data and resample to monthly without forward-filling suspensions |

---

## 14. Tool notes for the next session

- **Vibe Wise plugin:** listed by `ListPlugins` as `44d61c0f-3699-4037-8c3b-96ec993734fb` (enabled). Its skills are `<id>:learn` and `<id>:reset`. They load only in sessions started after the plugin was enabled. If the student types `/reset`, check the skill list for `44d61c0f-…:reset` and invoke it. If it's missing, tell them to start a new chat; **don't claim it doesn't exist.**
- **Memory:** the project's memory files are `overview.md` and `ways-of-working.md` under `/projects/01a04886-05a9-72d1-8115-c133647b0b44/`. `overview.md` already records the 21 Oct model expansion. It still says "Goswami & Uddin (2025)" (should be 2026), "sample period will include the AFC" and "frequency undecided", all inconsistent with this handover (I-16).
- **Deep-research workflow** that worked: the `deep-research` skill → TaskCreate/TaskUpdate → four parallel general-purpose research agents → one report-writer agent → SendUserFile.
- **Blocked or limited sources:**
  - ScienceDirect is blocked by robots rules (Hanauer & Kalsbach; Li, Wei & Zhang 2026).
  - MDPI rate-limits.
  - FAJ is paywalled.
  - Garuda and SINTA can't be searched directly; only through web search.
