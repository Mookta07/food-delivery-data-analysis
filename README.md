# 🍽️ Food Delivery Data Analysis

## 📌 Project Overview
This project analyzes a food delivery dataset by integrating data from
multiple sources (CSV, JSON, and SQL). The final merged dataset serves
as the single source of truth for all business and hackathon questions.

---

## 📂 Datasets Used
- **orders.csv** – Order-level transaction data
- **users.json** – User details including city and membership
- **restaurants.sql** – Restaurant information (cuisine, rating)

---

## 🔧 Tools & Technologies
- Python
- Pandas
- SQLite
- Jupyter Notebook

---

## 🔗 Data Integration Logic
- `orders.user_id` → `users.user_id` (LEFT JOIN)
- `orders.restaurant_id` → `restaurants.restaurant_id` (LEFT JOIN)

LEFT JOIN is used to ensure that all orders are retained even if
user or restaurant information is missing.

---

## 📊 Analysis Performed
- Order trends over time
- City-wise and cuisine-wise revenue analysis
- Gold vs Regular membership comparison
- Restaurant rating impact on revenue
- Seasonal revenue distribution

---

## 📈 Key Insights
- Gold members place a significant number of orders.
- High-rated restaurants generate higher revenue.
- Certain cities and cuisines dominate the platform.

---

## 📁 Repository Structure
