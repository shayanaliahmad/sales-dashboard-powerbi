# Sales Dashboard (2024–2026)

A one-page Power BI report that answers three questions: how are sales trending, what is selling, and where does the revenue come from?

![Sales dashboard](images/dashboard.png)

## Headline numbers
| Total sales | Orders | Customers | Average order value |
|---|---|---|---|
| 102.5K | 100 | 12 | 1.03K |

## Key insights
- **Steady growth:** sales rose from 21.3K (2024) to 34.5K (2025, +62%) and 46.8K (2026, +36%)
- **Laptop-led:** laptops bring in 51% of sales, followed by smartphones (24%) and tablets (18%)
- **Concentrated products:** 5 of 18 products generate 68% of sales, with the Dell XPS 15 alone at 24%
- **Concentrated customers:** the top 5 of 12 customers account for 70% of sales
- **Markets:** the United States contributes 64% and China 30%

## What's in the report
- KPI cards for orders, customers and total sales
- Quarterly sales trend
- Top 10 products by sales
- Sales split by category
- Slicers for order date, country and category

## Data model and preparation
`orders` (100 rows) links many-to-one to `customers` (12 rows) on `customer_id`.

- Loaded two semicolon-delimited CSV files with Power Query
- Parsed `order_date` using the en-GB locale, after the default conversion swapped day and month and distorted the quarterly trend
- Merged first and last name into `customer_name`

## Repository
| Path | Contents |
|---|---|
| `sales_dashboard.pbix` | The Power BI report |
| `data/` | Source CSV files |
| `images/` | Dashboard screenshot |

## How to open
Download `sales_dashboard.pbix` and open it in Power BI Desktop (Windows). The data is stored in the file, so it opens as is. To refresh, point the data source to the files in `data/`.
