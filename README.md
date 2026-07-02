# 📊 Credit Risk Monitoring Dashboard

<div align="center">


### Interactive Power BI Dashboard for Credit Risk Analysis and Customer Segmentation

Analyzing **30,000 credit card customers** to identify default risk patterns through demographic analysis, payment behavior monitoring, and debt repayment insights.

</div>

---

# 📖 Project Overview

This project presents a Business Intelligence solution developed in **Power BI** to analyze credit card customer behavior and credit default risk.

The dashboard enables stakeholders to:

- Monitor portfolio health
- Identify high-risk customer segments
- Analyze payment delinquency patterns
- Evaluate repayment performance
- Support credit risk management decisions

---

# 💼 Business Problem

Financial institutions need to identify customers who are likely to default on their credit card payments.

Early risk detection helps reduce bad debt, improve credit management, and support better lending decisions.

---

# 📂 Dataset

**Dataset:** UCI Credit Card Default Dataset

**Total Records:** 30,000 Customers

### Data Categories

| Category | Description |
|-----------|------------|
| Customer Information | Age, Gender, Education, Marital Status |
| Credit Limit | Assigned credit limit |
| Payment History | PAY_0 to PAY_6 |
| Billing Information | BILL_AMT1 to BILL_AMT6 |
| Repayment Information | PAY_AMT1 to PAY_AMT6 |
| Target Variable | Default Payment Next Month |

---

# 🎯 Project Objectives

The project aims to answer the following business questions:

- Which customer segments have the highest default risk?
- How does payment delinquency affect default probability?
- Does credit limit influence customer risk?
- How does repayment behavior impact future defaults?
- Which customer groups should receive closer monitoring?

---

# 🛠 Data Preparation

### Power Query Transformations

- Cleaned raw dataset
- Standardized categorical values
- Created Age Group segmentation
- Created Credit Limit Bands
- Prepared data for dashboard reporting

---

# 📐 Data Modeling & DAX

### Key Measures

```DAX
Total Customers
Default Customers
Default Rate
Average Age
Average Credit Limit
Customer Count
```

---

### Dashboard 1 – Executive Overview

Purpose:
Provide a high-level overview of customer portfolio performance.

Key KPIs:
- Total Customers
- Default Customers
- Default Rate
- Average Credit Limit
- Average Age

Key Visuals:
- Default Distribution
- Default Rate by Gender
- Default Rate by Education
- Default Rate by Marital Status

![Dashboard 1](screenshots_dashboard/dashboard1.png)

### Dashboard 2 – Customer Demographics Analysis

Purpose:
Identify demographic groups with higher default risk.

Key Visuals:
- Default Rate by Age Group
- Default Rate by Credit Limit Band
- Customer Risk Segmentation by Age and Gender

![Dashboard 2](screenshots_dashboard/dashboard2.png)

### Dashboard 3 – Payment Behavior Analysis

Purpose:
Analyze the impact of payment history on future default risk.

Key Visuals:
- Default Rate by Payment Status
- Payment Risk Matrix
- Payment Delinquency Heatmap
- High-Risk Customer Segments

![Dashboard 3](screenshots_dashboard/dashboard3.png)

### Dashboard 4 – Debt & Repayment Analysis

Purpose:
Evaluate repayment performance relative to customer debt levels.

Key Visuals:
- Default Rate by Payment Ratio
- Average Bill Amount
- Average Payment Amount
- High Outstanding Balance Segments

![Dashboard 4](screenshots_dashboard/dashboard4.png)

---

## Key Insights

- Overall default rate is 22.12%.
- Customers with lower credit limits have significantly higher default risk.
- Payment delinquency is the strongest indicator of future default.
- Customers with repayment ratios below 10% exhibit the highest default rates.
- Male customers generally show higher default rates than female customers.

---

## Project Structure

Credit_Risk_Monitoring_Dashboard/
│
├── README.md
├── Credit_Risk_Dashboard.pbix
├── dataset/
├── screenshots_dashboard/