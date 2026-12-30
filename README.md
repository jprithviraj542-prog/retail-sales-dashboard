# Retail Sales Dashboard

A two-page Power BI dashboard for a small shop chain with four stores in Pune, Satara and Kolhapur.

**The question:** Are we growing, where are we weak, and what should we do next?

> **Note:** this project uses computer-generated demo data, from April 2024 to March 2026. It is not from a real business.

## Dashboard

### Overview
![Overview page](screenshots/overview.png)

### Products and Payments
![Products and Payments page](screenshots/products-and-payments.png)

## Main findings (FY2026)

1. **Sales grew 7.3%, but one store fell.** Satara fell 9.0% while the other three stores grew.
2. **Satara's problem is fewer orders.** Orders fell from 755 to 644, while the average order rose from ₹638 to ₹680.
3. **Grocery sells the most but earns little.** It brings 48% of sales but only 25% of profit, with a margin of 11.1%.

## Suggested next steps

- Find out why Satara has fewer orders before spending money there. The data shows the fall, not the reason.
- Review grocery discounts, and test placing higher-margin snacks near groceries.

## How it was made

1. **Clean (Power Query):** removed 45 duplicate rows (15,198 to 15,153), fixed spaces and capital letters in payment names, and marked blank payments as UNKNOWN.
2. **Model:** a star schema, with `sales` linked to `Dates`, `products` and `stores`.
3. **Measures (DAX):** sales, cost, profit, margin, orders, average order value and year-on-year growth.
4. **Check:** compared the totals with a separate Python calculation.

FY2026 means April 2025 to March 2026.

## Files

| File | What it is |
|---|---|
| `Retail_Sales_Dashboard.pbix` | The Power BI file |
| `data/` | The three CSV files |
| `screenshots/` | Pictures of both pages |

**To refresh the data on your computer:** open the file, go to **Transform data > Data source settings**, and change the path of each CSV file to your `data` folder.

## Tools

Power BI Desktop, Power Query, DAX
