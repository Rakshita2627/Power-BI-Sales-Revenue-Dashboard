ShopEase Retail Pvt. Ltd. | Sales & Revenue Analysis Dashboard

Project Overview
ShopEase Retail Pvt. Ltd. is a retail analytics project developed using Microsoft Power BI to analyse sales and revenue performance across different product categories, regions and sales channels.
The project transforms raw retail sales data into an interactive business intelligence dashboard, helping identify sales trends, profitable products, regional performance and opportunities for business improvement.

Project Objectives
- Analyse overall sales and revenue performance.
- Identify top-performing products and categories.
- Evaluate regional sales performance.
- Understand profitability and sales trends.
- Compare performance across different sales channels.
- Support data-driven business decisions through interactive visualizations.

Tools & Technologies
- Microsoft Power BI – Dashboard development and visualization
- Power Query – Data cleaning and transformation
- DAX – Measures and business calculations
- Microsoft Excel – Dataset handling

Dataset Overview
The project uses retail sales data containing information about:
- Order Information: Order ID and Order Date
- Customer Information: Customer ID and Customer Name
- Location: Region, State and City
- Product Details: Category, Sub-category and Product Name
- Sales Information: Quantity, Unit Price, Discount, Cost, Sales and Profit
- Payment & Channel: Payment Mode and Sales Channel

Data Cleaning & Transformation
Data preparation was performed using Power Query.

- Removed duplicate records using Order_ID.
- Handled blank values in important descriptive columns.
- Applied Trim and Clean transformations.
- Standardized text values for consistent reporting.
- Checked quantity values and removed invalid or negative entries.
- Verified date and numeric data types.

Data Modelling
Created a Calendar table containing:
- Date
- Year
- Month
- Month Year
- Quarter

Established a one-to-many relationship between Calendar[Date] and Raw_Sales_Data[Order_Date] to support time-based analysis and consistent date filtering.

DAX Measures
The following measures were developed:

- Total Sales: Sum of Sales_Amount.
- Total Profit: Sum of Profit.
- Total Orders: Distinct count of Order_ID.
- Profit Margin %: Total Profit divided by Total Sales.
- Average Order Value: Total Sales divided by Total Orders.
- YoY Growth %: Compares current sales with previous-year sales.

Dashboard Overview
Dashboard 1 – Sales Overview
Provides an overview of business performance through key metrics and sales trends.

Dashboard 2 – Product & Sales Analysis
Focuses on product categories, sub-categories, regional performance and sales channel analysis.

Dashboard Preview
Sales Overview
![Sales Dashboard 1](dashboard1.png)

Product & Sales Analysis
![Sales Dashboard 2](dashboard2.png)

Business Insights & Recommendations
 1. Category Performance
Electronics contributes approximately 71.69% of total sales.
Recommendation: Maintain sufficient stock for Electronics and promote other categories to balance sales contribution.

 2. Regional Performance
The West region records the highest sales, while the East region records the lowest.
Recommendation: Introduce targeted offers and promotional campaigns to improve sales in the East region.

 3. Top Product Performance
Business Laptop is one of the leading products in terms of sales and profit.
Recommendation: Maintain product availability and promote complementary accessories.

4. Sub-category Performance
Laptops contribute the highest sales among sub-categories.
Recommendation: Focus on laptop inventory management and competitive pricing strategies.

5. Sales Channel Performance
Marketplace, Online and Retail Store contribute relatively balanced sales.
Recommendation: Continue improving customer experience across all three channels.

Project Files
- [Power BI Dashboard](Sales_Revenue_Analysis.pbix)
- [Sales Dataset](Sales_Revenue_Raw_Data.xlsx)
- [Dashboard Screenshot 1](dashboard1.png)
- [Dashboard Screenshot 2](dashboard2.png)

Conclusion
This project demonstrates the complete data analytics workflow, from data cleaning and transformation to data modelling, DAX calculations and interactive dashboard development.

The analysis provides useful insights into product performance, regional sales and business profitability, demonstrating how Power BI can transform raw retail data into meaningful business intelligence.

---

Project by: Rakshita Tapase
