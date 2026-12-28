# Breast Cancer Tumour Classification 

Predicting whether a breast tumor is **benign** or **malignant** from nine cell measurements, using XGBoost and Random Forest.

## Dataset

This notebook uses data from the Original Breast Cancer Wisconsin dataset: https://archive.ics.uci.edu/dataset/15/breast+cancer+wisconsin+original 

The dataset contains 699 rows with ID, 9 features scored from 1-10, and one class label. The features include: clump thickness, size uniformity, shape uniformity, marginal adhesion, epithelial size, bare nucleoli, bland chromatin, normal nucleoli and mitoses.

## Data Prep

- Removed 16 rows where `bare_nucleoli` was recorded as `?`.
- Removed exact duplicate rows, leaving 675 rows.
- Recoded the class from 2/4 to **0 (benign)** and **1 (malignant)**: 439 benign (65%) and 236 malignant (35%).
- Added `uniformity_avg`, the mean of size and shape uniformity.
- Dropped `id` from the features.
- Split the data 80/20, stratified by class (`random_state=42`).

## Modelling 

Both models were tuned with 5-fold `GridSearchCV`, selecting on F1 score.
 
Best XGBoost parameters: `max_depth=1`, `learning_rate=0.1`, `n_estimators=200`, `min_child_weight=3`, `subsample=1.0`, `colsample_bytree=1.0`.

## Results: 

| Model | Evaluation | Precision | Recall | F1 | Accuracy |
|---|---|---|---|---|---|
| XGBoost | Cross-validation | 0.961 | 0.974 | 0.966 | 0.976 |
| XGBoost | Test | 0.935 | 0.915 | 0.925 | 0.948 |
| Random Forest | Cross-validation | 0.960 | 0.963 | 0.961 | 0.972 |
| Random Forest | Test | 0.935 | 0.915 | 0.925 | 0.948 |
 
XGBoost was selected for its slightly higher cross-validation F1. Both models scored the same on the test set.

### XGBoost confusion matrix (test set, 135 rows)
 
| | Predicted benign | Predicted malignant |
|---|---|---|
| **Actual benign** | 85 | 3 |
| **Actual malignant** | 4 | 43 |

## Limitations: 

- The dataset and test set are small, so a few cases can noticeably change the scores.
- The model has not been validated on outside data. It is a learning project and **not for medical diagnosis**.

