# Company Financial Indicators: Statistical Hypothesis Tests

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-data%20analysis-150458?logo=pandas&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-hypothesis%20testing-8CAAE6?logo=scipy&logoColor=white)
![statsmodels](https://img.shields.io/badge/statsmodels-regression-4B8BBE)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

Do ownership type and capital structure affect company performance, and do the companies meet common financial benchmarks? This project answers those questions for 100 companies with eight hypothesis tests at α = 0.05. Each test reports its statistic and p-value together with a confidence interval or effect size, a robustness check, and a Holm correction for multiple testing.

**Main finding:** ownership type (public vs. private) makes no measurable difference to EBITDA, leverage or ROE. Capital structure does: each additional 1.0 of debt-to-equity is associated with about **7 percentage points lower ROE**, controlling for ownership and revenue.

---

## Contents

- [Dataset](#dataset)
- [Methods](#methods)
- [Results](#results)
- [Charts](#charts)
- [How to run](#how-to-run)
- [Repository structure](#repository-structure)
- [Limitations](#limitations)
- [Author](#author)

## Dataset

| Property | Value |
|---|---|
| Observations | 100 anonymized companies (63 private, 37 public), no missing values |
| Period | Last year, plus the previous-year debt ratio |
| File | [`data/financial_companies.csv`](data/financial_companies.csv) |

| Column | Meaning |
|---|---|
| `Ownership_Type` | `Private` or `Public` (publicly traded/listed) |
| `Revenue_Mln` | Revenue over the past year, millions of RUB |
| `EBITDA_Mln` | EBITDA over the past year, millions of RUB |
| `Debt_Ratio` | Debt leverage ratio (debt-to-equity) |
| `ROE_Percent` | Return on equity, % |
| `Debt_Ratio_Prev` | Debt leverage ratio in the previous year |

## Methods

1. **Exploratory analysis:** descriptive statistics, group means by ownership type, missing-value check.
2. **Correlations and distributions:** Pearson correlation matrix (with a Spearman check), pairplot and boxplots by ownership type.
3. **Assumption checks:** Shapiro-Wilk normality tests; Levene test for equal variances.
4. **Hypothesis tests:** one-sample, two-sample and paired t-tests, a one-sample proportion z-test, Mann-Whitney U, and an OLS regression with heteroskedasticity-robust (HC3) standard errors.
5. **Robustness:** Welch t-tests next to the pooled t-tests, Wilcoxon signed-rank tests next to the one-sample and paired t-tests, an exact binomial test next to the proportion z-test.
6. **Multiple testing:** Holm-Bonferroni correction across all eight tests.

## Results

Correlation highlights: Revenue and EBITDA r = 0.77; ROE and debt ratio r = -0.67 (Spearman -0.59); debt ratio and previous-year debt ratio r = 0.80. Revenue and EBITDA are almost unrelated to leverage and ROE (|r| < 0.1).

| # | Hypothesis (H₁) | Test | Statistic | p-value | Holm p | Decision |
|---|---|---|---|---|---|---|
| H1 | Mean revenue > 480 mln RUB | One-sample t (one-sided) | t = 1.449 | 0.075 | 0.301 | Fail to reject H₀ |
| H2 | Mean ROE < 15% | One-sample t (one-sided) | t = -29.48 | < 0.001 | < 0.001 | **Reject H₀** |
| H3 | Public EBITDA > Private EBITDA | Two-sample t (one-sided) | t = 0.069 | 0.473 | 0.799 | Fail to reject H₀ |
| H4 | Private debt ratio < Public debt ratio | Two-sample t (one-sided) | t = -0.874 | 0.192 | 0.576 | Fail to reject H₀ |
| H5 | Debt ratio changed year over year | Paired t (two-sided) | t = -4.123 | < 0.001 | < 0.001 | **Reject H₀** |
| H6 | Share with debt ratio > 2.0 ≠ 30% | Proportion z (two-sided) | z = -4.146 | < 0.001 | < 0.001 | **Reject H₀** |
| H7 | ROE distributions differ by ownership | Mann-Whitney U (two-sided) | U = 1047 | 0.400 | 0.799 | Fail to reject H₀ |
| H8 | Higher debt ratio lowers ROE | OLS slope, HC3 (one-sided) | z = -8.181 | < 0.001 | < 0.001 | **Reject H₀** |

Full table with estimates and robustness checks: [`results/hypothesis_tests.csv`](results/hypothesis_tests.csv).

**What the significant results mean**

- **H2 - ROE is far below 15%.** Mean ROE is 2.4% (95% CI 1.6-3.3%). Equity is used inefficiently, and the regression in H8 suggests the debt burden is a large part of the reason.
- **H5 - companies are deleveraging.** The mean debt ratio fell by 0.12 (95% CI -0.18 to -0.06), and 64% of companies reduced leverage.
- **H6 - heavy borrowing is rare.** Only 11% of companies have debt-to-equity above 2.0 (95% CI 6-19%), well below the 30% benchmark. This points to conservative financing or limited access to credit, and lower default risk.
- **H8 - leverage drives ROE.** ROE falls by about 7.1 pp per 1.0 of debt ratio (95% CI -8.8 to -5.4, R² = 0.46). Ownership type (p = 0.60) and revenue (p = 0.23) are not significant once leverage is in the model.

**What the non-significant results mean**

- **H1:** mean revenue (499.8) is above 480, but the one-sided 95% lower bound (477) is not, so revenue is in line with the benchmark rather than above it.
- **H3, H4, H7:** public and private companies have almost the same EBITDA (Cohen's d = 0.01), similar debt ratios (d = -0.18) and similar ROE (rank-biserial r = -0.10).

All four significant results remain significant after the Holm correction, and every robustness check agrees with the main test.

## Charts

![Correlation matrix](images/correlation_matrix.png)

![ROE vs debt ratio](images/roe_vs_debt.png)

![Year-over-year change in debt ratio](images/debt_ratio_change.png)

![Public vs private companies](images/ownership_boxplots.png)

<details>
<summary>Pairplot by ownership type</summary>

![Pairplot](images/pairplot.png)

</details>

## How to run

```bash
git clone https://github.com/trieusonovich/Analysis-of-company-financial-indicators-with-statistical-hypothesis-tests..git
cd Analysis-of-company-financial-indicators-with-statistical-hypothesis-tests.
pip install -r requirements.txt
jupyter notebook financial_hypothesis_tests.ipynb
```

Run the notebook from the repository root. It reads `data/financial_companies.csv` and writes the charts to `images/` and the results table to `results/`. Tested with Python 3.11, pandas 3.0, SciPy 1.18, statsmodels 0.15.

## Repository structure

```
├── financial_hypothesis_tests.ipynb   # Full analysis
├── data/
│   └── financial_companies.csv        # 100 companies, 6 columns
├── images/                            # Charts used in this README
├── results/
│   └── hypothesis_tests.csv           # All tests: statistic, p, Holm p, estimates, checks
├── requirements.txt
└── README.md
```

## Limitations

- One cross-section of 100 anonymized companies, with no industry or year information, so results may not generalize.
- The regression shows an association between leverage and ROE, not a causal effect.
- The benchmarks (480 mln RUB revenue, 15% ROE, 30% high-debt share) are set by the research question, not estimated from market data.

## Author

**Nguyen Dinh Trieu**
Economics (Analytical Economics and Econometrics)
trieu31072004@gmail.com
