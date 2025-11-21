
# 📊 Customer Churn Analysis — Exploratory Data Analysis (EDA)

This project performs an in-depth Exploratory Data Analysis (EDA) on a **Customer Churn dataset** to understand key factors influencing customer retention and identify patterns that lead to churn.

## 🔍 Project Objective

The goal of this analysis is to:
- Understand customer demographics and service usage patterns
- Identify factors contributing to customer churn
- Generate insights that help businesses improve retention strategies
- Build visualizations to communicate findings effectively

## 📂 Dataset Overview

The dataset contains customer information such as:
- **Demographics** (gender, senior citizen, partner status, dependents)
- **Subscription details** (services used, contract type, payment method)
- **Billing information** (monthly & total charges)
- **Target Variable** → `Churn` (Yes/No)

### Feature Summary

| Variable Type | Example Columns |
|---------------|----------------|
| Categorical   | Gender, InternetService, Contract |
| Numerical     | Tenure, MonthlyCharges, TotalCharges |
| Target        | Churn |

## 🛠 Tech Stack & Tools

| Purpose | Tools Used |
|---------|------------|
| Programming | Python (Pandas, NumPy) |
| Visualization | Matplotlib, Seaborn |
| Notebook Environment | Jupyter Notebook |
| Data Cleaning | Pandas |

## 📌 Key Analysis Steps

✔ Data Cleaning & Handling Missing Values  
✔ Univariate & Bivariate Analysis  
✔ Churn distribution insights  
✔ Correlation heatmaps  
✔ Service-wise churn comparison  
✔ Contract & Payment method impact  

## 📈 Important Insights

- Customers with **month-to-month contracts** show significantly higher churn.
- **Fiber optic Internet service users** have higher churn rates than DSL users.
- **Higher monthly charges** correlate with increased churn probability.

> These insights suggest pricing strategy + long-term contracts + improved fiber service experience may reduce churn.

## 📊 Visual Outputs

- Churn count bar plot
- Tenure vs Churn distribution
- Heatmap of numerical correlations
- Service usage vs churn plots

*(Charts available in the notebook)*

## 📁 Project Structure

```
📦 customer-churn-eda
│── data/                 # dataset files
│── notebooks/
│   └── churn_eda.ipynb   # analysis notebook
│── images/               # exported graphs
│── README.md             # project documentation
│── requirements.txt
```

## ▶ How to Run

```bash
# Clone the repository
git clone <repo-link>

# Install dependencies
pip install -r requirements.txt

# Launch Jupyter Notebook
jupyter notebook
```

## 📜 Future Work

- Build predictive models (Logistic Regression, Random Forest)
- Dashboard using Power BI / Tableau
- Automated churn prediction pipeline

## 👤 Author

**Devanshu Shah**  
Data Analytics Enthusiast
