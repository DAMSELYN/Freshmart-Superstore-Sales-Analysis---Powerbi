# Freshmart Superstore Sales Analysis

## **1. Project Overview**

This Power BI project analyzes sales performance data to uncover trends, patterns, and insights that inform business decisions at Fresh Mart Superstores.

The project leverages data visualization and interactive dashboards to highlight the most important business metrics, supported by a comprehensive report covering sales, profit, customer segments, and payment trends — enabling data-driven decision-making.

---

## **2. Problem Statement & Objectives**

Over the year, Fresh Mart has been tracking its sales performance across product categories, customer demographics, and locations. Management wants to use Power BI to uncover insights on revenue trends, customer behavior, and operational performance.

This project aims to answer key business questions such as:

- What is the total revenue, total gross income, total orders, and average rating across all branches?
- Which branch or city recorded the highest total sales and gross income, and how do they compare monthly?
- How do sales and gross income differ between Member vs. Normal customers, and does gender influence buying behavior?
- Which product line generates the most revenue and has the highest customer ratings?
- What are the most preferred payment methods among customers, and how do they relate to total sales and branch location?
- What are the daily and monthly sales trends? Which are the top-performing months?
- How many orders occur each day, and are there any peak hours?
- What time of day generates the most orders, and how much revenue is made during these periods?

---

## **3. Data Collection & Description**

The dataset used in this project was sourced from the company's internal sales records. It contains detailed transactional data, including product information, customer demographics, and sales amounts.

<u>Key columns:</u>

- **Invoice ID** — Computer-generated sales slip invoice identification number.
- **Branch** — Branch of supercenters (3 branches available: A, B, and C).
- **City** — Location of supercenters.
- **Customer type** — *Member* (customers using a member card) or *Normal* (no member card).
- **Gender** — Gender of customer.
- **Product line** — General item categorization: Electronic Accessories, Fashion Accessories, Food and Beverages, Health and Beauty, Home and Lifestyle, Sports and Travel.
- **Unit price** — Price of each product ($).
- **Quantity** — Number of products purchased by customer.
- **Tax** — 5% tax fee applied to purchases.
- **Total** — Total price including tax.
- **Date** — Date of purchase (records available from January 2019 to March 2019).
- **Time** — Purchase time (10 AM to 9 PM).
- **Payment** — Payment method used (Cash, Credit Card, or E-wallet).
- **COGS** — Cost of goods sold.
- **Gross margin percentage** — Gross margin percentage.
- **Gross income** — Gross income.
- **Rating** — Customer satisfaction rating on overall shopping experience (scale of 1–10).

---

## **4. Data Cleaning & Preparation**

Data preparation was performed in Power Query within Power BI.

<u>Steps taken:</u>

- Reviewed each table's columns and rows — no null values were found.
  - **City** table: 3 columns, 1,000 rows.
  - **Customer** table: 3 columns, 1,000 rows.
  - **Product** table: 2 columns, 1,000 rows.
  - **Supermarket Sales** table: 12 columns, 1,000 rows.
- Used the first row as headers for the City, Customer, and Product tables.
- Created a conditional custom column for time of day, grouping entries into Morning, Afternoon, and Evening.
- Removed duplicates from dimension tables: `Dim_City`, `Dim_Customer`, `Dim_Cal`, and `Dim_Product`.
- Duplicated the Supermarket Sales table to create the Calendar dimension table (`Dim_Cal`):
  - Extracted **Year**, **Month Name**, **Day Name**, and **Hour** columns from the date field.
  - Extracted time of sale from the time column, ensuring correct date/time formatting.
  - Created a conditional column for hour of the day.
  - After removing duplicates, `Dim_Cal` was reduced to 6 columns and 89 rows.
- Created relationships between fact and dimension tables to build a **star schema model**.
<img width="842" height="335" alt="image" src="https://github.com/user-attachments/assets/20a2d10c-382e-437c-a933-5df8047ea82d" />



---

## **5. Exploratory Data Analysis (EDA)**

EDA was conducted through Power BI visuals to explore key patterns and trends:

- **Regional Sales:** Identified top-performing and underperforming branches and cities.
- **Product Analysis:** Determined the most profitable product categories.
- **Time Series Analysis:** Observed seasonal, monthly, daily, and hourly variations in sales performance.
- **Customer Insights:** Analyzed purchase behavior by customer type and gender to assess influence on buying behavior.

Visualizations such as clustered bar charts and line graphs were used to enhance interpretability.

---

## **6. Dashboard Design & Insights**

A Power BI dashboard was designed to present insights clearly and efficiently.

<u>Key pages:</u>

- **Sales Overview Page** — Displays total revenue, profit margins, total customers, sales quantity, and average rating KPIs.
- <img width="962" height="584" alt="image" src="https://github.com/user-attachments/assets/6d7e59e0-bf22-43a3-9ec9-d88bf13b4be4" />


- **Regional Performance Page** — Highlights sales distribution across different regions using maps.
- <img width="977" height="583" alt="image" src="https://github.com/user-attachments/assets/5dcc96e9-30eb-477e-87f2-f76ffdd39acc" />


- **Product Performance Page** — Compares category-level performance and profitability.
- <img width="963" height="582" alt="image" src="https://github.com/user-attachments/assets/908e88a8-a329-4d94-aeee-953436411f4a" />

- **Time Analysis Page** — Displays trends and seasonality via dynamic slicers (year, quarter, month).
- <img width="965" height="589" alt="image" src="https://github.com/user-attachments/assets/afac6276-cc09-4d64-a498-d86f24e5d7e6" />


<u>Key Insights:</u>
<img width="857" height="482" alt="image" src="https://github.com/user-attachments/assets/8737f8a3-bc6f-46d6-90db-2e0d589c4bc1" />

