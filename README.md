# Excel Retail Sales Analysis

End-to-end analysis of 540,000+ transactions from a UK online retailer, built entirely in Microsoft Excel: Power Query for cleaning, PivotTables for analysis and an interactive dashboard with slicers.

![Interactive Excel dashboard](images/dashboard.png)

## Problem

Which products and markets actually drive revenue, and which stock is tying up inventory?

## Approach

1. **Clean (Power Query):** imported the raw data, removed missing customer IDs, cancelled invoices and duplicates, and typed the columns into an analysis-ready table.
2. **Analyse (PivotTables):** revenue by product, country and period.
3. **Pareto (80/20) analysis:** ranked products by cumulative share of revenue.
4. **Slow-movers report:** listed the products with the lowest quantities sold.
5. **Dashboard:** Pivot Charts with slicers for country and time.

![Cleaned data in Power Query](images/power-query-cleaned-data.png)

## Findings

- **Revenue is concentrated:** about 20% of products generate about 80% of revenue, so procurement, marketing and stock-holding should focus on that core range.
- **Slow-moving stock:** a clear list of the lowest-selling products, as candidates for promotion, bundling or discontinuation.
- **Markets:** the country slicer breaks sales down by market, showing the key markets and where there is room to grow.

| Pareto analysis | Quarterly sales |
|---|---|
| ![Pareto analysis](images/pareto-analysis.png) | ![Quarterly sales](images/sales-quarterly.png) |

| Monthly sales | Slow-moving products |
|---|---|
| ![Sales over time](images/sales-over-time.png) | ![Slow-moving products](images/slow-moving-products.png) |

## Files

| Path | Contents |
|---|---|
| `online-retail-analysis-workbook.zip` | The Excel workbook: raw data, Power Query steps, PivotTables and dashboard (unzip to open) |
| `project-report.pdf` | Written report |
| `images/` | Dashboard and analysis screenshots |

**Data:** [Online Retail](https://archive.ics.uci.edu/dataset/352/online+retail), UCI Machine Learning Repository (Dec 2010 – Dec 2011).

## Skills

Excel · Power Query (ETL) · PivotTables and Pivot Charts · slicers and dashboard design · Pareto analysis · inventory analysis
