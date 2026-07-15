# 📊 RavenStack SaaS Analytics Dashboard | Power BI

A comprehensive **Power BI dashboard** built using the **RavenStack SaaS dataset** to analyze subscription revenue, customer churn, feature adoption, support performance, and business growth metrics. The project focuses on data modeling, DAX calculations, and interactive business intelligence reporting.

---

## 📌 Project Overview

This dashboard provides actionable insights into the overall health of a SaaS business by monitoring key subscription and customer success metrics.

The project demonstrates:
- Data Modeling using a Star Schema
- Advanced DAX Calculations
- Interactive Dashboard Design
- Business KPI Tracking
- Time Intelligence Analysis

---

## 🚀 Dashboard Preview

### Executive Dashboard

![Dashboard](images/dashboard.png)

### Data Model

![Schema](images/schema.png)

---

# 📊 Key Business KPIs

The dashboard tracks important SaaS metrics including:

- 💰 Monthly Recurring Revenue (MRR)
- 💵 Annual Recurring Revenue (ARR)
- 📈 Month-over-Month Growth
- 👥 Active Accounts
- ❌ Churned Accounts
- 🌍 Revenue Distribution by Country
- 📦 Revenue by Subscription Plan
- 📅 Daily Revenue Trend

---

# 🗂 Dataset Structure

The project follows a **Star Schema** consisting of multiple fact and dimension tables.

## Dimension Tables

- **Dim_Accounts**
  - Account Information
  - Country
  - Industry
  - Plan Tier
  - Signup Date
  - Referral Source

- **Dim_Date**
  - Date
  - Month
  - Quarter
  - Year
  - Weekday
  - Weekend Flag

---

## Fact Tables

### Fact_Subscriptions
Stores subscription details including:
- MRR
- ARR
- Billing Frequency
- Plan Tier
- Upgrade Flag
- Auto Renew

### Fact_Feature_Usage
Contains feature adoption statistics:
- Usage Count
- Usage Duration
- Error Count
- Best Feature

### Fact_Churn_Events
Tracks customer churn information:
- Churn Date
- Churn Revenue
- Churn Reason
- Reactivation
- Upgrade/Downgrade History

### Fact_Support_Tickets
Contains customer support metrics:
- Resolution Time
- First Response Time
- CSAT Score
- Escalation Flag
- Priority

---

# 📈 DAX Measures

Several business KPIs were created using DAX, including:

- Total MRR
- Total ARR
- MRR Growth %
- MRR MoM %
- Churn Rate %
- Reactivation Rate %
- Churned Accounts
- Average MRR per Account
- Average CSAT
- Average Resolution Time
- Average First Response Time
- Average Usage Duration
- Feature Error Rate %
- Feature Adoption %
- Escalation Rate %
- Total Feature Uses

---

# 📊 Dashboard Features

### KPI Cards
- Total MRR
- Total ARR
- Active Accounts
- Churned Accounts
- MoM Growth

### Revenue Analysis
- MRR by Subscription Plan
- ARR by Country
- Daily MRR Trend

### Interactive Filters
- Month-Year Slicer
- Dynamic Cross Filtering
- Interactive Visuals

---

# 🛠 Tools & Technologies

- Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)
- Data Modeling (Star Schema)

---

# 📚 Skills Demonstrated

- Data Modeling
- Star Schema Design
- Data Transformation
- DAX Calculations
- KPI Development
- Business Intelligence
- Dashboard Design
- Data Visualization
- Time Intelligence
- Analytical Reporting

---

# 📁 Repository Structure

```
📦 RavenStack-SaaS-PowerBI
│
├── Dashboard.pbix
├── README.md
├── images
│   ├── dashboard.png
│   └── schema.png
└── dataset
    └── RavenStack_Data.csv
```

---

# 💡 Business Insights

The dashboard enables stakeholders to:

- Monitor recurring revenue growth
- Track customer churn trends
- Compare subscription plan performance
- Analyze regional revenue contribution
- Measure customer support efficiency
- Evaluate product feature adoption
- Make data-driven business decisions

---

# 🎯 Learning Outcomes

Through this project, I gained practical experience in:

- Designing scalable Power BI data models
- Building reusable DAX measures
- Implementing business KPIs
- Creating executive dashboards
- Applying SaaS analytics concepts
- Developing interactive reporting solutions

---

## 👨‍💻 Author

**Bhavin Prajapati**

B.Tech Artificial Intelligence & Data Science

### Connect with me

- LinkedIn: https://www.linkedin.com/in/bhavin-prajapati-8b3b5a351/?skipRedirect=true

---

## ⭐ If you found this project helpful, consider giving it a Star!
