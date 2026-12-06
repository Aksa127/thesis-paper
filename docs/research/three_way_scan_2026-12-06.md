# Three-way scan (WHY / HOW / WHAT): gap-claim papers

Thesis: *Explainable AI for Machine Learning Asset Pricing in an Emerging Market: Evidence from the Indonesia Stock Exchange*
Scan date: 6 Dec 2026. References follow the corrected forms in `factcheck/batch_A.md`.

**How the texts were read.** All reading was done with WebFetch, which returns a model-written extraction of the page, not the raw text. Quotes below are the strings WebFetch returned. Check them against the PDF before quoting them in the thesis. The shell had no network access. No paywall-bypass sites were used.

| # | Paper | Read scope | Source actually read |
|---|---|---|---|
| 1 | Goswami & Uddin (2026) | Full text (Springer HTML; the page shows a CC BY 4.0 licence). Tables 2–3 were not in the extracted text. | link.springer.com/article/10.1007/s10479-025-06717-2 |
| 2 | Kang, Ryu & Webb (2025) | Full text (Springer HTML, Introduction to Conclusion). Table and figure contents were not extracted. | link.springer.com/article/10.1186/s40854-025-00870-0 |
| 3 | Indra et al. (2025) | Near-full text (MDPI HTML, Sections 1–6, read in three extraction passes). Some sections only through targeted questions. | mdpi.com/1911-8074/18/12/714 |
| 4 | Raissa et al. (2025) | Full text (publisher PDF). Figure contents unreadable. | archive.conscientiabeam.com/index.php/11/article/download/4426/8746 |
| 5 | Santoso et al. (2026) | Abstract only (paywalled Springer chapter) | link.springer.com/chapter/10.1007/978-3-032-23407-0_29 |
| 6 | Debora & Sapanji (2026) | Abstract only. The OJS galley link (download/4202/433) returned an unrelated article (MOORA forest-health review), and view/4202/433 gave a server error. | teknosi.fti.unand.ac.id/index.php/teknosi/article/view/4202 |
| 7 | Nurfadillah & Masithoh (2026) | Full text (OJS PDF, stored copy) | journal.ummat.ac.id/index.php/jseit/article/download/43739/pdf |
| 8 | Ballegeer, Bogaert & Benoit (2025) | Full text of the arXiv accepted manuscript (2509.01409v1), Sections 1–6. The start of the SRA definition in §3.6 was partly truncated. | arxiv.org/html/2509.01409v1 |
| 9 | Chan, Tang & Yang (2026) | Abstract only. The Springer page failed to load and DeepDyve shows the abstract only. | deepdyve.com/lp/springer-journals/financial-performance-prediction-and-stability-analysis-using-shap-3CqPL5ZtCH |
| 10 | Goulet Coulombe et al. (2025) | Full text of the 18 Feb 2025 version (EDHEC-hosted PDF), including the Conclusion and Appendix | edhec.edu/sites/default/files/2026-02/Scientific%20paper.%20ssrn-4628462.pdf |
| 11 | Han et al. (2026) | Full text of arXiv v2 PDF (one extraction pass) | arxiv.org/pdf/2606.12843v2 |

**Correction to batch_A #1.** batch_A recorded Goswami & Uddin as "abstract only; no OA full text found". The Springer article page loaded here as full text with a CC BY 4.0 notice, so the Kendall τ 0.43–0.55 figure **can now be located**: §3.3, which refers to Table 3. The table itself did not come through, so per-model values are still unread.

---

## 1. Significance of predictors: Revisiting stock return predictions using explainable AI
Source: *Annals of Operations Research* 357(1), 223–257 | 2026 (online 2025) | https://doi.org/10.1007/s10479-025-06717-2

- **WHY:** The paper re-examines 166 published asset-pricing characteristics and asks which ones carry predictive power once flexible ML models are used. XAI is meant to replace opaque "black-box" importance with a ranking of predictors.
- **HOW:**
  - **Data:** Chen & Zimmermann (2022) open-source predictors plus Kenneth French data. The market is not named outright in the text. Both sources are US-equity datasets, so "US" is our inference.
  - **Sample:** monthly, Jan 2000 to Jul 2019; 10,075 firms after filtering; 166 predictors plus 12 Welch–Goyal variables reduced to 3 PCs, giving 664 covariates with interactions.
  - **Split:** train 2000–2017, test 2018–2019, with no validation set (§2.4).
  - **Models:** linear regression, RF, Extra Trees, XGBoost, NN1–NN5.
  - **XAI:** SHAP (global, local, dependence plots) and LOOM (leave-one-out, after Gu et al. 2020), plus long-short quintile portfolios sorted on predictors (§3.4).
  - **Robustness (§4):** alternative abnormal-return targets (FF3, FF4), a 90/10 random split, and a 4-year-train / 1-year-test rolling window.
  - **Agreement statistic:** Kendall's τ between the LOOM and SHAP rankings (§3.3, Table 3), computed over all Z features.
- **WHAT:**
  - Ensemble and DL models generalise better across return measures. Momentum and trading-based features dominate.
  - τ(LOOM, SHAP) ranges from 0.43 to 0.55, which the authors call "moderate to strong agreement" (§3.3).
  - Key predictors matter economically in long-short portfolios. Table 4 gives t-statistics for high-minus-low R²_OOS spreads.
  - **Unresolved relative to this thesis:**
    - The τ comes with no CI or test.
    - Agreement is measured across two methods only, on one test window. Rankings are not compared across the rolling windows, across seeds or across market regimes. §4.2 reports performance only.
    - The SHAP explainer type is not named (checked §2.3).
    - Not an emerging market.
  - **Method weaknesses** (empirical; read: full text minus table bodies)
    - checked: none found: Research hypothesis clarity (no formal hypotheses in §1–§2) | checked: found: Variable operational definitions | checked: found: Internal validity | checked: found: External validity | checked: found: Statistical reporting completeness | checked: found: Conclusion conservatism
    - No validation set; hyperparameters were read off grid-search figures. This distorts the out-of-sample R² ranking of models when the chosen settings were in effect tuned on the test window. [author-acknowledged, section: §2.4 "This study does not incorporate a validation set"]
    - Shallow, lightly regularised NNs. This distorts the "ensembles beat DL" comparison when the deep models are under-specified rather than truly worse. [author-acknowledged, section: §3.1 "relatively shallow"]
    - The robustness test uses a 90/10 random split. It inflates performance when future observations leak into training. [author-acknowledged, section: §4.2]
    - Kendall's τ is reported as a range with no CI, p-value or bootstrap. This distorts the claim of "moderate to strong agreement" when sampling variability in τ over ~664 ranked covariates is large enough for the interval to include weak agreement. [reader-inferred; checked §3.3]
    - SHAP rankings come from one 2-year test window (2018–2019). The ranking distorts the "significance of predictors" conclusion when importance shifts across regimes. [reader-inferred; checked §3.2, §4.2]
    - No microcap or price filter is described and delisting returns are not mentioned (checked §2.1). This distorts return-based results when delisting returns are missing (survivorship) or when microcaps drive predictability. [reader-inferred]
    - The training-period end is stated inconsistently (§2.4: 2000–2017; §4.2: "January 2000 to 2018"), which leaves the exact out-of-sample window unclear. [reader-inferred: an inconsistency observed in the text]

## 2. How well do machine learning models in finance work?
Source: *Financial Innovation* 11(1), Art. 128 | 2025 | https://doi.org/10.1186/s40854-025-00870-0

- **WHY:** Does ML predict returns in an emerging market (Korea) with limited data and high volatility, and are the return drivers different from those in developed markets? The paper states two hypotheses: performance differs, and key drivers differ.
- **HOW:**
  - **Data:** all 3,616 Korea Exchange firms (KOSPI/KOSDAQ/KONEX), 2005–2022, monthly.
  - **Target:** monthly excess return.
  - **Predictors:** 80 firm characteristics (64 from Green et al. 2017 plus 16 added) and 10 macro variables. Missing values are filled with the cross-sectional median and ranks scaled to [−1, 1]. Annual data lagged 6 months, monthly data 1 month.
  - **Models:** OLS-Huber, ENet, PCR, PLS, RF, XGB, LGBM, and a feed-forward NN with up to 5 layers.
  - **Validation:** expanding window (train 2005–2011, validate 2012–2014, test from 2015), retrained annually to 2022. Metric is pooled R²_OOS.
  - **XAI (six methods):** PFI, SHAP, LIME, PDP, ICE, ALE.
  - **Agreement/stability statistic:** none. Agreement is described in words ("The consistency across our three interpretability methods (PFI, SHAP, and LIME)… strengthens our confidence").
- **WHAT:**
  - Tree ensembles beat the linear models and the NN.
  - R²_OOS is lower than reported for developed markets.
  - mom36m is the top predictor for most models. PDP/ICE/ALE locate thresholds in its effect.
  - **Unresolved relative to this thesis:**
    - No quantitative cross-method agreement.
    - No comparison of attributions across the annual refits.
    - No inference on R² differences (no Diebold–Mariano test in the body text).
    - Explanation timing is unclear: PFI is "an average of the entire training sample", and the timing of the other methods is not stated.
    - NN seeds are not reported.
  - **Method weaknesses** (empirical; read: full text minus table/figure contents)
    - checked: found: Research hypothesis clarity (two hypotheses, Introduction) | checked: found: Variable operational definitions | checked: found: Internal validity | checked: found: External validity | checked: found: Statistical reporting completeness | checked: found: Conclusion conservatism
    - PDP, ICE and ALE are applied to correlated characteristics. The effect shapes (e.g., the mom36m thresholds) are distorted when predictors are strongly correlated or serially dependent. [author-acknowledged, section: Empirical results, "may be sensitive to correlated predictors and time-series dependencies"; Methodology (PDP), "requires the assumption of independence"]
    - The NN may be undertrained. This distorts the tree-vs-NN comparison and the NN's attributions when the NN's poor fit reflects insufficient training rather than model class. [author-acknowledged, section: Empirical results, "complex models such as NNs appear insufficiently trained"]
    - "Consistency" across PFI/SHAP/LIME is asserted with no agreement statistic. This distorts the robustness claim when rankings agree only at the top or differ by model. The text itself is inconsistent on whether mom36m leads in the NN: the PFI text says "all the models except the NN", while the SHAP text includes the NN. [reader-inferred; checked Empirical results, Conclusion]
    - Model comparison rests on point estimates of R²_OOS with no significance test. This distorts the "trees outperform" ranking when the R² differences are within sampling noise. [reader-inferred; checked Empirical results (Table 3 text)]
    - The comparison with developed markets uses R² reported by other studies, not the same pipeline. This distorts Hypothesis 1 when differences in design (sample, predictors, tuning) drive the gap. [reader-inferred]
    - Median imputation of missing characteristics distorts the importance of sparsely covered predictors when missingness is non-random (e.g., concentrated in small KOSDAQ/KONEX firms). [reader-inferred; checked Data]

## 3. Stock return prediction on the LQ45 market index in the Indonesia Stock Exchange using a machine learning algorithm based on technical indicators
Source: *Journal of Risk and Financial Management* 18(12), Art. 714 | 2025 | https://doi.org/10.3390/jrfm18120714

- **WHY:** Indonesian ML studies report statistical fit but not economic profitability. The paper aims to "bridge the gap between statistical predictability and economic profitability" for LQ45 stocks at intermediate horizons, with interpretability (§1, §2.5).
- **HOW:**
  - **Data:** 6 purposively selected LQ45 stocks (BBCA, BBRI, BMRI, ASII, ICBP, UNVR) from Yahoo Finance, daily, Jan 2016 to Sep 2025.
  - **Target:** cumulative simple return over h ∈ {1, 5, 21} trading days (Eq. 4).
  - **Features:** technical indicators (lags, momentum, volatility, EMA, RSI, MACD, volume).
  - **Models:** Linear, Ridge, RF, XGBoost.
  - **Validation:** chronological split (train 2016–2022, test 2023–2025), with expanding-window CV inside training.
  - **Tests:** ADF/KPSS, Ljung–Box and variance ratio (§3.9). Diebold–Mariano tests at 5 days (Table 6).
  - **XAI:** mean |SHAP| for XGBoost (Table 11). Ridge is interpreted by coefficient magnitudes instead (Table 12). The two are compared qualitatively in §4.5.3.
  - **Agreement/stability statistic:** none.
- **WHAT:**
  - R² is near zero or negative.
  - Directional accuracy is about 49–54% and AUC about 0.49–0.53.
  - Every strategy underperforms Buy & Hold (Sharpe: B&H 0.1916, Ridge 0.1232, XGB −0.1935).
  - Top SHAP features (ATR_14, Stoch_D, BB_Width, OBV_norm) have mean |SHAP| < 0.0004.
  - **Unresolved relative to this thesis:**
    - Not cross-sectional.
    - Six stocks.
    - Daily, short-horizon technical setting.
    - One XAI method on one model, with no stability across stocks, horizons or windows. The paper does not say whether SHAP is pooled or per stock (checked §4.5).
  - **Method weaknesses** (empirical; read: §1–§6 via extraction passes; table bodies only partly)
    - checked: found: Research hypothesis clarity | checked: found: Variable operational definitions | checked: found: Internal validity | checked: found: External validity | checked: found: Statistical reporting completeness | checked: found: Conclusion conservatism
    - Six purposively chosen large-cap constituents. Results cannot generalise to the rest of LQ45 or to smaller IDX stocks when predictability varies with size or liquidity. [author-acknowledged, section: §5/§6, "The analysis focused on six LQ45 constituents rather than the full 45-stock index"; called "the most important limitation"]
    - There are three RQs (§1) and no formal hypotheses. Yet the conclusion says results "confirm the hypothesis that short-term LQ45 stock returns tend to be random". This distorts the reading when "confirm" is taken as a formal test outcome rather than an interpretation. [reader-inferred]
    - The "relatively consistent" feature order compares XGBoost mean |SHAP| with Ridge coefficient magnitudes (§4.5.3). These are different importance scales, which distorts the agreement claim when the scales are not comparable. [reader-inferred]
    - Horizons are reported inconsistently: the Discussion says "only two forecasting horizons (5-day and 21-day returns)", while §4 reports 1D, 5D and 21D. Which results the limitations refer to is unclear. [reader-inferred: an inconsistency observed in the text]
    - Diebold–Mariano results are shown for the 5-day horizon only (Table 6). This distorts the model ranking at 1D and 21D, which has no reported test. [reader-inferred; checked §4.2]
    - Conclusion conservatism: the conclusions are restrained ("semi-efficiency"; SHAP effects too small for reliable forecasting).

## 4. Bridging finance and technology: Machine learning-based portfolio construction in the Indonesian market
Source: *International Journal of Management and Sustainability* 14(3), 964–981 | 2025 | https://doi.org/10.18488/11.v14i3.4426

- **WHY:** Few emerging-market ML studies use macro indicators, and few apply ML to portfolio construction in Indonesia (§1).
- **HOW:**
  - **Data:** 33 "primarily large-cap, dividend-paying" Indonesian stocks (Table 1; Figure 1 says 30). Daily data, Jan 2022 to Dec 2024. Train Jan 2022–Sep 2024, test Oct–Dec 2024.
  - **Target:** closing price three months ahead.
  - **Features:** OHLCV, EMA, RSI, MACD and six macro/market series (USDIDR, DJI, HSI, Nikkei, FTSE, SUN). RF importance is used for feature selection.
  - **Models:** RF, SVR and Bagging, plus feature-selected variants, tuned per stock with 10-fold CV and grid search.
  - **Portfolio:** stocks with predicted Sharpe > 1 (BMRI, BBNI, MEGA) are weighted four ways and evaluated on Q1 2025.
  - **XAI:** SHAP summary plots for the best models.
  - **Agreement/stability statistic:** none.
- **WHAT:**
  - Average MAPE is 9.806% (Table 2).
  - The authors report that the ML-MV and ML-MAPE portfolios beat IHSG and Markowitz in a quarter when all portfolios were negative.
  - SHAP supports H2 (EMA) and H9 (FTSE). H3/H4 are "not supported" (nonlinear), and H5–H8 and H10 are "not proven".
  - **Unresolved relative to this thesis:**
    - The target is a price, not a return.
    - 33 large caps.
    - One test quarter.
    - One XAI method, with no stability analysis.
  - **Method weaknesses** (empirical; read: full text, figures as captions only)
    - checked: found: Research hypothesis clarity | checked: found: Variable operational definitions | checked: found: Internal validity | checked: found: External validity | checked: found: Statistical reporting completeness | checked: found: Conclusion conservatism
    - Hypotheses are judged with descriptive measures, not statistical tests. "Supported" verdicts (H1, H11 portfolio superiority; H2, H9 feature directions) are distorted when differences are within sampling noise over one evaluation quarter. [author-acknowledged, section: §4.4, "utilized descriptive performance measures instead of rigorous statistical testing"]
    - The models ignore temporal structure. Accuracy is distorted when serial dependence or regime change matters. [author-acknowledged, section: §5, "the predictive models in this study do not utilize the time series nature of the data"]
    - One market and one quarter. Results cannot generalise across periods or market states. [author-acknowledged, section: Abstract, "limited to a single market and quarter"]
    - The 10-fold CV is not stated to respect time order (checked §3.3). Tuning is distorted when shuffled folds leak future prices into validation. [reader-inferred]
    - The price-level target with MAPE favours persistence-like predictions. "Accuracy" is overstated when the lagged price alone explains most of the variation. [reader-inferred]
    - Internal inconsistencies: 30 vs 33 stocks (Figure 1 vs text), and a conclusion "average MAPE of 0.098" against 9.806% in Table 2. [reader-inferred: inconsistencies observed in the text]

## 5. Explainable AI and gated recurrent units for predicting stock movements in the IDX ESG Leaders Index
Source: *Data Science and Emerging Technologies* (LNDECT 302), Springer, pp. 409–423 | 2026 | https://doi.org/10.1007/978-3-032-23407-0_29

- **WHY (abstract):** Forecast prices of IDX ESG Leaders stocks and use XAI to show which factors drive the predictions.
- **HOW (abstract):**
  - Five IDX ESG Leaders stocks; period and frequency not stated in the abstract.
  - Target: stock price.
  - Model: GRU, evaluated with MAPE on 70:30, 80:20 and 90:10 train/test splits.
  - XAI: permutation importance only.
- **WHAT (abstract):**
  - The 70:30 split was most accurate.
  - Low price, high price and trading value were most important, with company-specific variation.
  - **Unresolved relative to this thesis:** a price target, five stocks, a single XAI method and no agreement or stability measure (all at abstract level).
  - **Method weaknesses**: not assessed (read scope: abstract_only)

## 6. Implementasi random forest regression untuk prediksi harga saham consumer non-cyclicals berbasis rasio fundamental
Source: *TEKNOSI* 12(1), 126–133 | 2026 | https://doi.org/10.25077/teknosi.v12i1.2026.126-133

- **WHY (abstract):** Predict Consumer Non-Cyclicals stock prices from fundamental ratios as a decision aid.
- **HOW (abstract):**
  - Data: IDX Consumer Non-Cyclicals firms, quarterly, 2022–2024. The number of firms is not stated in the abstract.
  - Target: stock price.
  - Features: EPS, BV, DER, ROA, ROE and NPM, plus derived PER, PBV, ratio interactions, lagged price and price change.
  - Model: RF regression, validated with TimeSeriesSplit; metrics MAE, RMSE and R².
  - XAI: native feature importance and SHAP.
- **WHAT (abstract):**
  - "Good" performance (no figures in the abstract).
  - Top features: Harga_Lag1 (lagged price), ROE, PER, DER×ROA.
  - **Unresolved relative to this thesis:** a price target, two importance methods with no reported agreement analysis (abstract level), and a sector-only quarterly sample.
  - **Method weaknesses**: not assessed (read scope: abstract_only)

## 7. Penerapan machine learning dalam prediksi return saham syariah di pasar modal Indonesia
Source: *Journal of Sharia Economy and Islamic Tourism* 7(1), 56–70 | 2026 | https://doi.org/10.31764/jseit.v7i1.43739

- **WHY:** Map which ML models are used for predicting Islamic (sharia) stock returns, how they compare with conventional methods, and the methodological, regulatory and market challenges in Indonesia (objectives at the end of §A; no explicit RQ).
- **HOW:**
  - Systematic literature review searching Scopus, DOAJ and Google Scholar, 2015–2025, with English and Indonesian keywords.
  - Inclusion/exclusion criteria are stated.
  - Three-stage screening (title/keyword, abstract, full text).
  - Thematic synthesis grouped into four focus areas.
  - Agreement/stability statistic: not applicable.
- **WHAT:**
  - SVM, ANN and LSTM dominate, with ensembles and hybrids also used.
  - Indonesian work centres on index forecasting (SVR, Neural Prophet, LSTM).
  - No Indonesian study is reported as applying XAI. SHAP and LIME are named only as recommended tools (§C.2).
  - Stated gap: "Research in Indonesia remains limited to index forecasting and portfolio optimization" (English abstract; restated in §D).
  - **Unresolved relative to this thesis:** it is secondary evidence on sharia stocks only. It cannot show the absence of XAI or cross-sectional studies outside its sharia-filtered corpus.
  - **Method weaknesses** (literature review; read: full text PDF)
    - checked: found: Search strategy | checked: found: Inclusion/exclusion criteria | checked: none found: Risk-of-bias assessment (checked §B, §C, §D) | checked: none found: Heterogeneity handling (checked §B, §C; studies are only grouped into four focus areas) | checked: found: Synthesis method (thematic, §B) | checked: none found: Publication bias (checked §B, §C, §D)
    - The number of records identified, screened and included is not reported, and there is no PRISMA flow with counts (§B; the content of Gambar 1 was not extractable). Readers cannot judge coverage, so the "limited to index forecasting" claim is distorted if the included corpus is small or skewed. [reader-inferred]
    - The 2015–2025 window is stated, but works outside it are cited as evidence (Maharesi 2013; Dar & Presley 2003). This distorts the claimed search protocol when out-of-window studies shape the synthesis. [reader-inferred: an inconsistency observed in the text]
    - Inclusion required a focus on sharia stocks or the sharia market (§B). This distorts the use of the review as evidence about Indonesian ML research in general, because conventional-stock studies were excluded by design. [reader-inferred]
    - The ~0.6%/month ML advantage is attributed both to Fieberg et al. (2023, European data) and to Triya et al. (2024) (§A, §C.2). This distorts the Indonesian-evidence reading when a European result is presented as local. [reader-inferred]
    - No quality appraisal, so weak and strong primary studies are weighted equally in the thematic synthesis. [reader-inferred]

## 8. Evaluating the stability of model explanations in instance-dependent cost-sensitive credit scoring
Source: *European Journal of Operational Research* 326(3), 630–640 | 2025 | https://doi.org/10.1016/j.ejor.2025.05.039 (read as arXiv 2509.01409v1, accepted manuscript)

- **WHY:** Instance-dependent cost-sensitive (IDCS) classifiers may cut credit-scoring costs, but their effect on explanation stability is unknown. This matters under regulatory transparency demands such as the EU AI Act's "high-risk" classification.
- **HOW:**
  - **Data:** four credit datasets: GMSC (n = 112,915; 6.74% default), VUB (18,667; 16.95%), HMEQ (5,960; 19.95%), SGCS (1,000; 30%).
  - **Models:** csboost, cslogit, csnet and csforest against their cross-entropy counterparts.
  - **XAI:** SHAP (PermutationExplainer) and LIME.
  - **Stability design:** training default rates are resampled from 1% to 30% at constant sample size, with 25 iterations per rate.
  - **Metrics:** per-instance coefficient of variation (CoV) and Sequential Rank Agreement (SRA, depth 10; the pooled variance of feature ranks).
  - **Tests:** two-sample Kolmogorov–Smirnov on the CoV distributions. Friedman with Hommel post-hoc on performance.
- **WHAT:**
  - IDCS models are more cost-efficient but give "significantly less stable model explanations for both SHAP and LIME" (§6).
  - Instability grows with class imbalance.
  - KS: IDCS CoV is higher at every default rate (p < 0.001, all four datasets; §4.2.1).
  - **Unresolved relative to this thesis:**
    - Credit classification, not return regression.
    - Stability is measured under data resampling, not along a walk-forward time axis.
    - Stability within each method, not agreement between methods.
  - **Method weaknesses** (empirical; read: arXiv accepted manuscript §1–§6, §3.6 partly truncated)
    - not checked: Research hypothesis clarity | checked: found: Variable operational definitions | checked: found: Internal validity | checked: found: External validity | checked: found: Statistical reporting completeness | checked: found: Conclusion conservatism
    - SRA's range depends on the number of variables. This distorts cross-dataset comparison of SRA levels whenever the datasets differ in feature count. [author-acknowledged, section: §4.2.2, cross-dataset comparisons not meaningful]
    - SGCS has only 1,000 instances. This distorts the IDCS findings on that dataset when "very few cases" drive the behaviour. [author-acknowledged, section: §5, "the actual IDCS behavior may be driven by very few cases"]
    - SHAP is estimated with the sampling-based PermutationExplainer. Measured instability is overstated when the explainer's own Monte Carlo noise is a material share of the variance across iterations. Separating that noise is not reported in the sections read. [reader-inferred; checked §3.6–§4.2]
    - The extracted text shows a formal test (KS) for CoV only. Whether the SRA differences were tested was not found. This distorts the "significantly less stable" wording for rank agreement if it rests on CoV alone. [reader-inferred; checked §4.2.1–§4.2.2, §6]

## 9. Financial performance prediction and stability analysis using SHAP-enhanced machine learning models
Source: *Computational Economics* (online first) | 2026 | https://doi.org/10.1007/s10614-025-11283-7

- **WHY (abstract):** Predict corporate financial performance and check whether SHAP explanations are stable over time.
- **HOW (abstract):**
  - Data: Taiwanese listed firms, 2018–2024; firm count and frequency not stated.
  - Task: financial-performance classification.
  - Models: XGBoost against unnamed benchmarks; metrics accuracy, precision, recall, F1 and AUC.
  - XAI: SHAP, with stability "across different years". The metric is not described in the abstract.
- **WHAT (abstract):**
  - XGBoost "significantly outperforms" the benchmarks.
  - SHAP contributions are described as "temporally stable".
  - **Unresolved relative to this thesis:** the target is firm performance, not returns. The stability metric and any inference on it are unknown at abstract level.
  - **Method weaknesses**: not assessed (read scope: abstract_only)

## 10. The anatomy of machine learning-based portfolio performance
Source: Working paper (SSRN 4628462; version dated 18 Feb 2025) | 2025 | https://doi.org/10.2139/ssrn.4628462

- **WHY:** Existing interpretation tools explain predictions, not how predictors drive *portfolio performance*. The paper proposes the Shapley-based portfolio performance contribution (SPPC) (§1).
- **HOW:**
  - **Data:** US CRSP stocks (NYSE/AMEX/NASDAQ), excluding stocks below the NYSE 20th market-cap percentile. Monthly data 1960–2021; out-of-sample evaluation 1973:01–2021:12 (588 months).
  - **Target:** one-month-ahead excess return (five return classes for the main model).
  - **Predictors:** 207 Chen–Zimmermann characteristics in 20 groups; median imputation and rank scaling to [−1, 1].
  - **Models:** XGBoost (classification, the main model; and regression), with Optuna TPE tuning on a 36-month validation window.
  - **Validation:** walk-forward, retrained monthly on a rolling window.
  - **XAI:** SPPC using interventional Shapley values (training background), estimated by antithetic permutation sampling (M = 50, 10% of training observations; Appendix). Compared with a "turn on-off" group-zeroing method (§3.5).
  - **Tracking over time:** two subsamples (1973–2002 and 2003–2021) and 60-month rolling windows, shown as waterfall and standardised line charts (§3.4).
  - **Agreement/stability statistic:** none.
- **WHAT:**
  - The XGBoost(c) long-short portfolio has a Sharpe ratio of 1.80 (market 0.47) and an FF6 alpha of 19.45%.
  - Risk, Earnings, Seasonal momentum and Momentum contribute most. Sales and Ownership contribute negatively.
  - Risk and Momentum contributions fall after 2002.
  - Turn on-off contributions sum to 27.68%, against the 19.45% alpha, and differ in sign for five groups.
  - **Unresolved relative to this thesis:**
    - Attribution dynamics are shown descriptively, with no rank-agreement statistic across refits or windows.
    - No standard errors or CIs for SPPC.
    - Only one non-Shapley comparison method.
    - A large-cap US universe.
  - **Method weaknesses** (empirical / methods; read: full text of the 2025 version including Conclusion and Appendix)
    - not checked: Research hypothesis clarity | checked: found: Variable operational definitions | checked: found: Internal validity | checked: found: External validity | checked: found: Statistical reporting completeness | checked: found: Conclusion conservatism
    - SPPC is estimated with M = 50 permutations on 10% of training observations to cut cost. Small group contributions are distorted when Monte Carlo error is comparable to their size. The authors report only that a 1% subsample and an independent permutation set gave "similar results". [author-acknowledged, section: Appendix (computation; ~580 core-months)]
    - No standard errors or CIs for SPPC contributions or their changes over time (checked §3.3, §3.4, §4, Appendix). This distorts the "post-2002 decline" reading when window-to-window variation is within estimation noise. [reader-inferred]
    - The universe excludes stocks below the NYSE 20th percentile (§3.1). Contribution patterns cannot generalise to small, illiquid stocks or to microcap-heavy emerging markets. [reader-inferred]
    - The post-2002 decline is "potentially" attributed to investor learning (§3.4). The hedged wording is conservative, and no test is offered. [reader-inferred]
    - The turn on-off comparison is not an exact decomposition (§3.5), so the divergence between the methods cannot be read as an error in either one. [author-acknowledged, section: §3.5, "does not provide an exact decomposition"]

## 11. Interpretable factor decomposition for decision intelligence in large-scale financial markets: Evidence from China's A-share market
Source: arXiv:2606.12843 (v2, 20 Jul 2026) | 2026 | https://arxiv.org/abs/2606.12843

- **WHY:** The paper decomposes cross-sectional return predictability into factor contributions. It claims no prior work quantifies SHAP-versus-ablation divergence "as a diagnostic for feature dependency structure" (§II).
- **HOW:**
  - **Data:** China A-shares (CSI All-Share, ST excluded), 2009–2019: 3,632 securities in the universe, 3,199 in the panel, 254,854 stock-months.
  - **Target:** binary — next-month return above the cross-sectional median.
  - **Features:** 13 features in 4 groups.
  - **Model:** XGBoost with fixed hyperparameters (sensitivity AUC 0.544–0.549). Baselines: equal-weight market, best single factor, logistic regression.
  - **Validation:** rolling 60-month train / 1-month test, 55 out-of-sample months. The refit frequency is implied but not stated.
  - **XAI:** TreeSHAP (mean |SHAP| over 55 months) and feature/group ablation (ΔAUC).
  - **Agreement statistic:** SHAP vs ablation, Spearman ρ = 0.54 and Kendall τ = 0.24 across seven groups (§IV.D). No CI or test for these.
  - **Other inference:** bootstrap CIs on AUC, spread and Sharpe; Newey–West and HAC t-stats; a binomial test on industry sign counts.
- **WHAT:**
  - AUC 0.547 [0.532, 0.563].
  - Long-short spread +2.38%/month (NW t = 5.94); Sharpe 2.23; Carhart alpha +2.31%/month.
  - Behavioural signals take 58.2% of SHAP share and valuation 10.7%.
  - SHAP and ablation rankings diverge (turnover #1 vs #3; size #2 vs #1).
  - **Unresolved relative to this thesis:**
    - Agreement is cross-method only, over seven groups, with no inference.
    - SHAP is aggregated over months, with no rank-stability statistic across refits (refits not analysed).
    - Survivorship bias.
    - Narrow feature set.
  - **Method weaknesses** (empirical; read: arXiv v2 full text, one extraction pass)
    - not checked: Research hypothesis clarity | checked: found: Variable operational definitions | checked: found: Internal validity | checked: found: External validity | checked: found: Statistical reporting completeness | checked: found: Conclusion conservatism
    - The universe excludes delisted stocks. Returns are overstated when failing firms are dropped. [author-acknowledged, section: §V.B, "excludes delisted stocks, introducing survivorship bias"]
    - Fundamentals are lagged one quarter. Results are distorted when firms filing near the deadline leak information. [author-acknowledged, section: §V.B, "residual look-ahead bias"]
    - Alphas use self-constructed rather than published Chinese factors, which distorts alpha estimates when the construction differs from the standard factors. [author-acknowledged, section: §V.B]
    - Single market. [author-acknowledged, section: §V.B, "cross-market validation is needed"]
    - ρ and τ are computed over only seven groups with no CI or test (§IV.D). A Kendall τ over n = 7 is highly imprecise, which distorts the "moderate correlation" reading when the true agreement could be near zero or high. [reader-inferred]
    - The claims that the SHAP hierarchy "holds across all calendar years" and that the behavioural share exceeds 50% in all 50 industries have no supporting table or interval. They are overstated when per-year or per-industry rankings vary. [reader-inferred; checked §IV.A–§IV.E]
    - Labels such as "substitutable" and "load-bearing" interpret the SHAP–ablation divergence without a test of feature dependence. [reader-inferred; checked §IV.D, §V]

---

## Cross-paper synthesis

### Common WHY
Every paper starts from the opacity of non-linear ML in finance. Each wants to know *which inputs drive predictions* (papers 1–7, 9, 11), *portfolio performance* (paper 10), or *whether explanations can be trusted* (papers 8, 9). The Indonesian papers (3–7) add a local framing: ML evidence for IDX is thin and mostly index-level or price-level.

### Divergent HOW

| # | Market | Universe size | Target | Horizon | Models | XAI methods | # XAI | Validation | Agreement/stability statistic? | Inference on agreement? |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 Goswami & Uddin | US (inferred from data sources) | 10,075 firms | Excess / abnormal return | 1 month | LR, RF, XTR, XGB, NN1–5 | SHAP, LOOM (+ predictor-sorted portfolios) | 2 | Single split 2000–17 / 2018–19; no validation set; rolling 4y/1y as robustness | Yes: Kendall τ, LOOM vs SHAP (range 0.43–0.55) | No |
| 2 Kang et al. | Korea | 3,616 firms | Excess return | 1 month | OLS-H, ENet, PCR, PLS, RF, XGB, LGBM, NN | PFI, SHAP, LIME, PDP, ICE, ALE | 6 | Expanding window, annual refit 2015–22 | No (qualitative "consistency") | No |
| 3 Indra et al. | Indonesia (LQ45) | 6 stocks | Cumulative return | 1, 5, 21 days | LR, Ridge, RF, XGB | SHAP (XGB); coefficients (Ridge) | 1 (+ coefficients) | Chronological split; expanding CV in training | No | No |
| 4 Raissa et al. | Indonesia | 33 (or 30) large caps | Closing price | 3 months | RF, SVR, Bagging | SHAP (RF importance for selection only) | 1 | Single split; 10-fold CV (time order not stated) | No | No |
| 5 Santoso et al. | Indonesia (ESG Leaders) | 5 stocks | Price | n/s (abstract) | GRU | Permutation importance | 1 | 70/30, 80/20, 90/10 splits | No (abstract) | n/a |
| 6 Debora & Sapanji | Indonesia (Cons. Non-Cyclicals) | n/s (abstract) | Price | Quarterly | RF | Native importance, SHAP | 2 | TimeSeriesSplit | No (abstract) | n/a |
| 7 Nurfadillah & Masithoh | Indonesia (sharia), review | n/a | n/a | n/a | n/a | none applied in reviewed IDX studies | 0 | SLR, thematic | n/a | n/a |
| 8 Ballegeer et al. | Credit (4 datasets) | 1,000–112,915 loans | Default (class) | n/a | cs/ci boost, logit, net, forest | SHAP (Permutation), LIME | 2 | 25 resamples × default rates | Yes: CoV, SRA (within method) | Yes for CoV (KS test) |
| 9 Chan et al. | Taiwan, firms | n/s (abstract) | Financial performance (class) | Annual (implied by "years") | XGB + benchmarks | SHAP | 1 | n/s (abstract) | Yes, over years (metric unknown) | Unknown |
| 10 Goulet Coulombe et al. | US (≥ NYSE p20) | n/s (CRSP universe) | Excess return (5 classes) | 1 month | XGBoost (c), (r) | SPPC (Shapley), turn on-off | 2 | Walk-forward, monthly rolling refit, 1973–2021 | Descriptive tracking over subsamples / 60-month windows | No |
| 11 Han et al. | China A-shares | 3,199 stocks | Above-median next return (binary) | 1 month | XGBoost (+ logit) | TreeSHAP, ablation | 2 | Rolling 60m/1m, 55 OOS months | Yes: Spearman / Kendall, SHAP vs ablation (7 groups) | No |

n/s = not stated in what was read.

### Strongest WHAT
- **Cross-sectional ML in markets other than the US:** non-linear ensembles beat linear models out of sample in Korea (2), and SHAP plus portfolios show strong behavioural-signal predictability in China (11).
- **Explanation methods disagree:** the papers that quantify agreement find it only moderate. LOOM vs SHAP τ = 0.43–0.55 (1); SHAP vs ablation τ = 0.24, ρ = 0.54 (11). Shapley and non-Shapley group attributions differ in sign for five groups (10).
- **Attributions change over time:** Risk and Momentum contributions fall after 2002 (10).
- **Stability can be measured and tested:** credit-scoring work defines stability metrics (CoV, SRA) and tests stability differences (8).
- **Indonesian studies are small and narrow:** 5–33 stocks or one sector, price or daily-return targets, one or two importance methods, and near-zero predictive R² where returns are the target (3).

### Unresolved global gap
None of the scanned cross-sectional return papers (1, 2, 10, 11) reports a rank-agreement statistic for attributions **across walk-forward refits**. Where agreement statistics exist, they are **between methods at one point** (1, 11), and none of them carries CIs or tests. Agreement across models, seeds and regimes is not quantified in any scanned paper. The only stability metric with a formal test is in credit scoring (8), and it works under resampling, not time. No scanned paper on IDX uses a full cross-section of stocks (including delisted ones) with a monthly return target.

---

## Implications for the gap paragraph (supported / needs adjustment)

1. **"Multi-method XAI has been applied … in Korea (Kang et al., 2025)"**: **Holds.** Kang uses six methods on all 3,616 KRX firms with monthly excess returns.
2. **"… and the United States (Goswami & Uddin, 2026)"**: **Holds, with qualifications.**
   - Two methods (SHAP and LOOM) plus portfolio sorts, so "multi-method" is minimal.
   - The paper does not name the market outright. "US" rests on the Chen–Zimmermann and French data sources.
   - Goswami & Uddin also *does* report a cross-method agreement statistic (τ), which matters for claim 6.
3. **"Indonesian studies remain confined to a handful of large stocks"**: **Needs adjustment.**
   - Holds for Indra (6) and Santoso (5).
   - Raissa uses 33 large caps, which is more than a "handful".
   - Debora & Sapanji is a sector sample of unknown size, not "large stocks" (abstract only).
4. **"price or short-horizon targets"**: **Holds.** Raissa, Santoso and Debora use price targets. Indra uses 1–21-day returns.
5. **"a single explanation method"**: **Needs adjustment.** It holds for Santoso (permutation importance) and Raissa (SHAP). Debora uses native importance plus SHAP, and Indra pairs XGBoost SHAP with Ridge coefficients and compares them qualitatively. What does hold is "one or two methods and no quantitative cross-method agreement".
6. **"no study of cross-sectional return prediction reports formal agreement statistics … across walk-forward refits"**:
   - **Supported within this scan:** none of papers 1, 2, 10 and 11 does this.
   - Two scanned papers *do* report formal agreement statistics *across methods* (Goswami & Uddin τ; Han et al. ρ/τ), without inference. The sentence holds only if "across walk-forward refits" stays explicit.
   - The scan covers 11 papers, so "no study" is a claim about this set, not a systematic search.
7. **"Existing work tracks attributions descriptively (Goulet Coulombe et al., 2025; Han et al., 2026)"**:
   - **Holds for Goulet Coulombe** (descriptive charts over subsamples and 60-month windows).
   - **Partly holds for Han.** Its tracking over time is descriptive (and refits are not analysed), but it reports cross-method ρ/τ.
   - Goulet Coulombe also needs its version and year settled (batch_A S1).
8. **"measures explanation stability in other financial tasks such as credit scoring (Ballegeer et al., 2025; Chan et al., 2026)"**:
   - **Holds for Ballegeer** (credit scoring; CoV and SRA with a KS test).
   - **Needs adjustment for Chan.** Its task is corporate financial-performance classification, not credit scoring, and its stability metric is unread (abstract only). The current wording ties Chan to credit scoring through "such as".
