# Marketing Campaign A/B Testing

## Project Overview

This project evaluates the effectiveness of a marketing advertisement campaign using **A/B testing** and **statistical inference**.

The objective is to determine whether displaying advertisements leads to a change in user conversion compared with showing Public Service Announcements (PSAs). The analysis combines exploratory data analysis (EDA), hypothesis testing, confidence intervals, and business interpretation to quantify the campaign's impact.

---

## Business Problem

A company wants to determine whether replacing Public Service Announcements (PSAs) with marketing advertisements affects user conversion.

**Business Question**

> Does displaying advertisements significantly change user conversion compared to displaying PSAs?

---

## Dataset

The dataset contains user-level experiment data from a randomized A/B test.

| Feature | Description |
|----------|-------------|
| Users | 588,101 |
| Treatment Group | Advertisement (Ad) |
| Control Group | Public Service Announcement (PSA) |
| Target Variable | Converted (True / False) |
| Additional Features | total_ads, most_ads_day, most_ads_hour |

---

## Methodology

The analysis follows a structured experimentation workflow:

1. Data Loading & Validation
2. Data Cleaning
3. Exploratory Data Analysis (EDA)
4. Statistical Assumption Checks
5. Two-Proportion Z-Test
6. Confidence Interval Estimation
7. Effect Size Analysis
8. Business Interpretation & Recommendations

---

## Statistical Approach

### Null Hypothesis (H₀)

The advertisement and PSA groups have the same conversion rate.

\[
H_0: p_{ad} = p_{psa}
\]

### Alternative Hypothesis (H₁)

The advertisement and PSA groups have different conversion rates.

\[
H_1: p_{ad} \neq p_{psa}
\]

A **two-sided two-proportion Z-test** was performed at a significance level of **α = 0.05**.

---

# Results

| Metric | Value |
|---------|------:|
| Ad Conversion Rate | **2.55%** |
| PSA Conversion Rate | **1.79%** |
| Absolute Lift | **0.77 percentage points** |
| Relative Lift | **43%** |
| Statistical Test | Two-Proportion Z-Test |
| p-value | **< 0.001** |
| 95% Confidence Interval | **0.60–0.94 percentage points** |

---

## Key Insights

- The advertisement campaign produced a statistically significant increase in conversion rate compared with the PSA campaign.
- The observed improvement corresponds to an absolute lift of **0.77 percentage points** and a **43% relative improvement** over the control group.
- The 95% confidence interval excludes zero, providing additional evidence that the observed improvement is unlikely to be due to random sampling variation.
- Exploratory analysis showed that users with higher exposure counts tended to have higher conversion rates; however, exposure-related variables were collected during the experiment and are interpreted descriptively rather than causally.

---

## Limitations

- The dataset does not contain pre-treatment user characteristics, so treatment-control balance could not be independently verified.
- Variables such as `total_ads`, `most_ads_day`, and `most_ads_hour` were measured during the experiment and therefore were analyzed descriptively rather than interpreted as causal drivers of conversion.
- The dataset does not include campaign cost, revenue, customer lifetime value (CLV), or long-term retention metrics, preventing ROI analysis.
- Results reflect the short-term impact of the experiment and may not generalize to different user populations or future campaigns.

---

## Business Recommendation

The results indicate that the advertisement campaign significantly outperformed the PSA campaign in increasing user conversions.

Based on the observed improvement, the advertisement strategy appears to be a strong candidate for deployment. However, before a production rollout, additional business metrics such as campaign cost, return on investment (ROI), customer lifetime value (CLV), and long-term retention should also be evaluated to determine the overall business impact.

---

## Technologies Used

- Python
- Pandas
- NumPy
- SciPy
- Statsmodels
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Repository Structure

```
marketing-campaign-ab-testing/
│
├── README.md
└── Marketing_Campaign_A_B_Test.ipynb
```

---

## Skills Demonstrated

- Designed and analyzed a randomized A/B experiment.
- Performed exploratory data analysis (EDA) and data validation.
- Applied statistical hypothesis testing using a two-proportion Z-test.
- Estimated treatment effect using confidence intervals, absolute lift, and relative lift.
- Visualized user behavior and experimental outcomes using Python.
- Interpreted experimental results in a business context.
- Identified study limitations and provided data-driven recommendations.
