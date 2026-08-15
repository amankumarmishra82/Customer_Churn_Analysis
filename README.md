
# 📊 Customer Churn Analysis & Prediction

An end-to-end Data Analytics, Business Intelligence, and Machine Learning project** focused on analyzing customer churn behavior, identifying key churn drivers, building interactive Power BI dashboards, and predicting customers who are at higher risk of churn.

The project combines **Python, Pandas, SQL, Power BI, DAX, and Machine Learning** to transform raw customer data into meaningful business insights and predictive customer-risk information.

📌 Project Overview

Customer churn is a major challenge for subscription-based businesses. Understanding why customers leave and identifying customers who are likely to churn can help businesses improve customer retention and reduce potential revenue loss.

This project analyzes the **Telco Customer Churn dataset** containing **7,043 customer records and 21 columns**.

The project follows an end-to-end data analytics and machine learning workflow:

Raw Customer Data
       ↓
Data Cleaning
       ↓
Exploratory Data Analysis
       ↓
SQL Analysis
       ↓
Power BI Dashboard
       ↓
Business Insights
       ↓
Machine Learning
       ↓
Model Evaluation
       ↓
Churn Prediction
       ↓
Customer Risk Classification


## 🎯 Problem Statement

Customer churn can significantly affect the revenue and growth of subscription-based businesses.

The objective of this project is to analyze customer behavior, identify the major factors associated with churn, and develop a machine learning model that can help identify customers who are at higher risk of leaving the company.

The project aims to:

* Analyze customer churn patterns
* Identify major churn drivers
* Understand customer behavior across different segments
* Analyze churn based on tenure, contract, payment method, services, and charges
* Build interactive Power BI dashboards
* Compare multiple machine learning classification models
* Predict customer churn probability
* Classify customers based on churn risk
* Generate actionable business recommendations for customer retention


## 🎯 Project Objectives

* Calculate overall customer churn rate
* Identify churned and active customers
* Analyze churn by contract type
* Analyze churn by payment method
* Analyze churn by internet service
* Study the relationship between tenure and churn
* Analyze monthly and total charges
* Analyze customer service usage
* Perform customer segmentation
* Build interactive Power BI dashboards
* Develop machine learning models for churn prediction
* Compare model performance using classification metrics
* Generate customer churn probabilities
* Categorize customers into different risk levels
* Provide actionable business recommendations


## 🛠️ Tools & Technologies

| Tool / Technology | Purpose                               |
| ----------------- | ------------------------------------- |
| 🐍 Python         | Data Cleaning, EDA & Machine Learning |
| 🐼 Pandas         | Data Manipulation & Cleaning          |
| 🔢 NumPy          | Numerical Operations                  |
| 📈 Matplotlib     | Data Visualization                    |
| 🤖 Scikit-learn   | Machine Learning                      |
| 🗄️ SQL           | Data Analysis & KPI Queries           |
| 📊 Power BI       | Interactive Dashboard                 |
| 📐 DAX            | KPI & Business Measures               |
| 📗 Excel          | Data Inspection                       |
| 🌐 GitHub         | Project Documentation                 |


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

### 👤 Customer Information

* Customer ID
* Gender
* Senior Citizen
* Partner
* Dependents

### 💳 Account Information

* Tenure
* Contract
* Paperless Billing
* Payment Method

### 🌐 Services

* Phone Service
* Multiple Lines
* Internet Service
* Online Security
* Online Backup
* Device Protection
* Tech Support
* Streaming TV
* Streaming Movies

💰 Billing

* Monthly Charges
* Total Charges

🎯 Target Variable

Churn


🧹 Data Cleaning

Data cleaning was performed using **Python and Pandas**.

 Steps Performed

1. Loaded the raw CSV dataset.
2. Inspected dataset dimensions and data types.
3. Checked for duplicate records.
4. Checked for missing values.
5. Identified blank values in `TotalCharges`.
6. Replaced blank values with `NaN`.
7. Converted `TotalCharges` from object/text to numeric.
8. Removed records containing missing values.
9. Validated the cleaned dataset.
10. Created customer tenure groups for analysis.
11. Prepared the cleaned dataset for further analysis and machine learning.
12. Exported the cleaned dataset for Power BI and other analysis.

### Example

python
df["TotalCharges"] = df["TotalCharges"].replace(
    " ",
    np.nan
)

df["TotalCharges"] = pd.to_numeric(
    df["TotalCharges"],
    errors="coerce"
)

df.dropna(inplace=True)

df.to_csv(
    "Customer_Churn_Clean.csv",
    index=False
)

 🔎 Exploratory Data Analysis

EDA was performed to understand customer behavior and identify patterns associated with churn.

Areas Analyzed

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
* Customer services


#📊 Power BI Dashboard

The Power BI report consists of two main pages.

📄 Page 1 — Executive Dashboard

KPIs

* 👥 Total Customers
* 📉 Churn Rate
* ❌ Total Churned Customers
* ✅ Active Customers
* 💰 Average Monthly Charges
* 💵 Total Revenue
* 🔄 Retention Rate

Visualizations

* Churn by Contract Type
* Churn by Payment Method
* Churn by Internet Service
* Churn by Gender
* Churn by Senior Citizen
* Customer Segmentation
* Interactive KPI Cards

Filters / Slicers

* Gender
* Contract
* Internet Service
* Payment Method

---

 📄 Page 2 — Customer Insights

Visualizations

* 📊 Churn by Tenure Group
* 💰 Average Monthly Charges by Churn
* 📈 Monthly Charges vs Total Charges
* 👥 Partner vs Churn
* 🛠️ Tech Support vs Churn
* 🔐 Online Security vs Churn
* 🧾 Paperless Billing vs Churn
* 📋 Customer Details Table

 Customer Details Table

* Customer ID
* Gender
* Tenure
* Contract
* Internet Service
* Payment Method
* Monthly Charges
* Total Charges
* Churn


# 🤖 Machine Learning — Churn Prediction

After completing the data analysis and Power BI dashboard, a machine learning component was added to predict customer churn.

The target variable was converted into binary form:


No  → 0
Yes → 1


The customerID column was excluded from model training because it is an identifier and does not provide meaningful predictive information.

 Machine Learning Workflow

Clean Dataset
      ↓
Feature Selection
      ↓
Target Encoding
      ↓
Train-Test Split
      ↓
Data Preprocessing
      ↓
Model Training
      ↓
Model Evaluation
      ↓
Model Comparison
      ↓
Best Model Selection
      ↓
Churn Probability
      ↓
Risk Classification

🧠 Machine Learning Models

Three classification models were developed and evaluated:

 1. Logistic Regression

Used as a baseline classification model to establish initial predictive performance.

 2. Decision Tree

Used to capture non-linear relationships between customer characteristics and churn.

 3. Random Forest

An ensemble learning model that combines multiple decision trees to improve predictive performance and robustness.

 📈 Model Performance

| Model               |   Accuracy |  Precision |     Recall |   F1 Score |    ROC-AUC |
| ------------------- | ---------: | ---------: | ---------: | ---------: | ---------: |
| Logistic Regression | **80.45%** | **64.95%** |     57.49% |     60.99% | **83.59%** |
| Decision Tree       |     78.96% |     60.21% |     61.50% |     60.85% |     82.96% |
| Random Forest       |     74.77% |     51.71% | **77.01%** | **61.87%** |     83.43% |

🏆 Selected Model — Random Forest

Random Forest was selected as the final churn prediction model because it achieved the highest **Recall (77.01%)** and **F1 Score (61.87%)** among the evaluated models.

Recall is particularly important for this project because the business objective is to identify as many customers who are actually likely to churn as possible.

Although Logistic Regression achieved higher accuracy, Random Forest provided substantially higher recall, making it more useful for identifying potential churners.

 🎯 Churn Probability & Risk Classification

The selected Random Forest model generates a **churn probability** for each customer.

For example:

Customer A → 3.38%  → Low Risk
Customer B → 82.63% → High Risk
Customer C → 2.74%  → Low Risk
Customer D → 28.94% → Low Risk
Customer E → 65.52% → Medium Risk


To make the model output easier to understand from a business perspective, customers were categorized into three risk levels.

| Churn Probability | Risk Category  |
| ----------------- | -------------- |
| ≥ 70%             | 🔴 High Risk   |
| 40% – 69.99%      | 🟠 Medium Risk |
| < 40%             | 🟢 Low Risk    |

This allows the business team to prioritize customers who require immediate retention attention.


 📈 Key Insights

* 📊 Approximately **26.5% of customers have churned**, indicating a significant customer retention challenge.
* 📄 **Month-to-Month contract customers** show the highest churn compared with One-Year and Two-Year contract customers.
* 💳 **Electronic Check** users show higher churn among payment methods.
* 🌐 **Fiber Optic** customers show higher churn compared with DSL customers.
* ⏳ Customers with **0–12 months of tenure** are more likely to churn.
* 💰 Customers with **higher monthly charges** show a greater likelihood of churn.
* 🛠️ Customers without **Tech Support** show higher churn.
* 🔐 Customers without **Online Security** show higher churn.
* 📑 Long-term contract customers demonstrate stronger retention.
* 🤖 Machine learning provides an additional predictive layer by assigning customers a **churn probability and risk category**.


💡 Business Recommendations

 1. Promote Long-Term Contracts

Encourage Month-to-Month customers to move toward One-Year or Two-Year contracts through discounts, loyalty benefits, and targeted offers.

 2. Improve New Customer Retention

Customers in their first 12 months show higher churn. Businesses should focus on:

* Better onboarding
* Early customer engagement
* Personalized communication
* Proactive support

 3. Monitor High-Risk Customers

Use the ML churn probability to identify customers who have a high predicted risk of churn.

Prioritize:

High-Risk Customer
       ↓
Personalized Offer
       ↓
Customer Support
       ↓
Retention Campaign


4. Review Higher Monthly Charges

Analyze customers with higher monthly charges and provide suitable plans, bundles, or loyalty offers where appropriate.

 5. Improve Customer Support

Promote Tech Support and Online Security services to improve customer experience and potentially reduce churn.

 6. Investigate Payment Behavior

Analyze why Electronic Check users show higher churn and encourage convenient alternative payment methods where appropriate.

 📐 Important DAX Measures

 Total Customers

DAX
Total Customers =
DISTINCTCOUNT(Sheet1[customerID])

Total Churned Customers

DAX
Total Churned Customers =
CALCULATE(
    COUNT(Sheet1[customerID]),
    Sheet1[Churn] = "Yes"
)
 Active Customers

DAX
Active Customers =
CALCULATE(
    COUNT(Sheet1[customerID]),
    Sheet1[Churn] = "No"
)
 Churn Rate

DAX
Churn Rate % =
DIVIDE(
    [Total Churned Customers],
    [Total Customers],
    0
)

 Retention Rate

DAX
Retention Rate % =
DIVIDE(
    [Active Customers],
    [Total Customers],
    0
)

 Average Monthly Charges

DAX
Average Monthly Charges =
AVERAGE(Sheet1[MonthlyCharges])
Total Revenue

DAX
Total Revenue =
SUM(Sheet1[TotalCharges])


# 📁 Project Structure

Customer_Churn_Analysis/
│
├── 📂 dashboard/
│   ├── dashboard_page_1.png
│   └── dashboard_page_2.png
│
├── 📂 data/
│   ├── Customer_Churn.csv
│   ├── Customer_Churn_Clean.csv
│   └── Customer_Churn_ML_Predictions.csv
│
├── 📂 powerbi/
│   └── Customer_Churn_Dashboard.pbix
│
├── 📂 report/
│   └── Customer_Churn_Analysis_Report.pdf
│
├── Churn_analysis.ipynb
│
└── README.md

🚀 Complete Project Workflow

                  CUSTOMER CHURN PROJECT
                           │
                           ▼
                   Raw Telco Dataset
                           │
                           ▼
                    Data Cleaning
                     Python/Pandas
                           │
                           ▼
                          EDA
                    Python/Matplotlib
                           │
              ┌────────────┴────────────┐
              ▼                         ▼
        SQL Analysis               Power BI
              │                         │
              ▼                         ▼
        KPI Analysis             Interactive
        & Segmentation             Dashboard
              │                         │
              └────────────┬────────────┘
                           ▼
                   Business Insights
                           │
                           ▼
                  Machine Learning
                           │
              ┌────────────┼────────────┐
              ▼            ▼            ▼
          Logistic      Decision      Random
         Regression       Tree        Forest
              │            │            │
              └────────────┼────────────┘
                           ▼
                    Model Comparison
                           │
                           ▼
                     Best Model
                           │
                           ▼
                   Churn Probability
                           │
                           ▼
                    Risk Category
                           │
              ┌────────────┼────────────┐
              ▼            ▼            ▼
          High Risk    Medium Risk    Low Risk
              │
              ▼
       Retention Strategy


🧠 Skills Demonstrated

Data Analytics

* Data Cleaning
* Data Transformation
* Exploratory Data Analysis
* Customer Segmentation
* KPI Analysis
* Business Analysis

Python

* Pandas
* NumPy
* Matplotlib
* Data Preprocessing

 SQL

* Data Aggregation
* Filtering
* KPI Queries
* Customer Analysis

 Power BI

* Dashboard Development
* Data Visualization
* Interactive Slicers
* KPI Cards
* DAX
* Business Reporting

 Machine Learning

* Train-Test Split
* Feature Preprocessing
* Categorical Encoding
* Feature Scaling
* Logistic Regression
* Decision Tree
* Random Forest
* Classification Metrics
* Churn Probability
* Risk Classification

 Business Intelligence

* Insight Generation
* Customer Retention Analysis
* Risk-Based Segmentation
* Business Recommendations
* Data Storytelling

 📸 Dashboard Preview

 Executive Dashboard

![Executive Dashboard](dashboard/dashboard_page_1.png)

 Customer Insights

![Customer Insights](dashboard/dashboard_page_2.png)



 📄 Project Report

A detailed project report covering the complete project is available in the `report` folder.

The report includes:

* Project Overview
* Dataset Information
* Data Cleaning
* Exploratory Data Analysis
* Power BI Dashboard
* KPI Analysis
* Business Insights
* Machine Learning
* Model Evaluation
* Churn Prediction
* Business Recommendations
* Conclusion

---

# 📌 Conclusion

This project demonstrates an end-to-end approach to **customer churn analysis and prediction**.

Python and Pandas were used for data cleaning and exploratory analysis, SQL was used for analytical queries, Power BI was used to build interactive dashboards, and Scikit-learn was used to develop and evaluate machine learning models.

The analysis identified important churn drivers such as **contract type, tenure, payment method, internet service, monthly charges, Tech Support, and Online Security**.

The machine learning component further extends the project by assigning each customer a **predicted churn probability and risk category**, helping businesses prioritize customers who may require retention efforts.

Overall, the project demonstrates how raw customer data can be transformed into **actionable business intelligence, predictive insights, and data-driven customer retention strategies**.



 👨‍💻 Author

 Aman Kumar

**Data Analyst | Python | SQL | Power BI | Excel | Machine Learning**

---

⭐ If you found this project useful, consider giving the repository a star!

```
```
