# Which telecom customers should receive a retention offer?

**M. S. Ramaiah University of Applied Sciences · Group dissertation · Vijay Rangaswamy and team**

The project uses monthly recharge and usage records to identify high-value customers at risk of becoming inactive. The decision is how to prioritise limited outreach when some customers are more valuable and some churners are hard to identify.

[Analysis notebook](notebooks/telecom_churn_prediction.ipynb) · [Dissertation](report/telecom_churn_dissertation.pdf) · [Model slides](presentations/telecom_churn_ml_presentation.pptx) · [Retention strategy](presentations/scm_retention_optimization.pptx)

## What the classifier caught

The tuned random forest produced the following counts on the notebook's stratified 30% test split. Each row represents one observed outcome.

| Observed outcome | Flagged | Unflagged | Total |
|---|---:|---:|---:|
| Churn | 292 | 311 | 603 |
| Active | 112 | 7,156 | 7,268 |
| Total | 404 | 7,467 | 7,871 |

**Precision was 72.3% and recall was 48.4%.** Of 404 flagged accounts, 292 met the churn definition. The classifier missed 311 churners, more than half of the observed cases. The notebook reports ROC AUC of 0.93 for this run. Its later forest refit uses a different configuration and yields different counts.

## From prediction to outreach

1. **Select the cohort.** Rank customers by average recharge in months 6 and 7. Retain those at or above the 70th percentile.
2. **Define the outcome.** Label a customer as churned when both call minutes and internet usage are zero in month 9. This is an inactivity proxy.
3. **Compare models.** The notebook explores logistic regression, PCA, a decision tree and random forests.
4. **Prioritise outreach.** The separate retention rule uses a score of at least 0.70 for high risk. Within that group, month 7 recharge above 478 triggers immediate action.

| Proposed action | Accounts |
|---|---:|
| Immediate | 68 |
| Targeted | 162 |
| No action | 7,641 |

The rule flags 230 accounts, so the classifier's 72.3% precision cannot be assigned to this smaller group. A campaign would need a separate evaluation and a control group to measure incremental retention.

## Reproduction notes

The figures above come from saved notebook outputs. The repository does not include the original 99,999-row file. To rerun, obtain the matching four-month dataset and place `telecom_churn_data.csv` in the notebook's working directory. The notebook uses Python, pandas, NumPy, Matplotlib, seaborn, scikit-learn, statsmodels, IPython and six. Package versions were not recorded.

Several preparation steps occur before the split. A stronger follow-up would fit all learned transformations inside each training fold, then evaluate the outreach rule on a later cohort. The current results describe a retrospective experiment. No financial savings were measured.
