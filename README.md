# E-Commerce-Business-Analytics-Python
E-Commerce Data Analysis Project using Python
# 🛒 E-Commerce Business Analytics (Olist Dataset)

An end-to-end data analytics project built in Python using the **Olist Brazilian E-Commerce dataset** (9 relational CSV files). This project analyzes order delivery performance, customer satisfaction, repeat purchase behavior, RFM customer segmentation, product category revenue, seller performance, and monthly revenue trends.

---

## 📊 Key Findings & Insights

* **Order & Delivery Performance:**
  * **Total Orders:** 99,441 | **Delivered Orders:** 96,478
  * **On-Time / Early Deliveries:** 88,644 (**91.88%**)
  * **Late Deliveries:** 7,826 (**8.11%**)
  * **Average Delivery Time:** 12.09 days (Median: 10 days, Max: 209 days)
* **Customer Satisfaction vs. Delivery Delay:**
  * There is a clear correlation between delivery timing and review scores. Orders with a **5-star rating** arrived on average **12.69 days early** (`-12.69` delay days), whereas **1-star reviews** averaged a much smaller buffer (`-3.36` days).
* **Customer Retention:**
  * **Total Unique Customers:** 96,096
  * **One-Time Customers:** 93,099 (**96.88%**)
  * **Repeat Customers:** 2,997 (**3.12%**) — indicating a major opportunity for loyalty and retention campaigns.
* **RFM Customer Segmentation (93,358 delivered-order customers):**
  * **Recent Customers:** 22,472
  * **Loyal Customers:** 22,472
  * **Potential Customers:** 18,557
  * **At Risk Customers:** 14,986
  * **Champions:** 14,871
* **Top Product Categories by Revenue:**
  1. `health_beauty` — **1,258,681.34** (8,836 orders)
  2. `watches_gifts` — **1,205,005.68** (5,624 orders)
  3. `bed_bath_table` — **1,036,988.68** (9,417 orders)
  4. `sports_leisure` — **988,048.97** (7,720 orders)
  5. `computers_accessories` — **911,954.32** (6,689 orders)
* **Top Seller by Revenue:** Seller `4869f7a5dfa277a7dca6462dcf3b52b2` generated **229,472.63** across 1,132 orders (1,156 items)[cite: 1].

---

## 📁 Dataset Overview

The analysis integrates 9 CSV datasets from Olist:

| Dataset | Rows | Columns |
| :--- | :---: | :---: |
| `olist_customers_dataset.csv` | 99,441 | 5 |
| `olist_orders_dataset.csv` | 99,441 | 8 |
| `olist_order_items_dataset.csv` | 112,650 | 7 |
| `olist_order_payments_dataset.csv` | 103,886 | 5 |
| `olist_order_reviews_dataset.csv` | 99,224 | 7 |
| `olist_products_dataset.csv` | 32,951 | 9 |
| `olist_sellers_dataset.csv` | 3,095 | 4 |
| `olist_geolocation_dataset.csv` | 1,000,163 | 5 |
| `product_category_name_translation.csv` | 71 | 2 |[cite: 1]

---

## 🛠️ Tech Stack & Libraries

* **Language:** Python 3
* **Data Manipulation:** Pandas, NumPy
* **Data Visualization:** Matplotlib, Seaborn
* **Environment:** Jupyter Notebook[cite: 1]

---

## 🔍 Project Workflow

1. **Data Loading & Inspection:** Loaded all 9 CSV files, checked shapes, data types, missing values, and duplicate order IDs (0 duplicates found).
2. **Data Cleaning & Feature Engineering:** Converted timestamp columns to `datetime` and engineered `delivery_days`, `estimated_delivery_days`, and `delay_days`.
3. **Delivery Performance Analysis:** Categorized delivered orders into *Late* vs. *On-Time/Early* and visualized the distribution.
4. **Customer Review Analysis:** Merged review scores with delivery delays to quantify how shipping speed impacts customer ratings.
5. **Repeat Customer & RFM Analysis:** Calculated Recency, Frequency, and Monetary scores (1–5 quantile scoring) and grouped customers into 5 actionable segments.
6. **Product & Seller Performance:** Translated Portuguese product categories to English and ranked top 10 categories, top 10 sellers by revenue, and fastest sellers by average delivery time.
7. **Monthly Revenue Analysis:** Aggregated delivered order item revenue by month to track business trends[cite: 1].

---

## 🚀 How to Run This Project
Install the required dependencies:

Bash
pip install pandas numpy matplotlib seaborn jupyter
Download the Olist dataset CSV files into your local data folder and update data_path in the notebook.

Launch Jupyter Notebook and run all cells:

Bash
jupyter notebook

👤 Author
Sanket Sawant

GitHub: @sawantsanket464-cryptoii

LinkedIn: sanket-sawant-5440srs
   git clone [https://github.com/sawantsanket464-cryptoii/](https://github.com/sawantsanket464-cryptoii/)<your-repo-name>.git
