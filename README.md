# The Price of Control

## Acquisition Premiums and Market Reactions in Private Equity versus Strategic Acquisitions

This repository contains the supporting materials for the thesis *The Price of Control: Acquisition Premiums and Market Reactions in Private Equity versus Strategic Acquisitions*. The thesis examines whether private equity acquirers and strategic acquirers differ systematically in acquisition pricing, announcement market reactions, and predicted value creation outcomes.

The empirical analysis is based on a global sample of completed mergers and acquisitions transactions announced between 2010 and 2022. The study combines descriptive statistics, multivariate regression analysis, event study methodology, propensity score matching, and regression based counterfactual prediction.

## Research Questions

The thesis addresses three main research questions:

1. Do private equity acquirers pay lower acquisition premiums than strategic buyers after controlling for observable deal and target characteristics?

2. Does the stock market react differently to acquisitions announced by listed private equity sponsors and strategic acquirers?

3. Holding observable deal and target characteristics constant, how would predicted outcomes differ if the same transaction had been completed by a different type of acquirer?

## Project Summary

Private equity and strategic acquirers operate in the same market for corporate control, but they are guided by different economic incentives. Strategic acquirers typically pursue operational integration, long term ownership, and synergy realisation. Private equity acquirers, by contrast, are guided by return discipline, operational improvement, leverage capacity, and eventual exit.

These differences generate clear theoretical predictions. Strategic acquirers may be willing to pay higher acquisition premiums because they can justify the price through expected synergies. Private equity acquirers, lacking the same operating synergies and constrained by required investment returns, should exhibit greater pricing discipline. The thesis tests whether these theoretical differences are visible in actual transaction data and whether they are reflected in acquirer announcement returns.

## Data

The main analytical dataset used in the thesis is:

    Augmented_Analytical_Dataset.xlsx

The dataset contains 5,353 completed transactions announced between 2010 and 2022. It includes deal identifiers, announcement dates, target and acquirer information, acquirer type classification, acquisition premiums, deal values, payment method indicators, cross border indicators, target financial controls, valuation multiples, and cumulative abnormal returns where available.

Some underlying data sources may be subject to licensing restrictions. These include commercial databases such as LSEG SDC Platinum, WRDS, CRSP, Datastream, Compustat, Capital IQ, and Worldscope. Users are responsible for ensuring that they have the appropriate permissions before using or redistributing any restricted data.

## Key Variables

| Variable | Description |
|---|---|
| PE_Dummy | Indicator equal to one if the acquirer is classified as a private equity firm or financial sponsor |
| Listed_PE_Dummy | Indicator equal to one if the private equity sponsor is publicly listed |
| Premium_4W | Acquisition premium based on the target share price four weeks before announcement |
| Premium_1W | Acquisition premium based on the target share price one week before announcement |
| Premium_1D | Acquisition premium based on the target share price one day before announcement |
| Deal_Value_USDmn | Transaction value in USD millions |
| Log_Deal_Value | Natural logarithm of deal value |
| Log_Target_Sales | Natural logarithm of target net sales |
| EV_EBITDA | Enterprise value to EBITDA multiple |
| EV_Sales | Enterprise value to sales multiple |
| Cash_Dummy | Indicator equal to one for all cash transactions |
| Cross_Border_Dummy | Indicator equal to one for cross border transactions |
| Unsolicited_Dummy | Indicator equal to one for unsolicited or hostile transactions |
| CAR | Acquirer cumulative abnormal return around the announcement window |

## Methodology

The empirical analysis is organised into five main components.

### 1. Descriptive Statistics

The thesis first compares private equity and strategic acquisitions using summary statistics. These include acquisition premiums, deal value, target characteristics, payment method, cross border status, valuation multiples, and announcement returns.

### 2. Acquisition Premium Regressions

The main regression model estimates the relationship between acquirer type and acquisition premium:

    Premium_i = alpha + beta PE_i + gamma X_i + Industry FE + Year FE + epsilon_i

where Premium_i is the acquisition premium, PE_i is the private equity acquirer indicator, and X_i is a vector of observable deal and target controls.

The preferred specification includes:

| Control | Purpose |
|---|---|
| Log deal value | Controls for transaction size |
| Log target sales | Controls for target size |
| EV to EBITDA | Controls for target valuation and profitability profile |
| EV to sales | Controls for target valuation and growth profile |
| Cash dummy | Controls for method of payment |
| Cross border dummy | Controls for international transaction effects |
| Unsolicited dummy | Controls for hostile or unsolicited deal structure |
| Industry fixed effects | Controls for sector specific differences |
| Year fixed effects | Controls for market cycle effects |

### 3. Robustness Checks

The thesis tests whether the main results are robust to alternative specifications, including:

| Robustness Check | Purpose |
|---|---|
| Alternative premium windows | Tests whether results depend on the four week premium measure |
| Alternative sample definitions | Tests sensitivity to sample construction |
| Exclusion of non corporate acquirers | Tests whether results are driven by ambiguous strategic acquirer classifications |
| Subsample analysis by time period | Tests whether effects differ across market environments |
| Subsample analysis by deal size | Tests whether the premium discount is stronger in larger transactions |
| Subsample analysis by payment method | Tests whether results differ between cash and non cash transactions |

### 4. Event Study Analysis

The event study examines acquirer announcement returns around the transaction announcement date. Cumulative abnormal returns are calculated over a short event window using a market model benchmark.

The event study distinguishes between:

| Group | Description |
|---|---|
| Strategic acquirers | Publicly listed corporate acquirers with observable stock returns |
| Listed private equity sponsors | Publicly listed private equity parent companies such as Blackstone, Apollo, KKR, and Carlyle |

Because most private equity funds are not publicly listed, the private equity event study results apply only to listed sponsors and should not be interpreted as representative of the entire private equity industry.

### 5. Propensity Score Matching and Counterfactual Prediction

The counterfactual analysis uses propensity score matching to pair private equity transactions with comparable strategic acquisitions. The first stage estimates the probability that a transaction is completed by a private equity acquirer, conditional on observable characteristics.

The thesis also uses regression based counterfactual prediction to estimate how acquisition premiums and announcement returns would differ under an alternative acquirer type while holding observable deal and target characteristics constant.

## Main Findings

The main findings of the thesis are as follows:

1. Raw descriptive statistics do not show a private equity premium discount. In unconditional averages, private equity transactions display slightly higher premiums than strategic acquisitions.

2. After controlling for observable deal and target characteristics, private equity acquirers pay significantly lower acquisition premiums than strategic buyers.

3. The preferred regression specification indicates a private equity premium discount of approximately five percentage points.

4. Robustness checks using alternative premium windows and alternative sample definitions support the main premium result.

5. Listed private equity sponsors show more favourable average announcement returns than strategic acquirers, although the small listed private equity sample limits formal inference.

6. Higher acquisition premiums are associated with less favourable acquirer announcement returns, consistent with market concerns about overpayment.

7. Propensity score matching indicates that private equity transactions are associated with lower premiums than comparable strategic transactions.

8. Regression based counterfactual prediction suggests that acquirer type is economically relevant in explaining acquisition outcomes.


## Interpretation and Limitations

The analysis should be interpreted with appropriate caution. The results provide evidence of systematic patterns in the data and are consistent with the theoretical prediction that private equity acquirers exhibit greater pricing discipline than strategic acquirers. However, the study is observational and cannot achieve the same level of causal credibility as a randomised experiment.

The main limitations are:

| Limitation | Explanation |
|---|---|
| Observable characteristics only | Matching and regression methods can control only for variables available in the data |
| Unobservable deal factors | Management quality, auction dynamics, bidder private information, and expected synergies cannot be fully captured |
| Listed sponsor restriction | Private equity CAR results apply only to publicly listed sponsors |
| Database coverage | Commercial M&A databases may not include abandoned or privately negotiated transactions |
| Event study horizon | Announcement returns capture short term market reactions, not long term operating performance |

## Academic Contribution

The thesis contributes to the literature by integrating three dimensions of the private equity versus strategic acquirer comparison within a single empirical framework:

1. Acquisition premiums
2. Announcement market reactions
3. Counterfactual value creation estimates

By combining regression analysis, event study methodology, propensity score matching, and case study evidence, the thesis provides a more complete view of how acquirer type shapes acquisition behaviour and market outcomes.

## Suggested Citation

If you use this repository or refer to the thesis, please cite it as follows:

    [Nava], [Brunilde Vittoria]. (2026). The Price of Control: Acquisition Premiums and Market Reactions in Private Equity versus Strategic Acquisitions. [Bocconi Commercial University].
   

## License

This repository is licensed under MIT license. For details see LICENSE.