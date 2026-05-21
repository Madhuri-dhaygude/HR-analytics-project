# 📊 HR Analytics Dashboard

> **Transforming raw employee data into actionable workforce insights using Power BI**

![HR Analytics Dashboard](https://github.com/Madhuri-dhaygude/HR-analytics-project/blob/main/Screenshot%202026-05-21%20132020.png)

---

## 📌 Project Purpose

Employee attrition is one of the most costly challenges for any organization. This project builds an end-to-end **HR Analytics Dashboard** that helps HR teams and business leaders identify *why* employees leave, *who* is most at risk, and *where* to focus retention efforts — all through interactive, data-driven visuals.

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| **Power BI** | Dashboard design, interactive visuals, DAX measures |
| **Microsoft Excel** | Data cleaning, deduplication, initial exploration |
| **DAX** | KPI calculations, custom measures, filtered aggregations |
| **Power Query** | Data transformation, column formatting, type corrections |

---

## 📂 Data Source

- **Dataset:** IBM HR Analytics Employee Attrition & Performance
- **Source:** [Kaggle — IBM HR Analytics Dataset](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset)
- **Records:** 1,470 employees (after removing 10 duplicate entries)
- **Fields:** 38 columns including Age, Department, Job Role, Monthly Income, Attrition, Job Satisfaction, Years at Company, Education Field, and more.

> ⚠️ **Data Quality Note:** The raw dataset contained 10 duplicate Employee IDs which were identified and removed before analysis to ensure accurate results.

---

## 🚀 Features & Business Impact

### 1. 🔴 Business Problem

Organizations struggle with high employee turnover without understanding the root causes. HR teams lack a centralized view to quickly identify which departments, salary bands, age groups, or job roles are most affected by attrition — leading to delayed action and increased hiring costs.

---

### 2. 🎯 Goals

- Calculate and monitor the overall **attrition rate** across the organization
- Identify **which job roles, age groups, and salary bands** have the highest attrition
- Understand how **job satisfaction levels** vary across roles
- Detect **early warning patterns** (e.g., attrition spike in Year 1)
- Enable HR teams to filter results by **department** for targeted action

---

### 3. 📈 Visuals Built

| Visual | Chart Type | Insight Delivered |
|--------|-----------|-------------------|
| KPI Cards | Card | Total employees, attrition count, rate, avg age, salary, tenure |
| Attrition by Job Role | Horizontal Bar | Which roles lose the most people |
| Attrition by Education Field | Donut Chart | Which education backgrounds churn most |
| Attrition by Age Group | Bar Chart | Which age brackets are highest risk |
| Attrition by Years at Company | Area/Line Chart | Tenure-based attrition pattern |
| Attrition by Salary Slab | Horizontal Bar | Salary band vs. attrition correlation |
| Attrition by Gender | Pie Chart | Gender distribution of leavers |
| Job Role × Job Satisfaction | Matrix Table | Satisfaction scores per role (1–4 scale) |

---

### 4. 💡 Key Insights

- **16.12% attrition rate** — 237 out of 1,470 employees left the organization
- **Laboratory Technicians (62)** had the highest attrition, followed by Sales Executives (58) and Research Scientists (47)
- **Salary is a major driver** — 163 out of 237 leavers (68.8%) earned under $5,000/month
- **Early tenure is critical** — attrition peaks at **Year 1 (59 employees)**, then drops sharply. Onboarding and early engagement programs are essential
- **26–35 age group** accounts for the highest attrition (116), indicating early-career retention gaps
- **Life Sciences** graduates represent 37.55% of all attrition by education field
- **Job satisfaction patterns** reveal that even roles with moderate satisfaction scores show high attrition when paired with low pay

---

### 5. 📊 Business Impact

| Impact Area | Result |
|-------------|--------|
| Retention Targeting | HR can now pinpoint high-risk roles and act proactively |
| Compensation Strategy | Clear evidence to justify salary adjustments in the <$5k band |
| Onboarding Programs | Year 1 spike data supports investment in structured onboarding |
| Department-Level Filtering | Managers can drill down by department for localized decisions |
| Executive Reporting | Single-page dashboard replaces hours of manual HR reporting |

---

## 🖼️ Dashboard Preview

![HR Analytics Dashboard Preview](https://github.com/Madhuri-dhaygude/HR-analytics-project/blob/main/Screenshot%202026-05-21%20132020.png)

> *Interactive dashboard with department-level filter slicer. Built in Power BI Desktop.*

---

## 📁 Project Structure

```
hr-analytics-dashboard/
│
├── README.md                  # Project documentation (this file)
├── HR_Analytics.csv           # Cleaned dataset (duplicates removed)
├── HR_Analytics_Dashboard.pbix  # Power BI dashboard file
└── dashboard_preview.png      # Dashboard screenshot
```

---

## 🧠 Learnings & Skills Demonstrated

- ✅ Data cleaning and deduplication in Excel/Power Query
- ✅ Building calculated measures using DAX (e.g., Attrition Rate = DIVIDE(attrition count, total employees))
- ✅ Designing professional, user-friendly dashboards with consistent color themes
- ✅ Applying the **5-step analytics framework**: Problem → Goals → Visuals → Insights → Impact
- ✅ Communicating data stories effectively for both technical and non-technical audiences

---

## 🔗 Connect With Me

If you found this project helpful or have feedback, feel free to connect!

- 💼 [LinkedIn](#) *(https://www.linkedin.com/in/madhuri-dhaygude-5702a1312)*
- 🐙 [https://github.com/Madhuri-dhaygude/HR-analytics-project]

---

*⭐ If you found this project useful, please give it a star!*
