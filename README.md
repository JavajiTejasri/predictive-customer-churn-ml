# 📊 Predictive Customer Churn Model for a Telecom Company

> An end-to-end Machine Learning project that predicts customer churn for a telecom company using Logistic Regression, Random Forest, and XGBoost with SHAP Explainable AI.

---

# 📑 Table of Contents

- Project Overview
- Business Problem
- Dataset
- Project Workflow
- Technologies Used
- Project Structure
- Exploratory Data Analysis
- Feature Engineering
- Machine Learning Models
- Model Evaluation
- Explainable AI (SHAP)
- Business Insights
- Results
- How to Run
- Future Improvements
- Author

---
## 🔗 GitHub Repository

**Repository Link:**

https://github.com/JavajiTejasri/predictive-customer-churn-ml

# 🚀 Project Overview

Customer churn is one of the biggest challenges faced by telecom companies.

This project builds a Machine Learning pipeline capable of identifying customers who are likely to leave the company.

The final solution includes:

- Data Cleaning
- Exploratory Data Analysis
- Feature Engineering
- Multiple ML Models
- Hyperparameter Tuning
- Cross Validation
- SHAP Explainability
- Business Recommendations

---

# 💼 Business Problem

ConnectTel is losing customers every month.

Instead of waiting until customers cancel their subscriptions, this model predicts customers who are at high risk of churning so the business can take preventive actions.

---

# 📂 Dataset

**Dataset Name**

WA_Fn-UseC_-Telco-Customer-Churn.csv

Dataset contains

- Customer Demographics
- Contract Details
- Internet Services
- Payment Methods
- Monthly Charges
- Total Charges
- Churn Status

Target Variable

**Churn**

---

# 🔄 Project Workflow

```
Dataset
   │
   ▼
Data Cleaning
   │
   ▼
EDA
   │
   ▼
Feature Engineering
   │
   ▼
Encoding & Scaling
   │
   ▼
Train/Test Split
   │
   ▼
Machine Learning Models
   │
   ▼
Hyperparameter Tuning
   │
   ▼
Cross Validation
   │
   ▼
Model Evaluation
   │
   ▼
SHAP Explainability
   │
   ▼
Business Recommendations
```

---

# 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- XGBoost
- SHAP
- Joblib
- Jupyter Notebook

---

# 📁 Project Structure

```text
Predictive-Customer-Churn/
│
├── data/
│   └── WA_Fn-UseC_-Telco-Customer-Churn.csv
│
├── images/
│
├── models/
│   └── customer_churn_xgboost.pkl
│
├── notebooks/
│   └── customer_churn_analysis.ipynb
│
├── README.md
│
└── requirements.txt
```

---

# 📊 Exploratory Data Analysis

The project includes visualizations such as

- Gender vs Churn
- Contract Type vs Churn
- Internet Service vs Churn
- Monthly Charges Distribution
- Payment Method vs Churn
- Correlation Heatmap
- Tenure Distribution

---

# ⚙ Feature Engineering

Created new features including

- ServiceCount
- TotalChargesPerTenure
- AvgMonthlyCharge

---

# 🤖 Machine Learning Models

Three models were trained and compared.

- Logistic Regression
- Random Forest
- XGBoost

---
# 📊 Model Performance

| Model | Accuracy | Precision | Recall | F1 Score | ROC-AUC |
|-------|---------:|----------:|--------:|---------:|--------:|
| Logistic Regression | *(your value)* | *(your value)* | *(your value)* | *(your value)* | *(your value)* |
| Random Forest | *(your value)* | *(your value)* | *(your value)* | *(your value)* | *(your value)* |
| XGBoost | *(your value)* | *(your value)* | *(your value)* | *(your value)* | **0.8268 (CV ROC-AUC)** |

# 📈 Model Evaluation

Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC Score
- Confusion Matrix
- ROC Curve

Cross Validation was performed using Stratified K-Fold Cross Validation.

Average ROC-AUC Score

**0.8268**

---

# 🧠 Explainable AI (SHAP)

SHAP was used to explain predictions made by the XGBoost model.

Generated

- SHAP Summary Plot
- SHAP Feature Importance Plot

---

# 💡 Business Insights

- Month-to-Month customers have the highest churn risk.
- Customers with high monthly charges are more likely to churn.
- Fiber Optic users churn more than DSL users.
- Customers without Online Security and Tech Support are more likely to leave.
- Customers with shorter tenure have a higher probability of churn.

---

# 📌 Recommendations

- Offer discounts to Month-to-Month customers.
- Reward long-term customers.
- Bundle Online Security and Tech Support.
- Contact high-risk customers before contract renewal.
- Create targeted retention campaigns.

---

# ▶️ How to Run

Clone the repository

```bash
git clone <repository-link>
```

Install dependencies

```bash
pip install -r requirements.txt
```

Open

```
notebooks/customer_churn_analysis.ipynb
```

Run all notebook cells.

---

# 📷 Project Visualizations

## Contract Type vs Churn

![Contract vs Churn](contract_vs_churn.png)

---

## Gender vs Churn

![Gender vs Churn](gender_vs_churn.png)

---

## Internet Service vs Churn

![Internet vs Churn](internet_vs_churn.png)

---

## Monthly Charges Distribution

![Monthly Charges](monthlycharges_distribution.png)

---

## Payment Method vs Churn

![Payment Method](payment_method_vs_churn.png)

---

## Senior Citizen vs Churn

![Senior Citizen](seniorcitizen_vs_churn.png)

---

## Tenure Distribution

![Tenure Distribution](tenure_distribution.png)

---

## Correlation Heatmap

![Correlation Heatmap](correlation_heatmap.png)

---

## Logistic Regression Confusion Matrix

![Logistic Confusion Matrix](logistic_confusion_matrix.png)

---

## Logistic Regression ROC Curve

![Logistic ROC Curve](logistic_roc_curve.png)

---

## XGBoost Confusion Matrix

![XGBoost Confusion Matrix](xgboost_confusion_matrix.png)

---

## XGBoost ROC Curve

![XGBoost ROC Curve](xgboost_roc_curve.png)

---

## SHAP Summary Plot

![SHAP Summary](shap_summary.png)

---

## SHAP Feature Importance

![SHAP Bar](shap_bar.png)

---
## SHAP Feature Importance

![SHAP Bar](images/shap_bar.png)

# 🔮 Future Improvements

- Deploy using Streamlit
- Create a Flask API
- Automate retraining
- Build a Power BI Dashboard
- Integrate with cloud platforms

---

# 👨‍💻 Author

**Tejasri Javaji**

B.Tech CSE (AI & ML)

Christ University, Bangalore
