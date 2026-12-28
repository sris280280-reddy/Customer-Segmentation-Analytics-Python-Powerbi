# Customer Shopping Behaviour Analysis

An end-to-end data analytics project uncovering customer spending patterns, product preferences, and subscription trends using Python, PostgreSQL, and Power BI.

---

## Overview

This project analyzes 10,000 retail transaction records to understand how customer demographics, discounts, shipping choices, and subscription statuses impact revenue and purchasing frequency. The workflow covers data cleaning and feature engineering in Python, business query execution in PostgreSQL, and interactive dashboard reporting in Power BI.

---

## Problem Statement

Retail businesses need clear visibility into what drives repeat purchases and higher order values across different customer segments. Without structured analysis of promotional campaigns, seasonal trends, and subscription adoption, marketing budgets risk being misallocated toward low-converting segments.

---

## Dataset

* **Source File:** `Customer_Shopping_Behavior.csv` (10,000 rows, 19 original columns)
* **Key Features:**
  * **Demographics:** Customer ID, Age, Gender, Location
  * **Purchase Details:** Item Purchased, Category, Purchase Amount (USD), Size, Color, Season
  * **Engagement & Logistics:** Review, Review Rating, Subscription Status, Shipping Type, Discount Applied, Promo Code, Previous Purchases, Payment Method, Frequency of Purchases

---

## Tools and Technologies

* **Python (Pandas, SQLAlchemy, psycopg2):** Data loading, cleaning, imputation, feature engineering, and database ingestion
* **PostgreSQL:** Relational data storage and analytical SQL querying
* **Power BI:** Interactive data visualization and KPI reporting
* **Jupyter Notebook:** Interactive development environment

---

## Methods

1. **Data Cleaning & Preprocessing (Python):**
   * Standardized all column names to lowercase snake_case and renamed `purchase_amount_(usd)` to `purchase_amount`.
   * Imputed 5,782 missing values in `promo_code` by grouping by `discount_applied` and filling non-discount records as `Unknown`.
   * Removed redundant `promo_code` column after validating alignment with `discount_applied`.
2. **Feature Engineering (Python):**
   * Binned customer ages into four quartile-based segments (`young_Adult`, `Adult`, `Middle_aged`, `Senior`) using `pd.qcut()`.
   * Mapped categorical purchase frequencies (`Weekly`, `Bi-Weekly`, `Fortnightly`, `Monthly`, `Quarterly`, `Every 3 Months`, `Every 6 Months`, `Annually`) into a numeric `purchase_frequency_days` column.
3. **Database Integration & SQL Analysis (PostgreSQL):**
   * Loaded the dataset into a PostgreSQL database (`Customer_Shopping_Behavior`, table `customer`) via SQLAlchemy.
   * Wrote 10 analytical SQL queries using CTEs, window functions (`ROW_NUMBER()`), subqueries, and conditional aggregations to answer core business questions.
4. **Dashboard Reporting (Power BI):**
   * Built an interactive Power BI report tracking Total Customers, Total Revenue, Average Purchase Amount, and Average Review Rating across segments.

---

## Key Insights

* **Customer Demographics:** The dataset spans ages 18 to 70 (average age 44), with Female shoppers representing the largest group (4,834 customers) and California generating the highest regional volume (526 transactions).
* **Category & Product Trends:** Accessories is the top-performing category (2,577 purchases), while Coats lead individual item sales (865 units) and Winter is the peak shopping season (2,535 transactions).
* **Spending & Discounts:** Average transaction value is $84.70 (ranging from $20 to $150), with 42.18% of orders utilizing a discount (`SALE20` being the most common promo code).
* **Subscription & Loyalty:** Only 27.2% of customers (2,720) hold active subscriptions, while the average customer has 25.26 previous purchases—highlighting strong repeat buying even among non-subscribers.
* **Shipping & Payment Preferences:** Express shipping (1,703 orders) and PayPal (1,711 transactions) are the most popular fulfillment and checkout choices.

---

## Dashboard / Model / Output

* **Jupyter Notebook (`Customer_Shopping_Behavior.ipynb`):** Complete Python data cleaning, transformation, and PostgreSQL upload pipeline.
* **SQL Script (`customer_behavior_queries.sql`):** 10 business intelligence queries covering revenue by gender, discount dependency, top-rated products, shipping comparisons, customer segmentation (New, Returning, Loyal), and age-group revenue.
* **Power BI Dashboard (`.pbix`):** Visual summary featuring KPI cards (Total Revenue, Total Customers, Average Purchase Amount, Average Review Rating) and demographic/category breakdowns.

---

## How to Run This Project

1. **Clone the Repository:**
   ```bash
   git clone https://github.com<your-username>/Customer-Shopping-Behaviour-Analysis.git
   cd Customer-Shopping-Behaviour-Analysis
2. Install Required Python Libraries:bash
pip install pandas sqlalchemy psycopg2-binary jupyter
Use code with caution.
3. Set Up PostgreSQL:
	• Create a PostgreSQL database named Customer_Shopping_Behavior.
	• Update the database credentials (username, password, host, port) in the Jupyter Notebook.
4. Run the Pipeline & Queries:
	• Execute all cells in the Jupyter Notebook to clean the data and load the customer table into PostgreSQL.
	• Run the provided .sql file in pgAdmin or psql to view business query outputs.
5. Explore the Dashboard:
	• Open the .pbix file in Power BI Desktop to interact with the visuals.

## Results & Conclusion

The analysis demonstrates that while repeat purchasing is consistently high across all age quartiles, subscription adoption remains underutilized at 27.2%. Targeting loyal non-subscribers (customers with 15+ previous purchases) with tailored subscription perks and seasonal promotions around high-performing categories like Accessories and Outerwear offers the clearest path to increasing customer lifetime value.

## Future Work

• Predictive Modeling: Build a machine learning classification model to predict subscription likelihood and churn risk.
• RFM Segmentation: Expand customer segmentation using Recency, Frequency, and Monetary (RFM) scoring.
• Automated ETL: Schedule automated data ingestion and Power BI dataset refreshes for live retail reporting.

## Author & Contact

• Author: N Srinivas Reddy
• GitHub: github.com/sris280280-reddy
• LinkedIn: linkedin.com/in/n-srinivas-reddy-aa3822317 
• Email: sris280280@gmail.com
