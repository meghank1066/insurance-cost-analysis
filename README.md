# Medical Insurance Cost Analysis

Which personal factors drive medical insurance charges, and how accurately can they be predicted?

This is a **revised version (November 2026)** of my Data Science CA1 at Dundalk Institute of Technology. Looking back at my original submission, I saw that the final model used only age and BMI, even though my own analysis showed that smoking was the biggest driver of costs. I rebuilt the analysis to fix that and a few other problems (listed below).

![Charges by age and BMI, split by smoking status](figures/03_age_bmi_vs_charges.png)

## Key findings

- **Smoking is the biggest driver.** Smokers' average charges are about **3.8x** non-smokers' ($32,050 vs $8,441).
- **Smoking and obesity compound.** Obese smokers (BMI ≥ 30) average about **$41,600** a year, roughly double non-obese smokers. For non-smokers, obesity adds less than $1,000.
- **The right model matters more than a complex one.** A linear model with a smoker × obesity interaction explains **89%** of the variation in unseen test data. The original age + BMI model explained about 16%. Average error drops from about **$9,200 to $2,500**, and the model matches a random forest while staying fully explainable.

| Model (test set, 335 people) | R² | MAE | RMSE |
|---|---|---|---|
| A: age + BMI (original final model) | 0.157 | $9,227 | $12,071 |
| B: all six variables | 0.796 | $4,069 | $5,940 |
| **C: B + smoker × obese + age²** | **0.890** | **$2,478** | **$4,359** |

## What I changed from the original

| Original | Revised |
|---|---|
| Final model used only age + BMI | Smoking status and a smoker × obesity interaction included |
| Charges standardised before modelling, so errors weren't in dollars (MAPE came out at 242%) | Models trained on raw charges; errors reported in USD |
| Scaler fitted on all the data before the train/test split (data leakage) | Data split first; test set used once, at the end |
| `smoker_binary` column was all missing values (encoding bug) | Each variable encoded once |
| One duplicate row kept | Duplicate removed (1,337 rows) |
| Repeated EDA sections and some mislabelled outputs | One clean pass, labels checked |

## Data

[Medical Cost Personal Dataset](https://www.kaggle.com/datasets/mirichoi0218/insurance) (Kaggle). It has 1,338 rows covering age, sex, BMI, children, smoker, region and annual charges (USD). The copy in `data/` is the version from the module, which contains two gender typos (`man`, `femalee`) that the notebook cleans.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook insurance_cost_analysis.ipynb
```

## Limitations

- This is a small, public, US dataset. Charges are billed amounts, and the data doesn't include existing medical conditions.
- The results show associations, not causes.
