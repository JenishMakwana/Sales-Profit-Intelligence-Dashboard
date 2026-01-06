# 📊 Sales & Profit Intelligence Dashboard using Power BI

## 📌 Project Overview
This project presents an interactive **Power BI dashboard** designed to analyze **sales performance, profitability, product trends, and customer behavior** using retail sales data.

The report follows a **business-oriented structure**, starting with a high-level executive summary and drilling down into product-level and customer-level insights.  
It also serves as a strong **Exploratory Data Analysis (EDA)** foundation for future **AI/ML applications** such as sales forecasting and customer segmentation.

---

## 🎯 Objectives
- Analyze overall sales and profit performance  
- Identify top-performing and loss-making products  
- Understand customer segments and purchasing behavior  
- Explore time-based trends and seasonality  
- Build insights that can support future ML models  

---

## 🛠️ Tools & Technologies
- **Power BI Desktop**
- **Power Query** – Data cleaning and transformation
- **DAX** – KPI and measure creation
- Retail Sales Dataset (Superstore-style)

---

## 📊 Dataset
The dataset used in this project is a public retail sales dataset (Superstore-style) commonly used for analytics and visualization practice.  
It contains transactional sales data including order details, product categories, customer segments, regions, sales, and profit information.

Source: Kaggle – Sample Superstore Dataset  
https://www.kaggle.com/datasets/vivek468/superstore-dataset-final

---

## 🔄 Data Preprocessing
- Corrected data types for date and numeric fields  
- Removed unused columns to simplify the data model  
- Created a dedicated **Date Table** for time intelligence  
- Built proper relationships between tables  
- Used **Order Date** as the primary date for analysis  

---

## 📈 Key KPIs
- **Total Sales**
- **Total Profit**
- **Profit Margin (%)**
- **Total Orders**

All KPIs dynamically update using slicers such as **Year** and **Region**.

---

## 📑 Report Pages

### 🔹 Page 1: Executive Summary
Provides a high-level view of business performance:
- KPI cards for quick insights  
- Monthly sales trend analysis  
- Sales by region  
- Profit by category with conditional formatting  

---

### 🔹 Page 2: Product & Sub-Category Analysis
Focuses on deeper product-level insights:
- Top 10 products by sales  
- Profit by sub-category  
- Sales vs Profit scatter plot to identify high-sales, low-profit products  

---

### 🔹 Page 3: Customer & Time Analysis
Analyzes customer behavior and time trends:
- Sales by customer segment  
- Order distribution across segments  
- Monthly sales seasonality and trends  

---

## 🎛️ Interactivity & Design
- Synced slicers across all pages for consistent filtering  
- Clean and consistent theme across visuals  
- Conditional formatting to highlight losses  
- User-friendly layout with logical page flow  

---

## 🤖 AI/ML Relevance
This project focuses on **Exploratory Data Analysis (EDA)**, which is a critical step before applying machine learning.

Insights from this dashboard can be extended to:
- **Sales forecasting** using time-series models  
- **Customer segmentation** using clustering techniques  
- **Anomaly detection** for identifying loss-making products  

---

## 📂 Repository Structure
- `Dashboard.pbix` – Power BI report file  
- `README.md` – Project documentation  
- `screenshots/` – Dashboard screenshots  

---

## 🚀 Future Enhancements
- Integrate sales forecasting models  
- Add predictive insights to the dashboard  
- Extend analysis to customer churn or demand prediction  