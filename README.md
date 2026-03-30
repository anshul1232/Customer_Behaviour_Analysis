# Customer_Behaviour_Analysis
data analytics project showcasing customer behaviour analysis using python,sql, and power Bi


                    Customer Shopping Behavior Analysis
🔍 Overview

This project focuses on analyzing customer shopping behavior using a real-world transactional dataset. The objective is to extract meaningful insights about customer preferences, spending patterns, and business performance using Python, SQL, and Power BI.

The project covers the complete data analytics lifecycle — from data loading and cleaning to visualization and reporting.

📁 Dataset
Records: ~3,900 transactions
Features: 18 columns
Includes:
Customer demographics (Age, Gender, Location)
Purchase details (Product, Category, Amount)
Behavioral data (Frequency, Discounts, Ratings, Subscription)
🛠️ Tools & Technologies
Python (Pandas, NumPy, Matplotlib, Seaborn)
MySQL (for querying and analysis)
Power BI (for dashboard creation)
Gamma (for presentation/PPT creation)
⚙️ Project Steps
1. Data Loading
Imported dataset using Pandas
Checked structure using .info() and .describe()
2. Exploratory Data Analysis (EDA)
Analyzed distributions, trends, and relationships
Visualized data using charts and graphs
3. Data Cleaning
Handled missing values (e.g., review ratings)
Standardized column names
Removed redundant columns
Created new features (age groups, purchase frequency)
4. SQL Analysis (MySQL)
Loaded cleaned data into MySQL
Performed business queries such as:
Revenue by gender
Top-rated products
Customer segmentation
Subscription behavior analysis
Discount impact on sales
5. Dashboard Creation (Power BI)
Built an interactive dashboard to visualize:
Sales trends
Customer segments
Product performance
Revenue insights
6. Reporting & Presentation
Created a detailed analytical report
Designed a presentation (PPT) using Gamma for storytelling
📊 Dashboard

The Power BI dashboard provides:

Interactive filters for deep analysis
Visual insights on customer behavior
Key KPIs like revenue, average spend, and top products
📈 Results & Insights
Identified high-value customer segments
Analyzed impact of discounts on revenue
Discovered top-performing product categories
Found patterns in subscription and repeat purchases
🚀 How to Run
1. Python (EDA & Cleaning)
pip install pandas numpy matplotlib seaborn
import pandas as pd
df = pd.read_csv("dataset.csv")
2. MySQL
Create database
Import cleaned dataset
Run SQL queries for analysis
3. Power BI
Load dataset from MySQL or CSV
Build visuals and dashboard
4. Presentation
Use Gamma to create and export PPT
📌 Conclusion

This project demonstrates end-to-end data analytics skills including data cleaning, analysis, visualization, and business storytelling. It highlights the ability to work with multiple tools and convert raw data into actionable insights.
