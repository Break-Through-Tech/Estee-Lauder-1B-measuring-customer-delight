# Measuring Customer Delight: Evaluating a Digital Fragrance Advisor Rollout for Estée Lauder Companies

**Break Through Tech AI Studio | Fall 2026**  
**Host Company:** Estée Lauder Companies  
**Challenge:** Measuring Customer Delight  
**Technical Focus:** Causal Inference | Difference-in-Differences | Business Impact Analysis

> **Important:** This project uses fully simulated market-level data. It does not use real Estée Lauder Companies customer, transaction, or financial data, and the results should not be interpreted as actual company performance.

---

## Team Members

| Name | GitHub Handle | Contribution |
|---|---|---|
| Yee Kit Chan | [@yeekitc](https://github.com/yeekitc) | Pre-launch regression, U.S.-Canada pre-trend diagnostics, model validation, and sensitivity analysis |
| Gaurvendra Pratap Singh Pundhir | [@gaurvsingh095](https://github.com/gaurvsingh095) | Naive before/after analysis, manual Difference-in-Differences, estimate tracking, regression DiD, anticipation/marketing analysis, and results interpretation |
| Anusha Tiwari | [@anushatiwari](https://github.com/anushatiwari) | Naive-vs-DiD comparison, business recommendation framing, presentation structure, and results communication |
| Atosi Chowdhury | [@atosic04](https://github.com/atosic04) | Control-market evaluation, error-metric analysis, counterfactual selection, and supporting exploratory analysis |

The team collaborated on final interpretation, quality assurance, presentation development, and stakeholder recommendations.

---

## Project Highlights

- Built a **Difference-in-Differences causal inference framework** to evaluate whether a simulated U.S. rollout of a digital fragrance advisor was associated with increased **revenue per session (RPS)**.
- Evaluated six potential comparison markets and selected **Canada** as the primary counterfactual based on pre-launch similarity, including a **0.860 correlation with U.S. RPS**.
- Progressed from a naive **+$0.342/session** before-and-after estimate to a fully adjusted estimate of approximately **+$0.209/session**, or **+7.81% relative to the U.S. pre-launch mean**.
- Estimated a **95% HC3 confidence interval of approximately $0.144-$0.275 per session** for the fully adjusted specification.
- Translated the estimate into an illustrative business scenario of roughly **$4.60M in annualized incremental revenue**, while explicitly accounting for uncertainty, costs, and the limitations of observational data.

---

## Setup and Installation

### Repository Structure

```text
Estee-Lauder-1B-measuring-customer-delight/
├── data/           # Simulated market-week dataset and data dictionary
├── figures/        # EDA, DiD, regression, sensitivity, and business-impact figures
├── notebooks/      # Exploratory, causal-inference, and business-impact notebooks
├── results/        # Saved estimates and model-result summaries
├── src/            # Reusable analysis and visualization functions
├── requirements.txt
├── Challenge-Project-Overview.md
└── README.md
```

### 1. Clone the repository

```bash
git clone https://github.com/Break-Through-Tech/Estee-Lauder-1B-measuring-customer-delight.git
cd Estee-Lauder-1B-measuring-customer-delight
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it on macOS/Linux:

```bash
source .venv/bin/activate
```

Activate it on Windows:

```bash
.venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

Core dependencies include:

- `pandas`
- `numpy`
- `matplotlib`
- `statsmodels`
- `jupyter`

### 4. Access the dataset

The simulated dataset is included in the repository:

```text
data/market_week_data.csv
```

The corresponding schema and field definitions are available in:

```text
data/DATA_DICTIONARY.md
```

No external credentials or proprietary data are required.

### 5. Launch Jupyter

```bash
jupyter lab
```

Recommended starting points:

```text
notebooks/eda_final.ipynb
notebooks/simple_did/
notebooks/regression_did/regression_did_hc3_and_anticipation.ipynb
notebooks/business_impact/41_business_impact.ipynb
```

---

## Project Overview

This project was completed through the **Break Through Tech AI Studio**, an experiential learning program in which student teams work with industry partners on applied technical challenges.

Our challenge was developed with **Estée Lauder Companies** and centered on a simulated rollout inspired by a digital fragrance-advisor experience.

### Business Question

> Did the availability of the digital fragrance advisor in the U.S. increase revenue per session, or could the observed increase be explained by other factors occurring around the launch?

A simple before-and-after comparison cannot answer this question reliably because revenue can also change because of:

- existing market trends,
- seasonality,
- paid media,
- promotions,
- changing visitor composition,
- or other events occurring around the launch.

Our goal was therefore not simply to determine whether U.S. revenue increased. It was to estimate a credible **counterfactual**:

> What would U.S. revenue per session likely have looked like if the feature had not launched?

We approached this as a **causal-inference problem** using Difference-in-Differences rather than as a traditional predictive machine-learning task.

### Business Relevance

For a company evaluating a digital customer experience, confusing correlation with causation can lead to costly expansion decisions.

A credible estimate can help stakeholders decide whether to:

1. expand the feature,
2. redesign or continue testing it, or
3. stop investment if incremental value does not justify the cost.

The project therefore combines statistical analysis with business decision-making and financial interpretation.

---

## Data Exploration

### Dataset

The project uses a **fully simulated market-week e-commerce panel** created specifically for the AI Studio challenge.

| Property | Value |
|---|---|
| Format | CSV |
| Observations | 728 |
| Columns | 16 |
| Markets | 7 |
| Weeks per market | 104 |
| Study period | January 2025 - December 2026 |
| Pilot market | United States |
| Feature launch | April 6, 2026 |
| Primary outcome | `revenue_per_session` |
| Missing values | None |

The seven markets are:

- Australia
- Canada
- France
- Germany
- Japan
- United Kingdom
- United States

Each row represents **one market during one week**.

### Key Variables

Business outcomes include:

- `sessions`
- `fragrance_orders`
- `fragrance_revenue`
- `conversion_rate`
- `average_order_value`
- `revenue_per_session`

Context variables include:

- `paid_media_index`
- `promo_intensity`
- `new_visitor_share`

Treatment indicators include:

- `pilot_market`
- `post_launch`
- `digital_feature_available`

### Preprocessing and Assumptions

We:

- parsed weekly dates and verified panel structure,
- separated pre- and post-launch observations,
- distinguished the pilot market from untreated markets,
- evaluated candidate comparison markets using **pre-launch data only**,
- checked trends and market similarity before estimating treatment effects,
- inspected marketing and promotional activity around launch,
- and treated RPS as the primary business outcome.

The dataset intentionally includes realistic complications such as **non-random control selection, anticipation behavior, overlapping marketing activity, and market-specific trends**.

### Exploratory Finding 1: Market Trends

![Revenue per session across markets](figures/eda/rps_all_markets.png)

**Interpretation:** Revenue per session changes over time even in markets where the feature never launched. This demonstrates why attributing the entire U.S. post-launch increase to the feature would be inappropriate.

### Exploratory Finding 2: U.S. vs. Canada

![Weekly U.S. and Canada revenue per session](figures/regression_did/m4_weekly_rps_us_canada.png)

**Interpretation:** Canada most closely tracked U.S. pre-launch performance among the candidate control markets and therefore offered the most credible available approximation of the U.S. counterfactual.

Pre-launch RPS correlation with the U.S.:

| Market | Correlation with U.S. |
|---|---:|
| **Canada** | **0.860** |
| United Kingdom | 0.637 |
| Germany | 0.632 |
| Japan | 0.555 |
| France | 0.550 |

Canada was not assumed to have the same revenue level as the United States. Difference-in-Differences instead relies on the stronger and more relevant assumption that the untreated **trends** are sufficiently comparable.

---

## Model Development and Causal-Inference Approach

### Why Difference-in-Differences?

The feature launched in the United States but not in the other markets. A randomized experiment was therefore unavailable.

Difference-in-Differences (DiD) estimates treatment impact by comparing:

1. the U.S. change before vs. after launch, with
2. the change experienced by an untreated comparison market over the same period.

The basic estimator is:

```text
DiD =
(U.S. post - U.S. pre)
-
(Control post - Control pre)
```

This removes changes shared with the untreated market and provides a more credible estimate than a simple U.S. before/after comparison.

### Step 1: Naive Before/After Baseline

The average U.S. revenue per session increased from approximately:

```text
$2.68 -> $3.02
```

giving a raw increase of:

```text
+$0.342 per session
```

This served only as a **descriptive baseline**, not a causal estimate.

### Step 2: Manual 2x2 Difference-in-Differences

Canada increased by approximately:

```text
+$0.096 per session
```

over the same period.

Therefore:

```text
$0.342 - $0.096 ≈ $0.246 per session
```

The initial DiD estimate was approximately:

**+$0.246 per U.S. session**

### Step 3: Regression DiD

We then implemented regression-based Difference-in-Differences using `statsmodels`.

This made it possible to:

- estimate confidence intervals,
- include market and time effects,
- test alternative specifications,
- examine anticipation,
- and introduce measured business controls.

### Step 4: Progressive Model Specifications

We evaluated three primary specifications:

**Model A: Baseline fixed-effects model**

- market effects,
- week effects.

**Model B: Anticipation specification**

- Model A controls,
- plus a two-week pre-launch anticipation window.

**Model C: Marketing-adjusted specification**

- market effects,
- week effects,
- anticipation window,
- paid media activity,
- promotional intensity.

All three use the same U.S.-Canada panel so movements in the estimated treatment coefficient are driven by specification changes rather than a changing sample.

### Statistical Inference

The final reported regression estimates use **HC3 heteroskedasticity-robust standard errors**.

Unlike a standard predictive ML workflow, this project did **not** use a train/test split or optimize predictive accuracy. The objective was treatment-effect estimation and robustness across economically defensible specifications.

---

## Code Highlights

| File | Purpose |
|---|---|
| [`src/eda_viz.py`](src/eda_viz.py) | Reusable data loading and visualization functions for market-level RPS analysis |
| [`src/simple_did.py`](src/simple_did.py) | Pre/post splitting, control selection, trend diagnostics, manual DiD, regression helpers, and estimate management |
| [`notebooks/eda_final.ipynb`](notebooks/eda_final.ipynb) | Consolidated exploratory analysis and counterfactual-market evaluation |
| [`notebooks/simple_did/`](notebooks/simple_did/) | Naive estimates, manual DiD, control-market diagnostics, and comparison analysis |
| [`notebooks/regression_did/regression_did_hc3_and_anticipation.ipynb`](notebooks/regression_did/regression_did_hc3_and_anticipation.ipynb) | Integrated regression DiD, HC3 inference, anticipation analysis, and marketing sensitivity |
| [`notebooks/business_impact/41_business_impact.ipynb`](notebooks/business_impact/41_business_impact.ipynb) | Translation of the treatment estimate into revenue and business-impact scenarios |
| [`results/estimates.csv`](results/estimates.csv) | Centralized record of estimates across model specifications |
| [`results/m5_results_and_interpretation.md`](results/m5_results_and_interpretation.md) | Final Model A/B/C statistical results and interpretation |

Separating reusable analytical functions from notebooks helped make the analysis **reproducible, auditable, and easier to extend across project milestones**.

---

## Results & Key Findings

### How the Estimate Changed

| Method | Estimated RPS Lift |
|---|---:|
| U.S. before/after | +$0.342 |
| Manual DiD | +$0.246 |
| Regression DiD | +$0.246 |
| Model A: market + week effects | +$0.246 |
| Model B: anticipation adjustment | +$0.249 |
| **Model C: marketing-adjusted** | **+$0.209** |

![Model comparison with HC3 confidence intervals](figures/anticipation_sensitivity/m5_models_abc_hc3_confidence_intervals.png)

**Interpretation:** The estimate remains positive across specifications, but decreases after accounting for paid media and promotional activity. This indicates that a portion of the raw post-launch increase was associated with concurrent marketing conditions rather than the feature alone.

### Preferred Estimate: Model C

Our fully adjusted specification estimates:

```text
+$0.209 per U.S. session
```

Equivalent to approximately:

```text
+7.81%
```

relative to the U.S. pre-launch average.

The **95% HC3 confidence interval** is approximately:

```text
$0.144 - $0.275 per session
```

| Model | ATT ($/session) | Relative Lift | 95% HC3 CI |
|---|---:|---:|---:|
| Model A | +0.2459 | +9.17% | [0.1747, 0.3171] |
| Model B | +0.2493 | +9.30% | [0.1780, 0.3206] |
| **Model C** | **+0.2093** | **+7.81%** | **[0.1440, 0.2747]** |

### Business Impact Scenario

Using approximately **423,000 U.S. sessions per week**:

```text
$0.209 × 423,000 ≈ $88,500 incremental revenue per week
```

Annualized:

```text
≈ $4.60M incremental revenue per year
```

![Illustrative cumulative incremental revenue](figures/m6_cumulative_incremental_revenue.png)

The confidence interval around the estimated treatment effect corresponds to an illustrative annualized revenue range of approximately:

```text
$3.16M - $6.04M
```

These are **scenario calculations using simulated data**, not forecasts or actual Estée Lauder Companies financial results.

Incremental revenue is also not equivalent to incremental profit. For example, using an illustrative 50% contribution margin and $1M in annual program costs would produce approximately:

```text
$4.60M × 50% - $1M = $1.30M
```

in first-year incremental profit under those assumptions.

### Fairness Considerations

Traditional individual-level algorithmic fairness analysis was not applicable because the project:

- contains no individual customers,
- contains no demographic attributes,
- makes no person-level predictions or decisions,
- and uses aggregated market-week observations.

The primary analytical-equity concern instead lies in **generalizability**: an effect estimated from the U.S.-Canada comparison should not automatically be assumed to apply to every international market.

---

## Discussion and Reflection

### What Worked

**1. Moving beyond before/after analysis**

The raw U.S. increase of +$0.342/session initially looks compelling. Comparing it with untreated-market behavior showed why that number could not be treated as feature impact.

**2. Explicit counterfactual selection**

Rather than arbitrarily choosing a comparison market, we evaluated candidate markets using only pre-launch information. Canada emerged as the strongest available control.

**3. Progressive model specification**

Moving from a manual DiD to fixed effects, anticipation analysis, and marketing-adjusted models made it possible to see which assumptions materially changed the result.

**4. Connecting statistics to a business decision**

A treatment coefficient alone is difficult for stakeholders to act on. Translating RPS lift into revenue, profitability, uncertainty, and expansion criteria made the analysis decision-oriented.

### What Did Not Fully Resolve

**1. Pre-launch trend differences**

The U.S. was already growing slightly faster than Canada before launch:

```text
U.S.:       +$0.00272 RPS/week
Canada:     +$0.00174 RPS/week
Difference: +$0.00098/week
```

This weakens a perfectly clean parallel-trends interpretation.

**2. Concurrent marketing**

Paid media and promotions changed around the launch. Adding these controls reduced the estimated treatment effect by roughly **$0.040 per session**, showing that they were meaningful confounders.

**3. One primary control market**

Canada was the strongest available comparison, but relying primarily on one control limits external validity and robustness.

**4. Observational inference**

Even after adjustment, the analysis cannot prove that the feature alone caused the entire estimated lift.

**5. Statistical limitations**

HC3 corrects for heteroskedasticity but not serial correlation across nearby weekly observations. Marketing controls may also be endogenous, so the final coefficient should be interpreted cautiously.

---

## Recommendation and Next Steps

### Recommendation

**Pursue a controlled expansion rather than an immediate full rollout.**

The consistency of the positive estimates makes further investment reasonable, but remaining causal uncertainty means expansion should also function as a stronger validation opportunity.

### Recommended Next Steps

1. **Test:** Launch in another market using randomized A/B assignment or a credible holdout wherever operationally feasible.
2. **Analyze additional outcomes:** Examine conversion rate, average order value, advisor engagement, and repeat behavior to understand the mechanism behind RPS changes.
3. **Expand control sensitivity:** Compare Canada-only estimates with synthetic or multi-market control approaches.
4. **Run an event study:** Estimate week-by-week treatment effects to better inspect anticipation and treatment dynamics.
5. **Evaluate economics:** Include implementation costs, contribution margin, traffic uncertainty, and duration of treatment effects.
6. **Scale conditionally:** Expand only if repeated tests show meaningful incremental value and favorable ROI.

A future experiment with randomized exposure would provide substantially stronger evidence than the observational rollout analyzed here.

---

## License

This repository is currently provided for **educational and portfolio purposes** as part of the Break Through Tech AI Studio challenge.

No open-source license is currently specified for this project. Unless an open-source license is approved by the Challenge Advisor, host organization, and repository owner, the absence of a license should **not** be interpreted as permission for unrestricted reuse or redistribution.

If an approved license is added later, this section should be updated accordingly.

---

## References

- [Challenge Project Overview](Challenge-Project-Overview.md)
- [Dataset and Data Dictionary](data/DATA_DICTIONARY.md)
- [Difference-in-Differences: Causal Inference for the Brave and True](https://matheusfacure.github.io/python-causality-handbook/13-Difference-in-Differences.html)
- [Panel Data and Fixed Effects: Causal Inference for the Brave and True](https://matheusfacure.github.io/python-causality-handbook/14-Panel-Data-and-Fixed-Effects.html)
- [statsmodels: Fitting Models Using Formulas](https://www.statsmodels.org/stable/example_formulas.html)
- [Using Quasi-Experiments and Counterfactuals to Build Great Products: Shopify Engineering](https://shopify.engineering/using-quasi-experiments-counterfactuals)

---

## Acknowledgements

We thank **Estée Lauder Companies** for hosting this AI Studio challenge and for providing a realistic business problem through which we could apply causal-inference techniques.

Special thanks to:

- **Luis Saldana**, Challenge Advisor, Estée Lauder Companies
- **Pradumna Gautam**, Break Through Tech AI Studio Coach
- **Break Through Tech** and the broader AI Studio team for technical, professional, and project support throughout the semester

We also appreciate the feedback and collaboration that helped us move from exploratory analysis to a stakeholder-ready business recommendation.

---

### Final Takeaway

> **The simulated fragrance-advisor rollout is associated with a positive adjusted RPS lift of approximately +$0.209 per session (+7.81%), but the evidence supports controlled validation before broad expansion, not an unconditional causal claim.**
