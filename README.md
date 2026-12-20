# VirtualWorks Task 5 — Diabetes Screening Prediction

## Project overview
A beginner-friendly binary classification exercise using the supplied **synthetic** `diabetes_screening.csv` dataset. The goal is to predict the recorded diabetes outcome from screening variables and evaluate a logistic regression model against a majority-class baseline.

**Learning project only — not a medical tool.** The data is synthetic and the model is not clinically validated. Do not use it for diagnosis, screening decisions or treatment.

## Files
- `VirtualWorks_Task5_Diabetes_Prediction.ipynb` — executable notebook with code, test-set metrics and confusion matrix.
- `diabetes_screening.csv` — supplied synthetic dataset.
- `Task5_Model_Report.docx` — written report with cleaning decisions, baseline comparison and interpretation.
- `confusion_matrix.png` — model confusion matrix figure.
- `requirements.txt` — Python dependencies.

## Method
- 1,000 rows; 8 predictors; binary target `diabetes`.
- Stratified 80/20 train/test split; `random_state=42`.
- Zeros in glucose, blood pressure, skin thickness, insulin and BMI are treated as missing; median imputation is fitted on training data only.
- Logistic regression with standardisation.
- Baseline: always predict the majority class in the training set.
- Metrics: accuracy, recall, precision, F1 and confusion matrix on the held-out test set.

## Test results
| Metric | Majority-class baseline | Logistic regression |
|---|---:|---:|
| Accuracy | 0.640 | 0.830 |
| Recall (diabetes=1) | 0.000 | 0.708 |
| Precision (diabetes=1) | 0.000 | 0.797 |
| F1 (diabetes=1) | 0.000 | 0.750 |

Logistic regression confusion matrix (actual rows, predicted columns; class order 0, 1):
```text
[[115, 13],
 [ 21, 51]]
```

## Run
Install dependencies:
```bash
pip install -r requirements.txt
```
Open the notebook in Jupyter or Google Colab. Keep `diabetes_screening.csv` in the same folder; in Colab, upload the CSV when prompted. Run all cells.

## Limitations
The dataset is synthetic and may not represent real populations or clinical practice. Zero handling is an assumption; confirm data definitions before applying similar cleaning to real data. Performance may differ across demographic groups and settings. A false negative may miss a positive case. External validation and subgroup evaluation would be needed before any real-world use.
