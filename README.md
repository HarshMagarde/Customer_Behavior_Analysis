# Customer Shopping Behavior Analysis

An end-to-end data analytics project that takes raw retail data from a CSV file to business insights: **Python (EDA and cleaning) → PostgreSQL (SQL analysis) → Power BI (dashboard) → report and presentation.**

---

## Overview

A retail business wants to understand **who its customers are, what they buy, and how they spend** so it can improve marketing, discounts, and loyalty programs.

This project answers questions such as:

- Which customer groups generate the most revenue?
- Do subscribers spend more than non-subscribers?
- Which products are rated highest, and which rely most on discounts?
- How loyal are customers, and are repeat buyers more likely to subscribe?

---

## Dataset

| Item | Detail |
|---|---|
| File | `customer_shopping_behavior.csv` |
| Size | 3,900 rows × 18 columns |
| Granularity | One row per customer purchase |

**Key columns:** Customer ID, Age, Gender, Item Purchased, Category, Purchase Amount (USD), Location, Size, Color, Season, Review Rating, Subscription Status, Shipping Type, Discount Applied, Promo Code Used, Previous Purchases, Payment Method, Frequency of Purchases.

---

## Tools

| Purpose | Tool |
|---|---|
| Data loading, EDA, cleaning | Python (pandas) in Jupyter Notebook |
| Database connection | SQLAlchemy, psycopg2 |
| Data storage and analysis | PostgreSQL |
| Visualization | Power BI |
| Reporting | PowerPoint / PDF report |

---

## Steps

### 1. Load data and explore (Python)
- Loaded the CSV into a pandas DataFrame.
- Ran EDA with `head()`, `info()`, `describe()`, and null checks.

### 2. Clean and prepare data (Python)
- **Missing values:** 37 missing `Review Rating` values filled with the **median rating of each product category**.
- **Column names:** standardized to lowercase with underscores (e.g. `Purchase Amount (USD)` → `purchase_amount`).
- **Feature engineering:**
  - `age_group`: customers split into 4 groups (Young Adult, Adult, Middle-aged, Senior) using quartiles.
  - `purchase_frequency_days`: purchase frequency text (Weekly, Monthly, etc.) converted to days.
- **Redundant column removed:** `promo_code_used` was dropped after confirming it was identical to `discount_applied`.

### 3. Load into PostgreSQL
- Connected Python to a local PostgreSQL database (`customer_behavior`) using SQLAlchemy.
- Wrote the cleaned DataFrame to a `customer` table with `df.to_sql()`.

### 4. Analyze with SQL
Ten business questions answered in [`Sql_queries.sql`](Sql_queries.sql):

| # | Question | SQL concepts |
|---|---|---|
| 1 | Revenue by gender | `GROUP BY`, `SUM` |
| 2 | Discount users who spent above average | Subquery |
| 3 | Top 5 products by average rating | `AVG`, `ORDER BY`, `LIMIT` |
| 4 | Standard vs Express shipping spend | `WHERE IN`, `AVG` |
| 5 | Subscribers vs non-subscribers | Aggregations |
| 6 | Top 5 products by discount rate | `CASE WHEN` |
| 7 | Customer segments (New / Returning / Loyal) | CTE, `CASE` |
| 8 | Top 3 products per category | CTE, window function (`ROW_NUMBER`) |
| 9 | Repeat buyers and subscription | Filtering, grouping |
| 10 | Revenue by age group | `GROUP BY`, `SUM` |

### 5. Build the dashboard (Power BI)
- Connected Power BI to the PostgreSQL table.
- Built an interactive dashboard with KPIs, charts, and slicers.

### 6. Report and presentation
- Summarized the findings and recommendations in a written report and a PowerPoint deck.

---

## Dashboard

> Add a screenshot of your dashboard here.

![Dashboard Preview](images/dashboard.png)

The Power BI file is included: `Customer_behavior_dashboard.pbix`.

---

## Results

Key findings from the data:

- **Revenue by gender:** male customers generated about **$157.9K** vs **$75.2K** for female customers (roughly 68% of total revenue).
- **Subscribers:** average spend is nearly identical for subscribers (~$59.49) and non-subscribers (~$59.87), so subscription alone does not drive higher spend per purchase.
- **Age groups:** revenue is fairly balanced across the four age groups, with Young Adults slightly ahead.
- **Shipping:** average spend per order is similar across shipping types, ranging from about $58 to $61.

> Add or update your own insights and recommendations from the dashboard (e.g. top products, discount-dependent items, loyalty segments).

---

## How to Run

### Prerequisites
- Python 3.9+
- PostgreSQL (and pgAdmin, optional)
- Power BI Desktop
- Jupyter Notebook or JupyterLab

### Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/HarshMagarde/Customer_Behavior_Analysis.git
   cd Customer_Behavior_Analysis
   ```

2. **Install Python libraries**
   ```bash
   pip install pandas sqlalchemy psycopg2-binary jupyter
   ```

3. **Create the database** in PostgreSQL:
   ```sql
   CREATE DATABASE customer_behavior;
   ```

4. **Run the notebook**
   Open `Customer_Behavior_pandas.ipynb`, update the connection details in the PostgreSQL cell, and run all cells. This cleans the data and creates the `customer` table.

   > If your password contains special characters such as `@`, encode it with `urllib.parse.quote_plus()`. Do not commit real passwords to GitHub; use environment variables instead.

5. **Run the SQL queries**
   Open `Sql_queries.sql` in pgAdmin (or any SQL client) connected to `customer_behavior` and run the queries.

6. **Open the dashboard**
   Open `Customer_behavior_dashboard.pbix` in Power BI Desktop and refresh the data source if prompted.

---

## Project Structure

```
├── customer_shopping_behavior.csv      # Raw dataset
├── Customer_Behavior_pandas.ipynb      # EDA, cleaning, load to PostgreSQL
├── Sql_queries.sql                     # 10 business questions in SQL
├── Customer_behavior_dashboard.pbix    # Power BI dashboard
├── images/                             # Dashboard screenshots
└── README.md
```

---

## Skills Demonstrated

Data cleaning · Feature engineering · SQL (CTEs, window functions, subqueries) · Python–PostgreSQL integration · Dashboard design · Data storytelling

---

## Author


**Harsh Magarde**
[LinkedIn](https://www.linkedin.com/in/harsh-magarde-4680902a6/) · your.harshmagarde123@gmail.com
