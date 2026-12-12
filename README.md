# Sales Performance & Analytics Dashboard (Microsoft Power BI)

## Project Overview
An end-to-end Business Intelligence dashboard built to analyze sales performance, product revenue share, and regional trends. Raw transactional and dimension datasets were cleaned in "Power Query", structured into a "3-table Star Schema", and analyzed using custom "DAX" measures in "Microsoft Power BI".

## Dashboard Preview
![Dashboard Overview](dashboard_overview.png)

## Data Model (Star Schema)
![Star Schema Model](data_model.png)

## Key Skills & Tools Used
 Business Intelligence: Microsoft Power BI Desktop
 ETL & Data Preparation: Power Query (Data type validation, cleaning, transformation)
 Data Modeling: Star Schema (`FactSales` connected to `DimProducts` and `DimRegions`)
 DAX Functions:`SUMX`, `RELATED`, `DISTINCTCOUNT`, `DIVIDE`
Visualizations: KPI Cards, Monthly Trend Line Chart, Category Donut Chart, Regional Bar Chart, Matrix Table and Interactive Slicers

## DAX Measures Created
```dax
Total Revenue = 
SUMX(
    FactSales,
    FactSales[Quantity] * RELATED(DimProducts[UnitPrice]) * (1 - FactSales[Discount] / 100)
)

Total Quantity Sold = SUM(FactSales[Quantity])

Total Orders = DISTINCTCOUNT(FactSales[SaleID])

Avg Transaction Value = DIVIDE([Total Revenue], [Total Orders], 0)
```
# Sales Performance & Analytics Dashboard (Microsoft Power BI)

## Project Overview
An end-to-end Business Intelligence dashboard built to analyze sales performance, product revenue share, and regional trends. Raw transactional and dimension datasets were cleaned in **Power Query**, structured into a **3-table Star Schema**, and analyzed using custom **DAX** measures in **Microsoft Power BI**.

## Dashboard Preview
![Dashboard Overview](dashboard_overview.png)

## Data Model (Star Schema)
![Star Schema Model](data_model.png)

## Key Skills & Tools Used
* **Business Intelligence:** Microsoft Power BI Desktop
* **ETL & Data Preparation:** Power Query (Data type validation, cleaning, transformation)
* **Data Modeling:** Star Schema (`FactSales` connected to `DimProducts` and `DimRegions`)
* **DAX Functions:** `SUMX`, `RELATED`, `DISTINCTCOUNT`, `DIVIDE`
* **Visualizations:** KPI Cards, Monthly Trend Line Chart, Category Donut Chart, Regional Bar Chart, Matrix Table, and Interactive Slicers

## DAX Measures Created
```dax
Total Revenue = 
SUMX(
    FactSales,
    FactSales[Quantity] * RELATED(DimProducts[UnitPrice]) * (1 - FactSales[Discount] / 100)
)

Total Quantity Sold = SUM(FactSales[Quantity])

Total Orders = DISTINCTCOUNT(FactSales[SaleID])

Avg Transaction Value = DIVIDE([Total Revenue], [Total Orders], 0)
```

## Repository Files
`Sales_Performance_Dashboard.pbix` — Interactive Power BI Desktop report file.
`FactSales.csv`, `DimProducts.csv`, `DimRegions.csv` — Source datasets used for modeling and analysis.






* `Sales_Performance_Dashboard.pbix` — Interactive Power BI Desktop report file.
* `FactSales.csv`, `DimProducts.csv`, `DimRegions.csv` — Source datasets used for modeling and analysis.
