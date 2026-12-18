# BMIN 5030 Final Project — Classifying Self-Reported Diabetes in BRFSS 2025

**Qijia Ge | University of Pennsylvania | Fall 2026**

## Project Overview

This project investigates whether lifestyle, socioeconomic, and healthcare-access characteristics improve classification of self-reported diagnosed diabetes beyond age, sex, and BMI using the 2025 BRFSS dataset.

## Final Report

- [Quarto source](BMIN-5030-Final-Project-final.qmd)
- [Rendered HTML report](BMIN-5030-Final-Project-final.html) — download and open in a browser.

## Methods

Using 223,526 respondents with complete predictor information, we compared:

- Baseline logistic regression
- Expanded logistic regression
- XGBoost

The analysis included data preprocessing, stratified five-fold cross-validation, hyperparameter tuning, held-out test evaluation, permutation feature importance, survey-weighted sensitivity analyses, and learning curves.

## Key Results

| Model | ROC AUC | PR AUC | Brier Score |
|---|---:|---:|---:|
| Baseline logistic regression | 0.7399 | 0.2999 | 0.1144 |
| Expanded logistic regression | 0.7896 | 0.3676 | 0.1079 |
| XGBoost | 0.7950 | 0.3789 | 0.1067 |

Adding predictors contributed more to classification performance than increasing model complexity. Survey-weighted evaluation preserved the model rankings. Learning curve analysis showed that XGBoost achieved a mean PR AUC of 0.3780 using only 50% of the original training data, compared with 0.3789 using the full training dataset.

## Reproducing the Analysis

1. Install R and Quarto.
2. Install the required R packages:

   ```r
   install.packages(c(
     "dplyr", "ggplot2", "haven", "knitr",
     "rsample", "scales", "tibble", "tidyr",
     "xgboost", "yardstick"
   ))
   ```

3. Download the dataset from the [CDC 2025 BRFSS data page](https://www.cdc.gov/brfss/annual_data/annual_2025.html).
4. Extract `LLCP2025.XPT` into the project directory.
5. Render the QMD file in RStudio or run:

   ```bash
   quarto render BMIN-5030-Final-Project-final.qmd
   ```

## Limitations

BRFSS is a cross-sectional survey. The models classify existing self-reported diagnosed diabetes and do not forecast future diabetes onset. Complete-case exclusions and self-reported responses may also limit generalizability.
