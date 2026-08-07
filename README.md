# Sales & Customer Analysis — Tableau Dashboards

Interactive **Sales** and **Customer** dashboards built in Tableau, delivering real-time, drill-down insights from structured sales data using a clean, mockup-driven design.

## Overview

This project transforms raw orders, customers, and product data into two interactive Tableau dashboards that let stakeholders explore business performance at a glance and drill into the details:

- **Sales Dashboard** — revenue, profit, quantity, and discount trends across time, product categories, and geography.
- **Customer Dashboard** — customer segmentation, order behavior, top customers, and demographic insights.

The dashboards are packaged as a single Tableau workbook (`Sales & Customer Dashboards.twbx`) with all data and custom icon assets embedded, so it opens and runs out of the box.

## Dashboards

### 📈 Sales Dashboard
- KPIs for total Sales, Profit, Quantity, and average Discount.
- Sales and profit trends over time (year / month).
- Breakdown by product **Category** and **Sub-Category**.
- Geographic view of sales by country / state / region.

### 👥 Customer Dashboard
- Customer count, orders per customer, and average order value.
- Top customers by sales and profit.
- Segmentation (e.g., Consumer / Corporate / Home Office).
- Demographic and location-based insights.

A custom navigation toggle (see `Icon - Customer Dashboard*.png`) and show/hide filter controls (`Icon - Filter Shown/Hidden.png`) provide an app-like navigation experience between the two views.

## Datasets

The workbook is driven by two complementary data sources:

### `datasets/eu-dataset/` (European sales model)
Relational CSVs (semicolon-delimited) plus a JSON price feed, provided in two sizes:

| Size | Files |
|------|-------|
| `small-dataset/` | `Customers.csv`, `Customers_Details.csv`, `Orders.csv`, `Orders_Archive.csv`, `Products.csv`, `ProductsLowQuality.csv`, `Product_prices.json`, `LOD.csv` |
| `big-dataset/`   | `Customers.csv`, `Orders.csv`, `Products.csv`, `USA Sales.csv` |

- **Orders** — `Order_ID`, `Customer_ID`, `Product_ID`, `Order_Date`, `Shipping_Date`, `Sales`, `Quantity`, `Discount`, `Profit`, `Unit_Price`.
- **Customers** — `Customer_ID`, name, address, city, country, phone, and a loyalty `Score`.
- **Products** — `Product_ID`, `Product_Name`, `Category`, and product image URL.

### `datasets/non-eu-dataset/` (Superstore-style US model)
Comma/semicolon CSVs modeled on the classic Superstore dataset:

- **Orders.csv** — `Order ID`, `Order Date`, `Ship Date`, `Ship Mode`, `Customer ID`, `Segment`, `Product ID`, `Sales`, `Quantity`, `Discount`, `Profit`.
- **Customers.csv** — `Customer ID`, `Customer Name`.
- **Products.csv** — `Product ID`, `Category`, `Sub-Category`, `Product Name`.
- **Location.csv** — `Postal Code`, `City`, `State`, `Region`, `Country/Region`.

## Project Structure

```
sales-customer-analysis-project-main/
├── README.md
├── Sales & Customer Dashboards.twbx        # Packaged Tableau workbook (data + assets embedded)
├── Icon - Customer Dashboard.png           # Navigation icon (inactive state)
├── Icon - Customer Dashboard (active).png  # Navigation icon (active state)
├── Icon - Filter Shown.png                 # Filter toggle (shown)
├── Icon - Filter Hidden.png                # Filter toggle (hidden)
└── datasets/
    ├── eu-dataset/
    │   ├── small-dataset/                   # Small relational sample
    │   └── big-dataset/                     # Full-size relational data
    └── non-eu-dataset/                      # Superstore-style US data
```

## How to Open

1. Install [Tableau Desktop](https://www.tableau.com/products/desktop) or the free [Tableau Public](https://public.tableau.com/) / [Tableau Reader](https://www.tableau.com/products/reader).
2. Open `Sales & Customer Dashboards.twbx`. Because it's a **packaged** workbook (`.twbx`), the data and icon assets are bundled — no manual data-source repointing is required.
3. Use the in-dashboard navigation icons to switch between the Sales and Customer views, and the filter toggle to show/hide filter panels.

> To rebuild the workbook from raw data instead, connect Tableau to the CSVs under `datasets/` and join Orders → Customers → Products on their respective ID keys.

## Tools & Technologies

- **Tableau** — dashboard design, calculated fields, LOD expressions, parameters, and navigation actions.
- **CSV / JSON** — structured source data.

## Author

**Shubham Bhatt**

- GitHub: [@shubhambhattog](https://github.com/shubhambhattog)
