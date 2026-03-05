# 📊 PaisaBazaar Credit Risk Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)

> **Analyzing credit health patterns of 1,00,000+ PaisaBazaar customers to identify what truly separates Good credit from Poor credit.**

---

## 🎯 Problem Statement

In India's rapidly growing fintech ecosystem, credit risk management is critical. This project analyzes real-world customer data from PaisaBazaar to answer:

- 🔴 What factors most strongly predict a **Poor credit score**?
- 🟢 What habits do **Good credit customers** share?
- 📊 How do **age, occupation, spending, and EMI behavior** impact credit health?
- 💡 How can financial institutions **identify at-risk customers early**?

---

## 📁 Project Structure

```
PaisaBazaar-Credit-Dashboard/
│
├── 📊 paisabazar.pbix          # Power BI Dashboard (4 pages)
├── 📄 cleaned_data.csv         # Python-cleaned dataset
└── 📝 README.md                # Project documentation
```

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| **Python (Pandas)** | Data cleaning & preprocessing |
| **NumPy** | Numerical operations |
| **Power BI Desktop** | Dashboard & visualization |
| **DAX** | Custom measures & KPIs |

---

## 📊 Dashboard Pages

### Page 1 — Executive Summary
> High-level overview of the entire customer credit portfolio

- 8 KPI Cards: High Risk Customers, % Good Credit, % Poor Credit, Avg Debt, Avg Utilization, EMI Ratio, Investment Rate, Credit Health Index
- Credit Score Distribution (Donut Chart)
- Avg Income by Credit Score (Bar Chart)
- Interactive Slicers: Credit Score + Age Group

### Page 2 — Risk Analysis
> Deep dive into WHO is at risk and WHY

- Avg Delayed Payments by Age Group
- Avg Delayed Payments by Delay Group
- Credit Health by Credit Mix

### Page 3 — Financial Behavior
> Understanding HOW customers manage money

- Spending Pattern by Credit Score
- Avg Monthly Investment by Credit Score
- EMI vs Monthly Balance Line Chart

### Page 4 — Credit Deep Dive
> Credit history, loan behavior, and payment habits

- Avg Number of Loans by Credit Score
- Avg Credit History Age by Credit Score
- Min Payment Behavior (Donut Chart)

---

## 🔢 DAX Measures (8 Custom Measures)

```dax
-- % Good Credit
% Good Credit = 
DIVIDE(
    COUNTROWS(FILTER('cleaned_data', 'cleaned_data'[Credit_Score] = "Good")),
    COUNTROWS('cleaned_data'), 0
)

-- High Risk Customers
High Risk Customers = 
COUNTROWS(
    FILTER('cleaned_data',
        'cleaned_data'[Credit_Utilization_Ratio] > 30 &&
        'cleaned_data'[Num_of_Delayed_Payment] > 5
    )
)

-- Credit Health Index
Credit Health Index = 
( AVERAGE('cleaned_data'[Credit_Score_Num]) * 0.4 ) +
( ( 1 - DIVIDE(AVERAGE('cleaned_data'[Credit_Utilization_Ratio]), 100, 0) ) * 0.3 ) +
( ( 1 - DIVIDE(
        COUNTROWS(FILTER('cleaned_data', 'cleaned_data'[Num_of_Delayed_Payment] > 0)),
        COUNTROWS('cleaned_data'), 0
    )) * 0.3 )
```

---

## 💡 Key Insights

| # | Insight | Impact |
|---|---------|--------|
| 1 | Only **18% customers** have Good credit score | Huge improvement opportunity |
| 2 | **Teens delay payments 16x** on average — highest of all age groups | Financial literacy gap |
| 3 | Very High delay group misses **34x more payments** than No/Very Low group | Delay = #1 risk factor |
| 4 | Good credit customers invest **₹67/month** vs Poor customers **₹47/month** | ₹20 difference = better credit |
| 5 | Good credit customers maintain **₹457 balance** vs Poor **₹339** | Financial cushion matters |
| 6 | Good credit customers have **284 months** history vs Poor **170 months** | Start early = better score |
| 7 | **52% customers** do NOT pay minimum amount | Biggest red flag in dataset |
| 8 | Poor customers have **4.76 loans** vs Good customers **2.20 loans** | Over-borrowing = risk |

---

## 📈 Dataset Overview

| Feature | Details |
|---------|---------|
| Source | PaisaBazaar (Real-world data) |
| Records | 1,00,000+ customers |
| Features | 27 columns |
| Target Variable | Credit_Score (Good / Standard / Poor) |
| Cleaning Tool | Python — Pandas & NumPy |

**Key Columns Used:**
`Credit_Score` `Age_Group` `Annual_Income` `Outstanding_Debt` `Num_of_Delayed_Payment` `Credit_Utilization_Ratio` `Total_EMI_per_month` `Amount_invested_monthly` `Monthly_Balance` `Credit_Mix` `Payment_of_Min_Amount`

---

## 🚀 How to Use

```bash
# Step 1 — Clone the repository
git clone https://github.com/YOUR_USERNAME/PaisaBazaar-Credit-Dashboard.git

# Step 2 — Open Power BI file
# Double click paisabazar.pbix
# (Requires Power BI Desktop — Free download from Microsoft)

# Step 3 — Explore the dashboard
# Use slicers to filter by Credit Score and Age Group
# Navigate across 4 pages using the page tabs
```

---

## 👨‍💻 Author

**[PAWAN PRASAD]**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=flat&logo=linkedin)](https://www.linkedin.com/in/pawan-prasad-88a3b43a5/E)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-black?style=flat&logo=github)](https://github.com/PAWAN0207)

---

<p align="center">
  <i>⭐ If you found this project helpful, please give it a star!</i>
</p>
