# Sepsis-ICU-Prediction

## Early Prediction of Sepsis in Intensive Care Patients Using Machine Learning

MSc Data Science dissertation project (module 7005SCN), Coventry University.
Author: Bosola Bakare. Supervisor: Babak Jamshidi. Ethics reference: P16850 (approved 15 October 2026).

## Overview

This project develops and compares machine learning models (logistic regression, random forest and gradient boosting) for the early prediction of sepsis in adult ICU patients, hour by hour and six hours ahead. It focuses on four questions:

1. Do tree-based ensemble models (random forest, gradient boosting) outperform logistic regression?
2. How well do models trained on one hospital system perform on the other?
3. How do class-imbalance methods (SMOTE, class weighting, no correction) affect discrimination and calibration?
4. Which variables drive predictions, and are they clinically plausible (SHAP)?

It also compares ways of handling missing data (including multiple imputation) and checks performance by gender and age group.

## Data

The project uses the PhysioNet/Computing in Cardiology Challenge 2019 dataset: hourly records for 40,336 de-identified adult ICU patients from two hospital systems (set A: 20,336 patients; set B: 20,000 patients). Each hour has 40 variables (vital signs, laboratory values and demographic/administrative data) and a binary outcome, SepsisLabel, based on the Sepsis-3 definition and set six hours before clinical onset. The data is released under a CC BY 4.0 licence.

The data is not included in this repository. The notebook downloads it automatically in its first code cell (no account needed):

```
aws s3 sync --no-sign-request s3://physionet-open/challenge-2019/1.0.0/training /content/sepsis/training
```

Dataset: https://physionet.org/content/challenge-2019/1.0.0/

## Repository contents

* `sepsis_pipeline_final.ipynb` : the whole analysis in one Google Colab notebook, with a markdown heading for each stage
* `requirements.txt` : Python libraries needed
* `LICENSE` : MIT licence for the code
* `.gitignore` : stops data and large files from being uploaded
* `README.md` : this file

No patient-level data or results files are stored here. Aggregated tables and figures are produced when the notebook is run and are reported in the dissertation.

## Workflow (the stages in the notebook)

1. Load and profile the data
2. Clean the data (plausibility limits)
3. Patient-level train/validation/test split (70/15/15, stratified by hospital and sepsis)
4. Causal feature construction (last value, hours since measured, six-hour averages), with fill-in values and scaling fitted on training data only
5. Model training and tuning (logistic regression, random forest, gradient boosting)
6. Imbalance handling comparison (SMOTE vs class weighting vs none)
7. Missing-data comparison, including before and after multiple imputation
8. Evaluation (AUROC, AUPRC, sensitivity, specificity, calibration, patient-level bootstrap confidence intervals)
9. Cross-hospital evaluation (train on one hospital, test on the other), including a physiology-only version
10. SHAP interpretation, a variable-removal check and a fairness check by gender and age

## Software requirements and dependencies

* Python 3 (run in Google Colab)
* Main libraries: pandas, NumPy, scikit-learn (including IterativeImputer), imbalanced-learn, SHAP, matplotlib, joblib, pyarrow, awscli
* The exact packages are in `requirements.txt`. The first code cell installs `awscli`, `imbalanced-learn` and `shap`; the rest are already available in Colab.

## Installation and configuration

1. Go to https://colab.research.google.com and choose File > Upload notebook, then select `sepsis_pipeline_final.ipynb` (or open it from GitHub).
2. Choose a standard runtime (a high-RAM runtime helps with the SMOTE and imputation stages).
3. No keys, passwords or accounts are needed.
4. The train/validation/test shares (default 70/15/15) are constants at the top of the split cell. The random seed is fixed at 42.

## Running and testing

1. Run the cells from top to bottom (Runtime > Run all). The full run takes several hours. Each stage saves its output and skips finished work if re-run, so it can be resumed if Colab disconnects. Colab deletes its files when a session ends, so the last cell zips the results for download.
2. Automated checks inside the notebook print `TEST PASSED` when they succeed: no duplicate patient-hours, no sepsis label that reverts from 1 to 0, no patient in more than one split, no missing values after preprocessing, and a leakage test showing that features rebuilt from past data alone match the full pipeline (10 of 10 patients).
3. When the whole notebook was re-run from the start, the results for the models without correction, class weighting, the cross-hospital test, SHAP and the variable-removal check were identical to the first run.

## Main results (test set, no imbalance correction)

| Model | AUROC | AUPRC |
|---|---|---|
| Logistic regression | 0.781 | 0.092 |
| Random forest | 0.845 | 0.129 |
| Gradient boosting | 0.848 | 0.127 |

A model that guessed would obtain an AUPRC of about 0.018. SMOTE and class weighting did not improve AUPRC and inflated predicted risk. Every model lost accuracy at the other hospital (AUROC falls of 0.010 to 0.111). Multiple imputation gave a modest gain; simple imputation made little difference.

## Known limitations

* The results come from two US hospital systems and are retrospective, so they may not generalise to other settings.
* Metrics are at hourly level, not patient level, and many false alarms are expected.
* Each imbalance method was tested at one setting; the missing-data comparison used one model and a 30% training sample.
* Gender and age comparisons were descriptive, with no formal tests. The dataset has no ethnicity variable.

## Ethics and data protection

This is a secondary analysis of an open, de-identified dataset. No participants were recruited, no re-identification or data linkage is attempted, and no patient-level data is stored in this repository. The models are for academic study only and are not intended for clinical use.

## Licence and third-party resources

* Code: MIT licence (see `LICENSE`).
* Data: CC BY 4.0 (PhysioNet/Computing in Cardiology Challenge 2019). Please cite the references below if reused.
* Libraries are used under their own open-source licences.

## Status

Final version submitted for assessment.

## References

Reyna, M., Josef, C., Jeter, R., Shashikumar, S., Moody, B., Westover, M. B., Sharma, A., Nemati, S., & Clifford, G. D. (2019). Early prediction of sepsis from clinical data: The PhysioNet/Computing in Cardiology Challenge 2019 (Version 1.0.0) [Data set]. PhysioNet. https://doi.org/10.13026/v64v-d857

Reyna, M. A., Josef, C. S., Jeter, R., Shashikumar, S. P., Westover, M. B., Nemati, S., Clifford, G. D., & Sharma, A. (2020). Early prediction of sepsis from clinical data: The PhysioNet/Computing in Cardiology Challenge 2019. Critical Care Medicine, 48(2), 210-217. https://doi.org/10.1097/CCM.0000000000004145



