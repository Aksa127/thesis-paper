# Literature Review (Narrative): Return Predictability, Machine Learning and Explainability on the Indonesia Stock Exchange

**Thesis:** *Explainable AI for Machine Learning Asset Pricing in an Emerging Market: Evidence from the Indonesia Stock Exchange*
**Prepared for:** Aksa (Business Analytics, BINUS University), as planning material for Bab 2 and the Bab 1 gap paragraph
**Date:** 6 December 2026 · **Mode:** ARS `lit-review` (narrative review) · **Language:** English (planning material; the thesis text itself will be in Indonesian)

---

## 0. How to read this review

- **Scope.** The review focuses on Indonesia. Evidence from other markets appears only where it frames an Indonesian finding or where no Indonesian study exists.
- **Sources.** It draws on two sets: (a) your approved source list (`sources_20261206.md`), after the 6 Dec fact-check; and (b) 40 Indonesian sources found in a documented search on 6 Dec 2026 (search log in Appendix A).
- **Recency.** (F) marks a pre-2021 source, which may be cited in **Bab 2 only**. Everything else is 2021+.
- **Read scope.** Most Indonesian findings below come from **abstracts only**; items read in full are marked. Before you quote a coefficient or a sign in the thesis, read the full text.
- **Labels.** [P] = preprint; [WP] = working paper; [Proc.] = conference proceedings. Indexing is in the annotated bibliography (Appendix B). Several SINTA ranks could not be confirmed because the SINTA portal refused automated access.
- **Wording.** Characteristics are described as "associated with" returns. Nothing here identifies causes (Kozak et al., 2018 (F)).

---

## 1. Factor models and firm characteristics on the IDX

**Factor-model tests.** Factor models fit Indonesian returns only partly.
- **Five-factor tests (F).**
  - Sutrisno and Ekaputra (2016) (F), on 2000–2015 data: FF5 explains more variation than FF3, but most intercepts stay significant, RMW and CMA are weak, and HML is redundant.
  - Ekaputra and Sutrisno (2020) (F), Indonesia and Singapore: FF5 does no better than FF3, and HML is **not** redundant.
  - Foye and Valentinčič (2020) (F): investment and profitability factors help in spanning tests, but every model leaves large intercepts on test portfolios.
- **The two Ekaputra–Sutrisno papers therefore disagree on value.** Sample period or factor construction is the likely source of the difference, but that is untested.

**The most complete recent evidence is Li, Wei and Zhang (2023).**
- **Design.** They apply the Jensen, Kelly and Pedersen (2023) Bayesian replication framework to 152 factors on Compustat Global data for 1991–2022.
- **Findings.** Size, value, quality and profitability factors matter; momentum does not (full text read in the fact-check).
- **Breakpoint sensitivity.** Momentum is sensitive to breakpoints: none of 8 momentum factors under Main-board breakpoints, 4 of 8 under NYSE-style breakpoints (October panel notes; recheck the table before citing).
- **This matters for your design.** Your RQ5 factors use NYSE-style breakpoints.

The same authors then propose an **Indonesian four-factor model**: market, size, value measured as operating cash flow-to-price, and profitability measured as return on net operating assets (Li, Wei & Zhang, 2026). The factor definitions come from their dataset page; read the open-access paper before citing them.

**Other recent characteristic studies.** These test one or two characteristics at a time with linear panels.
- Maharani and Narsa (2023), all IDX firms 2012–2022: an intangible-capital factor has explanatory power similar to size and value.
- Zainul et al. (2025): investor sentiment strengthens the profitability and investment premiums.
- Yoda et al. (2026): ROA and total factor productivity are positively associated with returns, and ESG matters only through these channels.

**Out-of-sample evidence.** Sharma et al. (2019) (F) is the only Indonesian study found that runs a multi-predictor **out-of-sample** horse race (342 firms, 7 predictors). Capital expenditure is the best predictor. Other predictors show weak out-of-sample power and small economic gains.

**Emerging-market context.**
- Hanauer and Lauterbach (2019) (F): across 28 emerging markets, profitability, value, issuance and momentum anomalies persist, and risk is not positively priced.
- Rouwenhorst (1999) (F): emerging-market return factors are local.

**Synthesis.** Value and profitability have the most consistent Indonesian support. Size depends on breakpoints. Investment is weak. No single linear model leaves zero intercepts. This is the starting point for asking whether non-linear models extract more.

---

## 2. Momentum and reversal

**Momentum.** Momentum is weak or absent on the IDX.
- Nanda (2021): no significant momentum returns in LQ45 stocks over 2010–2019.
- Negara and Wibowo (2022) [Proc.], 2009–2019: momentum generally earns no abnormal return.
- Verda (2024), industry momentum, 880 stocks, 2014–2023: FF3 alphas up to 1.9% per month, none significant.
- **Regional and cross-country evidence (F):**
  - Hameed and Kusnadi (2002) (F): no significant momentum profits in six Asian markets.
  - Chui et al. (2010) (F): momentum profits are smaller in less individualistic countries, and Indonesia scores low on individualism.

**Reversal.** Short-horizon reversal has better support.
- Kusmayadi et al. (2024), 670 firms, 2020–2023: winner and loser portfolios both reverse in month one.
- Sembiring (2024): profitable contrarian strategies during COVID-19.
- Nanda et al. (2026): overnight (close-to-open) reversal in 30-minute data (full PDF skimmed). This is intraday evidence, not the 1-month reversal your feature set uses.
- **No Indonesian 2021+ source supports long-horizon (36-13) reversal.** Miswanto and Putri (2023) test only 6- and 12-month horizons on 26 LQ45 stocks.

**Possible mechanism.** IDX trade data show that:
- retail investors trade contrarian and institutions trade momentum (Koesrindartoto et al., 2020 (F));
- individual investors show a disposition effect (Kesuma et al., 2022).

These behaviours are consistent with short-term reversal and weak momentum, but no study links them to cross-sectional predictability.

**Synthesis.** Your theory-check priors ("momentum + or ≈0, low importance"; "short-term reversal −, medium–high importance") match this evidence. The long-term reversal row now rests on theory alone.

---

## 3. Liquidity, volatility and investor type

**Liquidity.**
- Febrianti and Saadah (2023), 113 manufacturing firms: illiquid stocks earn higher returns, more so when firms are financially constrained.
- Dwiputri and Nugroho (2021), 2006–2016: market liquidity is a priced systematic risk on the IDX.
- Butt et al. (2022), 20 emerging markets: a positive illiquidity premium that weakens over time and is consistent with mispricing. Indonesia's inclusion is not confirmed in the abstract.
- Leippold et al. (2022), China: liquidity is the most important ML predictor in a retail-heavy market. A comparable test for Indonesia does not exist.

**Volatility and lottery effects.**
- Julianto and Ekaputra (2020) (F), 2013–2018: a high-minus-low MAX portfolio earns about −1.6% per month.
- Widianingsih and Setiawan (2022), 499 firms: idiosyncratic volatility rises with illiquidity and information asymmetry, so IVOL and illiquidity measures overlap. This supports your correlation-grouping pre-step.
- Pontoh and Budiarso (2021): the IVOL–return relation changes sign and significance across COVID sub-periods.

**Investor type.**
- Koesrindartoto et al. (2024), more than 5 million transactions: foreign investors outperform domestic investors.
- Rudiawarni et al. (2024): foreign net buying is positively associated with excess returns.
- Naufa and Lantara (2017) (F): higher foreign ownership comes with higher volatility.

**Synthesis.** Illiquidity and volatility are plausible important predictors, and both are concentrated in small stocks. In the US, ML gains concentrate in hard-to-arbitrage stocks (Avramov et al., 2023), and microcaps dominate variable importance (Jo & Kim, 2026). **No Indonesian study tests whether ML predictability or predictor importance concentrates in small or illiquid stocks.** Your RQ4 size/liquidity split addresses this.

---

## 4. Sharia-compliant versus other stocks

**The evidence on a Sharia return effect conflicts.**

| Study | Design | Finding on Sharia returns |
|---|---|---|
| Dharani et al. (2024) | 544 stocks, 2018–2023 | Positive association with returns; a Sharia factor helps explain returns |
| Modjo, Hutagaol-Martowidjojo and Victoria (2025) | KOMPAS100, COVID downturn | Sharia-compliant stocks outperformed |
| Rifqi (2016) (F) | JII vs JCI, 2004–2015 | A performance cost after 2008. Identification of this paper still needs your confirmation |
| Lusyana and Sherif (2017) (F) | ISSI inclusion events | Positive inclusion effect |
| Wahyono (2023) | ISSI inclusion/exclusion events | No abnormal returns |

**Volatility studies are index-level.**
- Alghifary et al. (2023): similar volatility persistence for IHSG and ISSI across COVID waves.
- Ghallabi et al. (2026): calendar effects differ between JCI and JII, but crisis effects are similar.
- Fithriyana et al. (2025), ISSI firms: profitability, liquidity and size are associated with lower volatility.

**Factor tests on Islamic stocks.**
- Munawaroh and Sunarsih (2020) (F), ISSI 2013–2017: market, HML, CMA and momentum are significant; SMB and RMW are not.
- Sunarsih and Sholihati (2023): no size, profitability or investment effect in Sharia portfolios before or after COVID.
- Effendie et al. (2025), JII: size and value effects stand out.

**Synthesis.** The question of a Sharia return premium is open and depends on sample and design. No study compares **which characteristics predict returns, or how well ML predicts them,** in Sharia versus non-Sharia stocks. This supports framing RQ4's Sharia split around differences in drivers, not a return direction, as your pre-registration pack already does. One more consideration: the Sharia screens cap leverage, which compresses leverage-related predictors in the Sharia subsample.

---

## 5. Crises and regimes

**Asian Financial Crisis (F).** AFC evidence is dated and microstructural.
- Tandelilin (2002) (F): spreads, trading and volatility rose in 1998, and microstructure relations were unstable.
- Maroney et al. (2004) (F): betas rose and returns fell after 1997 in six Asian markets.

**Market-level studies.**
- Almudhaf (2018) (F): Indonesian index predictability is time-varying and has declined.
- Modjo, Hidayat and Soepriyanto (2025): the GFC hit IDX financial-sector returns harder than COVID did.
- Dewi et al. (2023): the foreign-flow volatility spillover disappeared during COVID.
- Sia et al. (2025): interest-rate shocks affect prices asymmetrically. This supports including rate and FX conditions as regime inputs.
- Sartono et al. (2025): global and risk variables help flag index crashes one day ahead.
- Basri (2017) (F): the 2013 taper tantrum is covered only at the macro-policy level.

**Synthesis.** Every crisis study found is index- or sector-level. **None tests whether characteristic–return relations or model explanations change across the 1998, 2008, 2013 and 2020 regimes.** Your RQ3 regime analysis (HMM regimes plus named crises plus the AFC-in-training experiment) addresses this directly. Pontoh and Budiarso (2021) is the only Indonesian precedent showing a characteristic relation (IVOL) changing across sub-periods.

---

## 6. Machine learning and explainable AI on Indonesian stocks

**Typical design.** The Indonesian ML literature predicts **prices or directions for a few stocks or an index at daily horizons**:
- Hansun and Young (2021): 6 bank stocks, LSTM;
- Sulistianingsih and Martono (2024): 8 banks, hybrid deep learning;
- Agusta et al. (2024): 10 firms, MLP;
- Kho et al. (2025): gradient-boosting variants;
- Sartono et al. (2025): the composite index.

A recent Indonesian review concludes that local ML work is limited to index forecasting and portfolio optimisation (Nurfadillah & Masithoh, 2026; a literature review in a journal with unconfirmed SINTA rank, so supporting only).

**Studies that add XAI use one main explanation method on small samples:**

| Study | Sample | Explanation method(s) |
|---|---|---|
| Indra et al. (2025) | 6 LQ45 stocks, technical indicators, 1–21-day returns | SHAP (XGBoost) plus Ridge coefficients, compared qualitatively |
| Raissa et al. (2025) | 33 large caps, 2022–2024, price target | SHAP (RF importance used only for feature selection) |
| Santoso et al. (2026) | 5 ESG Leaders stocks, GRU | Permutation importance |
| Debora and Sapanji (2026) | One sector, quarterly fundamentals, price levels | Native importance plus SHAP |
| Ahmad et al. (2026) | 3 LQ45 stocks, daily | TreeSHAP |
| Bukhori et al. (2025) | One stock, one year | SHAP |
| Rohmatullah et al. (2025) | Universe not stated in the abstract (closest to factor investing) | SHAP for signal attribution |

**None of these reports agreement between explanation methods or the stability of explanations over time, seeds or regimes.** The three-way scan read the full texts of Indra et al. and Raissa et al.; the others are at abstract level.

**Emerging-market context outside Indonesia.**
- Hanauer and Kalsbach (2023): non-linear ML beats linear models out of sample in emerging markets, also after costs.
- Cakici et al. (2023), 46 markets: gains vary with the number of firms and idiosyncratic risk.
- Choi et al. (2025): regression trees underperform linear models when observations are few. Relevant to a market with ~300 stocks in the test period.
- Kang et al. (2025), Korea, 3,616 firms: six XAI methods applied, but compared qualitatively.
- Goswami and Uddin (2026), US data (inferred from the data sources): SHAP and LOOM rankings of 166 predictors agree only moderately (Kendall τ 0.43–0.55, §3.3), with no confidence interval, on one test window.
- Han et al. (2026) [P], China: SHAP and ablation rankings agree only weakly to moderately (τ = 0.24, ρ = 0.54), again without inference.
- Goulet Coulombe et al. (2025) [WP], US: Shapley-based attributions of portfolio performance shift over time, tracked descriptively.

So the cross-sectional studies that do quantify agreement measure it **between two methods at one point in time**. None measures it across walk-forward refits, seeds or regimes, or attaches inference (three-way scan, full texts).

**Explanation stability outside return prediction.** It has been measured in credit scoring (Ballegeer et al., 2025; Lin & Wang, 2025) and firm financial-performance prediction (Chan et al., 2026). The general XAI literature documents disagreement between methods and across seeds:
- Krishna et al. (2024): disagreement between explanation methods;
- Yasodhara et al. (2021): instability across seeds;
- Black et al. (2022): top-k disagreement across similar models;
- Bilodeau et al. (2024): impossibility results for feature attribution.

**Synthesis.** Relative to the Indonesian literature, the thesis differs on five counts at once:
1. **target:** monthly cross-sectional excess returns, not prices;
2. **universe:** all IDX stocks, delisted included;
3. **evaluation:** out-of-sample R², a forecast test and long-short alphas;
4. **explanation:** several complementary XAI methods;
5. **trust:** formal agreement and stability statistics.

No abstract read mentions survivorship handling. Confirm this from full texts before stating it as a gap.

---

## 7. Evidence matrix (Indonesian studies × themes)

● = main theme · ○ = secondary · ML = machine learning · XAI = explanation method used

| Study | Factors / characteristics | Momentum / reversal | Liquidity / volatility / investors | Sharia | Crisis / regime | ML | XAI |
|---|---|---|---|---|---|---|---|
| Li, Wei & Zhang (2023; 2026) | ● | ○ | ○ | | | | |
| Sutrisno & Ekaputra (2016) (F); Ekaputra & Sutrisno (2020) (F); Foye & Valentinčič (2020) (F) | ● | | | | | | |
| Sharma et al. (2019) (F) | ● | | | | | | |
| Maharani & Narsa (2023); Zainul et al. (2025); Yoda et al. (2026) | ● | | ○ | | | | |
| Nanda (2021); Negara & Wibowo (2022) [Proc.]; Verda (2024) | | ● | | | | | |
| Kusmayadi et al. (2024); Sembiring (2024); Nanda et al. (2026) | | ● | | | ○ | | |
| Miswanto & Putri (2023) | ○ | ● | | | | | |
| Koesrindartoto et al. (2020 (F); 2024); Rudiawarni et al. (2024); Kesuma et al. (2022) | | ○ | ● | | | | |
| Febrianti & Saadah (2023); Dwiputri & Nugroho (2021) | | | ● | | | | |
| Julianto & Ekaputra (2020) (F); Widianingsih & Setiawan (2022) | | | ● | | | | |
| Pontoh & Budiarso (2021) | ○ | | ● | | ● | | |
| Dharani et al. (2024); Sunarsih & Sholihati (2023); Munawaroh & Sunarsih (2020) (F); Effendie et al. (2025) | ○ | | | ● | | | |
| Wahyono (2023); Lusyana & Sherif (2017) (F); Rifqi (2016) (F) | | | | ● | | | |
| Alghifary et al. (2023); Ghallabi et al. (2026); Modjo, Hutagaol-Martowidjojo & Victoria (2025); Fithriyana et al. (2025) | | | ○ | ● | ○ | | |
| Tandelilin (2002) (F); Almudhaf (2018) (F); Basri (2017) (F) | | | ○ | | ● | | |
| Modjo, Hidayat & Soepriyanto (2025); Dewi et al. (2023); Sinaga et al. (2022); Sia et al. (2025) | | | ○ | | ● | | |
| Sartono et al. (2025) | | | | | ● | ● | |
| Hansun & Young (2021); Sulistianingsih & Martono (2024); Agusta et al. (2024); Kho et al. (2025) | | | | | | ● | |
| Indra et al. (2025); Raissa et al. (2025); Ahmad et al. (2026); Bukhori et al. (2025) | | | | | | ● | SHAP |
| Santoso et al. (2026) | | | | | | ● | Permutation |
| Debora & Sapanji (2026) | | | | | | ● | Native + SHAP |
| Rohmatullah et al. (2025) | ○ | | | | | ● | SHAP |
| Nurfadillah & Masithoh (2026) (review) | | | | ○ | | ● | |
| **This thesis** | ● | ● | ● | ● | ● | ● | **Multi-method + agreement/stability** |

---

## 8. Contradictions to report (not to resolve)

1. **Value redundancy:** Sutrisno and Ekaputra (2016) (F) find HML redundant; Ekaputra and Sutrisno (2020) (F) find it is not.
2. **Momentum vs breakpoints:** Li et al. (2023) find momentum depends on Main-board vs NYSE-style breakpoints. Your factor construction uses NYSE-style breakpoints.
3. **Sharia premium:** positive (Dharani et al., 2024; Modjo, Hutagaol-Martowidjojo & Victoria, 2025; Lusyana & Sherif, 2017 (F)), none (Wahyono, 2023), or a cost (Rifqi, 2016 (F)).
4. **Profitability in Sharia portfolios:** no RMW effect (Sunarsih & Sholihati, 2023; Munawaroh & Sunarsih, 2020 (F)), while the full-market evidence is positive (Li et al., 2023).
5. **IVOL:** sign and significance shift across COVID sub-periods (Pontoh & Budiarso, 2021).

---

## 9. Gaps and how the thesis addresses them

Every gap is stated "to our knowledge" and rests on the sources reviewed here (mostly abstracts).

| Gap in the Indonesian literature | Evidence | Thesis RQ |
|---|---|---|
| G1. No ML study models monthly next-month excess returns across the full IDX cross-section with out-of-sample R² and forecast tests | §6 | RQ1 |
| G2. Indonesian XAI studies use one or two methods with no quantitative cross-method agreement; outside Indonesia, agreement is measured only between two methods at one time point, without inference, and never across walk-forward refits | §6; three-way scan | RQ2, RQ3 |
| G3. Characteristic evidence tests one anomaly at a time with linear methods; only one out-of-sample multi-predictor study (Sharma et al., 2019 (F)) | §1–2 | RQ1, RQ2 |
| G4. No study tests whether predictability or predictor importance concentrates in small/illiquid stocks | §3 | RQ4 |
| G5. Sharia studies are index- or event-level; none compares stock-level drivers | §4 | RQ4 |
| G6. Crisis studies are index- or sector-level; none tests whether characteristic–return relations or explanations shift across regimes | §5 | RQ3 |
| G7. Economic evaluation (long-short alphas against several factor models, including a local four-factor model) is missing from Indonesian ML work | §1, §6 | RQ5 |
| G8. Survivorship handling is not mentioned in the abstracts read (unconfirmed) | §6 | Design |

---

## 10. Implications for the theory-check table (pre-registration Part C)

These are flagged for your decision, not applied:
- **Value +, High:** supported (Li et al., 2023, 2026), with the HML disagreement noted.
- **Profitability +, Medium:** supported full-market (Li et al., 2023; Foye & Valentinčič, 2020 (F); Yoda et al., 2026, ROA). **Not** supported in Sharia portfolios, which is consistent with your "lower in Sharia" RQ4 prior.
- **Momentum + or ≈0, Low:** supported (Nanda, 2021; Verda, 2024; Li et al., 2023).
- **Short-term reversal −:** supported (Kusmayadi et al., 2024; Sembiring, 2024).
- **Long-term reversal −:** no Indonesian source.
- **Illiquidity +:** supported (Febrianti & Saadah, 2023; Dwiputri & Nugroho, 2021).
- **Volatility/MAX −:** supported for MAX (Julianto & Ekaputra, 2020 (F)). The IVOL sign is regime-dependent (Pontoh & Budiarso, 2021).
- **New candidate characteristics** found in the search but not in your table: **capital expenditure** (Sharma et al., 2019 (F)) and **foreign net buying** (Rudiawarni et al., 2024). Foreign flow data may not be available in Datastream. Decide whether to add either.

---

## 11. Limitations of this review

- Narrative review: no pre-registered protocol, and one reviewer (AI-assisted).
- Most Indonesian findings come from abstracts. Signs and magnitudes need full-text confirmation.
- SINTA ranks could not be read from the SINTA portal, and Scopus coverage was checked at journal level only.
- English and Indonesian keywords were used. Garuda was searched through its own search box; Google Scholar and SINTA were not reachable directly.
- **AI disclosure:** literature search, verification and drafting were assisted by an AI research tool (Claude with the Academic Research Skills plugin). All sources were verified to exist online on 6 Dec 2026. Check your university's AI-use policy for how to disclose this in the thesis.

---

## Appendix A. Search log (6 December 2026)

Full log: 60 logged queries plus 18 DOI look-ups. They ran on WebSearch (standard and extended), Garuda and the Crossref API; the SINTA portal was unreachable. The complete query-by-query table is in the companion file `indonesia_search_log_2026-12-06.md`. Summary:

| Source | Queries | Notes |
|---|---|---|
| Web search (standard) | 50+ | English, plus Indonesian terms in Garuda |
| Web search (extended) | 1 | Indonesian ML/XAI return prediction, 2021–2026 |
| Garuda (title search) | 7 | "machine learning return saham", "SHAP saham", "explainable stock", "anomali momentum saham", "Fama French Indonesia", "five-factor Indonesia", "prediksi return saham machine learning" |
| Crossref API | 5 queries + 18 DOIs | 2 queries rate-limited |
| SINTA | — | Failed (refused automated access) |

**Excluded (14):** red flags include a probable duplicate publication (Sitanggang & Rizkianto), a journal later discontinued from Scopus (JAFEB; Herwany et al., 2021), and doubtful venues (JATIT, Syntax Literate, IJSAB). Details are in `indonesia_search_log_2026-12-06.md` §3.

---

## Appendix B. Annotated bibliography

### B1. Indonesian sources new to your list (2021+)

| Reference (APA 7) | Indexing (unverified unless stated) | Annotation | Read |
|---|---|---|---|
| Abbas, Y., & Nainggolan, Y. A. (2023). Profit, cash flow, and leverage: The case of ASEAN stock market performance during the COVID-19 pandemic. *Journal of Accounting in Emerging Economies, 13*(5), 898–921. https://doi.org/10.1108/JAEE-09-2021-0294 | Scopus (journal) | 1,720 ASEAN firms incl. Indonesia; current ratio positive and long-term debt negative for COVID CARs. Multi-country | Abstract |
| Agusta, S., Rakhman, F., Mustakini, J. H., & Wijayana, S. (2024). Enhancing the accuracy of stock return movement prediction in Indonesia through recent fundamental value incorporation in multilayer perceptron. *Asian Journal of Accounting Research, 9*(4), 358–377. https://doi.org/10.1108/AJAR-01-2024-0006 | Scopus (journal) | 10 IDX firms, daily direction; fundamentals add accuracy beyond technicals | Abstract |
| Ahmad, M. S., Hadiyanto, H., & Sanjaya, R. (2026). Explainable multimodal stock price forecasting using a hybrid LSTM–XGBoost framework: Evidence from Indonesian LQ45 companies. *Ingénierie des Systèmes d'Information, 31*(10), 3043–3060. https://doi.org/10.18280/isi.310914 | Scopus (journal) | 3 LQ45 stocks, next-day price; TreeSHAP only | Abstract |
| Alghifary, M. S., Kadji, D., & Hafizah, I. (2023). Indonesian stocks' volatility during COVID-19 waves: Comparison between IHSG and ISSI. *International Journal of Islamic Economics and Finance, 6*(1), 105–132. https://doi.org/10.18196/ijief.v6i1.14838 ⚠ Crossref title differs | SINTA unverified | IHSG vs ISSI volatility similar across COVID waves | Abstract |
| Bukhori, H. A., Bukhori, S., Anam, S., Yusuf, F. I., & Sari, M. (2025). GWO-enhanced hybrid deep learning with SHAP for explainable TLKM.JK stock forecasting. *Jurnal Teknik Informatika (Jutif), 6*(4), 2566–2585. https://doi.org/10.52436/1.jutif.2025.6.4.5205 | SINTA 2 (journal site) | One stock, one year; SHAP only | Abstract |
| Dewi, R. M., Anggraeni, L., & Irawan, T. (2023). Indonesian stock market return volatility and foreign portfolio capital: Evidence before and during Covid-19 pandemic. *Jurnal Aplikasi Bisnis dan Manajemen, 9*(1), 152–162. https://doi.org/10.17358/jabm.9.1.152 | SINTA unverified (likely S3) | Foreign-flow volatility spillover disappears during COVID | PDF summary |
| Dwiputri, C., & Nugroho, V. C. (2021). Peran likuiditas dalam asset pricing di Bursa Efek Indonesia [The role of liquidity in asset pricing on the Indonesia Stock Exchange]. *Jurnal Ilmiah Bisnis dan Ekonomi Asia, 15*(1). https://doi.org/10.32815/jibeka.v15i1.179 ⚠ pages | DOAJ; SINTA unverified | Market liquidity is a priced risk on the IDX, 2006–2016. Supporting only | Abstract |
| Effendie, A. R., Putra, R. A., Husnaqilati, A., Danardono, Putra, D. A., Chendryanto, V., & Tantri, J. (2025). The updated Fama-French model for Indonesia's Islamic financial markets. *IAENG International Journal of Applied Mathematics, 55*(10), 3337–3345. | Scopus (journal); no DOI | JII stocks; size and value effects prominent | PDF summary |
| Febrianti, V. D., & Saadah, S. (2023). Stock liquidity and stock returns: The moderating role of financial constraints. *Journal of Accounting and Investment, 24*(2), 292–305. https://doi.org/10.18196/jai.v24i2.16483 | SINTA 2 (journal site, to 2022) | Illiquidity premium, larger for constrained firms | Abstract |
| Fithriyana, R., Irfan, A., & Sudirman, W. F. R. (2025). Firm fundamentals and sectoral heterogeneity in Sharia-compliant stock return volatility: Evidence from Indonesia. *Journal of Islamic Economics Lariba, 11*(2), 969–994. https://doi.org/10.20885/jielariba.vol11.iss2.art12 | SINTA unverified | ISSI firms; profitability, liquidity and size associated with lower volatility | Abstract |
| Ghallabi, F., Bougatef, K., & Mnari, O. (2026). Calendar anomalies and asymmetric volatility of returns in the Indonesian stock market: Conventional vs Islamic indices. *Journal of Islamic Accounting and Business Research, 17*(3), 497–518. https://doi.org/10.1108/JIABR-08-2023-0282 | Scopus (journal) | JCI vs JII: calendar effects differ, crisis effects similar | Abstract |
| Hansun, S., & Young, J. C. (2021). Predicting LQ45 financial sector indices using RNN-LSTM. *Journal of Big Data, 8*, Article 104. https://doi.org/10.1186/s40537-021-00495-x | Scopus (journal) | Typical design: 6 stocks, price level | Abstract |
| Kesuma, W., Ekaputra, I. A., & Chalid, D. A. (2022). Individual investor attention to stock split and the disposition effect. *Review of Behavioral Finance, 14*(5), 701–717. https://doi.org/10.1108/RBF-11-2020-0274 | Scopus (journal) | Disposition effect among IDX individual investors | Abstract |
| Kho, D. C., Purnomo, H. D., & Hendry, H. (2025). Performance analysis of gradient boosting models variants in predicting the direction of stock closing prices on the Indonesia Stock Exchange. *BAREKENG: Jurnal Ilmu Matematika dan Terapan, 19*(2), 1393–1408. https://doi.org/10.30598/barekengvol19iss2pp1393-1408 | SINTA unverified | XGBoost variants beat other boosters for direction | Abstract |
| Koesrindartoto, D. P., Aaron, A., & Wang, S. (2024). Do foreign investors underperform or outperform domestic investors in trading activities? Evidence from Indonesia. *International Journal of Financial Studies, 12*(4), Article 100. https://doi.org/10.3390/ijfs12040100 | Scopus/ESCI (journal) | Foreign investors outperform | Abstract |
| Maharani, A., & Narsa, I. M. (2023). Six-factor plus intellectual capital in the capital asset pricing model and excess stock return: Empirical evidence in emerging stock markets. *Cogent Economics & Finance, 11*(2), Article 2252652. https://doi.org/10.1080/23322039.2023.2252652 | Scopus (journal) | All IDX firms 2012–2022; intangible factor | Abstract |
| Modjo, M. I., Hidayat, C. C., & Soepriyanto, G. (2025). Evaluating the impact of worldwide market crises on Indonesia's financial sector: A comparative examination of the Global Financial Crisis (GFC) and COVID-19 pandemic. *SAGE Open, 15*(2). https://doi.org/10.1177/21582440251344766 | Scopus/SSCI (journal) | GFC harder hit than COVID (sector index) | Abstract |
| Modjo, M. I., Hutagaol-Martowidjojo, Y., & Victoria, M. (2025). Shaping performance in downturns: The role of ESG and Shariah compliance in Indonesia. *Cogent Business & Management, 12*(1), Article 2537798. https://doi.org/10.1080/23311975.2025.2537798 | Scopus (journal) | Sharia and high-ESG stocks outperformed in COVID | Abstract |
| Pontoh, W., & Budiarso, N. S. (2021). The idiosyncratic risk during the Covid-19 pandemic in Indonesia. *Investment Management and Financial Innovations, 18*(4), 57–66. https://doi.org/10.21511/imfi.18(4).2021.06 | Scopus (journal) | IVOL–return link changes across sub-periods | Abstract |
| Rohmatullah, F. A., Alzami, F., Sani, R. R., Dewi, I. N., Winarno, S., & Sulistyono, T. (2025). Deep learning factor investing in the Indonesian stock market. *IJCCS (Indonesian Journal of Computing and Cybernetics Systems), 19*(4), 451–460. https://doi.org/10.22146/ijccs.112549 | SINTA unverified | Non-linear factor discovery beats a linear baseline; SHAP only; universe not stated | Abstract |
| Rudiawarni, F. A., Sulistiawan, D., & Sergi, B. S. (2024). The role of the net purchase of stocks by foreign investors in boosting stock returns: Evidence from the Indonesian stock market. *Economic Modelling, 135*, Article 106730. https://doi.org/10.1016/j.econmod.2024.106730 | Scopus (journal) | Foreign net buying positively associated with returns | Abstract |
| Sartono, B., Elenaputri, T. S., Angraini, Y., & Dito, G. A. (2025). Long short-term memory-based prediction of Indonesian composite stock index returns for early identification of market crises. *Applied Computational Intelligence and Soft Computing, 2025*, Article 6174081. https://doi.org/10.1155/acis/6174081 | Scopus (journal) | Index-level crash signals, 2002–2023 | Abstract |
| Sembiring, F. M. (2024). Firm size, market risk, and return reversal anomalies during the COVID-19 pandemic. *Jurnal Manajemen, 28*(1), 45–63. https://doi.org/10.24912/jm.v28i1.1488 | SINTA unverified | Short-term reversal and profitable contrarian strategies | Abstract |
| Sia, P.-C., Puah, C.-H., Leong, C.-M., Yii, K.-J., & Tang, M. M.-J. (2025). Does inflation or interest rate matter to Indonesian stock prices? An asymmetric approach. *Journal of Economics and Development, 27*(1), 72–86. https://doi.org/10.1108/JED-07-2024-0239 | Scopus (journal) | Asymmetric rate effects on prices, 1997–2023 | Abstract |
| Sinaga, J., Wu, T., & Chen, Y. (2022). Impact of government interventions on the stock market during COVID-19: A case study in Indonesia. *SN Business & Economics, 2*(9), Article 136. https://doi.org/10.1007/s43546-022-00312-4 | Springer; Scopus unverified | Sector responses to COVID interventions | Abstract |
| Sulistianingsih, N., & Martono, G. H. (2024). Comparative study on stock movement prediction using hybrid deep learning model. *ECTI Transactions on Computer and Information Technology, 18*(4), 531–542. https://doi.org/10.37936/ecti-cit.2024184.256303 ⚠ end page | Scopus (journal) | 8 banks, close-price inputs | PDF summary |
| Verda, I. N. (2024). Empirical tests of the existence of industry momentum on the Indonesian Stock Exchange. *Indonesian Capital Market Review, 16*(2). https://doi.org/10.7454/icmr.v16i2.1223 ⚠ pages | ESCI, DOAJ | 880 stocks; industry momentum not significant | Abstract |
| Wahyono, B. (2023). Do political connections affect the market reaction to firms' inclusion in or exclusion from the Sharia index? *Eurasian Business Review, 13*(4), 835–854. https://doi.org/10.1007/s40821-023-00249-0 | Scopus (journal) | No abnormal returns on ISSI changes | Abstract |
| Widianingsih, Y. P. N., & Setiawan, D. (2022). Idiosyncratic risk volatility: Stock price informativeness or price error? *Journal of Risk and Financial Management, 15*(10), Article 479. https://doi.org/10.3390/jrfm15100479 | Scopus/ESCI (journal) | IVOL rises with illiquidity and asymmetry | Abstract |
| Yoda, T. C., Husni, T., Luthan, E., & Rahim, R. (2026). Do ESG practices enhance stock returns through firm fundamentals? Evidence from Indonesia. *Investment Management and Financial Innovations, 23*(1), 447–455. https://doi.org/10.21511/imfi.23(1).2026.33 | Scopus (journal) | ROA and TFP positively associated with returns | Abstract |
| Zainul, Z. R., Fachrudin, K. A., Syahyunan, & Irawati, N. (2025). The moderating role of investor sentiment on profitability and investment premiums: Evidence from the Indonesian stock market. *Investment Management and Financial Innovations, 22*(2), 100–111. https://doi.org/10.21511/imfi.22(2).2025.09 | Scopus (journal) | Sentiment strengthens RMW and CMA premiums | Abstract |

### B2. Indonesian sources new to your list, pre-2021 (F, Bab 2 only)

| Reference (APA 7) | Indexing | Annotation | Read |
|---|---|---|---|
| Almudhaf, F. (2018). Predictability, price bubbles, and efficiency in the Indonesian stock-market. *Bulletin of Indonesian Economic Studies, 54*(1), 113–124. https://doi.org/10.1080/00074918.2017.1311007 | Scopus/SSCI | Time-varying, declining index predictability | Abstract |
| Basri, M. C. (2017). India and Indonesia: Lessons learned from the 2013 taper tantrum. *Bulletin of Indonesian Economic Studies, 53*(2), 137–160. https://doi.org/10.1080/00074918.2017.1392922 ⚠ initials | Scopus/SSCI | Macro-policy context for 2013 | Abstract |
| Koesrindartoto, D. P., Aaron, A., Yusgiantoro, I., Dharma, W. A., & Arroisi, A. (2020). Who moves the stock market in an emerging country – Institutional or retail investors? *Research in International Business and Finance, 51*, Article 101061. https://doi.org/10.1016/j.ribaf.2019.101061 | Scopus/SSCI | Retail contrarian, institutions momentum | Abstract |
| Luxianto, R., Arief, U., & Prasetyo, M. B. (2020). Day-of-the-week effect and investors' psychological mood: Testing in a highly mispriced capital market. *Journal of Indonesian Economy and Business, 35*(3), 257–269. | SINTA unverified | Speculative stocks drive a weekday pattern | PDF summary |
| Lusyana, D., & Sherif, M. (2017). Shariah-compliant investments and stock returns: Evidence from the Indonesian stock market. *Journal of Islamic Accounting and Business Research, 8*(2), 143–160. https://doi.org/10.1108/JIABR-10-2015-0052 | Scopus | Positive ISSI inclusion effect | Abstract |
| Munawaroh, U., & Sunarsih, S. (2020). The effects of Fama-French five factor and momentum factor on Islamic stock portfolio excess return listed in ISSI. *Jurnal Ekonomi & Keuangan Islam, 6*(2), 119–133. https://doi.org/10.20885/jeki.vol6.iss2.art4 | SINTA unverified | MKT, HML, CMA, UMD significant; SMB, RMW not | Abstract |
| Naufa, A. M., & Lantara, I. W. N. (2017). Foreign ownership, return volatility, trading volume, and risk of stocks in Indonesia. *International Journal of Banking and Finance, 13*(2), 119–141. https://doi.org/10.32890/ijbf2017.13.2.5 | Scopus unverified | Foreign ownership associated with higher volatility | Abstract |
| Sharma, S. S., Narayan, P. K., Thuraisamy, K., & Laila, N. (2019). Is Indonesia's stock market different when it comes to predictability? *Emerging Markets Review, 40*, Article 100623. https://doi.org/10.1016/j.ememar.2019.100623 | Scopus/SSCI | OOS predictor horse race; capex best, others weak | Abstract |
| Tandelilin, E. (2002). The impact of Asian financial crisis on stocks' behavior: Evidence from Jakarta Stock Exchange. *Jurnal Ekonomi dan Bisnis Indonesia, 17*(4), 361–371. | SINTA unverified; no DOI | AFC microstructure instability | PDF summary |

### B3. Sources already on your list

Full corrected APA 7 references, verdicts and indexing are in **source_factcheck_2026-12-06.md**. Cited above from that report: Goulet Coulombe et al. (2025); Han et al. (2026); Avramov et al. (2023); Ballegeer et al. (2025); Bilodeau et al. (2024); Black et al. (2022); Butt et al. (2022); Cakici et al. (2023); Chan et al. (2026); Choi et al. (2025); Chui et al. (2010); Debora & Sapanji (2026); Dharani et al. (2024); Ekaputra & Sutrisno (2020); Foye & Valentinčič (2020); Goswami & Uddin (2026); Hameed & Kusnadi (2002); Hanauer & Kalsbach (2023); Hanauer & Lauterbach (2019); Indra et al. (2025); Jensen et al. (2023); Jo & Kim (2026); Julianto & Ekaputra (2020); Kang et al. (2025); Kozak et al. (2018); Krishna et al. (2024); Kusmayadi et al. (2024); Leippold et al. (2022); Li, Wei & Zhang (2023, 2026); Lin & Wang (2025); Maroney et al. (2004); Miswanto & Putri (2023); Nanda (2021); Nanda et al. (2026); Negara & Wibowo (2022); Nurfadillah & Masithoh (2026); Raissa et al. (2025); Rifqi (2016); Rouwenhorst (1999); Santoso et al. (2026); Sunarsih & Sholihati (2023); Sutrisno & Ekaputra (2016); Yasodhara et al. (2021).
