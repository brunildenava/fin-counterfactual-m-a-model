# The Price of Control

**Acquisition Premiums and Market Reactions in Private Equity versus Strategic Acquisitions**

An empirical study of whether *who buys* a company systematically changes *what is paid* for it and *how the market reacts* — comparing private equity (financial) acquirers with strategic (corporate) acquirers across a global sample of M&A transactions from 2010 to 2022.

---

## Overview

When a company is sold, two very different buyers may sit across the table: a **strategic acquirer**, buying to hold and integrate, and a **private equity sponsor**, buying to improve and eventually exit. Their incentives differ, so their behaviour should too. This thesis tests that intuition on a large sample and then goes one step further, asking a counterfactual question that the literature rarely addresses directly: *for a given deal, how would the outcome have differed had the other type of buyer executed it?*

The analysis is built around three research questions:

1. **Premiums** — Do private equity acquirers systematically pay lower acquisition premiums than strategic buyers, and what deal and target characteristics drive the size of that gap?
2. **Market reactions** — Does the market react differently to PE versus strategic announcements, and does it penalise *strategic* overpayment more harshly than *financial* overpayment?
3. **Counterfactual value creation** — Holding observable characteristics constant, can a credible counterfactual estimate what value-creation outcomes would have been under the alternative acquirer type?

Methodologically, the thesis combines large-sample econometrics (premium regressions, an event study, propensity score matching, and regression-based counterfactual prediction) with six illustrative case studies drawn from the hospitality, technology, pharmaceutical, and consumer sectors across North America and Europe.

---

## Key Findings

| Question | Result | Strength of evidence |
|---|---|---|
| **Premium discount** | Raw premiums are marginally *higher* for PE (39.5% vs 37.7%). Once target characteristics are controlled for, a PE discount of **≈ −5.3 pp** emerges (p < 0.01). | Robust |
| **Matched estimate** | Propensity-score matching (603 pairs) puts the discount at **≈ −7 pp** (p ≈ 0.004). | Robust |
| **Comparison-group robustness** | Excluding non-corporate acquirers (investor groups, creditors, etc.) leaves the discount intact and slightly larger, **≈ −6.6 pp** (p < 0.01). | Robust |
| **Heterogeneity** | The discount concentrates in *larger* (≈ −7.7 pp) and *cash-financed* (≈ −5.8 pp) deals — the classic leveraged-buyout profile. | Shown |
| **Announcement returns** | Listed PE sponsors earn more favourable average CARs; higher premiums are associated with lower acquirer CARs. | Directional |
| **Overpayment interaction** | The premium–CAR relationship appears weaker for PE than for strategic buyers, but the interaction is not statistically significant. | Suggestive |
| **Counterfactual** | The typical PE deal would have carried a **5–7 pp higher** premium under a strategic buyer; the implied effect on returns is positive but imprecise. | Indicative |

---

## Repository Structure

```text
the-price-of-control/
├── README.md
├── thesis/
│   └── The_Price_of_Control.pdf          # full thesis (9 chapters, Appendices A–F)
├── data/
│   ├── Augmented_Analytical_Dataset.xlsx  # analytical sample + data dictionary sheet
│   └── README.md                          # data notes & licensing
├── code/
│   ├── 01_data_construction.*             # merge SDC + WRDS, build variables
│   ├── 02_descriptives.*                  # Tables 1–2
│   ├── 03_premium_regressions.*           # Tables 3, 3B + Appendix B
│   ├── 04_event_study.*                   # CAARs, Figure 1, Tables 4–5
│   ├── 05_propensity_matching.*           # Tables 6–7, Appendix D
│   └── 06_counterfactual.*                # Table 8, regression-based prediction
├── figures/
│   └── caar_announcement.png              # cumulative abnormal return trajectory
└── results/
    └── tables/                            # exported regression/matching output
```

> The `code/` layout above reflects the analytical pipeline described in the thesis; adapt filenames to your own scripts.

---

## Data

| Source | Role |
|---|---|
| **Refinitiv / LSEG SDC Platinum** | Primary deal-level data: deal value, dates, acquirer/target identity and nationality, payment method, premiums, acquisition technique. |
| **Capital IQ** | Verification of the private equity / financial-sponsor classification and supplementary deal characteristics. |
| **WRDS Event Study** | Daily abnormal returns and cumulative abnormal returns (market model, CRSP value-weighted benchmark). |

**Sample:** 5,353 completed transactions (Jan 2010 – Dec 2022) — 1,493 private equity and 3,860 strategic acquirers.

The three samples used in the event-study analysis are strictly nested: a **692-event** WRDS extract with complete five-day returns ⊃ the **685-deal** merged CAR sample (30 PE + 655 strategic) ⊃ the **629-deal** regression sample (27 PE + 602 strategic).

### The Augmented Analytical Dataset

`data/Augmented_Analytical_Dataset.xlsx` provides one row per deal with all variables used in the analysis — including the constructed controls (Log Target Sales, EV/EBITDA, EV/Sales, the Unsolicited/hostile dummy, and a non-corporate-acquirer flag) — plus a **Data Dictionary** sheet defining every field and its source.

### Data availability

SDC Platinum, Capital IQ, and WRDS are **licensed, proprietary databases**. The raw vendor data cannot be redistributed. The augmented dataset shares only the derived analytical variables required to follow the results; full reproduction of every figure requires your own institutional access to these providers. Please confirm you are permitted to share any derived extract under your data licences before publishing this repository.

---

## Methodology

- **Acquisition premium** — defined relative to the target price four weeks before announcement; premiums winsorised at the 1st/99th percentiles.
- **Premium regressions** — OLS on the PE dummy plus deal- and target-level controls, with industry and year fixed effects and standard errors clustered by target industry. Controls are added in stages to show how the coefficient evolves once like is compared with like.
- **Event study** — market model estimated over 250 trading days ending 30 days before announcement; cumulative abnormal returns measured over the (−2, +2) window, with (−1, +1)/(−5, +5) and a Fama–French three-factor benchmark as robustness checks.
- **Propensity score matching** — first-stage logit (n = 1,757; pseudo-R² = 0.053); 1:1 nearest-neighbour matching without replacement, 0.05 caliper, yielding 603 matched pairs.
- **Counterfactual prediction** — the estimated premium and CAR models generate deal-by-deal predictions under the alternative acquirer type.
- **Case studies** — six named transactions analysed within the same conceptual framework as the large-sample evidence.

---

## Reproducing the Analysis

```bash
# 1. Clone
git clone https://github.com/<your-username>/the-price-of-control.git
cd the-price-of-control

# 2. (If using Python) set up an environment
pip install -r requirements.txt

# 3. Run the pipeline in order
#    Steps 01–06 in code/ rebuild the tables, figure, and matching output.
```

Because the raw inputs are proprietary, the scripts assume you supply SDC/WRDS exports in `data/raw/`. The included `Augmented_Analytical_Dataset.xlsx` reproduces the regression and matching results directly.

---

## Citation

```bibtex
@mastersthesis{priceofcontrol2026,
  title  = {The Price of Control: Acquisition Premiums and Market Reactions
            in Private Equity versus Strategic Acquisitions},
  author = {[Author Name]},
  school = {Bocconi University},
  year   = {2026}
}
```

---

## Author & Acknowledgements

- **Author:** [Author Name]
- **Institution:** Bocconi University
- **Supervisor:** [Supervisor Name]

Data accessed via Refinitiv/LSEG SDC Platinum, S&P Capital IQ, and WRDS.

## License

- **Code:** released under the MIT License (see `LICENSE`).
- **Thesis text and figures:** © [Author Name], all rights reserved.
- **Vendor data:** subject to the respective SDC Platinum, Capital IQ, and WRDS licence terms; not redistributed here.