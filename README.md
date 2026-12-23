# Cityfurnish | Rental Business Analytics & AI Insights

## Project Overview

An end-to-end business analytics project focused on understanding rental business performance, payment collections, customer behaviour, operational exceptions, and rental demand forecasting.

The project uses Python, SQL, and Power BI to transform raw business data into actionable insights and proposes an AI-assisted reporting workflow to support faster business decision-making.

## Business Objectives

- Analyse monthly successful payment collections and payment performance.
- Understand new versus existing customer contribution.
- Evaluate customer payment activity through cohort analysis.
- Identify failed payment patterns across customer segments.
- Investigate rental and payment date inconsistencies.
- Forecast weekly new rental demand.
- Develop a KPI framework and interactive Power BI dashboards.
- Design a proposed AI-assisted business reporting workflow.

## Technology Stack

| Category | Tools |
|---|---|
| Programming | Python |
| Data Analysis | Pandas, NumPy, Matplotlib |
| Database | SQL |
| Data Visualization | Power BI |
| Business Intelligence | DAX, Power Query |
| Forecasting | Python, Linear Regression |
| AI Integration | LLM-assisted insight generation (proposed workflow) |
| Documentation | Jupyter Notebook, GitHub |

## Dataset Overview

The analysis covers three business datasets:

| Dataset | Records | Description |
|---|---:|---|
| Customers | 500 | Customer information and acquisition channels |
| Rentals | 660 | Rental transactions, categories, and rental status |
| Payments | 2,155 | Successful and failed payment transactions |

## Key Business Insights

### 1. Payment Performance

- Total payment transactions: 2,155
- Successful transactions: 1,927
- Failed transactions: 228
- Payment success rate: 89.42%
- Successful payment collections: ₹19,89,273

### 2. Customer Analysis

- Analysed new and existing customer payment contributions.
- Developed monthly customer cohort analysis.
- Evaluated customer payment activity over subsequent months.

### 3. Payment Exceptions

- Identified payments recorded after rental end dates.
- Investigated failed payment patterns across acquisition channels, cities, and customer age segments.
- Identified cases requiring further reconciliation between rental records and payment transactions.

### 4. Rental Demand Forecasting

- Aggregated new rentals into weekly time series.
- Used the last four available weeks for holdout validation.
- Evaluated forecast performance using MAE and WAPE.
- Compared a baseline forecast with linear regression.

**Linear Regression Results:**
- MAE: 7.46 rentals
- WAPE: 53.32%

The forecast provides an initial demand-planning estimate. Its accuracy limitations should be considered before operational use.

## Power BI Dashboards
The project includes two dashboard pages:

**Page 1 – Business Performance Overview**
- Successful collections
- Payment success and failure rates
- Monthly collection trends
- Weekly new rental trends

https://github.com/KumarAsishSahoo/cityfurnish_rental-business-analytics-ai-insights-/blob/main/Screenshots/Screenshot%202026-12-11%20155240.png?raw=true

**Page 2 – Business Drivers & Customer Insights**
- Collections by product category and city
- Customer cohort analysis
- Payment exceptions
- Customer and payment behaviour

https://github.com/KumarAsishSahoo/cityfurnish_rental-business-analytics-ai-insights-/blob/main/Screenshots/Screenshot%202026-12-11%20155311.png?raw=true


## Proposed AI-Assisted Automation Workflow

A proposed reporting architecture designed to automate recurring business analytics:

1. Data ingestion from CSV files and business databases.
2. Data validation using Python.
3. Data processing and KPI calculation using SQL and Python.
4. AI-assisted insight generation using validated business metrics.
5. Power BI dashboard refresh.
6. Automated report delivery through email or Microsoft Teams.

**Important:** This workflow is a proposed architecture documented as part of the assignment, not a fully deployed production system.

## Project Structure

```text
Cityfurnish/
│
├── Cityfurnish_Analytics.ipynb
├── cityfurnish.pbix
├── Cityfurnish_data/
├── cityfurnish_assignmet_report.docx
└── README.md
```

## Key Skills Demonstrated

- Data Cleaning and Validation
- Exploratory Data Analysis (EDA)
- SQL-Based Business Analysis
- Customer Cohort Analysis
- Payment Performance Analysis
- KPI Development
- Business Intelligence and Dashboard Development
- Time-Series Forecasting
- AI-Assisted Analytics Workflow Design
- Business Insight Communication

## Project Limitations

- Payment records do not contain complete refund and bank settlement information.
- Payments recorded after rental end dates require business validation.
- Customer payment activity is not necessarily equivalent to subscription retention.
- Forecast accuracy is limited by the available historical observations.
- The AI-assisted reporting architecture has been documented but not deployed.

## Author

**Asish Kumar Sahoo**

Aspiring Data Analyst | Business Intelligence Analyst

- GitHub: [KumarAsishSahoo](https://github.com/KumarAsishSahoo)
- Portfolio: [Personal Portfolio](https://kumarasishsahoo.github.io/Portfolio/)

---

*This project was completed as part of a Data Analytics AI Specialist take-home assignment for Cityfurnish.*