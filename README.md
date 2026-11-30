# Sales-Pipeline-Power-Bi-Dash-Board-Analysis
Interactive Power BI dashboard analyzing sales pipeline revenue, win rate, and performance by product, and manager.

# Sales Pipeline Data Analysis Dashboard

An interactive Power BI dashboard that analyzes a B2B sales pipeline: revenue, deal value, win rate, and performance by product, region, and sales manager.

![Dashboard Preview](images/dashboard.png)

## Objective

Give sales leaders a single view of pipeline health so they can see what is selling, who is selling it, and where revenue is coming from.

## Key Metrics

| Metric | Value |
|---|---|
| Total Revenue | $3.1M |
| Average Deal Value | $2.8K |
| Win Rate | 53.86% |

## Dashboard Features

- **KPI cards:** Total revenue, average deal value, won deals, and win rate
- **Revenue by manager:** Compares sales manager performance
- **Revenue by product:** Ranks the six products by revenue
- **Revenue by regional office:** Donut chart of Central, East, and West
- **Monthly revenue trend:** Line chart showing seasonality
- **Top deals by product:** Won deals per product
- **Slicers:** Filter by regional office, product, year, and close date

## Data Model

The data comes from four related tables:

| Table | Description |
|---|---|
| `sales_pipeline` | Deal records: stage, close date, close value |
| `accounts` | Customer account details |
| `products` | Product names and series |
| `sales_teams` | Sales agents, managers, and regional offices |

## Tools Used

- Power BI Desktop
- DAX (measures for revenue, average deal value, win rate)
- Power Query (data cleaning and modeling)

## Key Insights

> Replace these with your own findings.

- Which product generates the most revenue?
- Which regional office contributes the largest share?
- Which sales manager leads in revenue?
- Which months show the peak and the dip in revenue?

## Repository Structure

```
├── dashboard/
│   └── Sales Pipeline DASHBOARD ANALYSIS.pbix
├── data/
│   ├── accounts.csv
│   ├── products.csv
│   ├── sales_pipeline.csv
│   └── sales_teams.csv
├── images/
│   └── dashboard.png
└── README.md
```

## How to Use

1. Download the `.pbix` file from the `dashboard` folder.
2. Open it in Power BI Desktop.
3. If prompted, point the data source to the CSV files in the `data` folder.
4. Use the slicers to explore the data.


**Your Name**
[LinkedIn](https://linkedin.com/in/your-profile) | [GitHub](https://github.com/your-username)
