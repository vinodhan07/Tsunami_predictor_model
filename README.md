# Diabetic Status Prediction Model

## 📌 Project Overview
This project involves building, tuning, and evaluating a **Logistic Regression** classification model to predict the likelihood of diabetes in patients. The workflow includes data cleaning, extensive preprocessing, hyperparameter tuning, and performance evaluation.

## 📂 Files in Repository
* `Diabetic Model.ipynb`: The main Jupyter Notebook containing the code for data processing, modeling, and evaluation.
* `diabetes.csv`: The dataset used for training and testing.
* `logistic_regression_model.joblib`: (Generated output) The saved trained model file.

## 📊 Dataset Details
The dataset (`diabetes.csv`) contains health metrics for various individuals.
* **Target Variable:** Derived from `glyhb` (Glycosylated Hemoglobin).
    * **1 (Diabetic):** `glyhb` ≥ 6.5
    * **0 (Non-Diabetic):** `glyhb` < 6.5
* **Features:** Cholesterol, HDL, Age, Gender, Height, Weight, Body Frame, Blood Pressure, Waist/Hip measurements.

## ⚙️ Methodology

### 1. Data Preprocessing
* **Cleaning:** Removed `id` (non-predictive) and columns with >60% missing values (`bp.2s`, `bp.2d`).
* **Imputation:**
    * Numerical columns imputed with the **Median**.
    * Categorical columns (`frame`) imputed with the **Mode**.
* **Encoding:** One-Hot Encoding applied to `location`, `gender`, and `frame`.
* **Scaling:** Numerical features standardized using `StandardScaler`.

### 2. Model Training
* **Algorithm:** Logistic Regression.
* **Tuning:** Grid Search Cross-Validation (`GridSearchCV`) was used to find the best hyperparameters.
    * **Best Parameters:** `C = 0.1`, `penalty = 'l1'`, `solver = 'liblinear'`.

## 📈 Results
The model was evaluated on a held-out test set (20% of data):

| Metric | Score |
| :--- | :--- |
| **ROC AUC** | **97.88%** |
| **Accuracy** | **91.36%** |
| **Precision** | 90.00% |
| **Recall** | 60.00% |

*The model exhibits excellent discrimination capability (High ROC AUC) and high precision, though it is conservative in predicting positive cases (lower Recall).*

## 🛠️ Prerequisites
To run the notebook, ensure you have the following Python libraries installed:

```bash
pip install pandas numpy seaborn matplotlib scikit-learn joblib"# Diabetic-Model" 
