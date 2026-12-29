# 🍕 Pizza Hut Sales & Customer Review Analysis

### An Interactive Business Intelligence Dashboard for Sales Performance and Customer Insights

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![Python](https://img.shields.io/badge/Python-Data%20Cleaning-3776AB?logo=python&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google%20Colab-Preprocessing-F9AB00?logo=googlecolab&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![Internship](https://img.shields.io/badge/GB%20Tech%20Corp-Internship-success)

---

## 📌 Project Overview

**Pizza Hut Sales & Customer Review Analysis** is a Data Analytics internship project developed at **GB Tech Corp**.

The project focuses on analyzing Pizza Hut's sales performance and customer feedback using Python, Pandas, Google Colab, and Power BI.

It combines two datasets: pizza sales transactions and customer reviews. Python and Pandas were used in Google Colab to clean and preprocess the datasets. The processed data was then used to create interactive Power BI dashboards.

The final dashboard provides insights into revenue performance, order trends, pizza categories, product preferences, customer ratings, ordering patterns, and review sentiment.

The primary goal is to transform raw datasets into meaningful business insights through data cleaning, analysis, and visualization.

## 🎯 Project Objectives

- Analyze overall sales and revenue performance.
- Identify popular pizza products and categories.
- Understand monthly revenue trends.
- Compare revenue contribution across pizza sizes.
- Analyze customer ordering time preferences.
- Compare weekday and weekend ordering patterns.
- Evaluate customer ratings and feedback.
- Analyze positive, negative, and neutral customer reviews.
- Present business insights through interactive dashboards.

## 🛠️ Technologies & Tools Used

| Technology | Purpose |
|---|---|
| Python | Data cleaning and preprocessing |
| Google Colab | Python development environment |
| Pandas | Data manipulation and preparation |
| Power BI | Interactive dashboard development |
| CSV | Dataset storage and exchange |

## 📂 Dataset Description

The project uses two primary datasets.

### 🍕 1. Pizza Sales Dataset

The original sales dataset contains **48,620 records** and 12 columns.

Important attributes include:

- Pizza ID
- Order ID
- Pizza Name ID
- Quantity
- Order Date
- Order Time
- Unit Price
- Total Price
- Pizza Size
- Pizza Category
- Pizza Ingredients
- Pizza Name

The cleaned sales dataset contains additional analytical fields, including Month, Day_Name, Year, and Revenue.

### ⭐ 2. Customer Reviews Dataset

The original customer review dataset contains **4,000 records** and 3 columns.

| Column | Description |
|---|---|
| Title | Review source or location |
| Stars | Customer rating |
| Text | Customer review content |

The cleaned review dataset contains **1,199 records**.

## 🧹 Data Cleaning & Preprocessing

Data cleaning and preprocessing were performed using Python and Pandas in Google Colab.

### Work Completed

- Loaded the original CSV datasets.
- Explored dataset structures and columns.
- Inspected records and data quality.
- Cleaned and prepared the pizza sales dataset.
- Processed the customer review dataset.
- Created additional analytical columns in the sales dataset.
- Prepared cleaned CSV files for Power BI visualization.

### Data Preparation Workflow

```mermaid
flowchart TD
    A["Original CSV Datasets"] --> B["Google Colab"]
    B --> C["Python & Pandas"]
    C --> D["Data Cleaning and Preprocessing"]
    D --> E["Cleaned Sales Dataset"]
    D --> F["Cleaned Reviews Dataset"]
    E --> G["Power BI"]
    F --> G
    G --> H["Interactive Dashboards"]
```

## 📊 Power BI Dashboard

The final Power BI report consists of three major dashboard pages.

### 📈 1. Executive Overview

Provides a high-level overview of sales performance and business metrics.

**Key Performance Indicators**

| Metric | Result |
|---|---:|
| Total Revenue | 817.86K |
| Total Orders | 21.35K |
| Total Pizzas Sold | 49.57K |
| Average Order Value | 38.31 |

**Visualizations**

- Category-wise Revenue Contribution
- Monthly Revenue Performance
- Revenue by Pizza Size
- Top 7 Pizzas by Revenue

**Dashboard Preview**

![Executive Overview](screenshots/executive-overview.png)

### 🍕 2. Category Insights

Provides a detailed analysis of pizza categories and product performance.

**Key Insights**

- Best-selling pizza identification.
- Highest-revenue pizza identification.
- Most preferred pizza size.
- Top-performing pizza category.

**Visualizations**

- Top 10 Pizzas by Quantity Sold
- Orders by Category
- Category Contribution Percentage
- Revenue vs Quantity by Category

**Dashboard Preview**

![Category Insights](screenshots/category-insights.png)

### ⭐ 3. Customer Insights & Review Analysis

Focuses on customer behavior, ratings, and feedback patterns.

**Key Performance Indicators**

| Metric | Result |
|---|---:|
| Total Cleaned Reviews | 1,199 |
| Average Customer Rating | 4.20 / 5 |
| Positive Reviews | 80.82% |
| Negative Reviews | 9.84% |

**Visualizations**

- Customer Ordering Time Preference
- Weekend vs Weekday Ordering Pattern
- Customer Satisfaction Score
- Customer Sentiment Analysis

The review sentiment visualization groups customer reviews into positive, neutral, and negative categories based on star ratings.

**Dashboard Preview**

![Customer Insights](screenshots/customer-insights.png)

## 🎛️ Interactive Dashboard Features

The Power BI report includes interactive filters to explore different aspects of the datasets.

- 🍕 Pizza Category
- 📏 Pizza Size
- 📅 Month
- ⭐ Review Stars

These filters allow users to dynamically explore sales performance and customer review patterns.

## 📉 Key Business Insights

Based on the analyzed datasets and dashboard visualizations:

1. **Revenue Performance:** Total revenue reached approximately 817.86K.
2. **Order Volume:** The dataset contains approximately 21.35K unique orders.
3. **Pizza Sales:** Approximately 49.57K pizzas were sold.
4. **Product Performance:** The Classic Deluxe Pizza was the best-selling pizza by quantity.
5. **Category Performance:** The Classic category contributed the highest revenue.
6. **Customer Satisfaction:** The average customer rating was approximately 4.20 out of 5.
7. **Customer Feedback:** Positive reviews accounted for 80.82% of the cleaned review dataset.

These insights provide an overview of product performance, sales trends, and customer satisfaction.

## 📁 Project Files

| File | Description |
|---|---|
| `pizza_sales.csv` | Original pizza sales dataset |
| `pizza_hut_reviews.csv` | Original customer reviews dataset |
| `pizza_sales_cleaned.csv` | Cleaned sales dataset |
| `pizza_reviews_cleaned.csv` | Cleaned customer reviews dataset |
| `data_cleaning.ipynb` | Google Colab data-cleaning notebook |
| `Pizza_Hut_Analysis.pbix` | Power BI dashboard report |

## 📚 Skills Demonstrated

Through this internship project, I gained practical experience in:

- Python programming
- Data cleaning and preprocessing
- Pandas DataFrame operations
- Google Colab
- Working with CSV datasets
- Power BI dashboard development
- Data visualization
- KPI analysis
- Sales and revenue analysis
- Customer review analysis
- Business intelligence
- Data-driven insights and reporting

## 🏢 Internship Experience

**Organization:** GB Tech Corp  
**Internship Domain:** Data Analytics  
**Project Title:** Pizza Hut Sales & Customer Review Analysis  
**Tools:** Python, Google Colab, Pandas, Power BI  
**Project Type:** Internship Project

This project was developed as part of my Data Analytics internship at **GB Tech Corp**.

During this project, I worked on cleaning and preprocessing sales and customer review datasets using Python and Pandas in Google Colab. I then used the prepared datasets to develop interactive Power BI dashboards and analyze business performance and customer insights.

The project provided practical exposure to the data analytics workflow, from raw data preparation to interactive visualization and business reporting.

## 👩‍💻 About the Developer

**Haaritha S**

BE Computer Science and Engineering  
2023–2027

**Data Analytics Intern – GB Tech Corp**

Interested in data analytics, Java development, frontend technologies, and building practical software applications.

---

⭐ Thank you for visiting my project!

*Turning Raw Data into Meaningful Insights. Understanding Customers. Supporting Better Business Decisions.* 📊🍕
