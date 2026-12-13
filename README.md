# SP Store | Sales Analytics

An end-to-end Power BI retail analytics project designed to answer eight business requirements using interactive dashboards, Power Query, dimensional modeling and DAX.

## Tools and skills

- Microsoft Power BI Desktop, Excel, Power Query (M), DAX
- Data cleaning, star schema, one-to-many relationships, field parameters, independent period comparisons and dashboard testing

## Business requirements

1. Top and bottom five products by sales, profit and quantity.
2. Daily, monthly, quarterly and annual sales trends.
3. Relationship between sales and profit.
4. Comparison of sales, profit and quantity across two user-selected periods.
5. Average discount by discount category.
6. Total number of orders.
7. Filterable order-level transaction details.
8. Sales by city.

## Dashboard pages

### 1. Sales Overview
Dynamic time granularity, order-level transaction details and city revenue rankings.

![Sales overview](Screenshots/sales-overview.png)

### 2. Comparative & Order Analysis
Independent date slicers, growth KPIs, period comparison charts, order count, average order value and customer count. The screenshot demonstrates the identical-period test (zero growth).

![Comparative analysis](Screenshots/comparative-analysis.png)

### 3. Product & Promotion Analysis
Dynamic top/bottom five rankings, sales-versus-profit scatter plot and average discounts by promotion category.

![Product and promotion analysis](Screenshots/product-promotion.png)

## Data preparation and model

Power Query was used to assign data types, trim and clean text, merge product data into the sales fact, add financial columns and append a no-promotion record. The model connects Fact_Sales to customer, product, date and promotion dimensions. Disconnected date selections support period comparisons; field parameters support dynamic visual selection.

![Data model](Screenshots/data-model.png)

## Calculation logic

- Revenue = units sold × unit price
- Net sales = revenue − discount value
- Estimated profit = net sales × 10% (faculty assumption)
- Average order value = net sales / order count
- Growth = (period 2 − period 1) / period 1, with zero-denominator handling recommended

## Findings and limitations

- Bhopal, Kanpur and Indore lead the displayed city revenue rankings.
- Electronics products are prominent among revenue leaders; iPhone 14 leads the displayed quantity ranking with 281 units.
- The comparison screenshot shows 3,510 orders, 50 customers and an average order value of approximately ₹34.85K.
- The trend is displayed for 2020–2023; the source also contains a transaction in 2024. Totals may differ across date scopes.
- Profit is an estimate, not actual accounting profit. Promotion effectiveness and the Buy 1 Get 1 Free discount convention require further validation.

## Validation

Manual checks covered dynamic rankings, time granularity, identical-period comparisons, financial calculations, navigation and filtering. The embedded Power BI model has not been independently executed outside Power BI Desktop.

## Repository contents

This public portfolio contains the README and dashboard/model screenshots. The original workbook and PBIX are intentionally excluded because they contain or may embed customer contact information. Share a sanitized version only after checking permissions and removing personal information from the underlying model.
