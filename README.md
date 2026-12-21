# 👥 HR Analytics Dashboard

An end-to-end **HR Attrition Analysis** project using **Python, SQL and Power BI**.
The project cleans and explores employee data, answers business questions with SQL, and presents the findings in an interactive Power BI dashboard.

![HR Analytics Dashboard](images/<img width="997" height="617" alt="image" src="https://github.com/user-attachments/assets/a14f097a-aa84-4dd6-bfa8-c0409d06bf80" />
)

---

## 📌 Project Objective

Employee attrition is costly. This project aims to find **who is leaving, from where, and why** so that HR teams can take action to retain talent.

## 📊 Key Metrics (from the dashboard)

| Metric | Value |
|---|---|
| Total Employees | 10,000 |
| Attrition (Yes) | 2,247 |
| Attrition (No) | 7,753 |
| **Attrition Rate** | **22.47%** |
| Average Age | 40 |

## 🔍 Dashboard Views

- Attrition by **Education** level
- Attrition by **Overtime** (Yes / No)
- Attrition by **Department**
- Attrition by **Distance from home**
- Attrition by **Gender**
- Attrition by **Years in current role**
- Interactive slicers for **Job Role** and **Gender**, plus a **Reset** button

## 💡 Key Insights

- Roughly **1 in 4 employees (22.47%)** has left the company.
- **Cyber Security** (503) and **Software Development** (462) have the highest attrition counts.
- Employees working **overtime account for about 35.5%** of all attrition cases.
- **Graduation** and **Degree** holders make up the largest share of leavers.

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Python (Pandas, NumPy, Matplotlib, Seaborn) | Data cleaning and exploratory analysis |
| Jupyter Notebook | Analysis workflow |
| MySQL | Business queries |
| Power BI | Interactive dashboard |

## 📁 Project Structure

```
HR-Analytics-Dashboard/
├── README.md
├── .gitignore
├── data/
│   ├── raw/HR_Attrition_dataset.csv
│   └── cleaned/cleaned_employee.csv
├── notebooks/HR_Attrition_Analysis.ipynb
├── sql/hr_analytics_queries.sql
├── dashboard/HR_Analytics_Dashboard.pbix
├── images/dashboard_preview.png
├── assets/icons/            # icons used in the dashboard
└── docs/GITHUB_UPLOAD_GUIDE.md
```

## 🗂️ Dataset

10,000 employee records with 23 columns, including `Age`, `Attrition`, `Department`, `Job_Role`, `Education`, `Gender`, `Salary`, `Overtime`, `Distance_From_Home`, `Job_Satisfaction`, `Work_life_balance` and `No_of_years_in_current_role`.

## 🧠 SQL Analysis Covered

- Total employees, highest and lowest salary
- Employees working overtime
- Headcount by job role and department
- Attrition by gender, marital status and department
- Department ranking by average salary (window function `DENSE_RANK`)

See [`sql/hr_analytics_queries.sql`](sql/hr_analytics_queries.sql).

## ▶️ How to Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/HR-Analytics-Dashboard.git
   ```
2. **Notebook:** open `notebooks/HR_Attrition_Analysis.ipynb` in Jupyter and update the CSV path to `data/raw/HR_Attrition_dataset.csv`.
3. **SQL:** import `data/cleaned/cleaned_employee.csv` into MySQL as a table named `employees`, then run the queries.
4. **Dashboard:** open `dashboard/HR_Analytics_Dashboard.pbix` in Power BI Desktop.

## 👤 Author

**Your Name**
🔗 [LinkedIn](https://www.linkedin.com/) · 💻 [GitHub](https://github.com/)

⭐ If you found this project useful, please give it a star!
