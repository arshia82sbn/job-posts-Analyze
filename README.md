# Job Posts Analysis

Exploratory data analysis of job postings — preprocessing raw job listing data, engineering features, and extracting insights about remote work trends, publication timing, and salary distributions.

## Overview

This project processes a dataset of job postings through three preprocessing steps followed by three analytical tasks:

### Preprocessing

1. **Row Removal** — Drop rows where `Level`, `Salary`, and `Collaboration Type` are all missing.
2. **Salary Parsing** — Extract numeric values from salary strings (e.g. `>6MT` → `6`).
3. **Missing Imputation** — Fill missing salaries with the mean salary per experience level (Junior, Mid-level, Senior, Intern).

### Analysis

1. **Remote Work Growth** — Measure the change in remote-work posting rates before and after COVID-19 (first official case: 2020-02-19).
2. **Publication Time** — Discretize the 24-hour day into dawn, morning, noon, and night; count postings per period.
3. **Data Role Salaries** — Compute average salary by level for postings related to data and machine learning, filtered by keyword matching on job titles.

## Project Structure

```
├── magnet.ipynb          # Main analysis notebook
├── job_posts.csv         # Raw dataset
├── requirements.txt      # Python dependencies
├── README.md
├── LICENSE
└── .gitignore
```

Generated artifacts (`.gitignore`d):

- `df.csv`               # Processed dataset
- `remote_growth`        # Serialized float result (joblib)
- `discrete_time`        # Serialized Series result (joblib)
- `data_mean`            # Serialized Series result (joblib)
- `result.zip`           # Bundle of all outputs

## Setup

```bash
python -m venv .venv
source .venv/bin/activate   # or .venv\Scripts\activate on Windows
pip install -r requirements.txt
```

Launch the notebook:

```bash
jupyter notebook magnet.ipynb
```

Or run it non-interactively:

```bash
jupyter nbconvert --to notebook --execute magnet.ipynb --output magnet_executed.ipynb
```

## Dataset

| Column             | Description                                              |
|--------------------|----------------------------------------------------------|
| Level              | Experience level: I (Intern), J (Junior), M (Mid), S (Senior) |
| Offers Remote      | Whether remote work is offered                           |
| Publish Time       | Posting publication timestamp                            |
| Salary             | Salary in million Tomans (parsed to numeric)             |
| Title              | Job title                                                |
| Close Time         | Posting closure timestamp                                |
| State              | Status: A (Archived), C (Closed), PB (Published)         |
| Collaboration Type | FT (Full Time) or PT (Part Time)                         |

## License

MIT
