# Toy Store Sales Analysis

Which stores, cities and products make the most profit for a toy store chain, and which products are at risk of running out?

I joined and cleaned five tables (829,262 sales) with **Python (pandas)**, with **SQL Server** as the data source, then built an interactive **Power BI** dashboard.

![Business performance overview](images/1_overview.png)

## Key findings

- **Total profit is $4.01M** from January 2022 to September 2023.
- **Toys (26.4%) and Electronics (25.8%)** bring in just over half of the profit.
- **Colorbuds** is the top product, with about $831K in profit. That's most of the Electronics category.
- **Mexico City** is the most profitable city, followed by Guadalajara and Monterrey.
- **Art & Crafts** sells the most units but is third in profit, because its products have small margins.
- **Action Figure** has the most profit at risk from low stock, about $37K of an estimated $130K.

Apart from the total, these numbers cover the 823,030 sales that have a stock record, with units capped at the stock on hand (see [Method](#method)).

## Dashboard

| Products and locations | Profit and stock |
|---|---|
| ![Products and locations](images/2_products_locations.png) | ![Profit and stock](images/3_profit_stock.png) |

![Recommendations](images/4_recommendations.png)

> The "City with Highest Profit" chart on the first page covers 10 of the 50 stores. The full city ranking is in the [notebook](notebooks/sales_analysis.ipynb).

Open [`toy_store_dashboard.pbix`](dashboard/toy_store_dashboard.pbix) in Power BI Desktop, or view the [PDF version](dashboard/toy_store_dashboard.pdf).

## Method

1. Load the calendar, inventory, products, sales and stores tables, from CSV or SQL Server.
2. Merge them, then drop 6,232 sales with no stock record and 3 products that a store never sold.
3. Calculate three measures:

| Column | Meaning | Total |
|---|---|---|
| `pred_profit` | Profit on all units sold | $3.97M |
| `profit` | Profit with units capped at the stock on hand | $3.84M |
| `loss` | The difference: profit at risk from low stock | -$130K |

**Limitation:** the inventory table is one snapshot, not a daily history. The `loss` value points to products that run low. It doesn't measure sales that were really lost.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook notebooks/sales_analysis.ipynb
```

The notebook reads the CSV files in `data/` by default. To use SQL Server, load the same tables into a database, uncomment the two packages in `requirements.txt`, and set `USE_SQL = True`, `SERVER` and `DATABASE` in the first code cell.

It also writes `data/stores_analysis.csv` (about 126 MB, not in the repo), the table behind the dashboard. To refresh the dashboard, point its data source to that file.

## Data

[Mexico Toy Sales](https://mavenanalytics.io/data-playground/mexico-toy-sales) by Maven Analytics, public domain. The company is fictitious.
