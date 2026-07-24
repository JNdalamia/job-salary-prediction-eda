# Data

This project uses `job_salary_prediction_dataset.csv` (250,000 rows, 10 columns), which is not committed to this repository.

To reproduce the analysis:
1. Obtain the dataset (add your source link here — e.g. Kaggle, course materials, etc.)
2. Place `job_salary_prediction_dataset.csv` in this `data/` folder
3. Run the notebook in `notebooks/`

## Schema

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
| `salary` | Numeric (continuous) | Annual salary — target |
