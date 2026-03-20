# Supply Chain Dashboard - Purchase Management

Dashboard developed as a final project for the Data Analytics Bootcamp at Datahack (IBM).
Analyzes 117 purchase orders with 22 active suppliers throughout 2018.
Total committed amount: $5,831,145. Global OTIF: 87.6%.

## Dataset
Source: Supply Chain case study database (Datahack)
Format: Excel file with 3 sheets: purchase orders (272 records), suppliers (31), and products (50).
Includes order and delivery dates, amounts, quantities, and supplier country of origin.

## Tools
- Power BI Desktop
- Power Query for data cleaning and modeling
- DAX for OTIF, InFull, LeadTime, and deviation metrics

## Dashboard Pages

**Purchase Management Overview:** main KPIs, completed orders by month, committed amount
by month and by product, and OTIF map by supplier country of origin.

**Supplier Summary:** OnTime, InFull, and LeadTime metrics by supplier.
Completed, in-progress, and canceled orders by supplier.

**Product Summary:** quantity received by month and by product, completed orders,
and canceled quantity by product.

## Global Filters
Date, category, subcategory, supplier, and product.

## Screenshots

![Purchase Management](sc_gestion_compras.png)
![Suppliers](sc_proveedores.png)
![Products](sc_productos.png)
