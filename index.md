# My Data Science Portfolio

CHENG ZHAOYI

Data Science student · University of Macau · CISC7204

## About Me

I am a data science student with a growing interest in turning messy real-world data into clear, evidence-based insights. I enjoy working across the full pipeline — from cleaning and exploring data, to building reproducible analyses and communicating the findings with clean visualisations.

**Technical stack:** Python · pandas · NumPy · Matplotlib · Seaborn · scikit-learn · Jupyter · Git / GitHub · GitHub Pages

## Projects

### 🌍 Physical Inactivity and Obesity Prevalence in US Adults (CDC BRFSS, 2021)

**Research question:** Is physical inactivity associated with higher obesity prevalence among US adults?

Using two publicly available CDC BRFSS datasets, this project investigates the relationship between state-level physical inactivity and adult obesity prevalence in the United States. It also compares obesity prevalence distributions across age, gender and race/ethnicity subgroups.

The state-level analysis uses 54 valid records from 2021. After data cleaning and exploratory data analysis, Pearson correlation and ordinary least-squares linear regression are used to examine the association between physical inactivity and obesity prevalence. A separate descriptive analysis compares demographic subgroup distributions.

**What the analysis shows:** the state-level results indicate a moderate-to-strong positive association between physical inactivity and obesity prevalence. The Pearson correlation is **r = 0.627**, and the regression model achieves an **R² of 0.3928**. The demographic analysis also shows differences in obesity prevalence across age, gender and race/ethnicity groups.

| Key result | Value |
|:---|:---|
| Valid state records (2021) | 54 |
| Pearson correlation | 0.627 |
| Regression slope | 0.2543 |
| R² score | 0.3928 |
| Subgroup records after cleaning | 1,349 |

**Methods:** Data cleaning · Exploratory data analysis · Pearson correlation · Linear regression · Demographic comparison

**Tools:** Python · pandas · NumPy · Matplotlib · Seaborn · scikit-learn · Jupyter Notebook

**Data source:** [CDC BRFSS state-level indicators](https://data.cdc.gov/api/v3/views/hn4x-zwk7/export.csv?accessType=DOWNLOAD) · [CDC BRFSS demographic subgroup indicators](https://data.cdc.gov/api/v3/views/dttw-5yxu/export.csv?accessType=DOWNLOAD)

**Project status:** ✅ completed

**Source code & full write-up:** [ass1-data-science-project](https://github.com/cheng-zhaoyi/ass1-data-science-project)

---

*The datasets and generated figures are not included in the repository. The analysis can be reproduced by downloading the source datasets from the official CDC links and running the notebook.*

