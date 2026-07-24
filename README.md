# Job Salary Prediction — EDA & Hypothesis Testing

Exploratory data analysis and formal statistical testing of a job salary dataset, examining how experience, skills, certifications, education, company size, remote work, job title, industry, and location relate to salary.

## Dataset

| | |
|---|---|
| File | `job_salary_prediction_dataset.csv` |
| Rows | 250,000 |
| Columns | 10 (9 features + 1 target) |
| Target | `salary` (continuous) |

| Column | Type | Description |
|---|---|---|
| `job_title` | Categorical | Job role (12 categories) |
| `experience_years` | Numeric (discrete) | Years of professional experience |
| `education_level` | Categorical (ordinal) | High School → PhD |
| `skills_count` | Numeric (discrete) | Number of professional skills listed |
| `industry` | Categorical | Industry sector (10 categories) |
| `company_size` | Categorical (ordinal) | Startup → Enterprise |
| `location` | Categorical | Country/region of employment (10 categories, incl. Remote) |
| `remote_work` | Categorical | No / Hybrid / Yes |
| `certifications` | Numeric (discrete) | Number of certifications held |
| `salary` | Numeric (continuous) | Annual salary — **target** |

<<<<<<< HEAD
> The dataset CSV is included in [`data/`](data/) — see [`data/README.md`](data/README.md) for the schema.
=======

>>>>>>> 954c232a2e2064951a2842b6416ad3397b1a752e

## Repository Structure

```
├── notebooks/
│   └── job_salary_eda_hypothesis_testing.ipynb   # full analysis
├── docs/
│   └── assignment_brief.pdf                      # original assignment brief
├── data/
│   └── README.md                                 # dataset schema & sourcing notes
├── images/                                        # exported charts used above
├── requirements.txt
├── LICENSE
└── README.md
```

## Analysis Overview

**Part A — Exploratory Data Analysis**
- Univariate distributions of `salary`, `experience_years`, `skills_count`, `certifications`, and all categorical features
- Bivariate relationships between each numeric feature and `salary` (scatter plots, correlation heatmap)
- Salary distribution across each categorical feature (box/violin plots)
- Multivariate and outlier exploration (grouped box plots, IQR-based outlier detection)

**Part B — Hypothesis Testing**
- Pearson correlation tests: `experience_years`, `skills_count`, `certifications` vs. `salary`
- One-way ANOVA (with assumption checks and post-hoc follow-up where significant): `education_level`, `company_size`, `remote_work`, `job_title`, `industry`, `location` vs. `salary`
- Multiple linear regression using all nine features, with overall model significance and per-feature significance
- Final ranking of features by strength of relationship with salary

## Key Findings

- `experience_years` has the strongest linear relationship with salary among numeric features (r ≈ 0.44); `skills_count` and `certifications` show weak associations
- Salary increases consistently with `education_level` and `company_size`
- Salary differs significantly across `job_title`, `location`, `remote_work`, and `education_level`; no significant difference was found across `industry`
- `location` and `company_size` emerge as the strongest overall predictors of salary, per ANOVA F-statistics and the regression model

### Sample Visuals

**Experience vs. Salary**

![Experience vs Salary](images/exp_vs_salary.png)

**Correlation Heatmap of Numeric Features**

![Correlation Heatmap](images/correlation_heatmap.png)

**Salary Distribution by Education Level**

![Salary by Education Level](images/salary_by_education.png)

## Tools

Python · pandas · NumPy · matplotlib · seaborn · SciPy · statsmodels

## Setup

```bash
git clone https://github.com/<your-username>/job-salary-prediction-eda.git
cd job-salary-prediction-eda
pip install -r requirements.txt
jupyter notebook notebooks/job_salary_eda_hypothesis_testing.ipynb
```

## License

MIT — see [LICENSE](LICENSE).
