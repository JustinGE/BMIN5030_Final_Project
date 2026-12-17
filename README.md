# BMIN 5030 Final Project — Classifying Self-Reported Diabetes in BRFSS 2025

**Qijia Ge · University of Pennsylvania**

This project asks whether lifestyle, socioeconomic, and healthcare-access
variables improve classification of self-reported diagnosed diabetes beyond
age group, sex, and BMI.

## Report

- [Quarto source](BMIN%205030%20Final%20Project.qmd)
- [Rendered HTML report](BMIN%205030%20Final%20Project.html) — download and open in a browser.

## Analysis and findings

Using 223,526 respondents with complete predictor data from the 2025
Behavioral Risk Factor Surveillance System (BRFSS), I compared baseline
logistic regression, expanded logistic regression, and XGBoost using
five-fold cross-validation and a held-out test set.

| Model | Held-out PR AUC |
|---|---:|
| Baseline logistic regression | 0.2999 |
| Expanded logistic regression | 0.3676 |
| XGBoost | 0.3789 |

The largest gain came from adding predictors to logistic regression.
Applying BRFSS sampling weights during evaluation preserved the model
ranking across PR AUC, ROC AUC, and Brier score. In an exploratory comparison,
using weights during training yielded slightly worse weighted test scores
for expanded logistic regression and XGBoost under the settings examined.

The outcome is a self-reported existing diagnosis from a cross-sectional
survey. Results describe the complete-case sample, and excluding respondents
with missing predictors may affect how broadly the findings apply.

## Reproduce the report

1. Install R, Quarto, and the R packages `dplyr`, `ggplot2`, `haven`, `knitr`,
   `rsample`, `scales`, `tibble`, `tidyr`, `xgboost`, and `yardstick`.
2. Download `LLCP2025XPT.zip` from the [CDC 2025 BRFSS data page](https://www.cdc.gov/brfss/annual_data/annual_2025.html).
   Extract the archive and place `LLCP2025.XPT` in the same folder as
   `BMIN 5030 Final Project.qmd`. If the extracted filename has a trailing
   space after `.XPT`, remove it.
3. From the repository root, run:

   ```bash
   quarto render "BMIN 5030 Final Project.qmd"
   ```
