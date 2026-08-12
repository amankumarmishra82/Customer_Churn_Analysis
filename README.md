# 📊 Customer Churn Analysis

An end-to-end **Data Analytics & Business Intelligence project** focused on analyzing customer churn behavior, identifying key churn drivers, and generating actionable business insights using **Python, SQL, Excel, and Power BI**.

---

## 📌 Project Overview

The **Customer Churn Analysis Dashboard** analyzes customer behavior and identifies the key factors influencing customer churn and retention.

Using the **Telco Customer Churn dataset containing 7,043 customer records**, the project transforms raw customer data into meaningful insights through **data cleaning, exploratory data analysis, SQL analysis, KPI development, and interactive Power BI dashboards**.

---

## 🎯 Problem Statement

Customer churn is a major challenge for subscription-based businesses. Losing existing customers can negatively impact revenue and long-term business growth.

The objective of this project is to:

* Analyze customer churn patterns
* Identify high-risk customer segments
* Understand the major factors contributing to churn
* Analyze customer behavior based on tenure, contracts, charges, and services
* Build an interactive dashboard for business decision-making
* Provide actionable recommendations to improve customer retention

---

## 🎯 Project Objectives

* Calculate overall customer churn rate
* Identify churned and active customers
* Analyze churn by contract type
* Analyze churn by payment method
* Analyze churn by internet service
* Study the relationship between tenure and churn
* Analyze monthly charges and churn
* Segment customers based on demographic and service attributes
* Develop an interactive Power BI dashboard
* Generate business recommendations

---

## 🛠️ Tools & Technologies

| Tool          | Purpose                     |
| ------------- | --------------------------- |
| 🐍 Python     | Data Cleaning & EDA         |
| 🐼 Pandas     | Data Manipulation           |
| 🔢 NumPy      | Numerical Operations        |
| 📈 Matplotlib | Data Visualization          |
| 🗄️ SQL       | Data Analysis & KPI Queries |
| 📊 Power BI   | Interactive Dashboard       |
| 📗 Excel      | Data Inspection             |
| 🌐 GitHub     | Project Documentation       |

---

## 📂 Dataset Information

**Dataset:** Telco Customer Churn Dataset

| Attribute       | Details            |
| --------------- | ------------------ |
| Industry        | Telecommunications |
| Records         | 7,043 customers    |
| Features        | 21 columns         |
| Target Variable | Churn              |
| Churn Values    | Yes / No           |

### Dataset Categories

**Customer Information**

* Customer ID
* Gender
* Senior Citizen
* Partner
* Dependents

**Account Information**

* Tenure
* Contract
* Paperless Billing
* Payment Method

**Services**

* Phone Service
* Multiple Lines
* Internet Service
* Online Security
* Online Backup
* Device Protection
* Tech Support
* Streaming TV
* Streaming Movies

**Billing**

* Monthly Charges
* Total Charges

**Target**

* Churn

---

## 🧹 Data Cleaning

Data cleaning was performed using **Python and Pandas**.

### Steps Performed

1. Loaded the raw CSV dataset.
2. Inspected dataset dimensions and data types.
3. Checked for duplicate records.
4. Checked for missing values.
5. Identified blank values in `TotalCharges`.
6. Replaced blank values with `NaN`.
7. Converted `TotalCharges` from object/text to numeric.
8. Removed records containing missing values.
9. Standardized categorical/text columns.
10. Created customer tenure groups.
11. Validated the cleaned dataset.
12. Exported the cleaned dataset for further analysis.

### Example

```python
df["TotalCharges"] = df["TotalCharges"].replace(" ", np.nan)

df["TotalCharges"] = pd.to_numeric(
    df["TotalCharges"],
    errors="coerce"
)

df.dropna(inplace=True)

df.to_csv(
    "Customer_Churn_Clean.csv",
    index=False
)
```

---

## 🔎 Exploratory Data Analysis

EDA was performed to understand customer behavior and identify patterns associated with churn.

### Areas Analyzed

* Churn distribution
* Contract type
* Payment method
* Internet service
* Customer tenure
* Monthly charges
* Total charges
* Gender
* Senior citizen status
* Partner and dependents
* Tech support
* Online security
* Paperless billing

---

# 📊 Power BI Dashboard

The Power BI report consists of two main pages.

## 📄 Page 1 — Executive Dashboard

### KPIs

* 👥 Total Customers
* 📉 Churn Rate
* ❌ Total Churned Customers
* ✅ Active Customers
* 💰 Average Monthly Charges
* 💵 Total Revenue
* 🔄 Retention Rate

### Visualizations

* Churn by Contract Type
* Churn by Payment Method
* Churn by Internet Service
* Churn by Gender
* Churn by Senior Citizen
* Customer Segmentation
* Interactive Slicers

### Filters

* Gender
* Contract
* Internet Service
* Payment Method

---

## 📄 Page 2 — Customer Insights

### Visualizations

* 📊 Churn by Tenure Group
* 💰 Average Monthly Charges by Churn
* 📈 Monthly Charges vs Total Charges
* 👥 Partner vs Churn
* 🛠️ Tech Support vs Churn
* 🔐 Online Security vs Churn
* 🧾 Paperless Billing vs Churn

---

## 📸 Dashboard Preview

### Executive Dashboard

> Add your Power BI dashboard screenshot here.

```text
![Executive Dashboard](Dashboard/dashboard_page_1.png)
```

### Customer Insights

> Add your second dashboard screenshot here.

```text
![Customer Insights](Dashboard/dashboard_page_2.png)
```

---

# 📈 Key Insights

* 📊 Approximately **26.5% of customers have churned**, indicating a significant customer retention challenge.
* 📄 **Month-to-Month contract customers** show the highest churn compared with One-Year and Two-Year contracts.
* 💳 **Electronic Check** users show the highest churn among payment methods.
* 🌐 **Fiber Optic** customers show higher churn compared with DSL customers.
* ⏳ Customers with **0–12 months of tenure** are more likely to churn.
* 💰 Customers with **higher monthly charges** show a greater likelihood of churn.
* 🛠️ Customers without **Tech Support** show higher churn.
* 🔐 Customers without **Online Security** show higher churn.
* 📑 Long-term contract customers demonstrate stronger retention.

---

# 💡 Business Recommendations

### 1. Promote Long-Term Contracts

Encourage Month-to-Month customers to move toward One-Year or Two-Year contracts through discounts, loyalty benefits, and promotional offers.

### 2. Improve New Customer Retention

Customers in their first 12 months show higher churn. Introduce stronger onboarding, personalized communication, and early engagement programs.

### 3. Review High Monthly Charges

Analyze customers with higher monthly charges and provide personalized plans, discounts, or bundled services where appropriate.

### 4. Improve Fiber Optic Customer Experience

Investigate service quality, pricing, technical issues, and customer satisfaction among Fiber Optic users.

### 5. Promote Support Services

Encourage customers to use Tech Support and Online Security services to improve their overall service experience.

### 6. Investigate Payment Behavior

Analyze why Electronic Check users have higher churn and improve the payment experience or encourage alternative payment methods.

---

# 📐 Important DAX Measures

### Total Customers

```DAX
Total Customers =
DISTINCTCOUNT(Sheet1[customerID])
```

### Total Churned Customers

```DAX
Total Churned Customers =
CALCULATE(
    COUNT(Sheet1[customerID]),
    Sheet1[Churn] = "Yes"
)
```

### Active Customers

```DAX
Active Customers =
CALCULATE(
    COUNT(Sheet1[customerID]),
    Sheet1[Churn] = "No"
)
```

### Churn Rate

```DAX
Churn Rate % =
DIVIDE(
    [Total Churned Customers],
    [Total Customers],
    0
)
```

### Retention Rate

```DAX
Retention Rate % =
DIVIDE(
    [Active Customers],
    [Total Customers],
    0
)
```

### Average Monthly Charges

```DAX
Average Monthly Charges =
AVERAGE(Sheet1[MonthlyCharges])
```

### Total Revenue

```DAX
Total Revenue =
SUM(Sheet1[TotalCharges])
```

---

# 📁 Project Structure

```text
Customer-Churn-Analysis/
│
├── 📂 Data/
│   ├── Telco-Customer-Churn.csv
│   └── Customer_Churn_Clean.csv
│
├── 📂 Python/
│   └── Customer_Churn_Analysis.ipynb
│
├── 📂 PowerBI/
│   └── Customer_Churn_Dashboard.pbix
│
├── 📂 Dashboard/
│   ├── dashboard_page_1.png
│   └── dashboard_page_2.png
│
├── 📂 Report/
│   └── Customer_Churn_Analysis_Report.pdf
│
└── README.md
```

---

# 🚀 Project Workflow

```text
Raw Dataset
     ↓
Data Cleaning
     ↓
Exploratory Data Analysis
     ↓
SQL Analysis
     ↓
KPI Development
     ↓
Power BI Visualization
     ↓
Business Insights
     ↓
Recommendations
```

---

# 🧠 Skills Demonstrated

* Data Cleaning
* Data Transformation
* Exploratory Data Analysis
* Pandas
* NumPy
* SQL
* Power BI
* DAX
* KPI Development
* Customer Segmentation
* Data Visualization
* Dashboard Design
* Business Intelligence
* Data Storytelling
* Business Recommendations

---

# 📌 Conclusion

This project demonstrates how customer data can be transformed into actionable business intelligence using Python, SQL, and Power BI.

The analysis identifies important churn drivers such as **contract type, tenure, payment method, internet service, monthly charges, and additional services**. These insights can help businesses identify high-risk customer segments and develop targeted retention strategies.

---

## 👨‍💻 Author

**Aman Kumar**

**Data Analyst | SQL | Python | Power BI | Excel**

---

⭐ If you found this project useful, consider giving the repository a star!
