# Bab 1 Supervisor Guide

**Thesis:** Using Explainable AI for Machine Learning Implementation in Asset Pricing Model in Emerging Markets

This guide covers the six Bab 1 sections. For each one, it explains what the section must achieve, what it should contain, and the mistakes examiners commonly catch.

> **Provisional design choices** (still to be confirmed): monthly data frequency; a long Indonesia-only window starting before 1997 (to include the Asian Financial Crisis), plus a shorter common window for the cross-country comparison. Final years depend on confirmed Refinitiv Datastream coverage.

---

## 1. Background (Latar Belakang)

**Purpose:** Convince the reader that a real, unsolved problem exists and that your study is a reasonable way to address it. Every paragraph should lead toward your research questions.

### Recommended structure (a "funnel," from broad to specific)

1. **Why return prediction matters.** It underpins portfolio construction, risk management, and the cost of capital. Keep this short; examiners already accept it.
2. **The limits of traditional asset pricing.** CAPM and Fama & French (2015) assume returns are a linear function of a few chosen factors. This makes them easy to interpret but unable to capture nonlinear effects and interactions between characteristics.
3. **ML as a response.** Gu, Kelly & Xiu (2020) show that tree-based models and neural networks predict US stock returns better out-of-sample than linear models, mainly because they capture nonlinearities and interactions.
4. **The new problem ML creates: opacity.** A model that predicts well but can't be explained is hard to trust in finance. You can't tell whether it learned real economic signal or overfit noise. Regulators and investors increasingly expect explainability. Cite Weber, Carl & Hinz (2024) here.
5. **XAI as the bridge.** XAI methods can reveal which characteristics drive predictions and how. Cite Demirbaga & Xu (2024) as an example of XAI applied to asset pricing.
6. **The emerging-market gap.** Most of this literature uses US or developed-market data. Emerging markets differ structurally: lower liquidity, more retail participation, less analyst coverage, weaker information efficiency, and exposure to crises. Indonesian studies such as Indra et al. (2025) exist but are limited in scope (e.g., LQ45 only) and rarely use XAI as validation.
7. **Your research gap, stated explicitly.** One clear paragraph: there is limited evidence on whether ML improves return prediction across the full Indonesian market, whether that improvement reflects theory-consistent signal as verified by multiple XAI methods, and whether the findings generalize to other emerging markets.
8. **Research questions.** End the section with them.

### Suggested research questions

- **RQ1:** Do Random Forest and XGBoost predict Indonesian stock returns better out-of-sample than a linear benchmark?
- **RQ2:** Which firm characteristics drive the ML predictions, and are these drivers consistent with established asset pricing theory?
- **RQ3:** Are the drivers identified by different XAI methods consistent with each other and stable over time, including through crisis periods?
- **RQ4:** Do the predictive performance and the identified drivers differ between Indonesia, India, and Vietnam?
- **RQ5 (optional):** Can stock-level predictions, aggregated to LQ45 and KOMPAS100 level, produce economically meaningful portfolio returns?

### Common mistakes

- Writing a general history of the stock market or of AI. Examiners skim this.
- Listing papers one by one without showing the gap they leave. Each citation should support a step in your argument.
- Research questions that don't match the gap paragraph. Check that every part of the gap has a matching question.

---

## 2. Research Objectives and Benefits (Tujuan dan Manfaat)

**Purpose:** Turn each research question into a measurable objective, then explain who benefits from the answers.

### Objectives

Map them one-to-one onto your research questions. Use measurable verbs such as "to measure," "to compare," "to identify," and "to test." Avoid vague verbs such as "to understand" or "to explore."

- To compare the out-of-sample predictive performance of RF and XGBoost against linear regression, measured by out-of-sample R² and the Diebold-Mariano test.
- To identify the key return drivers using SHAP, ALE, permutation importance, native tree importance, and LIME, and to evaluate their consistency with factor theory.
- To assess the agreement between XAI methods and the stability of feature importance across walk-forward refits and market regimes.
- To compare model performance and return drivers between Indonesia, India, and Vietnam.
- To evaluate the economic value of the predictions through long-short quintile portfolios and Sharpe ratios, including at LQ45 and KOMPAS100 level.

### Benefits

Split them into groups, and make each one specific to your findings.

- **Academic:** Out-of-sample evidence on ML asset pricing in emerging markets; a replicable XAI triangulation approach for validating ML models; evidence on whether return drivers generalize across emerging markets.
- **Investors and fund managers:** Insight into which characteristics matter in Indonesian equities and whether ML-based stock selection adds value.
- **Regulators and the exchange (OJK, BEI):** Evidence on how explainable ML models can be audited, relevant to the governance of AI use in financial services.

### Common mistake

Generic benefits such as "to add knowledge" or "as a reference for future research." Every thesis claims these. Name the specific knowledge.

---

## 3. Scope (Ruang Lingkup)

**Purpose:** Draw clear boundaries so examiners can't criticize you for what you deliberately left out. Each limit should have a short justification.

### What to state

- **Markets:** Indonesia (primary); India and Vietnam (comparators). Index-level analysis on LQ45 and KOMPAS100.
- **Asset class:** Common stocks only. No bonds, derivatives, REITs, or ETFs.
- **Frequency (provisional):** Monthly returns and monthly-updated features.
- **Prediction target:** Next month's excess return (stock return minus the risk-free rate).
- **Sample period (provisional):** A long Indonesia window starting before 1997 so it includes the Asian Financial Crisis. A shorter common window for the cross-country comparison, starting when Vietnam's market has enough listed stocks. Final years to be set after confirming Datastream coverage.
- **Models:** RF and XGBoost, with linear regression as the benchmark. Deep learning is out of scope. Justify this by noting that tree-based models were among the strongest performers in Gu, Kelly & Xiu (2020), work well with tabular data, and are supported by exact TreeSHAP calculations.
- **Features:** Firm characteristics grounded in established theory (value, size, momentum, profitability, investment, liquidity, risk). Macroeconomic variables, news sentiment, and alternative data are out of scope, unless you decide to include them.
- **XAI methods:** The six listed. Explain that you're using them to validate the model, not to make causal claims.
- **What you're not doing:** No live trading, no causal inference. Decide whether transaction costs are in or out, and state it either way.

### Common mistake

A scope that contradicts the methodology. For example, the scope says "LQ45 stocks" while the methodology uses all BEI stocks. This is likely one of the inconsistencies in your current draft.

---

## 4. Methodology (Metodologi)

**Purpose:** In Bab 1, give an overview of how you'll answer each research question. The full detail belongs in Bab 3, but the overview must be complete and in the right order.

Present it as a pipeline, in this order.

### Step 1: Data collection

Monthly prices, returns, trading volume, and accounting data from Refinitiv Datastream for all three markets, including delisted stocks. Point-in-time constituent lists for LQ45 and KOMPAS100. Risk-free rate for each country.

### Step 2: Data cleaning

- Remove penny stocks and extremely illiquid stocks (for example, a minimum price or a minimum number of trading days per month), with a justification.
- Handle missing values consistently. A common approach is to fill missing characteristics with the cross-sectional median for that month.
- Winsorize extreme values to limit the influence of data errors.

### Step 3: Feature construction

- Build characteristics grouped by theoretical category.
- **Lag accounting data** by several months after the fiscal year-end so the model only uses information investors actually had at that time. This prevents look-ahead bias, and examiners often ask about it.
- **Cross-sectional rank normalization:** each month, rank every characteristic across stocks and scale it to a fixed range, such as −1 to 1. This removes the effect of outliers and makes the features comparable across time and across countries.

### Step 4: Model training with walk-forward validation

- Start with an initial training window, then predict the next period out-of-sample.
- Expand the window and refit periodically (for example, once a year), then repeat until the end of the sample.
- Tune hyperparameters using a validation slice inside each training window only. The test period must never influence tuning.

### Step 5: Evaluating predictive performance (answers RQ1)

- Out-of-sample R². Note that Gu, Kelly & Xiu (2020) measure it against a forecast of zero rather than the historical mean, and explain whichever choice you make.
- The Diebold-Mariano test, to check whether the difference in forecast accuracy between ML and the linear model is statistically significant.

### Step 6: Evaluating economic value (answers RQ5)

Each month, sort stocks into quintiles by predicted return, go long the top quintile and short the bottom, then report average returns and Sharpe ratios. For LQ45 and KOMPAS100, aggregate stock-level predictions to index level (bottom-up aggregation).

### Step 7: XAI analysis (answers RQ2 and RQ3)

- **Global importance:** SHAP, permutation importance, and native tree importance. Which features matter most overall?
- **Shape of effects:** ALE plots. How does a feature affect predicted returns? (For example, is the momentum effect linear or does it flatten?) ALE is preferred over partial dependence plots because it stays reliable when features are correlated.
- **Interactions:** SHAP interaction values. Which pairs of features work together?
- **Local explanations:** LIME, for individual predictions and specific periods such as the crisis.
- **Triangulation:** Compare feature rankings across methods using a rank correlation measure. Strong agreement suggests a robust finding; disagreement should be reported and discussed.
- **Theory check:** Compare the top-ranked features with the factors in Fama & French (2015) and the momentum literature. This is the concrete standard for "theory-consistent." Decide in advance which theoretical predictions you're testing against.
- **Stability:** Track how feature importance changes across walk-forward refits and across regimes (pre-crisis, crisis, post-crisis).

### Step 8: Cross-country comparison (answers RQ4)

Repeat Steps 3–7 for India and Vietnam on the common window, then compare performance and drivers across the three markets.

### Research question mapping

| Research question | Method | Output |
|---|---|---|
| RQ1: Does ML beat the linear benchmark? | Walk-forward training; out-of-sample R²; Diebold-Mariano test | Performance comparison table |
| RQ2: What drives predictions, and is it theory-consistent? | SHAP, ALE, permutation and native importance; theory check | Feature rankings; effect shapes; theory comparison |
| RQ3: Do XAI methods agree, and are drivers stable? | Rank correlation across methods; importance across refits and regimes | Agreement and stability analysis |
| RQ4: Do results differ across countries? | Steps 3–7 repeated on the common window | Cross-country comparison |
| RQ5: Is there economic value? | Long-short quintile portfolios; Sharpe ratios; bottom-up index aggregation | Portfolio performance tables |

### Common mistake

Methods with no link to a research question. The mapping table above helps prevent this.

---

## 5. Framework (Kerangka Pikir)

**Purpose:** Show the logic of your study in a single diagram, explaining why each step follows from the one before. This is different from the methodology, which shows how. Many students submit a methodology flowchart as their framework, and examiners notice.

### Suggested flow for the diagram

1. **Theoretical foundation:** Asset pricing theory (CAPM, Fama-French five-factor), plus the limits of linearity.
2. **Problem:** Linear models miss nonlinear effects; ML captures them but is opaque; evidence from emerging markets is limited.
3. **Approach:** ML models (RF, XGBoost) compared with a linear benchmark, using firm characteristics grounded in theory.
4. **Validation layer:** Out-of-sample statistical tests, economic value tests, and XAI triangulation compared against theoretical expectations.
5. **Context:** Indonesia (primary), with India and Vietnam as comparators, including crisis periods.
6. **Expected contribution:** Evidence on whether ML adds theory-consistent predictive value in emerging markets, and whether this generalizes across markets.

### Two features that strengthen the diagram

- **A feedback arrow** from the XAI results back to theory. This shows that XAI can either confirm existing theory or reveal patterns that theory doesn't explain, which is a contribution either way.
- **Research questions labeled** at the points where they're answered.

Check that the existing SVG diagrams reflect this logic and aren't just a sequence of processing steps.

---

## 6. Research Object (Objek Penelitian)

**Purpose:** Define exactly what is being studied and justify every choice.

### What to state

- **Indonesia (primary):** All stocks listed on the BEI over the sample period, **including stocks that were later delisted**. If you only use currently listed stocks, the sample over-represents firms that survived, which inflates returns and makes predictions look better than they really are (survivorship bias).
- **India (comparator):** Nifty 500 constituents. Use **point-in-time membership**, meaning the stocks that were actually in the index at each date, not today's list.
- **Vietnam (comparator):** VN-Index constituents, again with point-in-time membership. Vietnam's market began in 2000 with very few stocks, which is why it sets the start of the common window.
- **Index-level analysis:** LQ45 and KOMPAS100, using point-in-time membership. These indices began at different dates (LQ45 in the late 1990s and KOMPAS100 in the late 2000s), so each index-level analysis can only cover the years the index existed. Confirm the exact launch dates from IDX sources.
- **Unit of analysis:** The stock-month (one stock in one month).
- **Why these three countries:** All are large Asian emerging markets with different levels of market development, liquidity, and foreign ownership restrictions. This variation is what makes the comparison informative.
- **Inclusion criteria:** Minimum data availability (for example, a minimum number of months of return history before a stock enters the sample) and the liquidity filters from Methodology Step 2.

### Common mistake

Not explaining why the comparator markets use index constituents while Indonesia uses all listed stocks. Prepare a justification, such as data quality and coverage in the comparator markets, or keeping the focus on investable large stocks.

---

## Consistency checklist before revising Bab 1

These items need to match across all six sections:

- [ ] The **universe** (all BEI stocks, not only LQ45) is the same in Background, Scope, Methodology, and Research Object.
- [ ] **Validation** is described as walk-forward everywhere. Any remaining reference to the old static train/validation/test split is removed.
- [ ] The **sample period** and **frequency** are the same everywhere (currently provisional).
- [ ] Every **research question** has a matching objective, method, and place in the framework.
- [ ] The **list of XAI methods** is identical in every section that mentions it.
- [ ] **Survivorship bias** and **point-in-time membership** are explained in Research Object and reflected in Methodology Step 1.

## Open items

- [ ] Confirm the earliest usable year in Refinitiv Datastream for Indonesian prices and fundamentals.
- [ ] Finalize data frequency (monthly recommended; weekly still under consideration).
- [ ] Set exact start and end dates for the Indonesia window and the common cross-country window.
- [ ] Decide whether transaction costs are in scope.
- [ ] Define the theoretical predictions the XAI results will be checked against.
