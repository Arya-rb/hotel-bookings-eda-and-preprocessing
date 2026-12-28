# Hotel Booking Cancellation Prediction

## Dataset

We used the [Hotel Booking Demand dataset](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand) from Kaggle, covering bookings for a City Hotel and a Resort Hotel.

- **Records:** 119,390 (about 87,000 after removing duplicates)
- **Original columns:** 32
- **Problem type:** Binary classification
- **Target:** `is_canceled` (`0` = not canceled, `1` = canceled)

## Objective

To build a supervised machine learning model that predicts whether a hotel booking will be canceled.

## Workflow

1. Data understanding, cleaning and EDA
2. Removal of unused and leakage-prone columns
3. Stratified 80/20 train-test split
4. Missing value imputation and standard scaling
5. One-hot encoding of features and label encoding of the target
6. Feature selection using Random Forest
7. Class weighting for imbalance in selected models
8. Training and tuning of four models
9. Model comparison and advanced tuning of the best model
10. Evaluation, saving, loading and prediction

Preprocessing is learned from training data only. The final comparison keeps preprocessing and feature selection inside a pipeline to avoid data leakage.

## Model Comparison

| Model | CV Accuracy |
|---|---|
| **XGBoost (selected)** | **78.99%** |
| Random Forest | 78.91% |
| Logistic Regression | 75.37% |
| Naive Bayes | 72.99% |

## Final Model: Tuned XGBoost

| Metric | Score |
|---|---|
| CV accuracy | 79.81% |
| Test accuracy | 79.88% |
| ROC-AUC | 0.8601 |
| Precision (canceled) | 0.69 |
| Recall (canceled) | 0.49 |
| F1-score (canceled) | 0.57 |

**Limitation:** about half of actual cancellations are missed. Future work could tune for recall or F1-score, or adjust the decision threshold.

## Team Contributions

| Member | Contribution |
|---|---|
| Ashmi Fathima S | Data understanding, EDA, XGBoost |
| Gokul R.S | Feature separation, train-test split, Logistic Regression |
| Harisanker S Paleri | Imputation, scaling, final model selection, evaluation and deployment |
| Arya R.B | Encoding, Random Forest |
| Mahadevan M | Correlation, feature selection, leakage checks, Naive Bayes |

## Tools

Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, XGBoost, Imbalanced-learn, Joblib, Google Colab and GitHub.

## How to Run

1. Clone the repository:
   ```bash
   git clone <repository-url>
   ```
2. Install the libraries:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn xgboost imbalanced-learn joblib
   ```
3. Open the notebook in Google Colab or Jupyter.
4. Update the dataset file path.
5. Run all cells in order.
