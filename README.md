# 🛍️ Customer Behavior Analysis | SQL + Python + Power BI

## 📌 Project Overview

This project analyzes customer shopping behavior to uncover patterns in purchasing, customer segmentation, and revenue generation. The goal is to transform raw data into actionable insights that support business decision-making.

---

## 🎯 Objectives

* Analyze customer purchase patterns
* Identify high-value customers and revenue drivers
* Compare behavior across shipping types and subscription status
* Provide business recommendations based on data insights

---

## 🛠️ Tools & Technologies

* **Python (Pandas, NumPy)** – Data cleaning & preprocessing
* **SQL (PostgreSQL)** – Data querying & analysis
* **Power BI** – Interactive dashboard & visualization

---

## 📂 Dataset

* 3,900 customer transactions
* 18 features including:

  * Customer ID
  * Age / Age Group
  * Purchase Amount
  * Shipping Type
  * Subscription Status
  * Product Category
  * Review Rating

---

## 🔄 Project Workflow

### 1️⃣ Data Collection

* Loaded dataset into Jupyter Notebook using Pandas

### 2️⃣ Data Cleaning (Python)

* Handled missing values (review ratings)
* Removed duplicates
* Standardized column names (snake_case)

### 3️⃣ Feature Engineering

* Created age groups
* Calculated purchase frequency
* Derived additional insights from raw data

### 4️⃣ Database Integration (PostgreSQL)

* Connected Python with PostgreSQL using SQLAlchemy
* Loaded cleaned data into database

### 5️⃣ Data Analysis (SQL)

* Performed aggregations (COUNT, AVG, SUM)
* Analyzed:

  * Revenue by subscription status
  * Shipping type impact
  * Customer segments
  * Product performance

### 6️⃣ Data Visualization (Power BI)

* Built interactive dashboard
* Created KPIs:

  * Total Customers
  * Average Purchase
  * Customer Ratings
* Visualized trends and comparisons

---

## 📊 Key Insights

* Non-subscribers contributed the majority of total revenue
* Express shipping customers showed slightly higher spending
* Certain age groups (young adults & middle-aged) drive most revenue
* Male customers generated higher revenue compared to female customers

---

## 📈 Business Recommendations

* Promote subscription plans to increase recurring revenue
* Introduce loyalty programs for repeat customers
* Optimize discount strategies to maintain profitability
* Target high-performing customer segments with personalized campaigns

---

## 📊 Power BI Dashboard

(Add screenshot here)

---

## 📊 Presentation

A detailed presentation with insights and business recommendations is included in this repository:
📁 `presentation/customer_analysis.pptx`

---

## 🚀 Conclusion

This project demonstrates an end-to-end data analytics workflow, showcasing skills in data cleaning, SQL analysis, and data visualization to drive business insights.

---

## 🔮 Future Improvements

* Add predictive modeling (customer churn prediction)
* Use real-time or larger datasets
* Automate ETL pipeline

---

## 📌 Author

**Raman Nanaware**
