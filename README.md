# Sales, Returns & Discounts Analysis — Power BI Dashboard

An interactive 5-page Power BI dashboard that analyses retail sales performance, the impact of discounts on profit margin, product returns, and customer behaviour.

## Dashboard preview
| Overview | Discounts |
|---|---|
| ![Overview](images/01-overview.png) | ![Discounts](images/02-discounts.png) |

| Returns | Customers |
|---|---|
| ![Returns](images/03-returns.png) | ![Customers](images/04-customers.png) |

## Pages
1. **Overview** — total sales, profit, orders, return rate, and average discount, with slicers for region, category, customer gender, payment method, and returns.
2. **Discounts** — how discount tiers affect profit margin, by category and region.
3. **Returns** — return rate by category and region, revenue lost to returns, and the relationship between delivery time and returns.
4. **Customers** — spending and order behaviour by gender and age group.
5. **Trends** — order volume over time by month and year.

## Data model
Star schema with one fact table and two dimensions:

- **Sales** (fact)
- **Customer** (dimension)
- **Products** (dimension)

## Custom DAX measures
Total Sales, Total Profit, Total Orders, Return Rate, Avg Discount, Avg Profit Margin, Zero Discount %, Revenue Lost to Returns, Avg Spending per Customer, and more.

## Key insights
> Add 3–4 findings from your dashboard here, with numbers. Example format:
> - Orders with a delivery time above X days have a return rate of Y%.
> - Discounts above X% reduce the average profit margin to Y%.

## Tools
Power BI Desktop · DAX · Data Modeling · Data Visualization

## Files
```
sales-returns-discounts-powerbi/
├── data_analysis_project.pbix
├── images/            # dashboard screenshots
└── README.md
```

## How to open
Download the `.pbix` file and open it with [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).

