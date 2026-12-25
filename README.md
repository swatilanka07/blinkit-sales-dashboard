# BlinkIt Grocery Sales Dashboard (Power BI)

An interactive Power BI dashboard analyzing BlinkIt grocery sales performance across outlets, item categories, fat content, and establishment years.

## Project Structure

```text
blinkit-sales-dashboard/
├── dashboard/
│   ├── BlinkIt_Dashboard.pbix
│   └── BlinkIt_Dashboard.pdf
├── data/
│   └── blinkit_grocery_dataset.xlsx
└── README.md
```

## Dataset

- **File:** `data/blinkit_grocery_dataset.xlsx` (sheet: `BlinkIT Grocery Data`)
- **Size:** 8,523 product-outlet records across 12 columns
- **Key Columns:** `Item Identifier`, `Item Type`, `Item Fat Content`, `Item Visibility`, `Item Weight`, `Outlet Identifier`, `Outlet Establishment Year`, `Outlet Location Type`, `Outlet Size`, `Outlet Type`, `Sales`, `Rating`

## Dashboard Highlights

Single-page interactive Power BI report featuring:
- **4 KPI Cards** summarizing headline sales and store metrics
- **3 Slicers** for interactive cross-filtering across the report
- **Outlet Size** (Donut Chart)
- **Fat Content** (Donut Chart)
- **Fat by Outlet** (Bar Chart)
- **Item Type** (Clustered Bar Chart)
- **Outlet Establishment** (Area Chart)
- **Outlet Type** (Summary Table)

## How to View

- **Quick Preview (no Power BI required):** View [dashboard/BlinkIt_Dashboard.pdf](dashboard/BlinkIt_Dashboard.pdf) directly on GitHub.
1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows).
2. Download and open `dashboard/BlinkIt_Dashboard.pbix`.
3. If prompted for the data source path, point it to your local copy of `data/blinkit_grocery_dataset.xlsx`.
