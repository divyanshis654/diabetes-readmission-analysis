# Diabetes Patient Readmission Analysis

Exploratory data analysis and statistical hypothesis testing on hospital readmissions of diabetes patients, using the **Diabetes 130-US Hospitals (1999–2008)** dataset. The goal is to understand *which patients are most likely to be readmitted* so hospitals can target follow-up care where it matters most.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![statsmodels](https://img.shields.io/badge/statsmodels-3F4F75?style=flat-square)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

---

## Problem

Unplanned readmissions are costly for hospitals (financial penalties, wasted bed capacity) and harmful for patients. If hospitals could flag the patients most likely to return, they could direct extra support — medication counselling, follow-up calls, early outpatient appointments — to the people who need it. This project analyses **101,766 encounters across 50 features** to find the factors associated with readmission.

## Dataset

**Diabetes 130-US Hospitals for Years 1999–2008** — UCI Machine Learning Repository.
Strack, B., DeShazo, J. P., Gennings, C., et al. (2014). *Impact of HbA1c Measurement on Hospital Readmission Rates.* BioMed Research International.

| File | Description |
|------|-------------|
| `data/diabetic_data.csv` | 101,766 inpatient encounters, 50 columns |
| `data/IDS_mapping.csv` | Lookup mapping coded IDs (admission type, discharge, admission source) to readable labels |

## What's inside

- **`diabetes_readmission_analysis.ipynb`** — the full analysis notebook
- **`data/`** — the raw dataset and ID mapping
- **`presentation/`** — a business-facing summary deck

## Approach

**Data cleaning & preparation**
- Handled `?`-coded missing values; dropped `weight` (96.9% missing), `medical_specialty`, and `payer_code`
- Removed expired/hospice patients (can't be readmitted), invalid gender rows, and duplicate patients (kept the first encounter per patient for independence)
- Mapped coded IDs to readable labels and engineered features: `total_prior_visits`, `insulin_prescribed`, `A1C_abnormal`, `med_changed`, `age_numeric`, and a binary readmission target

**Exploratory data analysis** — univariate and bivariate analysis of readmission against age, length of stay, number of medications, insulin status, medication change, prior visits, and a correlation heatmap.

**Hypothesis testing** — four business hypotheses tested formally at α = 0.05, using the right test for each question (chi-square test of independence, two-proportion z-test, and mean-comparison tests).

## Key findings

- **Prior inpatient visits are the strongest signal** — readmission climbs from ~37% (0 prior visits) to over 65% (5+ prior visits). Patients with 2+ prior stays should be flagged for enhanced discharge planning.
- **Readmission rises with age**, peaking in the 80–90 bracket (~46%); the 60–90 segment is the highest-risk group.
- **Insulin dose changes and medication changes** both signal unstable control and higher readmission — not a cure, but a cue for closer follow-up.
- **Length of stay alone is not a strong differentiator** — complexity (medications, prior history) matters more than any single stay.
- Statistically significant associations (e.g. medication change ↔ readmission) can still be **practically weak** (small Cramér's V), so they work best combined, not as standalone predictors.

## Tech stack

**Python** · pandas · NumPy · Matplotlib · Seaborn · SciPy · statsmodels

## Run it

```bash
git clone https://github.com/divyanshis654/diabetes-readmission-analysis.git
cd diabetes-readmission-analysis

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install pandas numpy matplotlib seaborn scipy statsmodels jupyter

jupyter notebook diabetes_readmission_analysis.ipynb
```

---

*Built as an applied data-analytics mini-project. Findings are based on a historical public dataset and are intended for analysis and learning, not clinical decision-making.*
