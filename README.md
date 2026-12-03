# Data Science Portfolio

Personal data-science portfolio website, built as a GitHub Pages site.

This repository contains the Markdown content used to publish my data-science portfolio.

- `index.md` — portfolio homepage, including my introduction and featured project.
- `README.md` — repository overview and publishing information.

## Featured Project

**Physical Inactivity and Obesity Prevalence in US Adults (CDC BRFSS, 2021)**

This project investigates whether state-level physical inactivity is associated with higher adult obesity prevalence in the United States. It also compares obesity prevalence across age, gender and race/ethnicity subgroups.

Key findings include:

- 54 valid state records for 2021 after data cleaning.
- Pearson correlation between physical inactivity and obesity prevalence: **r = 0.627**.
- Linear regression **R² = 0.3928**.
- 1,349 demographic subgroup records after cleaning.

The analysis uses Python, pandas, NumPy, Matplotlib, Seaborn and scikit-learn.

## Data and Figures

The raw CDC datasets and generated figures are **not stored in this repository**.

To reproduce the analysis, download the datasets from the official CDC sources linked in `index.md`, place the CSV files in the locations expected by the notebook, install the dependencies in `requirements.txt`, and run the Jupyter Notebook.

## Project Repository

Source code and the full project write-up:

[ ass1-data-science-project ](https://github.com/cheng-zhaoyi/ass1-data-science-project)

## GitHub Pages

This repository is intended to be published with GitHub Pages. The homepage content is maintained in [`index.md`](index.md).
