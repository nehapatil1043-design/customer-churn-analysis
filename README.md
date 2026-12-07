# Customer Churn Analysis (Python)

Churn analysis of an OTT subscription platform using Python, SQL (SQLite), Pandas and data visualization.

> **Reference:** This project uses the YouTube tutorial by **Rishabh Mishra** as a reference. The analysis, extensions and documentation were completed by **Neha Patil**.

## What the project does
- Connects Python to a SQLite database with 3 tables (customer, subscription, support)
- Cleans the data (renames columns, fixes data types, handles missing values)
- Joins the 3 tables and creates new columns (churn flag, tenure, churn risk, customer age)
- Calculates KPIs: churn rate, retention rate, ARPU, revenue at risk, escalation rate
- Creates charts with Matplotlib and Seaborn

## Tools used
Python, Pandas, NumPy, SQLite (sqlite3), Matplotlib, Seaborn, Jupyter Notebook

## Files
| File | Description |
|------|-------------|
| `churn_analysis.ipynb` | Main notebook with the full analysis |
| `customer_churn.db` | SQLite database |
| `customer_churn_data_raw.xlsx` | Raw data (one sheet per table) |
| `Churn_Analysis_Report_Neha.pdf` / `.pptx` | Summary report of the findings |

## Extensions to the reference project
- Customer age calculated from date of birth
- Churn by state, with revenue and user count
- Churn by subscription type, with revenue and user count
- Corrected chart title and axis label (churn by state, percent values)
- Corrected spelling in the data (`Refferal` to `Referral`)
- Written insights and next steps (below)

## Key insights
- **Overall:** 6 of 21 customers churned, so churn rate is **28.57%** and retention is **71.43%**.
- **Plan type:** The **Basic** plan loses the most customers (**60%**). Premium is lowest (**14.29%**).
- **State:** **Karnataka** (100%), **Meghalaya** (66.67%) and **Telangana** (50%) have the highest churn. Several states have 0% churn.
- **Subscription type:** **Referral** customers churn the most (**83.33%**). Organic customers did not churn at all.
- **Support:** Customers with escalated complaints churn more. The correlation between escalation and churn is **0.77**.
- **Revenue:** Churned customers took **73.94** of monthly revenue with them. ARPU is **18.85**.
- **Customer age:** The average customer is about **37 years** old.
- **Next steps:** Investigate why Basic and Referral customers leave, and contact customers with high churn scores before they cancel.
- **Limitation:** The dataset has only **21 customers**, so these results are illustrative rather than statistically strong.

## How to run
1. Install the libraries: `pip install pandas numpy matplotlib seaborn jupyter openpyxl`
2. Open `churn_analysis.ipynb` in Jupyter Notebook
3. Click Kernel, then Restart & Run All

## Credit
Reference tutorial and dataset: Rishabh Mishra (YouTube). Project completed and extended by Neha Patil.
