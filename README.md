# Kenya Loans Portfolio Analytics

## 📊 Project Overview

An interactive Power BI analytics project developed to analyze a Kenya loan portfolio and generate insights into portfolio performance, credit risk, customer characteristics, branch performance, and loan products.

The project demonstrates an end-to-end data analytics workflow, covering data preparation and transformation, DAX-based KPI development, dashboard development, analysis, evaluation, and business recommendations.

---

## 🎯 Business Objective

The objective of this project was to transform loan portfolio data into an interactive analytical solution that supports data-driven lending and credit-risk decisions.

The analysis focuses on:

- Portfolio size and outstanding exposure
- Loan defaults and credit risk
- Customer characteristics
- Branch and county performance
- Loan product performance
- Credit-score analysis
- Repayment channels
- Interest-rate and loan-term analysis

---

## 🗂️ Dataset

The project uses a **10,000-record Kenya loan portfolio dataset** containing customer, financial, credit, branch, product, and repayment information.

The raw Excel dataset is not included in this repository.

### Key Data Areas

- Customer demographics
- Income
- Credit score
- Loan amount
- Outstanding balance
- Loan product
- Interest rate
- Loan term
- Loan status
- Default status
- Branch and county
- Repayment channel
- Disbursement date

---

## 🧹 Data Preparation

The data was prepared and transformed using **Power Query within Power BI**.

Key preparation activities included:

- Data cleaning and transformation
- Data type validation
- Creation of analytical categories
- Preparation of date fields
- Creation of age groups
- Creation of income bands
- Creation of credit-score bands
- Creation of interest-rate bands
- Creation of loan-term categories
- Preparation of fields for branch, county, product, and repayment analysis

---

## 📐 DAX & KPI Development

DAX measures were developed to support portfolio and credit-risk analysis.

### Key KPIs

- Total Portfolio
- Outstanding Balance
- Average Loan
- Default Rate
- Active Loans
- Defaulted Loans
- NPL Ratio
- Average Credit Score
- High-Risk Customers

These measures were used throughout the dashboard to provide dynamic and interactive analysis.

---

## 📈 Dashboard

The Power BI report contains five analytical pages covering portfolio performance, credit risk, customer insights, branch performance, and loan performance.

### 1. Executive Overview

Provides a high-level view of the loan portfolio, including portfolio KPIs, loan status, portfolio composition, trends, and geographic analysis.

![Executive Overview](./Dashboard_Screenshots/Page%201_Executive_Overview.png)

---

### 2. Credit Risks

Focuses on credit-risk performance, including credit scores, defaulted loans, high-risk customers, NPL ratio, credit-score bands, county risk, and product-level defaults.

![Credit Risks](./Dashboard_Screenshots/Page%202_Credit_Risks.png)

---

### 3. Customer Insights

Analyzes customer characteristics including age, income, gender, occupation, and average loan size.

![Customer Insights](./Dashboard_Screenshots/Page%203_Customer_Insights.png)

---

### 4. Branch Performance

Provides branch-level analysis of portfolio size, outstanding balances, branch performance, and monthly trends.

![Branch Performance](./Dashboard_Screenshots/Page%204_Branch_Performance.png)

---

### 5. Loan Performance

Analyzes loan performance by interest-rate bands, outstanding balance, repayment channels, loan terms, and portfolio KPIs.

![Loan Performance](./Dashboard_Screenshots/Page%205_Loan_Performance.png)

---

## 🔎 Key Findings

- The portfolio contains **10,000 loans** with a total portfolio value of approximately **KES 49.89 billion**.
- Total outstanding balance is approximately **KES 24.80 billion**.
- **3,360 loans** are recorded as defaulted, resulting in an overall default rate of approximately **33.6%**.
- Defaulted loans represent approximately **KES 8.36 billion** of outstanding balance.
- The dashboard reports an **NPL ratio of approximately 33.7%** under the project definition.
- **Meru** has the largest portfolio at approximately **KES 6.42 billion** and a branch-level default rate of about **31.2%**.
- **Westlands and Kisumu** record comparatively higher branch-level default rates of approximately **35.4%**.
- **Business loans** have the largest product portfolio at approximately **KES 8.72 billion**.
- **Personal loans** record the highest product-level default rate at approximately **34.8%**.
- The average credit score is approximately **578**.
- The average loan amount is approximately **KES 4.99 million**.

---

## 💡 Recommendations

Based on the analysis:

1. **Strengthen early-warning monitoring** for higher-risk customer segments and loan products.

2. **Review underwriting and collections strategies** for products and branches with elevated default rates.

3. **Use multiple risk indicators** including credit score, income, age, and occupation when assessing customer credit risk.

4. **Closely monitor defaulted outstanding balances** because of their material exposure within the portfolio.

5. **Investigate better-performing branches**, such as Meru, to identify practices and customer/product characteristics that could potentially be replicated elsewhere.

6. **Use the dashboard for recurring portfolio reviews** to monitor KPIs, credit risk, branch performance, and product performance.

---

## 🧠 CRISP-DM Methodology

This project follows the **CRISP-DM (Cross-Industry Standard Process for Data Mining)** framework.

### 1. Business Understanding

Defined the portfolio management and credit-risk questions that the analysis needed to address.

### 2. Data Understanding

Explored loan, customer, branch, product, financial, credit, and repayment variables.

### 3. Data Preparation

Cleaned and transformed the dataset using Power Query and prepared analytical categories required for the dashboard.

### 4. Modeling

Developed DAX measures and analytical categories in Power BI to support KPI calculations and segmentation.

### 5. Evaluation

Evaluated portfolio size, outstanding exposure, defaults, credit risk, customer characteristics, branch performance, and loan-product performance.

### 6. Deployment

Developed an interactive five-page Power BI dashboard designed to support portfolio monitoring and data-driven decision-making.

---

## 🛠️ Tools Used

- **Microsoft Power BI**
- **Power Query**
- **DAX**
- **Data Modeling**
- **Data Visualization**
- **Microsoft Excel**

---

## 📄 Project Documentation

For the detailed methodology, analysis, findings, and recommendations, see the full CRISP-DM project report:

**[View Kenya Loans CRISP-DM Project Report](./Kenya_Loans_CRISP_DM_Project_Report.pdf)**

---

## 🎯 Project Outcome

The project transformed a **10,000-record loan portfolio dataset** into an interactive Power BI decision-support solution.

The project demonstrates practical capabilities in:

- Data cleaning
- Data transformation
- Data modeling
- DAX
- KPI development
- Credit-risk analysis
- Dashboard development
- Business analysis
- Data storytelling
- Insight generation

---

## 👩‍💻 Author

### Mary Njeri Wanjiku

**Data Analyst | Power BI | SQL | Excel | Business Analytics**

[LinkedIn](https://linkedin.com/in/mary-wanjiku-06a253313) | [GitHub](https://github.com/wanjiku166)
