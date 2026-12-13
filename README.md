
# SP Store | Sales Analytics

An end-to-end retail sales analytics project developed using Microsoft Power BI to transform raw sales data into actionable business insights through interactive dashboards, Power Query, dimensional modeling and DAX.

## Project Objectives

- Analyze retail sales and product performance.
- Identify sales trends across different time periods.
- Evaluate discounts and promotional strategies.
- Compare business performance between selected periods.
- Support data-driven business decisions.

## Tools and Technologies

- Microsoft Power BI Desktop
- Microsoft Excel
- Power Query (M Language)
- DAX (Data Analysis Expressions)
- Data Cleaning and Transformation
- Star Schema Data Modeling
- Field Parameters
- Interactive Data Visualization

## Business Requirements

1. Identify the top and bottom five products by sales, profit and quantity sold.
2. Analyze daily, monthly, quarterly and annual sales trends.
3. Visualize the relationship between sales and profit.
4. Compare sales, profit and quantity between two user-selected periods.
5. Calculate the average discount offered in each discount category.
6. Calculate the total number of orders.
7. Display filterable order-level transaction details.
8. Analyze sales performance across different cities.

## Dashboard Pages

### 1. Sales Overview

- Dynamic daily, monthly, quarterly and annual sales trends.
- Detailed order-level transaction analysis.
- City-wise revenue performance.
- Interactive visual filtering.

![Sales Overview](sales-overview.png)

### 2. Comparative & Order Analysis

- Independent date range slicers.
- Sales, profit and quantity growth percentages.
- Period-wise performance comparison.
- Total orders, average order value and customer count.
- Identical-period validation demonstrating zero growth.

![Comparative Analysis](comparative-analysis.png)

### 3. Product & Promotion Analysis

- Dynamic top five and bottom five product rankings.
- Revenue, profit and quantity-based metric selection.
- Sales versus profit scatter plot.
- Average discount analysis by promotion category.

![Product and Promotion Analysis](product-promotion.png)

## Data Cleaning and Transformation

Power Query was used to prepare the raw dataset for analysis.

Key transformations included:

- Promoting column headers.
- Correcting data types.
- Renaming and removing unnecessary columns.
- Trimming and cleaning text values.
- Merging product data with sales transactions.
- Creating custom financial columns.
- Appending a No Promotion record.
- Checking column quality and data consistency.

## Data Modeling

The project uses a Star Schema architecture to establish relationships between the central sales fact table and dimension tables.

### Fact Table

- Fact_Sales

### Dimension Tables

- Dim_Customers
- Dim_Product
- Dim_Date
- Dim_Promotion

### Supporting Tables

- Period_1
- Period_2
- Product Metric
- Sales Period

One-to-many relationships support filtering across the model. Disconnected date tables enable independent period comparisons, while field parameters enable dynamic metric and time-granularity selection.

![Data Model](data-model.png)

## Key Calculation Logic

| Metric | Calculation |
|---|---|
| Revenue | Units Sold × Unit Price |
| Net Sales | Revenue − Discount Value |
| Estimated Profit | Net Sales × 10% |
| Average Order Value | Net Sales / Total Orders |
| Growth Percentage | (Period 2 − Period 1) / Period 1 × 100 |

Growth calculations should handle zero denominators safely.

Profit is calculated using the faculty-provided assumption of a 10% margin on net sales.

## Key Business Metrics

| Metric | Value |
|---|---:|
| Total Orders | 3,510 |
| Total Customers | 50 |
| Total Products | 30 |
| Product Categories | 8 |
| Average Order Value | ₹34.85K |
| Dashboard Pages | 3 |
| Business Requirements Addressed | 8 |

## Business Insights

- Bhopal, Kanpur and Indore are among the highest revenue-generating cities.
- Electronics products are prominent among the leading revenue-generating products.
- Apple iPhone 14 leads the displayed quantity ranking with 281 units sold.
- Discount categories range from 0% to 70%, including Buy 1 Get 1 Free promotions.
- Independent period comparisons help identify changes in business performance.

## Business Recommendations

- Prioritize inventory availability for high-performing products.
- Investigate lower-performing products and geographical markets.
- Evaluate promotional effectiveness before increasing discount percentages.
- Monitor sales trends regularly to support inventory and marketing decisions.
- Collect actual cost information to improve profitability analysis.

## Testing and Validation

Manual functional testing covered:

- Dynamic top and bottom five product rankings.
- Sales period field parameters.
- Independent date slicers.
- Identical-period comparison with zero growth.
- Financial calculations and currency formatting.
- Dashboard navigation.
- Visual interactions and transaction filtering.

## Project Limitations

- Profit is estimated using an assumed 10% margin rather than actual accounting costs.
- The sales trend displays 2020–2023, while the source dataset also contains a transaction in 2024.
- Totals may vary depending on the selected date scope.
- Promotion effectiveness and the Buy 1 Get 1 Free discount convention require further validation.
- The embedded Power BI model has not been independently executed outside Power BI Desktop.

## Repository Structure

    SP-Store-Sales-Analytics/
    ├── README.md
    ├── sales-overview.png
    ├── comparative-analysis.png
    ├── product-promotion.png
    └── data-model.png

## Data Privacy

The original Excel dataset and Power BI PBIX file are excluded from this public repository because they contain or may embed customer contact information.

Only sanitized project materials should be shared publicly after verifying data-sharing permissions.

## Skills Demonstrated

- Data Analysis
- Business Intelligence
- Data Cleaning
- ETL
- Power Query
- DAX
- Dimensional Modeling
- Dashboard Development
- KPI Analysis
- Business Reporting
- Data Storytelling
- Functional Testing

## Conclusion

This project demonstrates an end-to-end business intelligence workflow, from raw data preparation and dimensional modeling to interactive dashboard development, functional validation and business insights.

## Author

**Mudrakola Manish**

Aspiring Data Analyst | Power BI | SQL | Python | Business Intelligence

GitHub: [MUDRAKOLAMANISH](https://github.com/MUDRAKOLAMANISH)
