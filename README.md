# Retail Sales & Performance Dashboard

## Project Overview
An interactive Power BI report designed to evaluate retail sales, profitability, category performance, and monthly revenue trends. This project uses 12 fictional sales records across three locations from October through December 2026.

## Dashboard Preview
![Retail Sales Dashboard](dashboard.png)

## Tools and Skills
- Microsoft Power BI Desktop
- DAX calculations
- Data importing and modeling
- KPI reporting
- Data visualization
- Interactive filtering

## Key Performance Indicators
| Metric | Value |
|---|---:|
| Total Revenue | $18,360 |
| Total Cost | $10,780 |
| Gross Profit | $7,580 |
| Gross Profit Margin | 41.3% |

## Key Findings
- Electronics generated the most revenue, accounting for approximately 45% of total sales revenue.
- Clothing achieved a higher gross profit margin than electronics.
- Recorded monthly revenue increased by 76.3% between October and December.

## DAX Measures
```dax
Total Revenue = SUMX(RetailSales, RetailSales[Units] * RetailSales[UnitPrice])
Total Cost = SUMX(RetailSales, RetailSales[Units] * RetailSales[UnitCost])
Gross Profit = [Total Revenue] - [Total Cost]
```

## Project Files
- [Power BI Dashboard](Retail_Sales_Dashboard.pbix)
- [Dashboard Screenshot](Dashboard.png)

## About the Data
This is an introductory portfolio project using synthetic data. The dataset does not represent actual sales from any employer or retailer.
