# Sales and customer dashboard

A three-page Power BI report on online sales, customers and products, built on Microsoft's AdventureWorks sample company.

<img alt="Executive summary: total sales, top customers, top products and sales against budget" src="https://github.com/user-attachments/assets/a319676a-b5c7-47bb-b0b1-98f7ee54d47a" />

## What it answers

| Page | Question |
|---|---|
| Executive summary | Are we ahead of budget, and who and what drives sales? |
| Customer analysis | Which customers and places buy the most? |
| Product analysis | Which products and categories sell? |

## How it works

```mermaid
flowchart LR
    W[(AdventureWorksDW2019)] --> V[4 SQL views]
    B[Budget.xlsx] --> P[Power BI model]
    V --> P --> R[3 report pages]
```

The views in [`sales-analysis.sql`](sales-analysis.sql) turn warehouse tables into a small star schema:

| View | What it does |
|---|---|
| `vw_date` | calendar with day, month, quarter and year |
| `vw_customer` | one row per customer, with city and country joined in |
| `vw_product` | finished goods only, with category and subcategory |
| `vw_internet_sales` | online sales for 2016 and 2017 |

Cleaning in SQL keeps the Power BI model simple and the logic readable.

## Open it

- **To see the report:** open `sales-analysis.pbix` in Power BI Desktop, which is free.
- **To rebuild the views:** restore AdventureWorksDW2019 in SQL Server and run `sales-analysis.sql`.

<details>
<summary><b>More screenshots</b></summary>

**Customer analysis**

<img alt="Customer analysis page" src="https://github.com/user-attachments/assets/f89e6233-d048-4c8e-9c56-5d9cd3460cba" />

**Product analysis**

<img alt="Product analysis page" src="https://github.com/user-attachments/assets/41efa4b5-c379-4629-9dce-054730009449" />

</details>

**Built with** SQL Server (T-SQL), Power BI and Excel. AdventureWorks is sample data, so the sales are not real.
