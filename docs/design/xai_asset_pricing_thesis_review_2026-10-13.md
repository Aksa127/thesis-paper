# Fix the Glass-Box Premise Before Writing Bab 1

The to-do list's main conditional ("if glass box is not part of XAI, use SHAP and LIME") rests on a false premise. In every major taxonomy, glass-box models (also called transparent or interpretable-by-design models) form **one of the two branches of XAI**. The other branch is post-hoc explanation. The to-do's note "XGBoost punya EBM" is also wrong: the Explainable Boosting Machine is a **separate Microsoft Research model in the InterpretML library**, and XGBoost's documentation never mentions it ([InterpretML](https://interpret.ml/docs/ebm.html); [XGBoost API](https://xgboost.readthedocs.io/en/stable/python/python_api.html)). Every taxonomy classes Random Forest and XGBoost as black boxes, so the thesis needs post-hoc XAI however the glass-box question is answered. The real open decision is whether to add a glass-box *benchmark*. OLS is already in the design; EBM is an option. The research supports widening the method set from SHAP+LIME to a design organised by five purposes: global importance, effect shape, interactions, local explanation, and agreement/stability. The methods in it should fail in different ways, because XAI methods often disagree on the same model ([Krishna et al., 2024](https://arxiv.org/html/2202.01602v4)). The literature has about a dozen XAI-in-stock-return studies since 2021. The closest templates are Kang, Ryu & Webb (2025, Korea) and Goswami & Uddin (2026). None verified applies multi-method XAI to a full Indonesian, Indian or Vietnamese cross-section. The guide's Indonesian anchor, Indra et al. (2025), used **six LQ45 stocks, daily technical indicators and one XAI method, and found near-zero or negative out-of-sample R²** ([MDPI](https://www.mdpi.com/1911-8074/18/12/714)), so the gap is larger and sharper than the guide states. This review finds 21 discrepancies across the guide, the to-do and the literature; five are high severity. The most consequential: the "theory check" against Fama-French five factors plus momentum must be rebuilt, because Indonesian evidence finds **momentum is not priced** ([Li, Wei & Zhang, 2023](https://ideas.repec.org/a/eee/pacfin/v82y2023ics0927538x23002469.html)). The first next step is to settle the glass-box/EBM and method-set decisions with the supervisor. Bab 1 should be revised after that, not before, and Bab 2 then drafted from the 30-source reference base at the end of this report.

## The four questions, confirmed before answering

Following the project instruction to confirm questions first, this review reads the supervisor's to-do as asking four things. First, what is the conceptual definition of XAI? Second, is "glass box" part of XAI, or only a characteristic of a model? Third, what XAI methods exist beyond SHAP and LIME, and how does the choice of method depend on the chosen models (RF and XGBoost)? Fourth, which earlier journals and papers discuss XAI for asset pricing, as the basis for a reference list of 25–30 sources? Beyond those four, the review compares the student's *Bab 1 Supervisor Guide* with the to-do and with the research findings, expands the XAI design, and sets out the steps toward the next milestone: discussing the Bab 1 results and starting Bab 2. As the student asked, the data-access items on the to-do (OneDrive, Refinitiv access) are left out. If any of these readings is wrong, flag it before acting on the recommendations.

## XAI is audience-centred explanation, and glass boxes are one of its two branches

### Question 1: the conceptual definition of XAI

The field has no single formal definition. Doshi-Velez and Kim note "very little consensus on what interpretable machine learning is and how it should be measured" ([Doshi-Velez & Kim, 2017](https://ar5iv.labs.arxiv.org/html/1702.08608v2)). Lipton says interpretability "is not a monolithic concept" and has "no formal technical meaning" ([Lipton, 2018](https://ar5iv.labs.arxiv.org/html/1606.03490)). The most-cited working definition comes from Barredo Arrieta et al. (2020): **"Given an audience, an explainable Artificial Intelligence is one that produces details or reasons to make its functioning clear or easy to understand."** The same paper separates five related terms. *Interpretability* is "the ability to explain or to provide the meaning in understandable terms to a human". *Explainability* is explanation "as an interface between humans and a decision maker". *Transparency* means a model "is considered to be transparent if by itself it is understandable". *Understandability* and *comprehensibility* complete the set ([Barredo Arrieta et al., 2020](https://ar5iv.labs.arxiv.org/html/1910.10045)). The finance-specific systematic review that the guide already cites takes over these definitions word for word. It treats explainability as the broader concept and transparency as interpretability by design ([Weber, Carl & Hinz, 2024](https://link.springer.com/article/10.1007/S11301-023-00320-0)). The thesis can therefore anchor its definition in a general taxonomy and in a finance-domain review.

A defensible definition for Bab 2 (and, in condensed form, for Bab 1) follows. Bab 1 should cite only the 2021+ source, because of the recency rule.

> *Explainable AI (XAI) is the set of models and methods that make an AI system's functioning or outputs understandable to a given audience (Barredo Arrieta et al., 2020; Weber et al., 2024). This understanding can be achieved in two ways: through the transparency of the model itself (interpretable-by-design or "glass-box" models), or through post-hoc methods that explain an opaque ("black-box") model after it has been trained (Lipton, 2018).*

The thesis should also state its terminology convention. Barredo Arrieta et al. and Weber et al. use "explainability" as the umbrella term. Rudin separates "interpretable" (glass box) sharply from "explainable" (post-hoc) ([Rudin, 2019](https://ar5iv.labs.arxiv.org/html/1811.10154)). Using the umbrella convention and acknowledging Rudin as a dissent is the safer choice for an examiner audience.

### Question 2: glass box is both a model characteristic and a branch of XAI

The to-do treats this as an either/or question. The literature answers **both**. Transparency is a property of the model, and that property is exactly why the taxonomies count such models as an XAI approach. Barredo Arrieta et al. split models into those "that are interpretable by design, and those that can be explained by means of external XAI techniques". They list linear and logistic regression, decision trees, kNN, rule-based learners, GAMs and Bayesian models as transparent, with post-hoc analysis "Not needed" ([Barredo Arrieta et al., 2020](https://ar5iv.labs.arxiv.org/html/1910.10045)). Other frameworks keep the same two-branch structure under different names:

- Lipton: transparency vs post-hoc interpretability ([Lipton, 2018](https://ar5iv.labs.arxiv.org/html/1606.03490))
- Guidotti et al.: a "transparent box design problem" next to three black-box problems ([Guidotti et al., 2018](https://ar5iv.labs.arxiv.org/html/1802.01933))
- Murdoch et al.: model-based vs post hoc ([Murdoch et al., 2019](https://ar5iv.labs.arxiv.org/html/1901.04592))
- Molnar: "interpretability by design" vs "post-hoc" ([Molnar, 2025](https://christophm.github.io/interpretable-ml-book/overview.html))
- InterpretML: "glassbox models" vs "blackbox explainability techniques" ([Nori et al., 2019](https://arxiv.org/abs/1909.09223v1))

Recent reviews keep the structure. Ali et al. (2023) organise 410 articles along four axes: data, model, post-hoc and assessment of explanations ([Ali et al., 2023](https://digibug.ugr.es/handle/10481/84480)). Weber et al. find that finance studies use both transparent models and post-hoc explanations, with post-hoc methods "recently preferred" ([Weber et al., 2024](https://link.springer.com/article/10.1007/S11301-023-00320-0)).

Barredo Arrieta et al. define three nested levels of transparency, which give the formal test for "glass box":

- **Simulatability**: a human can run the model mentally.
- **Decomposability**: each part (input, parameter, calculation) has an intuitive explanation.
- **Algorithmic transparency**: the learning procedure itself is understandable.

([Barredo Arrieta et al., 2020](https://ar5iv.labs.arxiv.org/html/1910.10045)). Lipton adds a caveat that matters for this thesis: transparency depends on size. A high-dimensional linear model or a deep tree may not be simulatable ([Lipton, 2018](https://ar5iv.labs.arxiv.org/html/1606.03490)). An OLS benchmark with dozens of rank-normalised characteristics is therefore decomposable but not really simulatable. The thesis should say "transparent at the decomposability level" rather than simply "fully interpretable".

The only substantive dissent is Rudin. She uses "Explainable ML" only for the case where "a second (posthoc) model is created to explain the first black box model". She argues that such explanations "must be wrong" because "they cannot have perfect fidelity" to the original model, and that high-stakes settings should use inherently interpretable models instead ([Rudin, 2019](https://ar5iv.labs.arxiv.org/html/1811.10154); [Rudin et al., 2022](https://arxiv.org/abs/2103.11251)). Her objection is about naming and priority. She does not deny that glass-box models deliver explanations, and the research found no source that excludes glass-box models from the explainability goal altogether. Rudin also claims it is "a myth that there is necessarily a trade-off between accuracy and interpretability" on structured data with meaningful features ([Rudin, 2019](https://ar5iv.labs.arxiv.org/html/1811.10154)). A monthly firm-characteristic panel is exactly that kind of data. This is the strongest argument for testing a glass-box benchmark empirically instead of assuming the black boxes win.

On the specific claims in the to-do:

**RF and XGBoost are black boxes.** Barredo Arrieta et al. say that combining decision trees "looses every transparent property" [sic]. Molnar says "boosted tree ensembles are not considered to be interpretable" ([Molnar, 2025](https://christophm.github.io/interpretable-ml-book/overview.html)). A finance-XAI review of 138 articles lists ANN, XGBoost and Random Forest as the most-evaluated black-box models ([Černevičienė & Kabašinskas, 2024](https://epubl.ktu.edu/object/elaba:205775352/index.html)). The to-do's example ("RF itu black box, tidak hanya neural net") is correct.

**"All ensembles are black boxes" is too broad.** EBM is a "tree-based, cyclic gradient boosting Generalized Additive Model" built from bagged and boosted shallow trees. Its boosting is restricted to "one feature at a time in round-robin fashion", which keeps the model additive and plottable term by term ([InterpretML docs](https://interpret.ml/docs/ebm.html)). Molnar likewise notes that boosted depth-1 stumps behave like a GAM ([Molnar, 2025](https://christophm.github.io/interpretable-ml-book/overview.html)). Being an ensemble is therefore not what makes a model opaque. Unconstrained interactions among many deep trees are what make it opaque.

**EBM is not part of XGBoost.** EBM was developed at Microsoft Research, first implemented in InterpretML (`pip install interpret`), and is a fast implementation of GA²M (Lou, Caruana, Gehrke & Hooker, 2013) ([GitHub README](https://github.com/interpretml/interpret); [Lou et al., 2013](https://www.microsoft.com/en-us/research/publication/accurate-intelligible-models-pairwise-interactions/)). XGBoost's own interpretability tools are post-hoc: split-based importance (`weight`, `gain`, `cover`) and TreeSHAP contributions through `pred_contribs` and `pred_interactions` ([XGBoost API](https://xgboost.readthedocs.io/en/stable/python/python_api.html)). The confusion probably comes from the shared word "boosting", or from XGBoost's built-in SHAP output.

**The to-do's definitions need tightening.** It defines a glass box as a model that can be explained to business users. That is an audience-based criterion, and in Barredo Arrieta et al. the audience criterion defines XAI *as a whole*. It does not separate glass boxes from black boxes, because a SHAP explanation of XGBoost can also be shown to a business user. What actually separates them is **where the explanation comes from**. A glass box's explanation is the model itself and is faithful by construction. A black box's explanation comes from a second method and is an approximation ([Rudin, 2019](https://ar5iv.labs.arxiv.org/html/1811.10154)). The to-do's black-box definition ("kita tidak bisa menjelaskan bagaimana AI bisa mencapai kesimpulan") is also too strong. Taken literally, it would make the thesis impossible, because the whole design rests on explaining RF and XGBoost. The literature defines a black box as a model whose internal logic is hidden from the user but can still be explained post hoc ([Guidotti et al., 2018](https://ar5iv.labs.arxiv.org/html/1802.01933); [Adadi & Berrada, 2018](https://doaj.org/article/1dd5a0d773ae446d8615f38503b05761)). Suggested replacement definitions:

> *Glass-box (transparent) model: a model whose structure is itself understandable to a human, at the level of simulatability, decomposability or algorithmic transparency, so that its explanations are exact (e.g., linear regression, small decision trees, GAMs including EBM). Black-box (opaque) model: a model whose internal logic is too complex to be understood directly (e.g., Random Forest, XGBoost, neural networks), so that understanding requires post-hoc XAI methods whose explanations approximate the model's behaviour.*

## RF and XGBoost need post-hoc methods, and the menu runs far beyond SHAP and LIME

### Question 3a: how model choice determines XAI method choice

The supervisor's point "xAI ada hubungan dengan model yang dipilih" is correct, and the literature describes the link as two decisions. The first is the **branch**. A transparent model is explained by reading its structure (coefficients, tree paths, shape functions). An opaque model needs post-hoc methods ([Barredo Arrieta et al., 2020](https://ar5iv.labs.arxiv.org/html/1910.10045)). The second is the **access level**, within the post-hoc branch. Methods are either *model-specific*, using the model's internals (TreeSHAP, Gini/gain importance), or *model-agnostic*, using only inputs and outputs (permutation importance, PDP/ALE, LIME, Kernel SHAP) ([Molnar, 2025](https://christophm.github.io/interpretable-ml-book/overview.html)). For tree ensembles, Barredo Arrieta et al. recommend "explanation by simplification and feature relevance techniques".

Tree ensembles also have a practical advantage. TreeSHAP computes **exact Shapley values in polynomial time** ([Lundberg et al., 2020](https://www.nature.com/articles/s42256-019-0138-9)). Chen et al. call interventional TreeSHAP bias-free and variance-free, and say tree ensembles are "particularly well suited" to Shapley explanations ([Chen et al., 2023](https://arxiv.org/pdf/2207.07605)). The sampling-based Kernel SHAP and LIME add estimator noise on top of model noise.

For the thesis, this has three concrete consequences:

1. RF and XGBoost can use exact TreeSHAP, including SHAP interaction values, which XGBoost computes natively.
2. The OLS benchmark is explained by its coefficients, so no post-hoc method is needed. Linear SHAP is available if SHAP values need to be compared across models ([Chen et al., 2023](https://arxiv.org/pdf/2207.07605)).
3. Model-agnostic methods (permutation importance, ALE) are the only ones that can be applied *identically* to OLS, RF, XGBoost and an optional EBM. That makes them essential for fair cross-model comparison.

### Question 3b: what exists beyond SHAP and LIME

Organised by purpose, the research identifies these methods for tabular tree models:

- **Global importance.** Held-out permutation feature importance (PFI), descended from Breiman's random-forest importance ([Breiman, 2001](https://mlanthology.org/mlj/2001/breiman2001mlj-random)). Model class reliance and the Rashomon importance distribution, which measure importance across all well-performing models rather than one ([Donnelly et al., 2023](https://papers.neurips.cc/paper_files/paper/2023/file/1403ab1a427050538ec59c7f570aec8b-Paper-Conference.pdf)). SAGE, a loss-based Shapley global measure ([Covert et al., 2020](https://proceedings.neurips.cc/paper/2020/hash/c7bf0b7c1a86d5eb3be2c722cf2cf746-Abstract.html)). The finance-standard R²-reduction measure of Gu, Kelly & Xiu ([NBER w25398](https://nber.org/papers/w25398)). Native Gini/gain importance.
- **Effect shape.** Partial dependence plots ([Friedman, 2001](https://www.cmi.ac.in/~madhavan/courses/dmml2025/literature/Friedman-Gradient-Boosting-Machine-2001.pdf)), ICE curves ([Goldstein et al., 2015](https://arxiv.org/abs/1309.6392)) and accumulated local effects (ALE) ([Apley & Zhu, 2020](https://ideas.repec.org/a/bla/jorssb/v82y2020i4p1059-1086.html)).
- **Interactions.** SHAP interaction values and Friedman's H-statistic ([Friedman & Popescu, 2008](https://arxiv.org/abs/0811.1679)).
- **Local explanation.** TreeSHAP local attributions, Anchors ([Ribeiro et al., 2018](https://ojs.aaai.org/index.php/AAAI/article/view/11491)) and counterfactual explanations ([Wachter et al., 2018](https://ora.ox.ac.uk/objects/uuid:86dfcdac-10b5-4314-bbd1-08e6e78b9094); [Mothilal et al., 2020](https://arxiv.org/abs/1905.07697)).
- **Simplification.** Global surrogate trees, RuleFit and inTrees rule extraction ([Deng, 2019](https://link.springer.com/article/10.1007/s41060-018-0144-8)), and glass-box models such as EBM used as benchmarks.

### Question 3c: the pitfalls that shape the choice

The reliability literature changes how the thesis should *use* these methods.

**Native impurity importance is biased.** It favours continuous and high-cardinality variables ([Strobl et al., 2007](https://link.springer.com/article/10.1186/1471-2105-8-25)). Split-improvement importance is biased toward features with more potential splits unless it is computed out of sample ([Zhou & Hooker, 2021](https://par.nsf.gov/biblio/10298437)). scikit-learn warns that MDI "can give high importance to features that may not be predictive on unseen data when the model is overfitting" ([scikit-learn](https://scikit-learn.org/stable/modules/permutation_importance.html)). Finance gives a direct example: native XGBoost importance and SHAP rankings disagreed when predicting the cost of capital across 43 countries ([Bussmann et al., 2025](https://www.frontiersin.org/journals/artificial-intelligence/articles/10.3389/frai.2025.1578190/full)).

**Correlated features break permute-and-predict methods.** PFI, PDP and ICE "can give highly misleading results when features are strongly dependent", because breaking the dependence forces the model to extrapolate ([Hooker, Mentch & Zhou, 2021](https://arxiv.org/abs/1905.03151)). Permuting one of two redundant features can also *understate* both ([scikit-learn](https://scikit-learn.org/stable/modules/permutation_importance.html)). This matters for a characteristic panel where size, dollar volume and turnover move together, as do the different momentum horizons. Grouping correlated features before computing importance is the standard remedy.

**Shapley values depend on how features are "removed".** Interventional SHAP is "true to the model" and conditional SHAP is "true to the data" ([Chen, Janizek, Lundberg & Lee, 2020](https://arxiv.org/abs/2006.16234v1)). Conditional values split credit among correlated features "even when the model doesn't use some of them" ([Chen et al., 2023](https://arxiv.org/pdf/2207.07605)). Kernel SHAP's independence assumption can mislead "even for a simple linear model" ([Aas, Jullum & Løland, 2021](https://nr.brage.unit.no/nr-xmlui/handle/11250/3025530?show=full)).

**LIME is unstable across repeated runs** under identical conditions ([Visani et al., 2022](https://ideas.repec.org/a/taf/tjorxx/v73y2022i1p91-101.html)).

**Methods disagree.** In Krishna et al.'s study, which included random forests and gradient-boosted trees, state-of-the-art explainers "often disagree". 84% of interviewed practitioners had often seen disagreement ([Krishna et al., 2024](https://arxiv.org/html/2202.01602v4)).

**Explanations are unstable across retrainings.** Gain and SHAP importances for tree ensembles became unstable when models differed only by random seed or hyperparameters ([Yasodhara et al., 2021](https://arxiv.org/abs/2110.00086v1)). On German Credit, models of similar accuracy agreed on fewer than two of their top five features on average ([Black, Leino & Fredrikson, 2022](https://par.nsf.gov//servlets/purl/10348722)).

**The same problems show up in finance.** Goswami & Uddin report a **Kendall's τ of only 0.43–0.55** between SHAP and leave-one-out rankings on 166 US characteristics ([Goswami & Uddin, 2026](https://link.springer.com/article/10.1007/s10479-025-06717-2)). Han et al. find that TreeSHAP and ablation diverge in ways that reveal substitutability between features ([Han et al., 2026](https://arxiv.org/abs/2606.12843)).

Taken together, the evidence argues against narrowing the design to SHAP and LIME. It argues for **triangulation across methods with different failure modes**, plus formal agreement and stability metrics.

## A dozen XAI-in-asset-pricing studies exist, but none covers a full Indonesian cross-section

### Question 4: the prior literature

The verified literature splits into four groups.

**Group 1: explicit post-hoc XAI on stock returns.** This group is small, recent and mostly published outside the top finance journals. The table summarises the closest precedents.

| Study | Market and data | Models | XAI methods | Main driver finding | Status |
|---|---|---|---|---|---|
| Goswami & Uddin (2026) | US, 2000–2019, 166 characteristics × 3 macro PCs | LR, RF, Extra Trees, XGBoost, NN1–5 | SHAP, leave-one-out (LOOM), Kendall τ agreement | Momentum and trading-based features dominate; SHAP–LOOM τ 0.43–0.55 | Peer-reviewed, *Annals of OR* ([Springer](https://link.springer.com/article/10.1007/s10479-025-06717-2)) |
| Kang, Ryu & Webb (2025) | Korea, short history, firm and macro variables | Tree ensembles and other ML | PFI, SHAP, LIME, PDP, ICE, ALE | 36-month momentum is the most consistent driver, with threshold effects | Peer-reviewed, *Financial Innovation* ([SKKU](https://pure.skku.edu/en/publications/how-well-do-machine-learning-models-in-finance-work/)) |
| Indra et al. (2025) | Indonesia, 6 LQ45 stocks, daily 2016–2025, technical indicators | Linear, Ridge, RF, XGBoost | SHAP | Volatility and volume most influential but small; out-of-sample R² ≈ 0 or negative | Peer-reviewed, *JRFM* ([MDPI](https://www.mdpi.com/1911-8074/18/12/714)) |
| Raissa et al. (2025) | Indonesia, 33 large caps, 2022–2024, macro and technical inputs | RF, SVR, Bagging | SHAP | Global indices and bond yields outweigh most technical indicators | Peer-reviewed, *IJMS* ([Conscientia Beam](https://archive.conscientiabeam.com/index.php/11/article/view/4426)) |
| Ergenç & Aktaş (2025) | Turkey, 21 BIST100 firms, 2013–2023 | 10 models incl. RF, XGBoost, LightGBM | SHAP, SHAP interaction values | Feature effects differ by sector | Peer-reviewed, *FIQ* ([IDEAS](https://ideas.repec.org/a/vrs/finiqu/v21y2025i1p42-66n1004.html)) |
| Han et al. (2026) | China, 3,632 A-shares, 2009–2019, 60-month rolling windows | XGBoost | TreeSHAP vs ablation | Turnover and momentum account for 58.2% of attribution, valuation 10.7% | Preprint ([arXiv](https://arxiv.org/abs/2606.12843)) |
| Goulet Coulombe et al. (2025) | US CRSP, 1960–2021, 207 characteristics | XGBoost | Shapley portfolio performance contribution | Risk and Momentum contributions turn negative after 2002 | Working paper ([EDHEC PDF](https://www.edhec.edu/sites/default/files/2026-02/Scientific%20paper.%20ssrn-4628462.pdf)) |
| Demirbaga & Xu (2024) | US CRSP, 1957–2022, 209 characteristics | XGBoost, DT, KNN, NN | SHAP, LIME | maxret, 52-week high, momentum and volatility dominate trees; reported R² ~0.76–0.82 | Working paper ([Durham](https://durham-repository.worktribe.com/OutputFile/2945113)) |
| Bussmann et al. (2025) | 1,433 firms, 43 countries incl. emerging markets, cost of capital | XGBoost | Native importance, SHAP | Native and SHAP rankings disagree | Peer-reviewed, *Frontiers in AI* ([Frontiers](https://www.frontiersin.org/journals/artificial-intelligence/articles/10.3389/frai.2025.1578190/full)) |

**Group 2: interpretable-by-design or sensitivity-based ML asset pricing.** Bryzgalova, Pelger & Zhu's "AP-Trees" build interpretable characteristic-managed portfolios whose out-of-sample Sharpe ratios reach up to three times those of standard sorts ([IDEAS](https://ideas.repec.org/a/bla/jfinan/v80y2025i5p2447-2506.html)). This is the glass-box branch inside top-tier finance, and it answers the supervisor's glass-box question within the asset-pricing literature itself. Avramov, Cheng & Metzker show that deep-learning signals are consistent with most known anomalies but earn their profits mainly from hard-to-arbitrage stocks, and that profitability drops sharply under realistic trading costs ([IDEAS](https://ideas.repec.org/a/inm/ormnsc/v69y2023i5p2587-2619.html)).

**Group 3: ML cross-sectional studies in emerging markets that use the finance-standard R²-reduction importance rather than SHAP.**
- Leippold, Wang & Zhou (China): **liquidity is the most important predictor**, unlike in the US ([SFI](https://www.sfi.ch/en/publications/machine-learning-in-the-chinese-stock-market)).
- Hanauer & Kalsbach (32 emerging markets, 15,000+ stocks): price-to-52-week-high, idiosyncratic volatility and turnover rank top three. Long-short returns are roughly 0.8% a month for linear models, 1.0% for trees and 1.2% for neural networks and ensembles ([IDEAS](https://ideas.repec.org/a/eee/ememar/v55y2023ics1566014123000274.html); [Robeco](https://robeco.com/en-ch/insights/2023/10/using-machine-learning-for-emerging-market-equity-returns)).
- Lalwani & Meshram (India, the only verified GKX-style Indian study): ML beats OLS. It uses no XAI ([IDEAS](https://ideas.repec.org/a/taf/applec/v54y2022i16p1814-1828.html)).

**Group 4: Indonesian context.** Li, Wei & Zhang test 152 factors from 1991 to 2022. They find that size, value, quality and profitability are priced and **momentum is not** ([IDEAS](https://ideas.repec.org/a/eee/pacfin/v82y2023ics0927538x23002469.html)).

Three conclusions follow for the thesis.

**Positioning.** The top finance journals (JFE, RFS, MS, JF) almost never use SHAP or LIME. They rely on R²-reduction importance, gradient sensitivities or interpretable-by-design structures. Applied SHAP/LIME/ALE work sits mainly in OR, information-systems and applied journals. The thesis can position itself where these two traditions meet, by reporting a finance-standard importance measure *and* post-hoc XAI.

**Gap.** No verified study applies multi-method XAI to a large Indonesian, Indian or Vietnamese cross-section. Verified Indonesian ML studies typically have one to 33 stocks, daily or index-level targets, technical inputs and single train/test splits ([Kho et al., 2025](https://doaj.org/article/fbff47aeb10a4ee6927e32efeec21ceb); [Zaria et al., 2025](https://doaj.org/article/e7a04de83416477795da7ba33fa88eeb); [Simalango et al., 2026](https://ejournal3.undip.ac.id/index.php/gaussian/article/view/56226)). There is also no verified peer-reviewed study that measures explanation stability across rolling retraining windows in equity-return prediction. That gives RQ3 a genuine contribution.

**Caveat on the gap claim.** The search did not systematically cover Indonesian SINTA/Garuda journals. Before Bab 2 states the gap as definitive, the student should run a targeted search there.

## Twenty-one discrepancies, five of them high severity

Severity is defined as follows:
- **High:** changes the research questions or design, or is a factual error an examiner would catch.
- **Medium:** an inconsistency or missing caveat an examiner would probably question.
- **Low:** a citation or wording fix.

Line references point to the to-do file and to sections of the guide.

| # | Source | What it says | What the research shows | Severity | Action |
|---|---|---|---|---|---|
| D1 | To-do, line 5 | "XGBoost punya Explainable Boosting Machine (EBM) → glass box" | EBM is a separate glass-box GA²M from Microsoft Research's InterpretML. XGBoost's docs never mention it; XGBoost natively offers only post-hoc gain/weight/cover importance and TreeSHAP ([InterpretML](https://interpret.ml/docs/ebm.html); [XGBoost API](https://xgboost.readthedocs.io/en/stable/python/python_api.html)) | High | Correct the note. Treat EBM as an optional *additional* model (see the EBM option below), not a feature of XGBoost |
| D2 | To-do, line 6 | "Jika glass box bukan bagian dari xAI, pakai SHAP dan LIME" | The premise is false. All major taxonomies count transparent models as one branch of XAI; Rudin's dissent is about terminology ([Barredo Arrieta et al., 2020](https://ar5iv.labs.arxiv.org/html/1910.10045); [Rudin, 2019](https://ar5iv.labs.arxiv.org/html/1811.10154)). The conditional also doesn't decide anything: RF/XGBoost are black boxes, so post-hoc XAI is needed either way | High | Replace the conditional with two separate decisions: (a) the post-hoc method set for RF/XGBoost; (b) whether to add a glass-box benchmark beyond OLS |
| D3 | To-do lines 2 and 6 vs guide Step 7 | To-do asks to explore beyond SHAP/LIME but its fallback narrows to SHAP+LIME; the guide already lists six methods | The disagreement and instability literature supports wider triangulation, not narrowing ([Krishna et al., 2024](https://arxiv.org/html/2202.01602v4); [Yasodhara et al., 2021](https://arxiv.org/abs/2110.00086v1)) | Medium | Adopt the expanded design below and present it to the supervisor as the answer to to-do line 2 |
| D4 | To-do, lines 9 and 12 | Glass box = "explainable to business users"; black box = "we cannot explain how AI reaches a conclusion" | The audience criterion defines XAI as a whole, not glass boxes. Glass box means transparency (simulatability, decomposability, algorithmic transparency). Black boxes *can* be explained post hoc ([Barredo Arrieta et al., 2020](https://ar5iv.labs.arxiv.org/html/1910.10045); [Guidotti et al., 2018](https://ar5iv.labs.arxiv.org/html/1802.01933)) | Medium | Use the replacement definitions in the Question 2 section. A literal black-box definition would contradict the thesis premise |
| D5 | To-do, line 10 | "Semua yang ensemble itu black box" | EBM is a bagged and boosted tree ensemble yet a glass box, because of its additive structure; boosted stumps behave like a GAM ([InterpretML](https://interpret.ml/docs/ebm.html); [Molnar, 2025](https://christophm.github.io/interpretable-ml-book/overview.html)). RF/XGBoost are correctly black boxes | Medium | Rephrase: "unconstrained tree ensembles such as RF and XGBoost are black boxes" |
| D6 | To-do, line 20 | "Bisa mulai kerjakan bab 1" | The glass-box/EBM decision changes Background ¶4–5, RQ1/RQ3, Objectives, Scope (models, XAI list), Methodology Steps 4 and 7, and the Framework | Medium | Settle decisions 1–3 (decisions table) with the supervisor before redrafting Bab 1 |
| D7 | Guide: Scope vs Objective 2 vs RQ mapping table | Scope: "the six listed" XAI methods. Objective 2 lists five (no SHAP interaction values). RQ2 row: "SHAP, ALE, permutation and native importance" (no LIME, no interaction values) | The guide's own checklist requires "the list of XAI methods is identical in every section" | Medium | Use one method list everywhere (see the core set below); map interactions and LIME to RQ2 explicitly |
| D8 | Guide, Background ¶5 | Cites Demirbaga & Xu (2024) as *the* XAI-in-asset-pricing example | SSRN working paper; 70/15/15 split not stated as chronological; out-of-sample R² of 0.761 → 0.815, orders of magnitude above typical monthly stock-return R² ([Durham](https://durham-repository.worktribe.com/OutputFile/2945113)) | High | Replace in Bab 1 with peer-reviewed Goswami & Uddin (2026) and Kang, Ryu & Webb (2025). Keep Demirbaga & Xu in Bab 2 only, labelled a working paper, for its workflow and never its R² |
| D9 | Guide, Background ¶6 | Indra et al. (2025) is "limited in scope (e.g., LQ45 only)" and Indonesian studies "rarely use XAI" | Indra et al. use **6 LQ45 stocks**, daily technical indicators and 5/21-day targets, and *do* use SHAP; out-of-sample R² ≈ 0 or negative and all strategies lose to buy-and-hold ([MDPI](https://www.mdpi.com/1911-8074/18/12/714)). Raissa et al. (2025) also use SHAP | High | Rewrite the gap: the problem is not missing XAI but **single-method XAI on tiny, technical-indicator designs** (see the Background edits) |
| D10 | Guide, Background ¶2–3 and Scope | Cites Fama & French (2015) and Gu, Kelly & Xiu (2020) in Bab 1 | Under the student's recency rule, foundational works belong only in Landasan Teori. Recent substitutes exist for every Bab 1 claim (Hanauer & Kalsbach 2023; Leippold et al. 2022; Goswami & Uddin 2026; Li et al. 2023) | Medium | Move FF2015/GKX2020 to Bab 2; cite 2021+ works in Bab 1 (confirm rule scope, decision 6) |
| D11 | Notes/reference list (not in guide) | Goswami & Uddin dated 2025 | Issue year is **2026**, *Annals of OR* 357(1), 223–257, online 26 Dec 2025 ([NJIT](https://researchwith.njit.edu/en/publications/significance-of-predictors-revisiting-stock-return-predictions-us/); [Springer](https://link.springer.com/article/10.1007/s10479-025-06717-2)) | Low | Cite as 2026 wherever it appears |
| D12 | Guide (whole) vs to-do, line 17 | The guide names five works (FF2015, GKX2020, Weber et al. 2024, Demirbaga & Xu 2024, Indra et al. 2025) | The supervisor expects 25–30, "sebanyak-banyaknya", with recency constraints | Medium | Adopt the 30-source core base below and keep the reserve list for Bab 2 growth |
| D13 | Guide, Step 7 "Theory check" and Framework node 1 | Check drivers against FF5 and the momentum literature | Indonesia: momentum not priced; size, value, quality and profitability priced ([Li et al., 2023](https://ideas.repec.org/a/eee/pacfin/v82y2023ics0927538x23002469.html)). HML redundancy findings conflict between two Indonesian FF5 tests ([Ekaputra & Sutrisno, 2016](https://jurnal.unmer.ac.id/index.php/jkdp/article/view/287); [2020](https://inderscience.com/offers.php?id=104408)). Emerging-market ML drivers are liquidity, turnover, 52-week-high and volatility, and are explained by mispricing or limits to arbitrage rather than risk ([Hanauer & Kalsbach, 2023](https://alphaarchitect.com/machine-learning-and-emerging-market-stock-returns/); [Avramov et al., 2023](https://ideas.repec.org/a/inm/ormnsc/v69y2023i5p2587-2619.html)) | High | Pre-register sign and rank predictions from three sources (FF5, Indonesian factor evidence, EM ML evidence); see the predictions table |
| D14 | Guide, Step 7 "Global importance" | Native tree importance listed as a headline global method, no caveat | MDI/gain is computed in sample and biased toward continuous/high-cardinality features ([Strobl et al., 2007](https://link.springer.com/article/10.1186/1471-2105-8-25); [Zhou & Hooker, 2021](https://par.nsf.gov/biblio/10298437)); disagrees with SHAP in finance ([Bussmann et al., 2025](https://www.frontiersin.org/journals/artificial-intelligence/articles/10.3389/frai.2025.1578190/full)) | Medium | Demote to a "biased reference point" reported in an appendix; exclude from the headline agreement test or flag it |
| D15 | Guide, Step 7 | Permutation importance with no correlation caveat | PFI can over- or under-state correlated features ([Hooker et al., 2021](https://arxiv.org/abs/1905.03151); [scikit-learn](https://scikit-learn.org/stable/modules/permutation_importance.html)) | Medium | Add a correlation-clustering pre-step; compute grouped PFI on the test window |
| D16 | Guide, Step 7 | "SHAP" with no estimator specified | Interventional vs path-dependent TreeSHAP answer different questions ("true to the model" vs approximately "true to the data") ([Chen et al., 2023](https://arxiv.org/pdf/2207.07605); [shap docs](https://shap.readthedocs.io/en/latest/generated/shap.TreeExplainer.html)) | Low | State "interventional TreeSHAP with a background sample from the training window" |
| D17 | Guide, Step 7 "Local explanations" | LIME for individual predictions and crisis periods | LIME gives different explanations across repeated runs ([Visani et al., 2022](https://ideas.repec.org/a/taf/tjorxx/v73y2022i1p91-101.html)); TreeSHAP local attributions are exact and deterministic ([Chen et al., 2023](https://arxiv.org/pdf/2207.07605)) | Medium | Make TreeSHAP the primary local method; keep LIME as a secondary, repeated-run comparison |
| D18 | Guide, Step 7 "Shape of effects" | ALE "stays reliable when features are correlated" | True relative to PDP, but ALE is valid only *within* intervals under strong correlation and is sensitive to bin choice ([Molnar, ALE chapter](https://christophm.github.io/interpretable-ml-book/ale.html); [Apley & Zhu, 2020](https://ideas.repec.org/a/bla/jorssb/v82y2020i4p1059-1086.html)) | Low | Add the caveat; report bin count and quantile binning; show confidence bands |
| D19 | Guide, provisional design and Scope | A pre-1997 Indonesia window "to include the Asian Financial Crisis"; RQ3 stability "through crisis periods" | No verified ML study evaluates performance through the 1997–98 AFC in Indonesia, India or Vietnam. Hanauer & Kalsbach put 1990–2001 (which includes the AFC) in *training* and test from 2002 ([Robeco](https://robeco.com/en-uk/insights/2023/10/using-machine-learning-for-emerging-market-equity-returns)). The AFC brought regime breaks: betas rose and co-movement shifted ([Maroney et al., 2004](https://www.cambridge.org/core/journals/journal-of-financial-and-quantitative-analysis/article/abs/changing-risk-return-and-leverage-the-1997-asian-financial-crisis/123EBC744EAC7DCEA606A713A04B1E4B); [Bai et al., 2012](https://scholar.xjtlu.edu.cn/en/publications/industry-and-country-factors-in-emerging-market-returns-did-the-a)) | Medium | With an expanding window, the AFC will probably sit inside the first training window and never be predicted out of sample. Decide whether the AFC is a training-period event or a test-period event, and guarantee at least one out-of-sample crisis (decision 5) |
| D20 | Guide, Benefits (regulators) | Evidence relevant to "governance of AI use in financial services" (OJK, BEI) | Supported, with limits. OJK's 2025 banking AI guidance names black-box opacity and difficulty validating outputs as risks ([OJK 2025](https://www.ojk.go.id/id/Publikasi/Roadmap-dan-Pedoman/Perbankan/Documents/Tata%20Kelola%20Kecerdasan%20Artifisial%20Perbankan%20Indonesia.pdf)). The 2023 fintech AI code lists "transparan dan dapat dijelaskan" ([OJK press release](https://ojk.go.id/id/berita-dan-kegiatan/siaran-pers/Pages/OJK-Bersama-Asosiasi-Fintech-Luncurkan-Panduan-Kode-Etik-Kecerdasan-Buatan-(Artificial-Intelligence)-di-Industri-Teknologi.aspx)). Both are non-binding guidance for banking/fintech. The EU AI Act's high-risk list covers credit scoring, not stock prediction ([Annex III](https://artificialintelligenceact.eu/annex/3/)) | Low | Phrase the benefit as "consistent with OJK's guidance on explainability" and avoid implying a capital-market legal requirement |
| D21 | Guide, Research Object | "All are large Asian emerging markets" (including Vietnam) | The notes could not confirm Vietnam's index-provider classification, and Vietnam is described as young and illiquid ([Nhon et al., 2025](https://pmc.ncbi.nlm.nih.gov/articles/PMC12463195)) | Low | Verify the classification before writing "emerging"; describe Vietnam's development level explicitly |

## A five-purpose XAI design built from methods that fail differently

### The core set and its supporting methods

The recommended design organises methods by the question each one answers. It deliberately combines model-specific with model-agnostic methods, and prediction-based with loss-based methods, so that agreement among them is informative rather than circular ([Covert, Lundberg & Lee, 2021](https://JMLR.org/papers/v22/20-1316.html)).

**Core** methods enter the agreement test and Bab 4. **Supporting** methods are reported for robustness. **Reference** methods go in an appendix. **Optional** methods are included if time allows.

| Purpose | Method | Role | Model-specific or agnostic | Known pitfall → mitigation | Key 2021+ source for Bab 3 |
|---|---|---|---|---|---|
| Pre-step | Spearman correlation clustering of characteristics into groups (size, value, momentum, liquidity, volatility, profitability, investment) | Core | n/a | Unclustered importance misattributes credit → define groups before any importance calculation | [scikit-learn](https://scikit-learn.org/stable/modules/permutation_importance.html); [Hooker et al., 2021](https://arxiv.org/abs/1905.03151) |
| Global importance | Mean \|TreeSHAP\| (interventional, background sample of 100–1,000 rows from the training window) | Core | Specific (trees); Linear SHAP for OLS | Off-manifold queries; "true to the model", not "true to the data" → state the estimator, fix the background seed | [Chen et al., 2023](https://arxiv.org/pdf/2207.07605) |
| Global importance | Grouped held-out permutation importance (n_repeats ≥ 10, test window) | Core | Agnostic | Extrapolation or redundancy under correlation → grouping | [Hooker et al., 2021](https://arxiv.org/abs/1905.03151) |
| Global importance | R²-reduction importance (GKX-style: drop in out-of-sample R² when a characteristic or group is neutralised) | Core (finance comparability) | Agnostic | Credit shifts to substitutes → report by group | [Goswami & Uddin, 2026](https://link.springer.com/article/10.1007/s10479-025-06717-2); [Hanauer & Kalsbach, 2023](https://ideas.repec.org/a/eee/ememar/v55y2023ics1566014123000274.html) |
| Global importance | Native Gini (RF) / gain (XGBoost) | Reference only | Specific | In-sample; cardinality bias → appendix, flagged as biased | [Zhou & Hooker, 2021](https://par.nsf.gov/biblio/10298437); [Bussmann et al., 2025](https://www.frontiersin.org/journals/artificial-intelligence/articles/10.3389/frai.2025.1578190/full) |
| Global importance | Grouped SAGE (loss-based Shapley) | Optional | Agnostic | Compute cost; marginal imputation is an approximation | [Covert et al., 2021](https://JMLR.org/papers/v22/20-1316.html); [SAGE package](https://github.com/icc2115/sage/) |
| Effect shape | 1D ALE with quantile bins and confidence bands | Core | Agnostic | Bin sensitivity; valid only within intervals → report bins, interpret extreme deciles cautiously | [Molnar, 2025](https://christophm.github.io/interpretable-ml-book/ale.html); [PyALE](https://pypi.org/project/PyALE) |
| Effect shape | ICE curves | Supporting | Agnostic | Extrapolation → use only as a heterogeneity diagnostic | [Kang et al., 2025](https://pure.skku.edu/en/publications/how-well-do-machine-learning-models-in-finance-work/) |
| Effect shape | SHAP dependence plots | Supporting | Specific | Colour by the strongest interacting feature | [Chen et al., 2023](https://arxiv.org/pdf/2207.07605) |
| Interactions | SHAP interaction values (exact for trees; XGBoost `pred_interactions`) | Core | Specific | Output is samples × features × features → compute on a subsample of test months | [Ergenç & Aktaş, 2025](https://ideas.repec.org/a/vrs/finiqu/v21y2025i1p42-66n1004.html) |
| Interactions | Friedman's H-statistic screen on top features | Supporting | Agnostic | Spurious under correlation, can exceed 1, costly → subsample, repeat for stability | [Molnar, 2025](https://christophm.github.io/interpretable-ml-book/interaction.html) |
| Local | TreeSHAP local attributions for selected stock-months (e.g., crisis months, top/bottom quintile names) | Core | Specific | None material; exact and deterministic | [Chen et al., 2023](https://arxiv.org/pdf/2207.07605) |
| Local | LIME | Supporting (comparability with prior studies) | Agnostic | Run-to-run instability → repeat runs, report stability | [Visani et al., 2022](https://ideas.repec.org/a/taf/tjorxx/v73y2022i1p91-101.html) |
| Local | Anchors, counterfactuals | Out of scope / future work | Agnostic | Built for classifiers; need a thresholded target | [Ribeiro et al., 2018](https://ojs.aaai.org/index.php/AAAI/article/view/11491) (foundational) |
| Agreement | Spearman ρ, Kendall τ, top-k feature agreement (k = 5, 10), sign agreement (SHAP vs ALE slope) | Core | n/a | Global correlation hides top-rank instability → add top-k metrics | [Krishna et al., 2024](https://arxiv.org/html/2202.01602v4); [Goswami & Uddin, 2026](https://link.springer.com/article/10.1007/s10479-025-06717-2) |
| Stability | Rank correlation across consecutive walk-forward refits, 5–10 random seeds per refit, regimes, RF vs XGBoost, and countries | Core | n/a | Seed-level instability → report seed bands | [Yasodhara et al., 2021](https://arxiv.org/abs/2110.00086v1); [Drobetz & Otto, 2021](https://link.springer.com/10.1057/s41260-021-00237-x) |
| Glass-box benchmark | OLS coefficients (already in design) | Core | Transparent | Decomposable but not simulatable at high dimension | [Weber et al., 2024](https://link.springer.com/article/10.1007/S11301-023-00320-0) |
| Glass-box benchmark | EBM shape functions and exact additive contributions | Option (see below) | Transparent (GA²M) | Slower training; additive terms split credit among correlated features | [InterpretML docs](https://interpret.ml/docs/ebm.html) |

**Implementation rules for Bab 3:**
- Run every explainer on the *test* window, not on the training data.
- Fix and report `random_state` for PFI, the SHAP background sample and LIME.
- Report the TreeSHAP `feature_perturbation` mode and the ALE bin count.
- Treat interventional TreeSHAP as answering "what does the model use?" If the economic question is "which characteristic carries information?", support it with grouped importance and ALE. Grouping keeps substitutable characteristics, such as the different size or liquidity proxies, from splitting or stealing credit.

### Pre-registered theory predictions turn "theory-consistent" into a test

The guide's open item, "define the theoretical predictions the XAI results will be checked against", should be closed **before** any results exist, as a table in Bab 2 (hypothesis development) and Bab 3. The research supports drawing predictions from three sources rather than from FF5 and momentum alone. A driver then counts as "theory-consistent" if its rank and ALE direction match a pre-specified prediction from a **risk-based** source (FF5) or a **mispricing/limits-to-arbitrage** source (Avramov et al., 2023; Hanauer & Kalsbach, 2023). Matching neither is a finding for the feedback arrow in the Framework.

| Characteristic group | Classical prediction | Indonesian evidence | Emerging-market ML evidence | Suggested thesis hypothesis |
|---|---|---|---|---|
| Value (B/M) | Returns increase with B/M ([Fama & French, 2017](https://ideas.repec.org/a/eee/jfinec/v123y2017i3p441-463.html)) | Value priced ([Li et al., 2023](https://ideas.repec.org/a/eee/pacfin/v82y2023ics0927538x23002469.html)); HML redundancy conflicting (Ekaputra & Sutrisno 2016 vs 2020) | Valuation ratios rank second-tier ([Cakici et al., 2023](https://open.icm.edu.pl/items/f88ffcae-dc39-44e1-b48a-602d7612de55/full)) | Positive ALE slope, mid-ranked |
| Profitability | Returns increase with profitability (FF2017) | Priced only among non-Sharia-compliant stocks (Li et al., 2023) | Profitability in EM top 15 (Hanauer & Kalsbach, 2023) | Positive slope; test for a Sharia-status interaction if data allow |
| Investment | Returns decrease with investment (FF2017) | Weak (Ekaputra & Sutrisno, 2016) | Not prominent | Weak or insignificant importance |
| Size | Size premium (FF5) | Size priced (Li et al., 2023); confirm sign from full text | Size among main global drivers (Cakici et al., 2023) | High importance; sign pre-specified from Li et al. |
| Momentum | Momentum literature: positive | **Not priced** (Li et al., 2023) | Dominant in US/Korea ([Goswami & Uddin, 2026](https://link.springer.com/article/10.1007/s10479-025-06717-2); [Kang et al., 2025](https://pure.skku.edu/en/publications/how-well-do-machine-learning-models-in-finance-work/)); 5 of top 20 even in Taiwan ([Bui et al., 2023](https://scholar.nycu.edu.tw/en/publications/momentum-in-machine-learning-evidence-from-the-taiwan-stock-marke/)) | Competing hypotheses: weak/nonlinear (Indonesian evidence) vs threshold effect (ML evidence). This is the most informative test in the thesis |
| Liquidity/turnover | Not in FF5 | Not tested by Li et al. in the notes | Top driver in China ([Leippold et al., 2022](https://www.sfi.ch/en/publications/machine-learning-in-the-chinese-stock-market)); turnover top 3 in EMs | Among top drivers; larger in Indonesia/Vietnam than in Nifty 500 |
| Volatility, 52-week high, short-term reversal | Not in FF5 | Not tested in the notes | Top 3 / top 15 in EMs ([Robeco](https://robeco.com/en-ch/insights/2023/10/using-machine-learning-for-emerging-market-equity-returns)) | High importance, interpreted through limits to arbitrage |

### The EBM option: three paths and a recommendation

The supervisor mentioned EBM only as an *example* of a glass box. Adding it is a choice, not a requirement.

| Path | What it means | Pros | Cons |
|---|---|---|---|
| A. OLS as the only glass box | Keep RF, XGBoost and OLS; frame OLS explicitly as the transparent branch of XAI | No extra compute or scope; already in design; answers the supervisor's conceptual question in Bab 2 | A linear glass box cannot test Rudin's claim that interpretable models can match black boxes on nonlinear structure; the glass-box comparison is weak because OLS has no nonlinearity |
| B. EBM as a bounded benchmark (Indonesia only) | Add `ExplainableBoostingRegressor` to the Indonesian walk-forward loop only; compare out-of-sample R² and compare EBM shape functions with RF/XGBoost ALE curves | Turns the supervisor's question into an empirical result; directly tests Rudin's "no trade-off" claim ([Rudin, 2019](https://ar5iv.labs.arxiv.org/html/1811.10154)); gives convergent validity (EBM shapes vs ALE) and an exact ground truth for checking the XAI pipeline; no verified peer-reviewed EBM study on equity returns exists, so it is a contribution | Slower training per refit ([InterpretML](https://interpret.ml/docs/ebm.html)); vendor accuracy benchmarks are classification datasets, not low-signal returns ([GitHub](https://github.com/interpretml/interpret)); no precedent to compare against; additive terms split credit among correlated features; RQ1/RQ3 wording must change |
| C. EBM as a full third model in all three countries | EBM everywhere, including the India and Vietnam comparisons | Fullest comparison | Triples the added compute; expands Bab 4 substantially; high scope risk for an undergraduate thesis |

**Recommendation: Path B, with Path A as the fallback.** It answers the supervisor's question with evidence instead of definitions. It costs one extra model in one market. It produces the one genuinely novel comparison the literature lacks (glass box vs black box on an emerging-market cross-section). It also keeps the cross-country part manageable. If a quick pilot on one walk-forward refit shows EBM training is too slow for the full Indonesian loop, fall back to Path A. In that case Bab 2 should still explain EBM as an example of the glass-box branch, and Bab 5 should list it as future work. The supervisor has to approve this.

### Updated research questions and objectives

RQ1, RQ4 and RQ5 can stay as drafted. If Path B is adopted, RQ1 gains a bracketed clause. RQ2 and RQ3 need rewording so they match the expanded design.

> **RQ1:** Do Random Forest and XGBoost predict next-month Indonesian excess stock returns better out-of-sample than a linear benchmark [and an interpretable-by-design Explainable Boosting Machine]?
>
> **RQ2:** Which firm characteristics drive the RF and XGBoost predictions, how do their effects behave (direction, shape and interactions), and are they consistent with pre-specified predictions from asset pricing theory and prior Indonesian and emerging-market evidence?
>
> **RQ3:** To what extent do different XAI methods agree on these drivers, and how stable are the drivers across model types, walk-forward refits, random seeds and market regimes, including crisis periods [and do they match the shape functions of an interpretable-by-design model]?

> **Objective 2:** To identify and characterise the key return drivers of RF and XGBoost using mean absolute TreeSHAP values, grouped permutation importance and R²-reduction importance (global importance), ALE plots (effect shape), SHAP interaction values (interactions) and TreeSHAP and LIME local attributions, and to test them against pre-specified theoretical predictions.
>
> **Objective 3:** To measure agreement between XAI methods (Spearman ρ, Kendall τ, top-k feature agreement and sign agreement) and the stability of driver rankings across models, walk-forward refits, random seeds and market regimes [and against EBM shape functions].

## Section-by-section edits to Bab 1

### Background (Latar Belakang)

**Steps 2–3 (limits of linear models; ML as a response).** Replace the Fama & French (2015) and Gu, Kelly & Xiu (2020) citations with 2021+ evidence. Possible claims and sources:
- Nonlinear ML beats linear models across 32 emerging markets ([Hanauer & Kalsbach, 2023](https://ideas.repec.org/a/eee/ememar/v55y2023ics1566014123000274.html)), in China ([Leippold et al., 2022](https://www.sfi.ch/en/publications/machine-learning-in-the-chinese-stock-market)) and in India ([Lalwani & Meshram, 2022](https://ideas.repec.org/a/taf/applec/v54y2022i16p1814-1828.html)).
- Linear factor models explain Indonesian returns incompletely, and momentum is not priced ([Li et al., 2023](https://ideas.repec.org/a/eee/pacfin/v82y2023ics0927538x23002469.html)).

Keep the detailed discussion of FF5 and GKX for Bab 2.

**Step 4 (opacity).** Keep Weber et al. (2024). Add the OJK framing with its limits ([OJK 2025](https://www.ojk.go.id/id/Publikasi/Roadmap-dan-Pedoman/Perbankan/Documents/Tata%20Kelola%20Kecerdasan%20Artifisial%20Perbankan%20Indonesia.pdf)).

**Step 5 (XAI as the bridge).** Replace Demirbaga & Xu with Goswami & Uddin (2026) and Kang, Ryu & Webb (2025). Add one sentence giving the two-branch definition of XAI. This answers the supervisor's conceptual question within Bab 1.

**Step 6–7 (the gap).** Replace the current gap paragraph with this one:

> *Tree ensembles and neural networks outperform linear models in predicting the cross-section of stock returns in large emerging-market panels (Hanauer & Kalsbach, 2023), China (Leippold et al., 2022) and India (Lalwani & Meshram, 2022), and recent studies apply post-hoc XAI to open these models (Goswami & Uddin, 2026; Kang et al., 2025). Indonesian evidence remains narrow. The closest study predicts 5- and 21-day returns for six LQ45 stocks from daily technical indicators, explains them with a single XAI method (SHAP), and finds near-zero or negative out-of-sample R² (Indra et al., 2025). No study has yet applied monthly, firm-characteristic, walk-forward machine learning to the full IDX universe, validated the resulting drivers with multiple complementary XAI methods against Indonesian factor evidence (Li et al., 2023), measured how stable those explanations are across refits and regimes, or tested whether the drivers carry over to India and Vietnam.*

This version is more defensible than the original for three reasons:
- It acknowledges that Indra et al. used SHAP.
- It turns their null result into motivation. Time-series technical prediction on a few large caps is the hardest setting, while cross-sectional ML on a broad universe is where gains appear.
- It adds the stability gap, which the research found no peer-reviewed study filling.

### Objectives and Benefits (Tujuan dan Manfaat)

Replace Objectives 2 and 3 with the wording above, so that each objective maps one-to-one to an RQ and names the same method list.

Make three changes to the benefits:
- **Academic benefit:** name the specific new knowledge: the first multi-method, stability-tested XAI evidence on a full Indonesian cross-section, plus a test of whether the Indonesian "no momentum" finding survives nonlinear modelling.
- **Regulator benefit:** use the hedged wording from D20.
- **Investor benefit:** tie it to the transaction-cost question. Avramov et al. show that ML profits concentrate in hard-to-arbitrage stocks and shrink after costs ([IDEAS](https://ideas.repec.org/a/inm/ormnsc/v69y2023i5p2587-2619.html)), which matters for Indonesian small caps. This also argues for at least a cost-sensitivity analysis, which resolves one of the guide's open items.

### Scope (Ruang Lingkup)

**Models.** List RF, XGBoost and OLS, plus EBM if Path B is adopted. Re-justify leaving out deep learning without GKX. On tabular emerging-market data, tree ensembles perform close to the best: trees earn about 1.0% a month against 1.2% for neural networks in Hanauer & Kalsbach. This is an honest concession that neural networks did slightly better there. Moderately complex models do best with short data histories ([Kang et al., 2025](https://pure.skku.edu/en/publications/how-well-do-machine-learning-models-in-finance-work/)). Trees also allow exact TreeSHAP ([Chen et al., 2023](https://arxiv.org/pdf/2207.07605)).

**XAI methods.** Replace "the six listed" with the core list by purpose, and add one sentence on the convention: "post-hoc methods for black-box models; OLS [and EBM] as glass-box benchmarks; explanations are used to validate and interpret the model, not to make causal claims." The causal caveat is supported by the pitfalls literature ([Molnar et al., 2022](https://eprints.cs.univie.ac.at/7412)).

**Sample period.** State explicitly whether the AFC is a training-period or test-period event (D19).

### Methodology (Metodologi)

**Step 4.** Add "repeat each refit with 5–10 random seeds" so that explanation stability can be measured.

**Step 7.** Rewrite it to follow the five purposes in the design table:
1. The correlation-clustering pre-step.
2. Interventional TreeSHAP as the named estimator.
3. Native importance moved to an appendix.
4. TreeSHAP as the primary local method, with LIME secondary.
5. The agreement metrics named.
6. The theory check pointing to the pre-registered predictions table.

**Optional Step 7b.** Add EBM comparison if Path B is adopted.

**RQ mapping table.** Update it so that RQ2 lists every method that answers it, including SHAP interaction values and LIME.

### Framework (Kerangka Pikir)

**Node 1 (theoretical foundation).** Expand it to "risk-based theory (CAPM, FF5) and mispricing/limits-to-arbitrage explanations". This lets the feedback arrow handle the likely result that liquidity and volatility dominate.

**Validation layer.** Split it into two visible branches, "post-hoc XAI on RF/XGBoost" and "glass-box benchmark (OLS [EBM])". This draws the supervisor's glass-box concept straight into the logic of the thesis.

**RQ labels.** Label RQ2 at the explanation node and RQ3 at the agreement/stability node.

### Research Object (Objek Penelitian)

Keep the survivorship and point-in-time content. Verify Vietnam's market classification before calling it "emerging" (D21). The justification for using index constituents in the comparator markets would be stronger with the evidence that predictability varies with market size and limits to arbitrage across countries ([Cakici et al., 2023](https://open.icm.edu.pl/items/f88ffcae-dc39-44e1-b48a-602d7612de55/full)).

### Additions to the consistency checklist

Add three checks to the guide's checklist:
- The XAI method list *and its purpose grouping* is identical in Scope, Objective 2, Step 7 and the RQ table.
- Every Bab 1 citation is 2021+, with foundational works appearing only in Bab 2.
- The glass-box benchmark (OLS alone, or OLS + EBM) is named the same way in RQ1, Scope, Methodology and the Framework.

## Eight decisions to confirm with the supervisor first

| # | Decision | Options | Recommendation | Why it matters |
|---|---|---|---|---|
| 1 | Glass-box benchmark | A: OLS only. B: + EBM in Indonesia. C: + EBM everywhere | B (fallback A) | Changes RQ1, RQ3, Scope, Methodology and Framework |
| 2 | XAI terminology convention | Umbrella (Barredo Arrieta / Weber) vs Rudin's interpretable/explainable split | Umbrella, acknowledging Rudin | Settles the to-do's conceptual question in one sentence |
| 3 | Final XAI method set | SHAP+LIME only vs expanded core set vs core + optional | Core set (TreeSHAP, grouped PFI, R²-reduction, ALE, SHAP interactions, TreeSHAP local, LIME, agreement/stability); SAGE and H-statistic optional | Answers to-do line 2; fixes D7 |
| 4 | Theory benchmark | FF5 + momentum only vs three-source pre-registered predictions | Three-source table | RQ2's central test; fixes D13 |
| 5 | Crisis coverage | AFC in training + GFC/COVID out of sample vs AFC out of sample (needs a short initial window and enough pre-1997 stocks) | Guarantee at least one crisis out of sample; treat the AFC as out of sample only if early coverage allows | RQ3 "through crisis periods" requires test-window crises (D19) |
| 6 | Scope of the recency rule | Strict (no pre-2021 in Bab 1) vs allow seminal works in Bab 1 | Draft strictly; confirm whether this is a faculty rule | Determines whether GKX/FF2015 can stay in Background (D10) |
| 7 | Working papers and preprints | Exclude vs allow with labels | Allow a few (Demirbaga & Xu, Goulet Coulombe et al., Han et al.), always labelled and never as sole support | Affects Bab 2 coverage and D8 |
| 8 | Transaction costs | In vs out | Include a cost-sensitivity analysis on the long-short results | ML profits concentrate in hard-to-arbitrage stocks ([Avramov et al., 2023](https://ideas.repec.org/a/inm/ormnsc/v69y2023i5p2587-2619.html)) |

## From the Bab 1 discussion to a Bab 2 draft

### Sequenced next steps

| Order | Action | Output for the next milestone |
|---|---|---|
| 1 | Send the supervisor a one-page decision memo covering decisions 1–8, with the D1/D2 corrections and the EBM options table | Written approval or redirection before any redrafting |
| 2 | Write a two-page "Konsep XAI" note: the definition, the two branches, glass-box vs black-box definitions, and why RF/XGBoost need post-hoc XAI. Use the Question 1 and 2 material above | Answers to-do next-steps 1–2; becomes the seed of Bab 2 sections 2.4–2.5 |
| 3 | Revise Bab 1 section by section using the edits above, then run the extended consistency checklist | Revised Bab 1 for discussion |
| 4 | Load the 30 core references into a reference manager; resolve every flagged field in the verification notes | Clean APA 7 bibliography |
| 5 | Run a targeted Garuda/SINTA search for Indonesian XAI or ML asset-pricing studies (search terms: SHAP, XAI, random forest, XGBoost, return saham, BEI) | Confirms or refines the gap statement before Bab 2 states it |
| 6 | Build the prior-research matrix (*penelitian terdahulu*) table: author, market, data, models, XAI methods, findings, gap, using the Question 4 table as the starting point | Core table for Bab 2 |
| 7 | Draft the Bab 2 outline below with section-to-reference mapping and the pre-registered predictions table | Bab 2 outline for discussion |
| 8 | (Optional, after decision 1) Time one EBM and one SHAP-interaction run on a single walk-forward refit | Evidence for Path B vs Path A |

### Proposed Bab 2 structure mapped to references

| Section | Content | Core references |
|---|---|---|
| 2.1 Asset pricing theory | CAPM, FF5, the factor zoo; limits of linearity | Fama & French (2015) [F]; Li et al. (2023) for Indonesia |
| 2.2 Emerging-market return predictability | Structural differences; Indonesian factor evidence; what drives EM returns | Li et al. (2023); Hanauer & Kalsbach (2023); Leippold et al. (2022); Lalwani & Meshram (2022) |
| 2.3 Machine learning in empirical asset pricing | Why trees/NN beat linear models; economic restrictions; interpretable-by-design asset pricing | Gu et al. (2020) [F]; Hanauer & Kalsbach (2023); Avramov et al. (2023); Bryzgalova et al. (2025) |
| 2.4 Random Forest and XGBoost | Algorithms, hyperparameters, why they are black boxes | Barredo Arrieta et al. (2020) [F]; Černevičienė & Kabašinskas (2024). The notes hold no verified record of the original XGBoost method paper; locate and verify it separately |
| 2.5 XAI: concepts and taxonomy | Definitions; glass box vs post hoc; model-specific vs agnostic; Rudin's critique | Barredo Arrieta et al. (2020) [F]; Lipton (2018) [F]; Rudin (2019) [F]; Weber et al. (2024); Černevičienė & Kabašinskas (2024) |
| 2.6 XAI methods and their reliability | SHAP/TreeSHAP, LIME, ALE, PFI; pitfalls and the disagreement problem | Lundberg & Lee (2017) [F]; Lundberg et al. (2020) [F]; Ribeiro et al. (2016) [F]; Apley & Zhu (2020) [F]; Krishna et al. (2024); Hooker et al. (2021); Chen et al. (2023) |
| 2.7 XAI in asset pricing: prior research | Prior-research matrix; synthesis of drivers; positioning | Goswami & Uddin (2026); Kang et al. (2025); Indra et al. (2025); Raissa et al. (2025); Ergenç & Aktaş (2025); Bussmann et al. (2025); Han et al. (2026) [preprint]; Goulet Coulombe et al. (2025) [WP]; Demirbaga & Xu (2024) [WP] |
| 2.8 Regulatory context | OJK guidance on explainability | OJK (2025) |
| 2.9 Research gap, hypotheses and framework | Pre-registered predictions table; hypotheses; framework diagram | All of the above |

## Annotated reference base: 30 core sources in APA 7th

The core base has 30 sources: **9 foundational** (Landasan Teori only) and **21 recent** (2021+). It is weighted toward XAI-in-asset-pricing: Strand 1 is the largest, with 11 entries. Working papers and preprints are marked, and every field the notes could not verify is flagged in bold brackets. No citation appears here that is not in the research notes.

### Strand 1: XAI in asset pricing and stock-return prediction

| # | Reference | Tag | Where to use |
|---|---|---|---|
| 1 | Goswami, B., & Uddin, A. (2026). Significance of predictors: Revisiting stock return predictions using explainable AI. *Annals of Operations Research, 357*(1), 223–257. https://doi.org/10.1007/s10479-025-06717-2 | [RECENT 2021+] | Bab 1 Background as the peer-reviewed XAI-in-asset-pricing example (replaces Demirbaga & Xu). Bab 3 precedent for SHAP vs R²-reduction rank agreement (Kendall τ) |
| 2 | Kang, Y., Ryu, D., & Webb, R. I. (2025). How well do machine learning models in finance work? *Financial Innovation, 11*(1), Article 128. https://doi.org/10.1186/s40854-025-00870-0 | [RECENT 2021+] | Closest multi-method template (PFI, SHAP, LIME, PDP, ICE, ALE) in a short-history Asian market. Bab 1, Bab 3 method justification, Bab 4 comparison of momentum threshold effects |
| 3 | Indra, Supian, S., Sukono, Riaman, Saputra, M. P. A., Azahra, A. S., & Pirdaus, D. I. (2025). Stock return prediction on the LQ45 market index in the Indonesia Stock Exchange using a machine learning algorithm based on technical indicators. *Journal of Risk and Financial Management, 18*(12), Article 714. https://doi.org/10.3390/jrfm18120714 | [RECENT 2021+] | Bab 1 gap paragraph (rewritten as above). Bab 4 benchmark for Indonesian out-of-sample R² near zero. **[Single-name authors written as given]** |
| 4 | Raissa, Z., Supratikno, H., Hulu, E., & Kim, S. S. (2025). Bridging finance and technology: Machine learning-based portfolio construction in the Indonesian market. *International Journal of Management and Sustainability, 14*(3), 964–981. https://doi.org/10.18488/11.v14i3.4426 | [RECENT 2021+] | Bab 2 Indonesian prior research. Shows SHAP has been used only on 33 large caps over 2022–2024. **[SINTA/Scopus indexing unverified]** |
| 5 | Ergenç, C., & Aktaş, R. (2025). Sector-specific financial forecasting with machine learning algorithm and SHAP interaction values. *Financial Internet Quarterly, 21*(1), 42–66. https://doi.org/10.2478/fiqf-2025-0004 | [RECENT 2021+] | Bab 3 emerging-market precedent (Turkey) for SHAP interaction values. Bab 2 prior research |
| 6 | Bussmann, N., Giudici, P., Tanda, A., & Yu, E. P.-Y. (2025). Explainable machine learning to predict the cost of capital. *Frontiers in Artificial Intelligence, 8*, Article 1578190. https://doi.org/10.3389/frai.2025.1578190 | [RECENT 2021+] | Bab 3 evidence that native XGBoost importance and SHAP disagree, which justifies demoting native importance. Includes emerging-market firms |
| 7 | Avramov, D., Cheng, S., & Metzker, L. (2023). Machine learning vs. economic restrictions: Evidence from stock return predictability. *Management Science, 69*(5), 2587–2619. https://doi.org/10.1287/mnsc.2022.4449 | [RECENT 2021+] | Bab 2 theory-consistency (mispricing/limits to arbitrage). Bab 1 Scope justification for a transaction-cost analysis |
| 8 | Bryzgalova, S., Pelger, M., & Zhu, J. (2025). Forest through the trees: Building cross-sections of stock returns. *The Journal of Finance, 80*(5), 2447–2506. https://doi.org/10.1111/jofi.13477 | [RECENT 2021+] | Bab 2.3/2.5 as the interpretable-by-design (glass-box) branch inside top-tier asset pricing; supports the conceptual answer to the supervisor |
| 9 | Goulet Coulombe, P., Rapach, D. E., Montes Schütte, E. C., & Schwenk-Nebbe, S. (2025). *The anatomy of machine learning-based portfolio performance* [Working paper]. SSRN (Abstract 4628462). https://www.edhec.edu/sites/default/files/2026-02/Scientific%20paper.%20ssrn-4628462.pdf | [RECENT 2021+] **[WORKING PAPER; journal status unconfirmed]** | Bab 2 evidence that Shapley contributions change sign over time, which motivates RQ3. Bab 4 discussion |
| 10 | Demirbaga, U., & Xu, Y. (2024). *Empirical asset pricing using explainable artificial intelligence* [Working paper]. SSRN. https://doi.org/10.2139/ssrn.4680571 | [RECENT 2021+] **[WORKING PAPER; posting year 2023 vs 2024 unresolved; reported R² implausible]** | Bab 2 only, for the SHAP+LIME workflow and the finding that drivers differ by model class. Never cite its performance figures; remove from Bab 1 |
| 11 | Han, X., Xiao, Y., Zhang, Z., & Zheng, M. (2026). *Interpretable factor decomposition for decision intelligence in large-scale financial markets: Evidence from China's A-share market* (arXiv:2606.12843) [Preprint]. arXiv. https://arxiv.org/abs/2606.12843 | [RECENT 2021+] **[PREPRINT, not peer-reviewed]** | Bab 2 emerging-market precedent for rolling-window TreeSHAP vs ablation. Bab 4 comparison of turnover/momentum dominance |

### Strand 2: ML asset pricing in emerging markets

| # | Reference | Tag | Where to use |
|---|---|---|---|
| 12 | Hanauer, M. X., & Kalsbach, T. (2023). Machine learning and the cross-section of emerging market stock returns. *Emerging Markets Review, 55*, Article 101022. https://doi.org/10.1016/j.ememar.2023.101022 | [RECENT 2021+] | Bab 1 Background (ML beats linear in EMs), Bab 2.2/2.3, and the predictions table (52-week high, idiosyncratic volatility, turnover). **[Whether Indonesia, India and Vietnam are among the 32 countries is unverified]** |
| 13 | Leippold, M., Wang, Q., & Zhou, W. (2022). Machine learning in the Chinese stock market. *Journal of Financial Economics, 145*(2, Part A), 64–82. https://doi.org/10.1016/j.jfineco.2021.08.017 | [RECENT 2021+] | Bab 1/2 evidence that liquidity dominates in a retail-heavy EM. Basis for the liquidity hypothesis |
| 14 | Lalwani, V., & Meshram, V. V. (2022). The cross-section of Indian stock returns: Evidence using machine learning. *Applied Economics, 54*(16), 1814–1828. https://doi.org/10.1080/00036846.2021.1982132 | [RECENT 2021+] | India comparator precedent (no XAI) in Bab 1/2. Bab 4 cross-country discussion |
| 15 | Li, N., Wei, C., & Zhang, L. (2023). Risk factors in the Indonesian stock market. *Pacific-Basin Finance Journal, 82*, Article 102175. https://doi.org/10.1016/j.pacfin.2023.102175 | [RECENT 2021+] | The Indonesian theory benchmark: Bab 1 Background, Bab 2.2, and the predictions table (momentum not priced; Sharia-status split) |

### Strand 3: XAI concepts and finance-specific reviews

| # | Reference | Tag | Where to use |
|---|---|---|---|
| 16 | Barredo Arrieta, A., Díaz-Rodríguez, N., Del Ser, J., Bennetot, A., Tabik, S., Barbado, A., García, S., Gil-López, S., Molina, D., Benjamins, R., Chatila, R., & Herrera, F. (2020). Explainable artificial intelligence (XAI): Concepts, taxonomies, opportunities and challenges toward responsible AI. *Information Fusion, 58*, 82–115. https://doi.org/10.1016/j.inffus.2019.12.012 | [FOUNDATIONAL – Landasan Teori only] | Bab 2.5 definition of XAI, the transparency levels and the classification of tree ensembles as non-transparent |
| 17 | Lipton, Z. C. (2018). The mythos of model interpretability. *Queue, 16*(3), 31–57. https://doi.org/10.1145/3236386.3241340 | [FOUNDATIONAL – Landasan Teori only] | Bab 2.5 transparency vs post-hoc split; the size caveat for linear models. **[Quotes checked against the arXiv version, not the Queue pages]** |
| 18 | Rudin, C. (2019). Stop explaining black box machine learning models for high stakes decisions and use interpretable models instead. *Nature Machine Intelligence, 1*(5), 206–215. https://doi.org/10.1038/s42256-019-0048-x | [FOUNDATIONAL – Landasan Teori only] | Bab 2.5 dissent and fidelity critique; justification for the glass-box benchmark |
| 19 | Weber, P., Carl, K. V., & Hinz, O. (2024). Applications of explainable artificial intelligence in finance: A systematic review of finance, information systems, and computer science literature. *Management Review Quarterly, 74*(2), 867–907. https://doi.org/10.1007/s11301-023-00320-0 | [RECENT 2021+] | Bab 1 opacity paragraph and the XAI definition (2021+ anchor); Bab 2.5 finance taxonomy. Use Springer's author order |
| 20 | Černevičienė, J., & Kabašinskas, A. (2024). Explainable artificial intelligence (XAI) in finance: A systematic literature review. *Artificial Intelligence Review, 57*, Article 216. https://doi.org/10.1007/s10462-024-10854-8 | [RECENT 2021+] | Bab 1/2 evidence that RF and XGBoost are the most-evaluated black boxes in finance XAI and that SHAP and feature importance dominate |

### Strand 4: XAI methods and their reliability

| # | Reference | Tag | Where to use |
|---|---|---|---|
| 21 | Lundberg, S. M., & Lee, S.-I. (2017). A unified approach to interpreting model predictions. In *Advances in Neural Information Processing Systems 30* (pp. 4765–4774). | [FOUNDATIONAL – Landasan Teori only] | Bab 2.6 definition of SHAP. **[No DOI; NeurIPS proceedings]** |
| 22 | Lundberg, S. M., Erion, G., Chen, H., DeGrave, A., Prutkin, J. M., Nair, B., Katz, R., Himmelfarb, J., Bansal, N., & Lee, S.-I. (2020). From local explanations to global understanding with explainable AI for trees. *Nature Machine Intelligence, 2*(1), 56–67. https://doi.org/10.1038/s42256-019-0138-9 | [FOUNDATIONAL – Landasan Teori only] | Bab 2.6 TreeSHAP and SHAP interaction values |
| 23 | Ribeiro, M. T., Singh, S., & Guestrin, C. (2016). "Why should I trust you?": Explaining the predictions of any classifier. In *Proceedings of the 22nd ACM SIGKDD International Conference on Knowledge Discovery and Data Mining* (pp. 1135–1144). https://doi.org/10.1145/2939672.2939778 | [FOUNDATIONAL – Landasan Teori only] | Bab 2.6 definition of LIME |
| 24 | Apley, D. W., & Zhu, J. (2020). Visualizing the effects of predictor variables in black box supervised learning models. *Journal of the Royal Statistical Society: Series B (Statistical Methodology), 82*(4), 1059–1086. https://doi.org/10.1111/rssb.12377 | [FOUNDATIONAL – Landasan Teori only] | Bab 2.6 definition of ALE and why it beats PDP under correlation |
| 25 | Krishna, S., Han, T., Gu, A., Wu, S., Jabbari, S., & Lakkaraju, H. (2024). The disagreement problem in explainable machine learning: A practitioner's perspective. *Transactions on Machine Learning Research*. https://arxiv.org/abs/2202.01602 | [RECENT 2021+] | Bab 3 justification for triangulation and the agreement metrics; Bab 2.6 disagreement problem. **[No DOI; OpenReview ID jESY2WTZCe]** |
| 26 | Hooker, G., Mentch, L., & Zhou, S. (2021). Unrestricted permutation forces extrapolation: Variable importance requires at least one more model, or there is no free variable importance. *Statistics and Computing, 31*, Article 82. https://doi.org/10.1007/s11222-021-10057-z | [RECENT 2021+] | Bab 3 caveat on PFI/PDP under correlated characteristics; justification for grouped importance and ALE |
| 27 | Chen, H., Covert, I. C., Lundberg, S. M., & Lee, S.-I. (2023). Algorithms to estimate Shapley value feature attributions. *Nature Machine Intelligence, 5*(6), 590–601. https://doi.org/10.1038/s42256-023-00657-x | [RECENT 2021+] | Bab 1 Scope (TreeSHAP exactness, a 2021+ substitute for GKX); Bab 3 choice of interventional vs path-dependent TreeSHAP |

### Strand 5: Asset pricing theory

| # | Reference | Tag | Where to use |
|---|---|---|---|
| 28 | Fama, E. F., & French, K. R. (2015). A five-factor asset pricing model. *Journal of Financial Economics, 116*(1), 1–22. https://doi.org/10.1016/j.jfineco.2014.10.010 | [FOUNDATIONAL – Landasan Teori only] | Bab 2.1 FF5 theory and the classical column of the predictions table. Move out of Bab 1 |
| 29 | Gu, S., Kelly, B., & Xiu, D. (2020). Empirical asset pricing via machine learning. *The Review of Financial Studies, 33*(5), 2223–2273. https://doi.org/10.1093/rfs/hhaa009 | [FOUNDATIONAL – Landasan Teori only] | Bab 2.3 benchmark design (characteristics, R²-reduction importance, out-of-sample R²). Move out of Bab 1 |

### Strand 6: Regulatory context

| # | Reference | Tag | Where to use |
|---|---|---|---|
| 30 | Otoritas Jasa Keuangan. (2025). *Tata kelola kecerdasan artifisial perbankan Indonesia* [Artificial intelligence governance for Indonesian banking]. https://www.ojk.go.id/id/Publikasi/Roadmap-dan-Pedoman/Perbankan/Documents/Tata%20Kelola%20Kecerdasan%20Artifisial%20Perbankan%20Indonesia.pdf | [RECENT 2021+] | Bab 1 regulator benefit and Bab 2.8, worded as non-binding banking guidance. **[Ch. 4 principle list not read; check page-numbered quotes in the PDF]** |

### Reserve list: verified sources to add as Bab 2 grows

These are all in the notes and can extend the base beyond 30, as the supervisor asked for "sebanyak-banyaknya".

**Recent (2021+) sources for any chapter:**
- *Emerging-market and international ML evidence:*
  - Cakici, Fieberg, Metko & Zaremba (2023), *JEDC* 155, 104725: 46 markets ([ICM](https://open.icm.edu.pl/items/f88ffcae-dc39-44e1-b48a-602d7612de55/full))
  - Drobetz & Otto (2021), *J. Asset Management* 22(7), 507–538: rankings shift over time ([Springer](https://link.springer.com/10.1057/s41260-021-00237-x))
  - Fieberg, Metko, Poddig et al. (2023), *OR Spectrum* 45, 289–323: ML adds most value in bear markets ([Springer](https://link.springer.com/10.1007/s00291-022-00693-w))
  - Tobek & Hronec (2021), *J. Financial Markets* 56, 100588 ([IDEAS](https://ideas.repec.org/a/eee/finmar/v56y2021ics1386418120300574.html))
  - Bui, Kong, Lin & Lin (2023), *PBFJ*, Article 102178, Taiwan momentum **[volume unverified]** ([NYCU](https://scholar.nycu.edu.tw/en/publications/momentum-in-machine-learning-evidence-from-the-taiwan-stock-marke/))
  - Ma, Sheng & Wang (2024), *PBFJ* 86, 102473 ([IDEAS](https://ideas.repec.org/a/eee/pacfin/v86y2024ics0927538x24002257.html))
- *Vietnam and India comparators:*
  - Nhon, Do-Thi & Nguyen-Trang (2025), *PLOS ONE* 20(9), e0332154: Vietnam, no XAI ([PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12463195))
  - Ghosh, Datta Chaudhuri, Babaei, Giudici & Raffinetti (2025), *Frontiers in AI* 8, 1668700: BRICS Nifty 50 with SHAP ([Frontiers](https://www.frontiersin.org/journals/artificial-intelligence/articles/10.3389/frai.2025.1668700/full))
- *Other XAI and interpretable asset-pricing work:*
  - Possatto (2022), *Revista Brasileira de Finanças* 20(3): Brazil, Shapley values **[pages/DOI unverified]** ([vLex](https://vlex.com.br/vid/painting-the-black-box-911668114))
  - Kapetanios & Kempf (2022), King's DAFM Working Paper 2022/1 **[WORKING PAPER]** ([KCL](https://www.kcl.ac.uk/business/assets/pdf/dafm-working-papers/2022-papers/interpretable-machine-learning-modelling-for-asset-pricing.pdf))
  - Chen, Pelger & Zhu (2024), *Management Science* 70(2), 714–750 ([IDEAS](https://ideas.repec.org/a/inm/ormnsc/v70y2024i2p714-750.html))
  - Ferrara & Ciano (2024), *ECECSR* 58(4), lower-tier, use only as an example of SHAP/LIME disagreement ([PDF](https://ecocyb.ase.ro/nr2024_4/1_MasimilianoFerrara_TizianaCiano.pdf))
- *XAI concepts:*
  - Ali et al. (2023), *Information Fusion* 99, 101805 ([UGR](https://digibug.ugr.es/handle/10481/84480))
  - Rudin, Chen, Chen, Huang, Semenova & Zhong (2022), *Statistics Surveys* 16, 1–85 ([arXiv](https://arxiv.org/abs/2103.11251))
  - Molnar (2025), *Interpretable Machine Learning* (3rd ed.), a 2025 edition and so RECENT ([book](https://christophm.github.io/interpretable-ml-book/))
  - Molnar et al. (2022), "General pitfalls…", in *xxAI – Beyond Explainable AI*, 39–68 **[editors/volume unverified]** ([Univie](https://eprints.cs.univie.ac.at/7412))
- *XAI method reliability:*
  - Aas, Jullum & Løland (2021), *Artificial Intelligence* 298, 103502 ([NR](https://nr.brage.unit.no/nr-xmlui/handle/11250/3025530?show=full))
  - Visani et al. (2022), *JORS* 73(1), 91–101 ([IDEAS](https://ideas.repec.org/a/taf/tjorxx/v73y2022i1p91-101.html))
  - Yasodhara et al. (2021), CD-MAKE 2021, 293–308 ([arXiv](https://arxiv.org/abs/2110.00086v1))
  - Zhou & Hooker (2021), *ACM TKDD* 15(2) **[article number/DOI unverified]** ([NSF PAR](https://par.nsf.gov/biblio/10298437))
  - Covert, Lundberg & Lee (2021), *JMLR* 22(209), 1–90 ([JMLR](https://JMLR.org/papers/v22/20-1316.html))
  - Donnelly et al. (2023), NeurIPS 36 **[pages unverified]** ([PDF](https://papers.neurips.cc/paper_files/paper/2023/file/1403ab1a427050538ec59c7f570aec8b-Paper-Conference.pdf))
  - Bilodeau et al. (2024), *PNAS* 121(2), e2304406120 **[volume/article inferred]** ([arXiv](https://arxiv.org/abs/2212.11870v3))
  - Black, Leino & Fredrikson (2022), ICLR ([PDF](https://par.nsf.gov//servlets/purl/10348722))
  - Klaise et al. (2021), *JMLR* 22(181), 1–7, Alibi ([JMLR](https://jmlr.org/papers/v22/21-0017.bib))
  - Hwang et al. (2026), arXiv:2601.12654 **[PREPRINT]** ([arXiv](https://arxiv.org/html/2601.12654))
- *Regulation:*
  - OJK, AFTECH, AFSI, AFPI & ALUDI (2023), AI code of ethics for fintech ([OJK](https://ojk.go.id/id/berita-dan-kegiatan/siaran-pers/Pages/OJK-Bersama-Asosiasi-Fintech-Luncurkan-Panduan-Kode-Etik-Kecerdasan-Buatan-(Artificial-Intelligence)-di-Industri-Teknologi.aspx))
  - Regulation (EU) 2024/1689, the AI Act ([EUR-Lex](https://eur-lex.europa.eu/eli/2024/1689/oj))

**Foundational, Landasan Teori only:**
- *XAI concepts:* Doshi-Velez & Kim (2017); Guidotti et al. (2018); Murdoch et al. (2019); Adadi & Berrada (2018)
- *EBM and InterpretML (cite these if Path B is adopted):* Lou, Caruana, Gehrke & Hooker (2013), KDD, 623–631; Nori, Jenkins, Koch & Caruana (2019), arXiv:1909.09223 **[preprint]**
- *Tree models and their importance measures:* Breiman (2001), *Machine Learning* 45; Strobl et al. (2007), *BMC Bioinformatics* 8, 25
- *Effect and interaction methods:* Friedman (2001), *Annals of Statistics* 29(5); Goldstein et al. (2015), *JCGS* 24(1); Friedman & Popescu (2008), *AOAS* 2(3) **[pages unverified]**; Covert et al. (2020), SAGE, NeurIPS 33
- *Asset pricing:* Fama & French (2017), *JFE* 123(3); Rouwenhorst (1999), *JF* 54(4); Kelly, Pruitt & Su (2019), *JFE* 134(3)

**Note on excluded pre-2021 empirical sources.** The notes also verify several pre-2021 *empirical* studies:
- Ekaputra & Sutrisno (2016, 2020) on FF5 in Indonesia
- Adela & Husodo (2020)
- Hanauer & Lauterbach (2019)
- Kusnadi & Hameed (2002)
- Maroney, Naka & Wansi (2004) and Bai, Green & Leger (2012) on the AFC
- Bekaert & Harvey (1997, 2002)
- Chui, Titman & Wei (2010)
- The 2020 method critiques by Kumar et al. and Slack et al.

These are neither recent nor clearly foundational, so they stay out of the main list. Under the recency rule they may appear only in Landasan Teori, and only if the supervisor accepts them as foundational context. Li et al. (2023) and Chen et al. (2023) are the 2021+ replacements for their main points.

**Do not cite** until details are verified:
- The Telkom University logistic-regression "Stock Return Prediction Model in Indonesia" (no authors, year or DOI)
- The 2024 *Humanities & Social Sciences Communications* Vietnam LSTM study (authors and DOI not visible)
- The Telkom student project on cross-sectional ML for LQ45 (not peer-reviewed)

## Verification notes

**Conflicts inside the research notes:**
- **Goswami & Uddin.** One note dated the paper 2025 with unverified volume and pages. Two others verified **2026, 357(1), 223–257** via NJIT and Springer; this report uses the 2026 citation. One note could read only the abstract, while another reports model and sample details and the Kendall τ of 0.43–0.55 from the Springer page. Check those specifics against the full text before quoting numbers.
- **GKX importance measure.** One note describes it as a leave-one-out *refit*; another as the drop in R² when a predictor is *set to zero*. Check the paper itself before writing Bab 3, because Hooker et al.'s argument for refit-based importance applies only to the refit version.
- **Demirbaga & Xu.** The year is 2023 in one note and 2024 (Durham version of 23 April 2024) in another. Confirm the SSRN posting date.
- **Weber, Carl & Hinz.** The SAFE Frankfurt listing orders the authors differently; use Springer's order (Weber, Carl, Hinz).
- **Lundberg et al. (2020).** One note lacked the full author list; another verified it on the Nature page, and this report uses that list.

**Limits on the regulatory sources:**
- **OJK date conflict.** Kontan says the 2025 OJK guide was issued on "29 February 2025", a date that does not exist. Cite the 29 April 2025 launch from OJK's own press release ([OJK](https://ojk.go.id/id/berita-dan-kegiatan/siaran-pers/Pages/Peluncuran-Tata-Kelola-Kecerdasan-Artifisial-Perbankan-Indonesia.aspx)).
- **EU AI Act dates.** The application dates on artificialintelligenceact.eu (December 2027 / August 2028) were not checked against EUR-Lex. The thesis needs only the Annex III scope point, which avoids the issue.

**Limits on the coverage of the literature:**
- **Indonesian journals.** Indonesian SINTA/Garuda journals were not searched systematically, so the "no Indonesian multi-method XAI study" gap is strong but not exhaustive.
- **Hanauer & Kalsbach.** Their country list was not confirmed, so it is unknown whether Indonesia, India or Vietnam are among the 32 countries. Vietnam's index classification was also not verified.
- **AFC and recessions.** No verified ML study covers the 1997–98 AFC. The only evidence that ML performs worse in recessions is a US preprint ([Wang, Fu & Fan, 2023](https://arxiv.org/abs/2304.09937)), and it conflicts with Fieberg et al.'s finding that ML adds most value in bear markets. The thesis should treat crisis performance as an open empirical question.
- **Missing method papers.** The notes contain no verified record of the original XGBoost method paper or an independent peer-reviewed EBM benchmark. Locate and verify both separately.
- **Unchecked guide claim.** The guide's claim that Gu, Kelly & Xiu measure out-of-sample R² against a zero forecast was not checked in the notes.

## Conclusion

The to-do's conceptual questions turn out to be design questions in disguise. Once glass-box models are recognised as one branch of XAI and RF/XGBoost as black boxes, the thesis no longer has to choose between "glass box" and "SHAP and LIME". It can use both branches. A transparent benchmark (OLS, and optionally EBM) runs alongside a triangulated set of post-hoc methods, and the comparison between the two branches becomes evidence rather than definition. This is the strongest available answer to Rudin's challenge, and no verified study has yet given it for an emerging-market cross-section.

The larger implication is about what "theory-consistent" can mean in Indonesia. The local factor evidence says momentum is not priced, and the emerging-market ML evidence says liquidity, turnover and volatility dominate. The most valuable result the thesis can produce may therefore be a well-documented *mismatch* with FF5, explained through limits to arbitrage. Pre-registering the predictions, and measuring how stable the explanations are across refits and crises, is what turns such a mismatch from an awkward finding into the thesis's main contribution.
