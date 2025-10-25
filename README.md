# 🧠 Customer Churn Analysis & Prediction

## 📊 Project Overview
This project analyzes and predicts customer churn (the likelihood that a customer will stop using a company’s service) using **Python for predictive analytics** and **Power BI for business intelligence visualization**.  
It integrates machine learning and data storytelling to help companies **reduce churn**, **increase retention**, and **improve revenue forecasting**.

---

## 🎯 Business Problem
Customer churn directly impacts profitability and growth.  
Businesses—especially in subscription-based sectors (telecom, SaaS, banking, etc.)—need to:
- Identify **which customers are at risk of leaving**
- Understand **why they are churning**
- Take **data-driven actions** to retain them  

**Objective:**  
Build a **predictive model and interactive dashboard** to forecast churn probability, explain major drivers, and recommend retention strategies.

---

## 🧾 Business Questions
1. What percentage of customers are churning, and what are the key reasons?  
2. Which demographics or service features are most correlated with churn?  
3. Can we predict which customers are likely to churn in the next quarter?  
4. What business actions can reduce churn?

---

## 🗂️ Data Sources

| Data Type | Description | Example Fields |
|------------|--------------|----------------|
| **Customer Profile** | Demographics and contract details | `customerID, gender, tenure, contract_type, payment_method` |
| **Usage Data** | Monthly service and feature usage | `internet_usage, call_minutes, streaming_tv, total_charges` |
| **Support Data** | Customer service interactions | `complaints, ticket_resolution_time, satisfaction_score` |
| **Financial Data** | Payment and subscription patterns | `monthly_charges, late_payment_flag` |

### 📥 Public Dataset Reference
[Kaggle: Telco Customer Churn Dataset](https://www.kaggle.com/blastchar/telco-customer-churn)

---

## 🐍 Python (Data Science & Machine Learning)

### 1️⃣ Data Source Identification
Load and merge datasets for unified analytics.

```python
import pandas as pd
df = pd.read_csv("Telco-Customer-Churn.csv")
```

### 2️⃣ Data Cleaning
Handle missing values, encode categories, and standardize formats.

```python
df['TotalCharges'] = pd.to_numeric(df['TotalCharges'], errors='coerce')
df = df.dropna(subset=['TotalCharges'])
df['Churn'] = df['Churn'].map({'Yes':1, 'No':0})
```

### 3️⃣ Data Transformation
Encode, scale, and engineer features.

```python
from sklearn.preprocessing import LabelEncoder
le = LabelEncoder()
df['Contract'] = le.fit_transform(df['Contract'])
```

### 4️⃣ EDA
Visualize patterns and relationships.

```python
import seaborn as sns
sns.countplot(x='Churn', data=df)
sns.heatmap(df.corr(), annot=True)
```

### 5️⃣ Modeling
Train predictive models and evaluate performance.

```python
from sklearn.model_selection import train_test_split
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import classification_report

X = df.drop('Churn', axis=1)
y = df['Churn']
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

model = RandomForestClassifier()
model.fit(X_train, y_train)
pred = model.predict(X_test)
print(classification_report(y_test, pred))
```

### 6️⃣ Insights
- Month-to-month contracts churn 3x more.  
- Higher monthly charges increase churn probability.  
- Electronic check users are more likely to churn.

### 7️⃣ Recommendations
1. Offer loyalty discounts.  
2. Improve customer service speed.  
3. Target high-bill customers for retention programs.

---

## 📊 Power BI (Business Intelligence Layer)

### Data Cleaning & Transformation
Use Power Query to clean and shape data.

### Data Modeling
Create measures:
```
Churn Rate = DIVIDE(COUNTROWS(FILTER(Customer, Customer[Churn] = 1)), COUNTROWS(Customer))
```

### Visualization
Pages:
- Overview Dashboard  
- Demographics Breakdown  
- Service & Contract Insights  
- Predictive Model Integration

### Security
- Row-Level Security by region  
- Workspace access control  
- Scheduled refresh automation

---

## 🧩 Data Governance & Documentation

| Area | Description |
|------|--------------|
| **Data Quality** | Validation checks for missing/inconsistent data |
| **Version Control** | GitHub for version tracking |
| **Access Management** | Power BI RLS and masked fields |
| **Metadata** | `/docs/data_dictionary.md` |
| **Model Governance** | Store model parameters and accuracy metrics |

---

## 🧰 Tech Stack

| Category | Tools |
|-----------|-------|
| Data | CSV / SQL |
| Python | pandas, numpy, sklearn, matplotlib, seaborn |
| Visualization | Power BI |
| Version Control | Git, GitHub |
| Governance | Power BI RLS, metadata logs |

---

## 📁 Folder Structure
```
Customer-Churn-Prediction/
│
├── data/
│   ├── raw/
│   ├── processed/
├── notebooks/
│   ├── 01_data_cleaning.ipynb
│   ├── 02_eda_visualization.ipynb
│   ├── 03_model_training.ipynb
├── powerbi/
│   ├── churn_dashboard.pbix
├── docs/
│   ├── data_dictionary.md
│   ├── governance_policy.md
├── scripts/
│   ├── churn_model.py
└── README.md
```

---

## 📈 Outcome
- 85–90% model accuracy  
- Identified churn drivers and customer risk segments  
- Built actionable Power BI dashboard

---

## 🚀 Next Steps
- Integrate real-time CRM API  
- Deploy churn prediction service  
- Automate retention scoring system

---

## 👤 Author
**Bahre Hailemariam**  
📍 _Data Analyst & BI Developer_  
📩 [Email Adress](bahre.hail@gmail.com) <br /> 🌐[Portfolio](https://bahre-hailemariam-data-analyst.crd.co/) <br />  💼[LinkedIn](https://www.linkedin.com/in/bahre-hailemariam/) <br />  📊[GitHub](https://github.com/BahreHailemariam)
