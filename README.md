# Sepsis-ICU-Prediction
# Early Prediction of Sepsis in Intensive Care Patients Using Machine Learning

MSc Data Science dissertation project, Coventry University.
Author: Bosola Bakare

## Overview
This project develops and compares machine learning models (logistic regression, random forest and gradient boosting) for the early prediction of sepsis in adult ICU patients. It focuses on three questions:

1. How well do models trained on one hospital system perform on another?
2. How do class-imbalance methods (SMOTE, class weighting, no correction) affect discrimination and calibration?
3. Which variables drive predictions, and are they clinically plausible (SHAP)?

## Data
The project uses the PhysioNet/Computing in Cardiology Challenge 2019 dataset: hourly records for 40,336 de-identified adult ICU patients from two hospital systems (set A: 20,336 patients; set B: 20,000 patients). Each hour has 40 variables (vital signs, laboratory values and demographic/administrative data) and a binary outcome, SepsisLabel, based on the Sepsis-3 definition and set six hours before clinical onset. The data is released under a CC BY 4.0 licence.

**The data is not included in this repository.** To download it:

```
aws s3 sync --no-sign-request s3://physionet-open/challenge-2019/1.0.0/ C:\sepsis
```

Dataset: https://physionet.org/content/challenge-2019/1.0.0/

## Planned workflow
1. Load and profile the data
2. Clean the data (plausibility limits)
3. Patient-level train/validation/test splits, plus train on hospital A / test on hospital B
4. Causal feature construction and imputation (fitted on training data only)
5. Model training and tuning (logistic regression, random forest, gradient boosting)
6. Imbalance handling comparison (SMOTE vs class weighting vs none)
7. Evaluation (AUROC, AUPRC, sensitivity, specificity, calibration, bootstrap confidence intervals)
8. Cross-hospital evaluation
9. SHAP interpretation

## Repository contents
- `notebooks/` : analysis notebooks, one per stage, run in order
- `results/` : aggregated tables and figures only (no patient-level data)
- `requirements.txt` : Python libraries needed

## Ethics and data protection
This is a secondary analysis of an open, de-identified dataset. No participants were recruited, no re-identification or data linkage is attempted, and no patient-level data is stored in this repository. The models are for academic study only and are not intended for clinical use.

## Status
Work in progress.

## References
Reyna, M., Josef, C., Jeter, R., Shashikumar, S., Moody, B., Westover, M. B., Sharma, A., Nemati, S., & Clifford, G. D. (2019). Early prediction of sepsis from clinical data: The PhysioNet/Computing in Cardiology Challenge 2019 (Version 1.0.0) [Data set]. PhysioNet. https://doi.org/10.13026/v64v-d857

Reyna, M. A., Josef, C. S., Jeter, R., Shashikumar, S. P., Westover, M. B., Nemati, S., Clifford, G. D., & Sharma, A. (2020). Early prediction of sepsis from clinical data: The PhysioNet/Computing in Cardiology Challenge 2019. Critical Care Medicine, 48(2), 210-217. https://doi.org/10.1097/CCM.0000000000004145

