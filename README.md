# Telco-Customer-Churn-Exploratory-Data-Analysis-EDA
📌 Project Overview
Customer churn is a critical business problem in the telecom industry.
This project performs Exploratory Data Analysis (EDA) on a telecom customer dataset to understand why customers leave the service and to identify key churn drivers that can help improve customer retention.

🎯 Objective
- Analyze customer demographics, services, contracts, and billing data

- Identify patterns and factors contributing to customer churn

- Provide actionable business insights to reduce churn

🛠️ Tools & Technologies Used

- Python

- Pandas & NumPy – Data manipulation

- Matplotlib – Data visualization

- Jupyter Notebook – Analysis environment

📁 Dataset Description

The dataset contains 7,000+ customer records with the following information:

🔹 Customer Demographics

- Gender

- Senior Citizen

- Partner

- Dependents

🔹 Services Used

- Internet Service

- Online Security

- Tech Support

- Streaming TV / Movies

🔹 Account & Billing

- Tenure

- Contract Type

- Payment Method

- Monthly Charges

- Total Charges

🔹 Target Variable

- Churn (Yes / No)

🧹 Data Cleaning & Preparation

The following preprocessing steps were performed:

- Converted TotalCharges from text to numeric

- Handled missing values in TotalCharges (mainly for new customers with tenure = 0)

- Converted SeniorCitizen from 0/1 to Yes/No

📊 Exploratory Data Analysis

1️⃣ Churn Distribution

- Around 26–27% of customers have churned

- Indicates a significant customer retention challenge

2️⃣ Churn by Gender

- Churn distribution is almost equal across genders

- Gender is not a strong churn driver

3️⃣ Churn by Contract Type

- Month-to-month contracts have the highest churn

- One-year and two-year contracts significantly reduce churn

4️⃣ Churn by Gender + Contract

- High churn for both genders on month-to-month contracts

- Confirms that contract type impacts churn more than gender

5️⃣ Tenure Analysis

- Customers with 0–12 months tenure churn the most

- Churn decreases as tenure increases

6️⃣ Monthly Charges Analysis

- Customers with higher monthly charges show higher churn

- Especially risky when combined with low tenure

7️⃣ Service-Based Insights

- Fiber optic customers without tech support have the highest churn

- Value-added services improve customer retention

🔍 Key Insights

- Month-to-month contracts are the largest churn driver

- New customers (first 12 months) are at highest churn risk

- High pricing without support increases dissatisfaction

- Demographics like gender have minimal impact

