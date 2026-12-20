# Bank Deposit Prediction

🇬🇧 English | [🇷🇺 Русский](README.ru.md)

Which bank clients are more likely to open a term deposit? The goal is to find the profile of such clients and build a classification model so that the marketing campaign targets the right people.

**Stack:** Python · pandas · scikit-learn · seaborn · matplotlib

> **Status:** data cleaning, EDA and preprocessing are done; modelling (logistic regression, trees, ensembles, Optuna) is in progress.

## Data

`bank_fin.csv` — 11 162 clients of a bank marketing campaign, 17 features:
- client: age, job, marital status, education, balance, credit and mortgage;
- last contact: type, day, month, duration, number of contacts;
- previous campaign: days since contact, number of contacts, outcome;
- target: `deposit` (yes / no).

## Solution

1. **Cleaning**
   - `balance` parsed from strings like `2 343,00 $` to float, 25 gaps filled with the median;
   - `unknown` in `job` and `education` replaced with the mode;
   - outliers in `balance` removed with the IQR rule → 10 105 clients left.
2. **EDA**
   - classes are nearly balanced: 4 681 clients (46%) opened a deposit;
   - deposit rate was compared by age group, marital status, education, job, month and outcome of the previous campaign.
3. **Preprocessing**
   - LabelEncoder for education and age groups, binary encoding for yes/no features;
   - one-hot encoding for job, marital status, contact, month and previous outcome;
   - correlation analysis, stratified 67/33 split;
   - SelectKBest (ANOVA F-test) — 15 features.

## Next steps

- [ ] Logistic regression and decision trees, depth tuning, GridSearch
- [ ] Random forest, gradient boosting, stacking
- [ ] Feature importance and Optuna tuning

## Run

```bash
pip install pandas numpy scikit-learn matplotlib seaborn
jupyter notebook bank_deposit.ipynb
```
