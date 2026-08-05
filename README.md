# Sales & Order Data Analysis Dashboard (Power BI)

An interactive Power BI dashboard analyzing sales and order data from a Kaggle dataset, focused on state-level performance and return trends.

## What This Project Does

- Imported and transformed a raw sales/orders dataset in Power BI
- Applied filtering by **State**, **Country**, and **Order ID**
- Built two focused analysis views — one for sales trends, one for order-level data
- Used Power BI's Quick Insights feature to auto-generate additional analysis (sales by ship mode, profit by city/region/sub-category, shipping cost trends)
- Published the report to the Power BI service

## Tools Used

- Power BI Desktop (data import, transformation, modeling)
- Power BI Service (publishing, Quick Insights)
- Map visualizations (state-level geographic breakdown)

## Dashboard Views

**Main Dashboard — State, Order ID, Sum of Sales, with map and filter panel**
![Dashboard Overview](dashboard_overview.png)

**Filtered Example — California, showing interactive filtering**
![Filtered California](dashboard_filtered_california.png)

**Quick Insights — Sales by Ship Mode & Profit by City**
![Insights 1](insights_sales_profit.png)

**Quick Insights — Profit by Region & Profit by Sub-Category**
![Insights 2](insights_profit_region.png)

## Key Takeaways

- Standard Class shipping accounts for the majority of sales
- New York City shows noticeably higher profit than other cities
- Western US and Eastern US regions have the highest profit
- Tables (furniture sub-category) show noticeably lower profit relative to sales

## File

- `StateWiseSalesinUSA.pbix` — the full Power BI project file
