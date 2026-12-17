# Predicting Student Pass/Fail Outcomes in a Portuguese Language Course

**Author:** Nandita Ghosh  
**Course:** Data Science (CSC7015)

## Overview
This repository contains the complete, reproducible Python analysis for predicting whether secondary school students pass (`G3 >= 10`) or fail (`G3 < 10`) a Portuguese language course using parental education, study-related behaviors, family-support and engagement indicators, and school context—without using prior course grades (`G1`, `G2`, `G3`) as predictors.

## Repository Contents
- `FinalProject.ipynb` — Complete Jupyter Notebook covering EDA (Milestone 2), initial ML models (Milestone 3), model revisions and sensitivity analyses (Milestone 4), and final diagnostics including outer-fold standardized coefficients, `G3 = 0` sensitivity, and a Gradient Boosting benchmark (Milestone 5).
- `student_performance_portuguese.csv` — Portuguese-language subset (`n = 649`, 549 Pass / 100 Fail) of the UCI Student Performance dataset (Cortez, 2008).

## Key Results (5×3 Nested Stratified Cross-Validation)
- **Selected Model:** Regularized Logistic Regression (with `ln(1 + absences)` and inner-CV threshold selection)
- **ROC-AUC:** `0.7877`
- **Balanced Accuracy:** `0.7352`
- **Fail-Class F1:** `0.4590`
- **Failure Recall:** `0.74` (74 of 100 failing students flagged, with 148 false alerts among 549 passing students)

## How to Run
1. Install Python 3.9+ and the required libraries:
   ```bash
   pip install pandas numpy scikit-learn matplotlib seaborn
   ```
2. Open `FinalProject.ipynb` in Jupyter Notebook or JupyterLab and select **Run All Cells** (ensure `student_performance_portuguese.csv` is in the same directory).

## Data Source
Cortez, P. (2008). *Student Performance* [Dataset]. UCI Machine Learning Repository. [https://doi.org/10.24432/C5TG7T](https://doi.org/10.24432/C5TG7T)
