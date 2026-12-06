# Thesis: Explainable AI for Machine Learning Asset Pricing on the IDX

**Working title:** *Explainable AI for Machine Learning Asset Pricing in an Emerging Market: Evidence from the Indonesia Stock Exchange*
**Author:** Aksa, Business Analytics, BINUS University (skripsi)

> This thesis tests whether machine learning can predict Indonesian stock returns, and whether explainable AI can reliably show why.

## Research questions (approved 21 Oct 2026)

| RQ | Question (short) | Code |
|---|---|---|
| RQ1 | Do tree ensembles and NN1–NN3 beat OLS, Elastic Net and EBM out of sample? | `src/thesis/models`, `src/thesis/evaluation` |
| RQ2 | Which characteristics drive predictions, and do they match the pre-registered theory-check table? | `src/thesis/xai`, `src/thesis/evaluation` |
| RQ3 | Do XAI methods agree, and are drivers stable across models, refits, seeds and regimes? | `src/thesis/xai`, `src/thesis/regimes` |
| RQ4 | Do results differ for large/liquid vs small/illiquid, and Sharia vs non-Sharia stocks? | `src/thesis/evaluation` |
| RQ5 | Do prediction-sorted long-short portfolios earn Sharpe ratios and alpha against six factor models? | `src/thesis/portfolios` |

Full design: [`docs/design/thesis_design_confirmed_2026-10-21.md`](docs/design/thesis_design_confirmed_2026-10-21.md).

## Repository layout

```
docs/
  design/            confirmed design (21 Oct) and session handovers (14, 21 Oct)
  research/          source list, fact-check, three-way scan, Indonesian lit-review, search log (6 Dec)
  preregistration/   pre-registration pack (DRAFT, not frozen)
manuscript/
  bab1/              Bab 1 draft (Indonesian) and Kerangka Pikir SVGs
data/                raw / interim / processed. NOT COMMITTED (licensed LSEG data)
src/thesis/          data, features, models, xai, regimes, portfolios, evaluation
notebooks/           exploration and pilot runs
scripts/             command-line entry points
results/             tables and figures (large model outputs are git-ignored)
tests/
```

## Status (6 Dec 2026)

- [x] Design confirmed (21 Oct)
- [x] Sources fact-checked; Indonesian lit-review and search log (6 Dec)
- [ ] Padding check on the Datastream data; fix the training start
- [ ] Freeze the pre-registration (resolve every `[CONFIRM]`, date it, store a copy that cannot be silently edited) **before any model is fitted on the test period**
- [ ] Supervisor decision memo
- [ ] Bab 1 sync with the final design
- [ ] Data pipeline and one-refit pilot timing

## Rules for this repo

- **Never commit data.** LSEG/Refinitiv Datastream and Worldscope data are licensed. `data/` contents and spreadsheet/parquet files are git-ignored.
- **Pre-registration first.** Commit the frozen pre-registration before any test-period run; the commit timestamp is part of the record. Log later changes in its Part H.
- **Thesis text** is in Indonesian with English technical terms; planning material is in English. References are APA 7.

## Setup

```bash
python -m venv .venv
.venv\Scripts\activate        # Windows (macOS/Linux: source .venv/bin/activate)
pip install -r requirements.txt
```

## AI assistance

Literature search, source verification, planning documents and this scaffold were prepared with AI assistance (Claude). Disclose this according to BINUS's AI-use policy.
