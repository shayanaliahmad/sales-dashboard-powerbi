# Sales Dashboard (2024–2026)

A one-page Power BI report on sales trends, top products and category mix.

![Dashboard](images/dashboard.png)

## Key insights
- Sales grew from 21.3K in 2024 to 34.5K in 2025 (+62%) and 46.8K in 2026 (+36%)
- Laptops account for 51% of total sales
- The Dell XPS 15 alone brings in 24% of total sales
- The United States is the largest market (64%), followed by China (30%)
- Q4 2026 was the strongest quarter (17.7K)

## Features
- KPI cards: orders, customers, total sales
- Quarterly sales trend
- Top 10 products by sales
- Sales split by product category
- Slicers for order date, country and category

## Data
| File | Rows | Contents |
|---|---|---|
| `data/orders.csv` | 100 | Order date, customer, product, category, quantity, sales |
| `data/customers.csv` | 12 | Customer name, location, score |

The two tables are related on `customer_id`. Both files are semicolon-separated, with dates as DD/MM/YYYY. Orders run from January 2024 to December 2026.

## Open it
Download `sales_dashboard.pbix` and open it in Power BI Desktop.

## Data preparation
- Parsed `order_date` with the en-GB locale so that day and month are not swapped
- Merged first and last name into `customer_name`

Built while following a Power BI course, using its practice dataset.
