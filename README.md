# Dashboard Supply Chain - Gestión de Compras

Dashboard desarrollado como proyecto del bootcamp de Data Analytics de Datahack (IBM).
Analiza 117 órdenes de compra con 22 proveedores activos durante 2018.
Monto comprometido total: $5.831.145. OTIF global: 87,6%.

## Dataset
Fuente: Base de datos del caso práctico Supply Chain (Datahack)
Formato: Excel con 3 hojas: órdenes de compra (272 registros), proveedores (31) y productos (50).
Incluye fechas de pedido y entrega, montos, cantidades y origen del proveedor por país.

## Herramientas
- Power BI Desktop
- Power Query para limpieza y modelado de datos
- DAX para métricas OTIF, InFull, LeadTime y desviaciones

## Páginas del dashboard

**Resumen Gestión de Compras:** KPIs principales, órdenes concluidas por mes, monto comprometido
por mes y por producto, y mapa OTIF por país de origen del proveedor.

**Resumen por Proveedores:** métricas OnTime, InFull y LeadTime por proveedor.
Órdenes concluidas, en proceso y anuladas por proveedor.

**Resumen por Productos:** cantidad recibida por mes y por producto, órdenes concluidas
y cantidad anulada por producto.

## Filtros globales
Fecha, categoría, subcategoría, proveedor y producto.

## Capturas

![Gestión de Compras](sc_gestion_compras.png)
![Proveedores](sc_proveedores.png)
![Productos](sc_productos.png)
