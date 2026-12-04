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

**[View the dashboard (PDF)](Customer_behavior_dashboard.pdf)** · Power BI file: [`Customer_behavior_dashboard.pbix`](Customer_behavior_dashboard.pbix)

The interactive dashboard includes:

- **KPI cards:** 3.9K customers, $59.76 average purchase amount, 3.75 average review rating
- **Revenue and sales by category:** Clothing, Accessories, Footwear, Outerwear
- **Subscription split:** 73% non-subscribers vs 27% subscribers
- **Revenue and sales by age group:** Young Adult, Middle-aged, Adult, Senior
- **Slicers:** Subscription Status, Gender, Category, Shipping Type

---

## Results

Key findings from the data:

- **Category:** Clothing is the top category with about **$104K** in revenue (1,737 sales), followed by Accessories (~$74K), Footwear (~$36K) and Outerwear (~$18.5K).
- **Gender:** male customers generated about **$157.9K** vs **$75.2K** for female customers (roughly 68% of total revenue).
- **Subscribers:** only 27% of customers subscribe, and their average spend (~$59.49) is nearly the same as non-subscribers (~$59.87), so subscription alone does not drive higher spend per purchase.
- **Age groups:** revenue and sales are fairly balanced across age groups, with Young Adults slightly ahead.
- **Shipping:** average spend per order is similar across shipping types, ranging from about $58 to $61.

**Recommendations**

- Grow the subscriber base (73% are not subscribed) with perks that encourage higher spend, since subscribing alone has not increased order value.
- Focus marketing on Clothing and Accessories, which drive most revenue, and review how to lift Outerwear and Footwear.
- Look for ways to engage female customers, who contribute a much smaller share of revenue.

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
├── Customer_behavior_dashboard.pdf     # Dashboard export (PDF)
├── LICENSE
└── README.md
```

---

## Skills Demonstrated

Data cleaning · Feature engineering · SQL (CTEs, window functions, subqueries) · Python–PostgreSQL integration · Dashboard design · Data storytelling

---


## Author

**Harsh Magarde**
[LinkedIn](https://www.linkedin.com/in/harsh-magarde-4680902a6/) · your.harshmagarde123@gmail.com
