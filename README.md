# Healthcare Cost Prediction

**Ntsang Nadine Mumandam Che** · Data science portfolio project · January 2027

Can a machine learning model improve on a simple average when estimating billed healthcare charges? This independent learning project explores that question using public teaching data, with an emphasis on reproducible evaluation and understanding errors.

## Results at a glance

| Model | 5-fold CV MAE | Held-out MAE | Held-out RMSE | Held-out R² |
|---|---:|---:|---:|---:|
| Mean baseline | 9,067 | 9,090 | 12,168 | -0.0005 |
| Linear regression | 4,243 | 3,862 | 5,657 | 0.7838 |
| Random forest | 2,678 | 2,353 | 4,186 | 0.8816 |
| **Gradient boosting (selected)** | **2,672** | **2,386** | **4,191** | **0.8813** |

Scores are in the original dataset's charge units; lower MAE and RMSE are better. Gradient boosting was selected before the test evaluation using 5-fold training cross-validation. It reduced held-out MAE by **73.8%** relative to the mean baseline. Random forest was marginally better on this single held-out split; the difference is not evidence that either model is universally superior.

![Model comparison](figures/02_model_comparison.png)

## Workflow

1. **Data validation:** Check schema, missing values, numeric fields and exact duplicates. The original 1,338 records become 1,337 after removing one exact duplicate.
2. **Train/test design:** Reserve 25% of records (335) as a held-out test set; use 1,002 training records and five-fold cross-validation for model choice.
3. **Exploratory analysis:** Compare the distribution of billed charges and smoking-status groups on the training data.
4. **Model comparison:** Evaluate a mean-cost baseline, multiple linear regression, random forest and gradient boosting. Fit categorical encoding inside the modelling pipelines.
5. **Error analysis:** Compare MAE, RMSE and R²; audit aggregate errors by recorded sex and smoking status, and examine the difference between summed predictions and the actual held-out total.

![Exploratory analysis](figures/01_exploratory_analysis.png)

![Group error analysis](figures/03_subgroup_errors.png)

The aggregate audit is descriptive only. Recorded sex is excluded from model features but retained for the audit. This does not establish fairness.

## Reproduce the analysis

- Python 3.12 recommended.
- Create a virtual environment and install dependencies:

```bash
python -m venv .venv
# macOS/Linux: source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1
pip install -r requirements.txt
jupyter lab
```

Open [healthcare_cost_prediction.ipynb](healthcare_cost_prediction.ipynb) and select **Run All**. The first cell downloads the public CSV if it is absent. Alternatively, download the source CSV manually and place it at `data/insurance.csv`. The notebook includes outputs from a successful full execution. The original dataset is not redistributed.

## Data

[Medical Cost Personal Datasets](https://www.kaggle.com/datasets/mirichoi0218/insurance) — Miri Choi, from material associated with Brett Lantz's *Machine Learning with R*. Kaggle lists Open Database / Database Contents licensing. [CSV mirror used for this analysis](https://github.com/krish1407/Medical-Cost-Personal-Datasets/blob/master/insurance.csv). See [data source and dictionary](data/README.md).

The six available predictors describe age, recorded sex, BMI, dependent count, smoking status and geographic region. The model uses five of them (excluding recorded sex). The target is billed medical charges, not a clinical outcome.

## Limitations and responsible use

This small public teaching dataset lacks detailed provenance, reporting period, diagnoses and longitudinal data. It cannot establish causal effects or represent healthcare populations generally. Model performance is internal only; an external cohort, better provenance and more extensive error and fairness evaluation would be needed for further research. This project is not suitable for real-world insurance pricing, eligibility decisions, or medical advice.

## Files

- `healthcare_cost_prediction.ipynb` — executed notebook with the complete workflow
- `figures/` — exploratory, comparison and subgroup error charts
- `results/` — aggregate model metrics and training/test summaries
- `data/README.md` — data attribution and dictionary
- `requirements.txt` — reproducibility dependencies
