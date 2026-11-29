# 🏦 Bank Loan Analytics – Portfolio Intelligence

**A Data Analytics and Visualization System for Financial Loan Portfolio Management**

[![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-Backend-black?logo=flask)](https://flask.palletsprojects.com/)
[![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![JavaScript](https://img.shields.io/badge/JavaScript-Frontend-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## 📌 Overview

**Bank Loan Analytics – Portfolio Intelligence** is a web-based financial data analytics and visualization system designed to help banks and financial institutions monitor loan portfolios, analyze repayment performance, and identify potential credit risks.

The application processes loan datasets from CSV files, performs data cleaning and analysis using Python and Pandas, stores processed records in a MySQL database, and presents meaningful financial insights through an interactive dashboard.

The system transforms raw financial data into understandable information using KPIs, charts, tables, and loan risk analysis.

## 🎯 Project Objectives

- Analyze overall bank loan portfolio performance.
- Monitor loan applications and funded amounts.
- Track total payments and repayment performance.
- Identify fully paid, current, and charged-off loans.
- Analyze loan distribution by grade and purpose.
- Compare charged-off rates across loan categories.
- Provide interactive financial dashboards.
- Store processed loan information in MySQL.

## ✨ Key Features

### 1. 📊 Loan Portfolio Dashboard
- Total loan applications.
- Total funded amount.
- Total amount received.
- Average interest rate.
- Average Debt-to-Income (DTI) ratio.
- Loan status distribution.

### 2. ⚠️ Credit Risk Analysis
- Charged-off loan analysis.
- Loan grade comparison.
- Repayment performance analysis.
- Risk distribution by loan category.
- Identification of categories with higher observed charge-off rates.

### 3. 📋 Loan Management Table
- View individual loan records.
- Search by Loan ID.
- Filter by loan grade.
- Filter by loan status.
- Filter by loan purpose.
- Filter by state.
- View loan amount and interest rate.

### 4. 📈 Loan Breakdown Analysis
Analyze loan portfolios based on:
- Loan grade.
- Loan purpose.
- Home ownership.
- Verification status.
- Loan status.
- Geographic distribution.

### 5. 📂 CSV File Upload
The system accepts two CSV datasets:

- `finance_1.csv` – Contains loan details.
- `finance_2.csv` – Contains repayment information and loan status.

Both datasets are combined using the common Loan ID.

### 6. 🗄️ MySQL Database Integration
- Store processed loan records.
- Maintain persistent financial data.
- Retrieve records through backend APIs.
- Manage data using MySQL Workbench.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Dashboard structure |
| CSS3 | Dashboard styling |
| JavaScript | Frontend interactions |
| Python | Data processing and analysis |
| Flask | Backend REST API |
| Pandas | CSV processing and data analysis |
| MySQL | Database management |
| MySQL Connector | Python-MySQL connectivity |
| Chart.js (if used) | Data visualization |
| MySQL Workbench | Database administration |

## 🏗️ System Architecture

```text
        ┌──────────────────────┐
        │    CSV Datasets      │
        │                      │
        │   finance_1.csv      │
        │   finance_2.csv      │
        └──────────┬───────────┘
                   │
                   ▼
        ┌──────────────────────┐
        │   Python + Pandas    │
        │                      │
        │  Data Cleaning       │
        │  Data Processing     │
        │  Data Analysis       │
        │  Dataset Merging     │
        └──────────┬───────────┘
                   │
                   ▼
        ┌──────────────────────┐
        │     MySQL Database   │
        │                      │
        │    loan_analytics    │
        └──────────┬───────────┘
                   │
                   ▼
        ┌──────────────────────┐
        │      Flask API       │
        │                      │
        │   REST Endpoints     │
        │   Data Retrieval     │
        │   Analytics Results  │
        └──────────┬───────────┘
                   │
                   ▼
        ┌──────────────────────┐
        │  Analytics Dashboard │
        │                      │
        │   KPIs               │
        │   Charts             │
        │   Tables             │
        │   Risk Insights      │
        └──────────────────────┘
```

## 📁 Project Structure

```text
Bank-Loan-Analysis/
│
├── app.py                  # Flask backend application
├── database.sql            # Database initialization script
├── requirements.txt        # Python dependencies
├── .env                    # Environment configuration
├── .gitignore              # Git ignored files
├── README.md               # Project documentation
│
├── finance_1.csv           # Loan details dataset
├── finance_2.csv           # Repayment dataset
│
├── templates/              # HTML templates (if applicable)
│
└── static/                 # CSS, JavaScript and assets
```

*Note: Adjust the folder structure above to match your actual project.*

## 📂 Dataset Information

The project uses two CSV files.

**finance_1.csv – Loan Details**

Contains information about individual loan applications, such as:

- Loan ID
- Loan amount
- Loan grade
- Interest rate
- Loan purpose
- Home ownership
- Annual income
- Debt-to-Income ratio
- Employment information

**finance_2.csv – Repayment Information**

Contains repayment-related information, such as:

- Loan ID
- Total payment
- Loan status
- Repayment information

The backend combines these datasets using Loan ID to create a unified loan analytics dataset.

## 📊 Example Analytics

Consider the following sample loan records:

| Loan ID | Funded Amount | Total Payment | Status |
|---|---:|---:|---|
| L001 | $10,000 | $10,000 | Fully Paid |
| L002 | $15,000 | $5,000 | Current |
| L003 | $8,000 | $2,000 | Charged Off |
| L004 | $20,000 | $12,000 | Current |

Example dashboard results:

| KPI | Value |
|---|---:|
| Total Applications | 4 |
| Total Funded Amount | $53,000 |
| Total Amount Received | $29,000 |
| Fully Paid Loans | 1 |
| Current Loans | 2 |
| Charged-Off Loans | 1 |

*Note: These are illustrative values, not actual results from the project dataset.*

## 🔌 Backend API

The Flask backend provides REST API endpoints for frontend communication.

The exact endpoints depend on your implementation.

Typical API responsibilities include:

| API Function | Description |
|---|---|
| Dashboard Analytics | Returns overall loan KPIs |
| Loan Records | Retrieves loan information |
| Loan Status | Provides repayment status statistics |
| Loan Grade | Returns grade-wise analysis |
| Loan Purpose | Provides purpose-wise breakdown |
| CSV Upload | Processes uploaded CSV datasets |

## 🧮 Important Financial Metrics

**1. Total Funded Amount**

Total money distributed through approved loans.

**2. Total Amount Received**

Total payments received from borrowers.

**3. Average Interest Rate**

Average interest rate across the loan portfolio.

**4. Debt-to-Income Ratio (DTI)**

Measures the relationship between a borrower's monthly debt obligations and monthly income.

**5. Charged-Off Rate**

Percentage of loans classified as charged off among the relevant loan population.

A basic calculation is:

```text
Charged-Off Rate =
(Charged-Off Loans / Total Loans) × 100
```

The denominator should be clearly defined when comparing different loan groups.

## 🔮 Future Improvements

- Add machine learning-based loan default prediction.
- Implement advanced credit risk scoring.
- Add downloadable PDF and Excel reports.
- Introduce role-based user authentication.
- Add real-time analytics.
- Implement advanced date and category filters.
- Deploy the application to a cloud platform.

## 🤖 AI and Machine Learning

The current version focuses on data analytics and statistical analysis.

It does not currently train machine learning models or predict individual loan defaults.

Machine learning-based credit risk prediction can be considered as a future enhancement.

## 👨‍💻 Developer

**Bimal Lal Kunwar**

B.Sc. CSIT Student | Computer Science Enthusiast | Developer

- GitHub: [@BIMAL-18](https://github.com/BIMAL-18)
- Project Repository: [Bank-Loan-Analysis](https://github.com/BIMAL-18/Bank-Loan-Analysis)

## 📄 License

This project is intended for educational and portfolio purposes.

You may add an MIT License to the repository if you want to distribute it under that license.

---

⭐ **If you find this project interesting, consider giving the repository a star!**

**Built with Python, Flask, Pandas and MySQL.**
