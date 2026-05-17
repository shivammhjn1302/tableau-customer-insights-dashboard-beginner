# Tableau Dashboard Specification

## Dashboard: Customer Insights Overview

### KPI Tiles
- Total Customers
- Total Spend
- Average Order Value
- Average Satisfaction Score

### Visuals
- Bar chart: Customer count by segment
- Map/bar proxy: Customer count by region
- Heatmap: Age group vs customer segment
- Scatter plot: Orders vs total spend
- Filter actions by region and segment

## How to Build in Tableau

1. Connect to `data/cleaned/customer_dashboard_data.csv`.
2. Create calculated fields from `dashboard/tableau_calculated_fields.md`.
3. Build worksheets and combine into one dashboard.
4. Add filters for region, segment, and age group.
5. Save as `Customer_Insights_Beginner.twbx`.
