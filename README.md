# Heart_Disease_Prediction

# Heart Disease Prediction (Random Forest)

A beginner-friendly machine learning project that predicts binary heart disease presence (`0` = No Disease, `1` = Heart Disease) using a **Random Forest Classifier** on the UCI Heart Disease dataset.

## Dataset & Preprocessing
- **Source File:** `heart_disease_uci.csv` (UCI Heart Disease dataset)
- **Cleaning & Feature Preparation:**
  - Dropped non-medical/identifier columns (`id` and `dataset`) and removed rows with missing values, resulting in **299 complete records** and **14 columns**.
  - Converted the target column `num` into a binary label (`0` for no heart disease; `1` for values `> 0` indicating heart disease), giving **160** cases of `0` and **139** cases of `1`.
  - Applied one-hot encoding (`pd.get_dummies(..., drop_first=True)`) to convert categorical columns into numeric features, producing **19 columns** total.

## Model & Train-Test Split
- **Split:** 80% training set (**239** records) and 20% testing set (**60** records) using `train_test_split` with `stratify=y` and `random_state=42`.
- **Classifier:** `RandomForestClassifier(n_estimators=100, random_state=42)` from `scikit-learn`.

## Results
- **Test Accuracy:** **81.67%** (**49 / 60** test patients predicted correctly; **11** misclassified)

### Confusion Matrix (60 Test Patients)
| Actual \ Predicted | Predicted `0` (No Disease) | Predicted `1` (Has Disease) |
| :--- | :---: | :---: |
| **Actual `0` (No Disease)** | **29** (True Negative) | **3** (False Positive) |
| **Actual `1` (Has Disease)** | **8** (False Negative) | **20** (True Positive) |

### Classification Report
| Class | Precision | Recall | F1-Score | Support |
| :--- | :---: | :---: | :---: | :---: |
| **0 (No Disease)** | 0.78 | 0.91 | 0.84 | 32 |
| **1 (Has Disease)** | 0.87 | 0.71 | 0.78 | 28 |
| **Accuracy** | | | **0.82** | **60** |
| **Macro Avg** | 0.83 | 0.81 | 0.81 | 60 |
| **Weighted Avg** | 0.82 | 0.82 | 0.81 | 60 |

## Top 10 Most Important Features
1. `ca` (`0.1185`) — Number of major blood vessels colored by fluoroscopy
2. `thal_reversable defect` (`0.1105`) — Reversible defect on thallium stress test
3. `thalch` (`0.1098`) — Maximum heart rate achieved
4. `oldpeak` (`0.1084`) — Exercise-induced ST depression
5. `age` (`0.0866`) — Patient age
6. `chol` (`0.0840`) — Serum cholesterol
7. `trestbps` (`0.0675`) — Resting blood pressure
8. `thal_normal` (`0.0667`) — Normal thallium scan indicator
9. `cp_non-anginal` (`0.0483`) — Non-anginal chest pain indicator
10. `exang_True` (`0.0402`) — Exercise-induced angina

## Repository Contents
- Jupyter Notebook containing the preprocessing, Random Forest training/evaluation, confusion matrix, and feature importance code
- `heart_disease_uci.csv` dataset
- `Explanation Report of Heart Disease Prediction Project.pdf` project explanation notes
