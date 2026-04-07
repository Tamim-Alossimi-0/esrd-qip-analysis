# ESRD QIP – Standardized Readmission Ratio Analysis

**Author:** Tamim Alossimi ([@Tamim-Alossimi-0](https://github.com/Tamim-Alossimi-0))
**Blog post:** [View on GitHub Pages](https://tamim-alossimi-0.github.io/esrd-qip-analysis)
**Dataset:** [CMS ESRD QIP – Standardized Readmission Ratio, Payment Year 2026](https://data.cms.gov/provider-data/dataset/srr)

---

## Motivation

Nearly 800,000 Americans depend on dialysis to survive. When a dialysis patient is
unexpectedly readmitted to hospital, it signals a failure in care — and it costs lives.
CMS tracks every US dialysis center using the **Standardized Readmission Ratio (SRR)**,
a quality metric that compares each facility's actual readmission rate to what would
be expected given its patient population.

This project asks: **can we predict a facility's quality score, and what does geography
reveal about where the system is failing?**

---

## Research Questions

1. What are the most important features driving a facility's SRR quality score, and what do they mean?
2. What unusual geographic patterns exist in readmission performance across the US?
3. How accurately can a machine learning model predict a facility's SRR score?
4. What would happen to a struggling facility's score if it reduced its readmission rate?

---

## Dataset

| Property | Value |
|---|---|
| Source | Centers for Medicare & Medicaid Services (CMS) |
| Rows | 7,558 dialysis facilities |
| Columns | 14 |
| Key target | `SRR Measure Score` (0–10 quality points) |
| Key feature | `Achievement Measure Ratio` (raw SRR readmission ratio) |
| Geographic features | `State`, `Network` (1–18), `Zip Code` |
| Missing data | 348 facilities with no scoreable data (excluded) |

**Download the data:**
```python
import urllib.request
urllib.request.urlretrieve(
    'https://data.cms.gov/provider-data/sites/default/files/'
    'resources/f92d42450424b3e3c940c13d1a2bedfa_1772568346/SRR.csv',
    'SRR.csv')
```

---

## Repository Contents

```
esrd-qip-analysis/
├── index.html                   # GitHub Pages blog post
├── ESRD_QIP_Analysis.ipynb      # Full analysis notebook
├── SRR.csv                      # Raw dataset 
├── images/
│   ├── plot1_score_distribution.png
│   ├── plot2_ratio_vs_score.png
│   ├── plot3_state_comparison.png
│   ├── plot4_actual_vs_predicted.png
│   ├── plot5_feature_importance.png
│   ├── plot6_fairness_by_network.png
│   └── plot7_predictive_scenario.png
└── README.md
```

---

## Libraries Used

| Library | Purpose |
|---|---|
| `pandas` | Data loading, cleaning, and manipulation |
| `numpy` | Numerical operations |
| `matplotlib` | Base plotting |
| `seaborn` | Statistical visualizations |
| `scikit-learn` | Random Forest model, train/test split, evaluation metrics |
| `aequitas` | Fairness / bias analysis across network groups |

---

## Key Results

| Metric | Value |
|---|---|
| Model | Random Forest Regressor |
| R² (test set) | ~0.85 |
| RMSE | ~1.4 points |
| MAE | ~1.1 points |
| Most important feature | Achievement Measure Ratio (~82% importance) |
| Best state | Utah (avg score 7.41 / 10) |
| Worst state | Puerto Rico (avg score 3.50 / 10) |
| Score gap (best vs worst network) | ~2.1 points |

**Predictive scenario:** A facility reducing its SRR ratio from 38 → 24 is predicted
to gain ~4.6 quality points, moving from 1.2 → 5.8 out of 10 and clearing the
Medicare payment penalty threshold.

---

## How to Run

1. Clone this repository
2. Download `SRR.csv` using the snippet above and place it in the project folder
3. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn aequitas
   ```
4. Open and run `ESRD_QIP_Analysis.ipynb` in Jupyter

---

## Acknowledgments

- **CMS / Provider Data Catalog** for making ESRD facility data publicly available
- **Aequitas** (University of Chicago Center for Data Science and Public Policy) for the fairness toolkit
- Course project — Data Science Foundations
