# 🛒 E-commerce Data Analytics & Customer Segmentation

## 📌 Project Overview
This project focuses on building an end-to-end data analytics pipeline for an e-commerce dataset. The goal is to extract meaningful business insights, analyze customer behavior, and develop an interactive dashboard for decision-making.

---

## 🎯 Objectives
- Analyze sales performance and revenue trends
- Identify top products and high-performing regions
- Understand customer purchasing behavior
- Perform customer segmentation using RFM analysis
- Build an interactive business dashboard

---

## 🛠️ Tools & Technologies
- **Python** (Pandas, NumPy)
- **SQLite** (Database)
- **Power BI** (Data Visualization)
- **Jupyter Notebook** (Data Exploration & Prototyping)

---

## 📂 Project Structure
```text
Ecommerce Data Analytics/
│
├── data_raw/          # Raw datasets
├── data_processed/    # Cleaned & transformed data
├── notebooks/         # Jupyter notebooks for EDA and modelling
├── sql/               # SQL queries and database files
├── powerbi/           # Power BI dashboard files (.pbix)
├── SS/                # Dashboard screenshots
└── README.md          # Project documentation
```

---

## 🔄 Project Workflow

### 1. Data Cleaning & Preprocessing
- Removed missing values and duplicates
- Converted data types (e.g., `InvoiceDate`, `CustomerID`)
- Created new features such as `TotalPrice = Quantity × UnitPrice`

### 2. Feature Engineering
- **RFM Analysis (Recency, Frequency, Monetary)**
- Basket-level analysis (average item price per order)
- Return behavior detection (negative quantity)

### 3. Database Creation
- Stored cleaned data into an SQLite database
- Created a structured `sales` table for rapid SQL querying

### 4. Business Analytics
Key metrics analyzed:
- Total Revenue
- Total Orders
- Total Customers
- Monthly Sales Trends
- Revenue by Country
- Top Products
- Top Customers

### 5. Customer Segmentation (RFM)
Customers were segmented into:
- **Best Customers**
- **Loyal Customers**
- **New Customers**
- **At-Risk Customers**

This categorization helps businesses to:
- Improve marketing strategies
- Retain high-value customers
- Identify churn risks

### 6. Power BI Dashboard
An interactive dashboard was built to visualize:
- 📊 Revenue trends over time
- 🌍 Country-wise sales distribution
- 👥 Customer segmentation insights
- 📦 Product performance
- 📈 Key KPIs (Revenue, Orders, Customers)

---

## 📊 Key Insights
- A small group of customers contributes a significantly large portion of the overall revenue.
- Certain countries dominate the overall sales performance.
- Some products have higher return rates, which may indicate quality check requirements or expectation mismatch.
- Customer segmentation reveals actionable opportunities for targeted marketing.

---

## 🚀 Business Impact
This project demonstrates how data analytics can:
- Improve strategic decision-making
- Enhance customer retention and personalization
- Optimize product marketing and inventory management
- Identify and capitalize on revenue opportunities

---

## 📸 Dashboard Preview

![Power BI Dashboard Thumbnail](SS/Screenshot%202026-04-13%20163653.png)

---

## 🧠 Skills Demonstrated
- Data Cleaning & Transformation
- Exploratory Data Analysis (EDA)
- SQL & Database Management
- Customer Segmentation (RFM analysis)
- Data Visualization & Business Storytelling

---

## 🔗 Repository
GitHub: [Ecommerce Data Analytics Project](https://github.com/YeMinMyat16/ecommerce-data-analytics-project)

---

## 📌 Future Improvements
- Deploy the analytics views using web frameworks like Streamlit.
- Add Machine Learning models for predictive analytics.
- Integrate real-time data pipelines.
- Scale using Apache Spark for Big Data processing capabilities.

---

## 👤 Author
**Ye Min Myat**  
*Data Science Student*
