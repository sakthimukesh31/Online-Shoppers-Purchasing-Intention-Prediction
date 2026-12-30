# Online-Shoppers-Purchasing-Intention-Prediction
## 1. Project Overview

Online shopping websites receive visitors every day, but not every visitor makes a purchase.

This project uses Machine Learning to predict whether an online shopping session will result in a purchase based on the visitor's browsing behaviour and session information.

The target variable is **Revenue**, which indicates whether a purchase was made during the session.

- `False (0)` – No purchase
- `True (1)` – Purchase

## 2. Problem Statement

To develop a Machine Learning classification model that predicts the purchasing intention of online shoppers using their browsing activity, session characteristics and visitor information.

## 3. Dataset

**Dataset Name:** Online Shoppers Purchasing Intention Dataset

**Source:** UCI Machine Learning Repository

**Dataset Link:** https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset

The dataset contains 12,330 online shopping sessions and 18 original attributes.

### Features Used

The dataset includes information about:

- Administrative page visits and duration
- Informational page visits and duration
- Product-related page visits and duration
- Bounce Rates and Exit Rates
- Page Values and Special Days
- Month
- Operating Systems and Browser
- Region and Traffic Type
- Visitor Type
- Weekend

**Target Variable:** Revenue

## 4. Technologies and Libraries Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

## 5. Project Workflow

### Step 1: Data Loading
Loaded the Online Shoppers Purchasing Intention dataset directly from the UCI repository.

### Step 2: Data Cleaning
- Checked for missing values.
- Identified duplicate records.
- Removed duplicate rows.
- Removed records without a target value.
- Converted the target variable into numerical labels.

### Step 3: Exploratory Data Analysis (EDA)
- Examined the distribution of purchase and non-purchase sessions.
- Analysed Page Values.
- Compared purchase outcomes across visitor types.
- Created a correlation heatmap.
- Identified potential outliers using the IQR method.

### Step 4: Feature Engineering

Created additional features to represent browsing behaviour:

- `TotalPages`: Total number of pages visited.
- `TotalDuration`: Total time spent across page categories.
- `ProductPageShare`: Proportion of product-related pages among total pages visited.

### Step 5: Data Preprocessing

Used Scikit-learn preprocessing tools:

- SimpleImputer for missing-value handling.
- StandardScaler for numerical feature scaling.
- OneHotEncoder for categorical feature encoding.
- ColumnTransformer to apply transformations to different feature groups.
- Pipeline to combine preprocessing and model training.

### Step 6: Model Training and Comparison

Trained and compared four classification algorithms:

1. Logistic Regression
2. K-Nearest Neighbors (KNN)
3. Decision Tree
4. Random Forest

### Step 7: Hyperparameter Tuning

Used GridSearchCV with cross-validation to tune the Random Forest model.

F1-score was selected as the tuning metric to balance precision and recall.

### Step 8: Model Evaluation

Evaluated the final model using:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC

Also generated a confusion matrix and ROC curve to understand model performance.

### Step 9: Feature Importance and Prediction

Examined feature importance using the trained Random Forest model and demonstrated prediction on an unseen test record.

### Step 10: Model Saving

Saved the trained model using Joblib for future use.

## 6. Model Evaluation

The final model is evaluated on a separate test dataset.

The evaluation considers both overall classification performance and the model's ability to identify purchase sessions.

The following metrics are reported:

| Metric | Purpose |
|---|---|
| Accuracy | Overall correct predictions |
| Precision | Correct purchase predictions among predicted purchases |
| Recall | Actual purchases correctly identified |
| F1-score | Balance between precision and recall |
| ROC-AUC | Ability to distinguish between the two classes |

The exact evaluation results are available in the project notebook.

## 7. Project Files

- `Online shopping intention predication project.ipynb` – Main project notebook.
- `README.md` – Project documentation.
- `online_shoppers_intention.csv` – Dataset, if included in the repository.
- `online_shoppers_purchase_model.joblib` – Saved trained model, if included.

## 8. How to Run the Project

The project can be executed using Google Colab or Jupyter Notebook.

1. Download or clone the repository.
2. Open the notebook in Google Colab or Jupyter Notebook.
3. Run the notebook cells in sequence.
4. The dataset is downloaded from the UCI repository by the notebook.
5. Review the analysis, model comparison and evaluation results.

## 9. Conclusion

This project demonstrates how Machine Learning can be applied to understand online shopping behaviour and predict whether a visitor is likely to make a purchase.

It covers the complete Machine Learning workflow, including data preparation, exploratory data analysis, feature engineering, preprocessing, model training, hyperparameter tuning and evaluation.

The project also demonstrates the importance of selecting suitable evaluation metrics when working with imbalanced classification datasets.

## 10. Acknowledgement

Dataset provided by the UCI Machine Learning Repository.

Project completed as part of the ACE – AI & ML Winter Series 2026 workshop.

---

**Project:** Online Shoppers Purchasing Intention Prediction

**Author:** Sakthimukesh K.

**Year:** 2026
