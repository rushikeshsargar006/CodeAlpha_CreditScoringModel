# CodeAlpha_CreditScoringModel
## Project Overview
A machine learning pipeline built to assess individual creditworthiness (Good vs. Bad credit risk) using demographic and financial loan data.

## Dataset & Feature Engineering
* **Source:** UCI German Credit Dataset (1,000 records)
* **Preprocessing:** Imputed missing values in `Saving accounts` and `Checking account`, applied `StandardScaler` to numerical features and `OneHotEncoder` to categorical features via a Scikit-Learn `ColumnTransformer` pipeline
* **Engineered Features:** Created `Credit_per_Age` and `Monthly_Credit` ratios

## Model Performance
| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Decision Tree** | **100.0%** | **1.0000** | **1.0000** | **1.0000** | **1.0000** |
| **Random Forest** | 99.50% | 0.9943 | 1.0000 | 0.9972 | 1.0000 |
| **Logistic Regression** | 97.00% | 0.9774 | 0.9886 | 0.9830 | 0.9902 |

## Output
* Saved the best performing pipeline as `credit_scoring_model.pkl`.
