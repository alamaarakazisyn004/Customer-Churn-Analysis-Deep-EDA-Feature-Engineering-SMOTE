#  Customer Churn Analysis

## 📌 Project Overview
This project focuses on analyzing customer churn behavior using a telecom dataset. It includes deep exploratory data analysis (EDA), feature engineering, and handling class imbalance using SMOTE.

---

##  Objectives
- Perform univariate and bivariate analysis
- Create new composite features
- Handle class imbalance using SMOTE
- Extract meaningful business insights

---

##  Dataset
- Telco Customer Churn Dataset
- Contains 7043 records and 21 features

---

##  Exploratory Data Analysis (EDA)

### Univariate Analysis
- Distribution of tenure, monthly charges, total charges
- Category-wise count analysis

### Bivariate Analysis
- Churn vs Contract type
- Churn vs Monthly Charges
- Churn vs Tenure

---

##  Feature Engineering

Created new features:
- `avg_monthly_spend`
- `tenure_charge_ratio`
- `service_count`
- `is_long_term`

---

##  Handling Class Imbalance

Used SMOTE to balance churn classes:
- Before: Imbalanced dataset
- After: Balanced dataset

---

##  Key Insights
- Customers with low tenure are more likely to churn
- Month-to-month contracts have higher churn rates
- Higher monthly charges increase churn probability
- Customers using more services are less likely to churn

---

##  Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib & Seaborn
- Scikit-learn
- Imbalanced-learn (SMOTE)

---

##  How to Run
1. Clone the repository
2. Install required libraries
3. Run the Python script or Jupyter Notebook

---

##  Conclusion
This project demonstrates how data analysis and feature engineering can improve understanding of customer churn and help build better predictive models.
