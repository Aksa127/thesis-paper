# Handover: XAI Asset Pricing Thesis (Skripsi), Session of 13–14 October 2026

**Student:** Aksa, Business Analytics, BINUS University
**Thesis (new working title):** *Explainable AI for Machine Learning Asset Pricing in an Emerging Market: Evidence from the Indonesia Stock Exchange*
**Previous title:** *Using Explainable AI for Machine Learning Implementation in Asset Pricing Model in Emerging Markets*
**Status:** Design realigned after the supervisor meeting. Bab 1 can be redrafted, but two items are still open (see §6).

---

## 1. How to work with the student

- Act as a research supervisor. Give complete, detailed instructions, and **confirm questions with the student before answering or writing**.
- Write thesis documents in **Indonesian**. Keep technical terms in **English**. Write planning and review material in English unless asked otherwise.
- Work section by section, using targeted edits rather than full rewrites. Flag inconsistencies between sections; don't resolve them on your own.
- Use APA 7th references, Markdown for drafts, and SVG for framework diagrams.
- **Recency rule (strict):**
  - Pre-2021 or foundational research may be used **only in Landasan Teori (Bab 2)**.
  - Every other chapter, **including Bab 1**, cites only research from 2021 or later (at most 5 years old).
  - It is still open whether Bab 3 may cite pre-2021 original method papers (§6).

## 2. What happened in this session

1. **13 Oct.** The student shared two files:
   - *Bab 1 Supervisor Guide* (`attachment.txt`): a section-by-section guide to the six Bab 1 sections, written for the original three-country design.
   - *to-do.txt*: notes in Indonesian from the meeting with the supervisor.

   The student asked for a deep-research review of both.
2. A report was delivered: **`XAI asset pricing thesis review.md`**. It is saved in the claude.ai Project at `claude/XAI asset pricing thesis review.md`. It contains:
   - answers to the supervisor's questions;
   - 21 discrepancies;
   - an expanded XAI design;
   - edits for each Bab 1 section;
   - a 30-source annotated reference base;
   - verification notes.

   ⚠️ **The report predates the Indonesia-only decision.** It still describes India and Vietnam as comparators, presents EBM as "Path B", and treats several decisions as open. It needs updating to match §4 below.
3. **14 Oct.** The student narrowed the scope to Indonesia only. Every discrepancy and decision was then confirmed one by one (results in §4).

### The supervisor's to-do list (original notes, translated)

- Explore XAI methods other than SHAP and LIME.
- XAI is related to the chosen model.
- Check conceptually whether a glass box is part of XAI or a characteristic of the model.
- "XGBoost has EBM → glass box." This is **wrong**; see §3.
- "If glass box is not part of XAI, use SHAP and LIME." The premise is **false**; see §3.
- Glass box = can be explained to business users. Black box = cannot be explained. RF and all ensembles are black boxes. These definitions were **refined**; see §3.
- Next steps: deepen the concept of XAI, collect 25–30 references on XAI for asset pricing, set up OneDrive, confirm Refinitiv access, start Bab 1.
- Next milestone: discuss Bab 1 results, then start Bab 2.
- The student asked to **skip** the OneDrive and Refinitiv checklist items.

## 3. Research answers (agreed with the student)

| Question | Answer | Key citations |
|---|---|---|
| What is XAI? | "Given an audience, an explainable AI is one that produces details or reasons to make its functioning clear or easy to understand." | Barredo Arrieta et al. (2020) [Bab 2 only]; Weber, Carl & Hinz (2024, p. 872) [usable in Bab 1] |
| Is a glass box part of XAI? | **Both.** Transparency is a property of the model, and transparent ("interpretable-by-design") models are one of XAI's two branches. The other branch is post-hoc explanation. Rudin (2019) is the only dissent, and her objection is about the label. | Weber et al. (2024): pp. 872–873 (transparent vs post-hoc), p. 899 (finance XAI shifted "from… explainability by design (transparent models)" to post-hoc), p. 900 (calls for a "comparison of transparent models and post-hoc explainability", which supports adding EBM). Also Guidotti et al. (2018); Nori et al. (2019); Lipton (2018) |
| Is EBM part of XGBoost? | **No, and it is not a subset.** Both descend from gradient boosting (Friedman, 2001). XGBoost trees combine features freely, so it is a black box. EBM boosts one feature (or one selected pair) at a time in round-robin order, with bagging and a small learning rate, and stores the result as shape functions, so it is a glass box. XGBoost restricted to `max_depth=1` is also additive, but it is still not EBM. | InterpretML docs; Nori et al. (2019); Lou et al. (2012, 2013); Molnar (2025) |
| Are RF and XGBoost black boxes? | Yes. "All ensembles are black boxes" goes too far, because EBM is a tree ensemble yet transparent. | Barredo Arrieta et al. (2020); Molnar (2025); Černevičienė & Kabašinskas (2024) |
| Definitions | **Glass box:** a model whose structure is itself understandable (simulatability, decomposability, algorithmic transparency), so its explanations are exact. **Black box:** a model whose internal logic is too complex to understand directly; it *can* still be explained, but only approximately, through post-hoc methods. | Barredo Arrieta et al. (2020); Guidotti et al. (2018); Rudin (2019) |
| How the model links to XAI | (1) The **branch**: transparent models are read directly, opaque models need post-hoc methods. (2) The **access level**: model-specific methods (TreeSHAP, Gini/gain) vs model-agnostic methods (permutation importance, ALE, LIME). | Molnar (2025); Weber et al. (2024) |
| Prior XAI-in-asset-pricing work | About a dozen studies from 2021 onward. The closest templates are Kang, Ryu & Webb (2025, Korea, six XAI methods) and Goswami & Uddin (2026, SHAP vs R²-drop, Kendall τ). **No verified study applies multi-method XAI to the full Indonesian cross-section, and none measures explanation stability across walk-forward refits.** | See the reference list in the report |

## 4. Confirmed design decisions

| # | Topic | Decision |
|---|---|---|
| 1 | Scope | **Indonesia only.** All BEI stocks, **including delisted ones** (to avoid survivorship bias), plus LQ45 and KOMPAS100 at index level with point-in-time membership. India and Vietnam are dropped, along with the common window, Methodology Step 8, and the comparator text in Research Object and Benefits. India and Vietnam papers are background for Bab 2 only. |
| 2 | Title | *Explainable AI for Machine Learning Asset Pricing in an Emerging Market: Evidence from the Indonesia Stock Exchange*. Needs supervisor approval. |
| 3 | Models | RF and XGBoost (black box), with **OLS and EBM** (`ExplainableBoostingRegressor`) as glass-box benchmarks. Deep learning is out of scope. |
| 4 | XAI method list | Use **the same list, word for word, in Scope, Objectives, Methodology and the RQ table:** **Glass-box:** OLS coefficients, EBM shape functions. **Post-hoc (core):** correlation-grouping pre-step; interventional TreeSHAP (global and local); grouped permutation importance; R²-drop importance; ALE; SHAP interaction values. **Secondary (appendix):** LIME (repeated runs), native Gini/gain importance (flagged as biased). **Agreement/stability:** Spearman ρ, Kendall τ, top-k overlap, sign agreement, across methods, refits, seeds, models and regimes. |
| 5 | Sample and crisis | **Main design:** train on 1990–1996 and test out-of-sample from **January 1997**, so the Asian Financial Crisis is predicted. **Go/no-go rule:** this applies only if Datastream has **≥100 stocks per month with both prices and fundamentals** over 1990–96. **Fallback:** the crisis stays in training, and 2008, 2013 and 2020 serve as out-of-sample crises. Background: the student has Refinitiv data from 10 Aug 1977, the date the exchange reopened. Only 24 stocks were listed in 1988, 61 in 1989 and 123 in 1990, so cross-sectional ML before about 1990 is not feasible. |
| 6 | Frequency and target | Monthly (provisional). The target is next-month excess return. |
| 7 | Validation | Walk-forward with an expanding window and periodic refit. Hyperparameters are tuned only inside each training window. |
| 8 | Recency rule in Bab 1 | **Strict.** Fama & French (2015) and Gu, Kelly & Xiu (2020) move to Bab 2. Bab 1 uses 2021+ substitutes such as Hanauer & Kalsbach (2023), Leippold et al. (2022), Avramov et al. (2023), Weber et al. (2024), Chen et al. (2023) and Li et al. (2023). |
| 9 | Order of work | Start Bab 1 now. |

### Research questions (current wording)

- **RQ1:** Do Random Forest and XGBoost predict next-month Indonesian excess stock returns better out-of-sample than a linear benchmark and an interpretable-by-design Explainable Boosting Machine? *(confirmed)*
- **RQ2:** Which firm characteristics drive the RF and XGBoost predictions, how do their effects behave (direction, shape and interactions), and are they consistent with theoretical expectations? *(The phrase "pre-specified predictions from asset pricing theory and prior Indonesian and emerging-market evidence" depends on open item 6.1.)*
- **RQ3:** To what extent do different XAI methods agree on these drivers, how stable are the drivers across model types, walk-forward refits, random seeds and market regimes, including crisis periods, and do they match the EBM shape functions? *(from the report; the student has not yet given final approval of this wording)*
- **RQ4 (replaces the cross-country RQ):** Do predictive performance and the XAI-identified return drivers differ between **large/liquid and small/illiquid** Indonesian stocks, and between **Sharia-compliant and non-Sharia** stocks? *(confirmed; the Sharia split was included at the student's request)*
  - Split stocks each month by market cap and by an illiquidity measure (e.g., Amihud).
  - Rationale: Avramov et al. (2023) find ML profits concentrated in stocks that are hard to arbitrage. Li et al. (2023) find profitability is priced only among non-Sharia stocks in Indonesia.
- **RQ5 (optional):** Do stock-level predictions, aggregated to LQ45 and KOMPAS100 level, produce economically meaningful long-short portfolio returns (Sharpe ratio)?

### Corrections accepted (to apply when redrafting)

- **D1:** Fix the note "XGBoost has EBM".
- **D2:** Replace the conditional "if glass box ≠ XAI, use SHAP + LIME".
- **D4/D5:** Use the glass-box and black-box definitions from §3. Change "all ensembles are black boxes" to "RF and XGBoost are black boxes".
- **D7:** Use one identical XAI method list everywhere. The original guide has six methods in Scope, five in Objective 2 and four in the RQ2 row of the mapping table.
- **D8:** Remove Demirbaga & Xu (2024) from Bab 1. It is an SSRN working paper with an implausible out-of-sample R² of about 0.8. Cite it in Bab 2 only, for its workflow and never for its R².
- **D9:** Rewrite the gap paragraph. Indra et al. (2025) used **6 LQ45 stocks, daily technical indicators, and SHAP only**, and found out-of-sample R² near zero or negative. The gap is single-method XAI on tiny designs, not the absence of XAI.
- **D11:** Goswami & Uddin is **2026**, *Annals of OR* 357(1), 223–257.
- **D15/D16/D18:** Add the method caveats:
  - Group correlated features before permutation importance.
  - State "interventional TreeSHAP with a background sample from the training window".
  - Report ALE bin choices and confidence bands; ALE is valid only within intervals.
- **D20:** Word the regulator benefit as "consistent with OJK's explainability guidance". OJK (2025), *Tata Kelola Kecerdasan Artifisial Perbankan Indonesia*, is non-binding banking guidance.

## 5. Corrected anchor citations (APA 7th)

- Weber, P., Carl, K. V., & Hinz, O. (2024). Applications of explainable artificial intelligence in finance: A systematic review of finance, information systems, and computer science literature. *Management Review Quarterly, 74*(2), 867–907. https://doi.org/10.1007/s11301-023-00320-0 *(in the Project docs; use Springer's author order)*
- Goswami, B., & Uddin, A. (2026). Significance of predictors: Revisiting stock return predictions using explainable AI. *Annals of Operations Research, 357*(1), 223–257. https://doi.org/10.1007/s10479-025-06717-2
- Kang, Y., Ryu, D., & Webb, R. I. (2025). How well do machine learning models in finance work? *Financial Innovation, 11*(1), Article 128. https://doi.org/10.1186/s40854-025-00870-0
- Indra, Supian, S., Sukono, Riaman, Saputra, M. P. A., Azahra, A. S., & Pirdaus, D. I. (2025). Stock return prediction on the LQ45 market index in the Indonesia Stock Exchange using a machine learning algorithm based on technical indicators. *Journal of Risk and Financial Management, 18*(12), Article 714. https://doi.org/10.3390/jrfm18120714
- Li, N., Wei, C., & Zhang, L. (2023). Risk factors in the Indonesian stock market. *Pacific-Basin Finance Journal, 82*, Article 102175. https://doi.org/10.1016/j.pacfin.2023.102175
- Hanauer, M. X., & Kalsbach, T. (2023). Machine learning and the cross-section of emerging market stock returns. *Emerging Markets Review, 55*, Article 101022. https://doi.org/10.1016/j.ememar.2023.101022
- Demirbaga, U., & Xu, Y. (2024). *Empirical asset pricing using explainable artificial intelligence* [Working paper]. SSRN. https://doi.org/10.2139/ssrn.4680571 *(Bab 2 only; posting year 2023 vs 2024 unresolved)*
- Foundational, Bab 2 only:
  - Fama & French (2015), *JFE* 116(1), 1–22.
  - Gu, Kelly & Xiu (2020), *RFS* 33(5), 2223–2273.
  - Barredo Arrieta et al. (2020), *Information Fusion* 58, 82–115.
  - Rudin (2019), *Nature Machine Intelligence* 1(5), 206–215.
  - Chen & Guestrin (2016), XGBoost, KDD '16.
  - Friedman (2001), *Annals of Statistics* 29(5).

The full 30-source base, with annotations and flags for unverified fields, is in the report.

## 6. Open items

1. **Theory-check table (Decision 5): not yet answered.** The proposal is to write expected direction and importance for each characteristic group *before* running the models, drawn from three sources: classical FF5 theory, Indonesian evidence (Li et al., 2023; Ekaputra & Sutrisno 2016 and 2020, which disagree on HML), and emerging-market ML evidence (Hanauer & Kalsbach, 2023; Avramov et al., 2023). Momentum becomes a test between two competing hypotheses, because Indonesia shows no momentum premium. The student needs this explained simply; that has been done once already.
2. **Bab 3 citations: not yet answered.** May Bab 3 cite pre-2021 original method papers, such as Apley & Zhu (2020) for ALE, Lundberg et al. (2017, 2020) for SHAP, and Chen & Guestrin (2016) for XGBoost?
3. **Supervisor approval** is needed for the title change, the Indonesia-only scope, adding EBM, and the new RQ4.
4. **Data checks before Bab 3:**
   - Stocks per month with both prices and fundamentals in 1990–96, for the ≥100 go/no-go rule.
   - Start date of the Sharia stock list. As far as I know, DES began in 2007 and ISSI in May 2011, which would limit the Sharia split to later years. Unverified.
   - Exact launch dates of LQ45 and KOMPAS100 from IDX sources.
   - Whether transaction costs are in scope.
5. **Unverified citation fields** are listed in the report's verification notes. Check them against the original sources before citing.
6. **SINTA/Garuda search** for Indonesian studies was not done, so the "no full-cross-section XAI study in Indonesia" claim is strong but not exhaustive.

## 7. Next steps

1. Get the student's answers to open items 6.1 and 6.2.
2. Ask the student which comes first: **(i) update the project report** to match §4, **(ii) draft Bab 1 in Indonesian**, or both. The student's last request was a recap followed by this handover, so this question is still unanswered.
3. When drafting Bab 1, follow the funnel structure in the Supervisor Guide, with the changes in §4:
   - The Background gap paragraph is rewritten around Indra et al. (2025) and the Indonesia-only scope.
   - Only 2021+ citations are used.
   - Every RQ maps to an objective, a method and a node in the Framework.
   - The Framework (Kerangka Pikir) shows logic, not a processing flowchart, and has a feedback arrow from the XAI results back to theory.
4. Milestone with the supervisor: discuss the Bab 1 results, then start Bab 2. The Bab 2 outline and reference mapping are in the report.

## 8. Files

| File | Location | Notes |
|---|---|---|
| Bab 1 Supervisor Guide | User upload `attachment.txt` | Written for the old three-country design |
| Supervisor to-do | User upload `to-do.txt` | Indonesian notes |
| Research review report | Project: `claude/XAI asset pricing thesis review.md` | Needs an Indonesia-only update |
| Research notes (4 files) | Session workspace `research_notes/XAI asset pricing thesis review/` | Not persistent beyond this session |
| Earlier Bab 1 draft | `draft_outline_skripsi.md` plus SVG kerangka pikir diagrams (from earlier sessions) | Background and Tujuan sections are out of sync with the final design |
| This handover | Project: `claude/handover_thesis_session_2026-10-14.md` | |
