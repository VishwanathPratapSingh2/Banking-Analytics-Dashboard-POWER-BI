# Banking-Analytics-Dashboard-POWER-BI

Banking Analytics & Dashboard
📌 Project Overview

This project focuses on risk analytics in banking and financial services, aiming to understand how data can be used to minimize the risk of losing money while lending to customers.

By leveraging Power BI dashboards and performing data cleaning, transformation, and KPI analysis, this project provides insights into:

Loan distribution and repayment likelihood

Deposits and account balances

Client engagement with the bank

Risk assessment for better decision-making

🎯 Problem Statement

Banks face a high risk of loan defaults if customer profiles are not properly analyzed. The project develops dashboards that help banks make data-driven lending decisions, ensuring that loans are approved only when applicants are likely to repay.

✅ Solution

Developed interactive dashboards in Power BI using cleaned and processed client-banking datasets.

Implemented calculated measures and KPIs (using DAX functions like SUM, SUMX, DISTINCTCOUNT, SWITCH, DATEDIFF) to track deposits, loans, fees, and engagement.

Created Loan Analysis, Deposit Analysis, and Summary Dashboards for decision-makers.

📂 Dataset Details

The dataset contains banking and client details across multiple tables linked with primary and foreign keys:

Banking Relationship

Client-Banking

Gender

Investment Advisor

Period

Data Cleaning Steps:

Created Engagement Timeframe and Engagement Days columns.

Categorized income into Low (<100,000) and Mid (<300,000) income bands.

Introduced Processing Fees calculation (0.05 for high fee structure).

📈 Key KPIs & Metrics

Total Clients = Distinct count of clients

Total Loan = Bank Loan + Business Lending + Credit Cards Balance

Total Deposit = Bank Deposit + Savings + Foreign Currency + Checking Accounts

Total Fees = Loan × Processing Fees

Checking Account Amount

Savings Account Amount

Credit Cards Balance

Foreign Currency Account Amount

Engagement Days & Account Length

📊 Visualizations

Dashboards created in Power BI:

Home Dashboard – Overview of KPIs

Loan Analysis Dashboard – Breakdown by income band, nationality, and gender

Deposit Analysis Dashboard – Savings, checking, and foreign currency accounts

Summary Dashboard – Overall insights into client engagement and bank performance

🏆 Results & Insights

Banks can easily track loan amounts, deposits, and fees.

Identification of high-risk customers before loan approval.

Insights into which types of banks attract more clients (e.g., private vs public).

Analysis of which nationalities hold the highest bank loans.

Helps in building strategies for client acquisition and retention.

🔮 Future Work

Integrating predictive analytics (ML models) to forecast loan default probability.

Expanding dashboards to include real-time transaction monitoring.

Enhancing customer segmentation for personalized banking services.

🛠️ Tools & Technologies

Power BI – Dashboard creation & visualization

Excel/CSV – Data preprocessing

DAX (Data Analysis Expressions) – Calculated measures and KPIs

Python (EDA in Jupyter Notebooks) – Exploratory data analysis



