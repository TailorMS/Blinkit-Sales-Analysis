# Blinkit-Sales-Analysis
Blinkit Grocery Sales Analysis is a data analytics project focused on understanding grocery sales performance across products, categories, outlets, and locations. Students will use Python, Pandas, NumPy, Matplotlib, Seaborn, and Jupyter Notebook to clean and analyze sales data, identify key patterns and performance drivers.

**Student: Tailor Muhammad S
Tool Used: Python (Jupyter Notebook)
Libraries: Pandas, NumPy, Matplotlib, Seaborn
Project Type: Data Analysis**

**1. Project Overview**

The Blinkit Grocery Sales Analysis project focuses on analyzing grocery sales data to understand product performance, outlet performance, and sales distribution across different locations.
The main objective is to identify high-performing and low-performing products, understand the factors affecting sales, evaluate outlet performance, and provide data-driven recommendations to improve overall business performance.
This analysis is useful for business managers, sales teams, and retail analysts who want to make better business decisions using data.

**2. Dataset**

Dataset Name: BlinkIT Grocery Data.xlsx
Dataset Information:
Total Rows: 8,523
Total Columns: 12
Outlet Establishment Years: 2011–2022
Total Sales: 1,201,681.49

**3. Data Preparation**

Data cleaning and preparation were performed using Python and Pandas.

Checks Performed:
Checked dataset structure and column names.
Checked missing values.
Checked duplicate records.
Checked data types.
Identified unique product categories.
Checked sales distribution and outliers.

Missing Values:

Item Weight: 1,463 missing values.
Other columns: No missing values.
Duplicate Records:
Total duplicate records: 0.
Fields Created / Modified:
Standardized Item Fat Content values.
Replaced LF and law fat with Low Fat.
Replaced Reg with Regular.
Created aggregated product-level sales analysis.
Created outlet-level sales analysis.
Calculated sales contribution percentages.
Calculated cumulative sales contribution for Pareto analysis.

Cancelled and Returned Orders:

The available dataset does not contain order status, cancellation, or return-related columns. Therefore, cancelled and returned orders could not be separately identified or excluded.

**4. KPI Definitions**

The following business metrics were calculated:

1. Total Sales
Formula:
Total Sales = SUM(Sales)
Result: 1,201,681.49

2. Average Sales
Formula:
Average Sales = MEAN(Sales)
Result: 140.99

3. Average Customer Rating
Formula:
Average Rating = MEAN(Rating)
Result: 3.97

4. Sales Contribution Percentage
Formula:
Sales Contribution % = (Product Sales / Total Sales) × 100

5. Profit Margin %
Not calculated because the dataset does not contain product cost or profit information.

6. Return Rate %
Not calculated because the dataset does not contain return information.

**5. Dashboard Preview**

The project contains Python-based visualizations and comparative analysis using Matplotlib and Seaborn.

Visualizations include:
Sales distribution analysis.
Total sales by product category.
Sales by outlet type.
Product visibility vs. sales.
Product weight vs. sales.
Customer ratings vs. sales.
Top 10 and bottom 10 products.
Top 5 and bottom 5 outlets.
Sales contribution analysis.
Pareto analysis of product sales.
Outlet location and size comparison.

**6. Key Findings**

1. Overall Sales Performance

Total sales reached 1,201,681.49.
Average sales per record were 140.99.
Average customer rating was approximately 3.97.

2. Product Category Performance

Fruits and Vegetables generated 178,124.08 in total sales.
Snack Foods generated 175,433.92.
Household products generated 135,976.53.
Household had the highest average sales per record at 149.42.

4. Outlet Performance
   
OUT035 was the highest-performing outlet, generating 133,103.91 in sales.
Supermarket Type1 generated the highest total sales of 787,549.89.
Tier 3 locations generated the highest total sales of 472,133.03.
Supermarket Type2 had the highest average sales per record among outlet types at 141.68.

6. Product Contribution

FDU12 was the highest revenue-contributing product.
It generated 2,371.01 in sales.
Its contribution to total sales was approximately 0.20%.

5. Areas Requiring Improvement

DRK12 (Soft Drinks) was identified as the lowest-performing product, with average sales of 32.32.
OUT017 was identified as the lowest-performing outlet by average sales, at 139.42.
Tier 1 had the lowest average sales among location types, at approximately 140.87.

**7. Recommendations**

1. Improve Low-Performing Products
Identify products with low average sales and consider promotional offers, better product placement, and customer preference analysis.

2. Improve Outlet Performance
Study the strategies and operations of high-performing outlets such as OUT035 and apply successful practices to lower-performing outlets.

3. Focus on Product Categories
Maintain sufficient inventory for high-performing categories such as Fruits and Vegetables and Snack Foods.

4. Improve Product Visibility
Analyze product visibility and placement to identify opportunities for better product exposure.

5. Location-Based Strategies
Develop targeted marketing and promotional strategies for underperforming location types.

7. Inventory Management
Use historical sales patterns to improve inventory planning, reduce slow-moving stock, and maintain product availability.

**8. How to Use the Project**

This project is implemented using Jupyter Notebook.

Steps to Run:

Download or clone the project repository.
Install the required Python libraries.
Keep the dataset in the appropriate project directory.
Open Blinkit_Grocery_Analysis.ipynb in Jupyter Notebook.
Execute the notebook cells sequentially.
Review the analysis, charts, and business findings.

Install Required Libraries:
**pip install pandas numpy matplotlib seaborn openpyxl jupyter**

Run Jupyter Notebook:
**jupyter notebook**

**9. Limitations**

The dataset does not contain transaction dates, so monthly and yearly sales trends cannot be analyzed.
No cost or profit columns are available, so profit and profit margin cannot be calculated.
No order status or return information is available.
Missing Item Weight values were identified but not explicitly imputed in the notebook.
