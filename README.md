# Sales Performance Analysis Dashboard | Power BI

## Project Overview

This project focuses on analyzing sales performance using Microsoft Power BI. It transforms raw sales data into meaningful visual insights through data cleaning, data transformation, interactive visualizations, and DAX calculations.

The dashboard provides insights into regional order distribution, top 5 trending products, and profit trends over time.

## Dataset

**Dataset:** `SalesData_1000Rows_WithIssues_copy.csv`

The dataset contains customer order information with the following columns:

- OrderID
- OrderDate
- CustomerName
- Region
- Product
- Category
- Quantity
- UnitPrice
- Sales
- Cost
- Profit

The original dataset contains missing values, duplicate records, and inconsistent date formats.

## Tools and Technologies

- **Microsoft Power BI** – Data visualization and dashboard development
- **Power Query Editor** – Data cleaning and transformation
- **DAX** – Calculated tables, calculated columns, and measures

## 1. Data Cleaning and Transformation

Data cleaning and preprocessing were performed using Power Query Editor.

The following steps were carried out:

### Duplicate Removal
- Removed duplicate rows from the dataset.

### Handling Missing Values

Missing values were handled based on the column type and availability of related data.

| Column | Cleaning Method |
|---|---|
| CustomerName | Replaced missing values with "Unknown". |
| Region | Replaced missing values with "Unknown". |
| Product | Replaced missing values with "Unknown". |
| OrderDate | Removed rows containing missing dates. |
| UnitPrice | Calculated missing values using Sales divided by Quantity. |
| Cost | Calculated missing values using Sales minus Profit, wherever both values were available. |
| Profit | Calculated missing values using Sales minus Cost, wherever both values were available. |

### Date Standardization
- Converted the OrderDate column into a consistent Date format.
- Used the English (United Kingdom) locale to correctly interpret day-month-year date values.

### Data Type Conversion
- Assigned appropriate data types to all columns, including Date, Text, Whole Number, and Decimal Number.

After cleaning and transformation, the dataset was loaded into the Power BI data model.

## 2. Dashboard Visualizations

The dashboard, titled **Sales Performance Analysis Dashboard**, includes the following visualizations:

### Regional Order Distribution – Pie Chart
- Displays the distribution of orders across different regions.
- Helps understand the contribution of each region to total orders.

### Top 5 Trending Products – Column Chart
- Displays the five most frequently ordered products.
- Uses order count to identify popular products.
- Applies a Top N filter to display only the top five products.

### Profit Trend Over Time – Line Chart
- Displays the trend of total profit over time.
- Uses OrderDate on the X-axis and the sum of Profit on the Y-axis.
- Helps identify changes in profitability over time.

### Total Profit – Card Visual
- Displays the total profit earned across the dataset.
- Uses a DAX measure to calculate the overall profit.

## 3. DAX Calculations

DAX was used to create the following calculated elements:

### Calculated Table – EastRegionOrders
Created a separate table containing only orders from the East region using the FILTER function.

### Calculated Column – ProfitCostDifference
Calculated the difference between the Profit and Cost columns for each order.

### Measure – TotalProfit
Created a measure using the SUM function to calculate the total profit earned across the dataset. This measure is displayed using a Card visual.

## 4. Key Learnings

Through this project, I gained practical experience in:

- Importing and cleaning datasets using Power Query.
- Handling missing values and duplicate records.
- Standardizing inconsistent date formats.
- Performing data transformations.
- Creating interactive visualizations in Power BI.
- Applying Top N filters to identify popular products.
- Writing DAX expressions for calculated tables, columns, and measures.
- Analyzing regional order distribution and profit trends.

## Conclusion

This project demonstrates how Microsoft Power BI can be used to transform raw sales data into meaningful business insights. By combining Power Query for data preparation, visualizations for analysis, and DAX for calculations, the project provides an overview of regional order distribution, product popularity, and profit performance.
