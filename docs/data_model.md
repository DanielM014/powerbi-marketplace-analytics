# Modelo de Datos — Analítica de Ventas y Logística de Marketplace

## Descripción General del Modelo

Este proyecto utiliza un modelo dimensional para analizar métricas comerciales, logísticas, de clientes, productos, vendedores y satisfacción en un dataset de e-commerce tipo marketplace.

El modelo sigue un enfoque de esquema en constelación/estrella, donde las tablas de hechos representan eventos del negocio y las tablas de dimensiones representan entidades descriptivas.

## Tablas de Hechos

### fact_orders

Representa el encabezado de la orden. Contiene una fila por cada orden e incluye el estado de la orden, la clave del cliente y marcas de tiempo relevantes para la compra, aprobación, entrega y entrega estimada.

Usos principales:

- Contar órdenes.
- Analizar el estado de las órdenes.
- Calcular el desempeño de entrega.
- Conectar clientes con actividad transaccional.
- Conectar eventos a nivel de orden con pagos y reseñas.

### fact_order_items

Representa los productos vendidos dentro de cada orden. Contiene información a nivel de ítem, incluyendo producto, vendedor, precio y valor del flete.

Usos principales:

- Calcular ingresos.
- Analizar ventas por categoría de producto.
- Analizar el desempeño de los vendedores.
- Calcular métricas relacionadas con el flete.

### fact_payments

Representa los eventos de pago asociados con cada orden.

Usos principales:

- Analizar métodos de pago.
- Analizar pagos en cuotas.
- Comparar el valor del pago con el precio de los ítems y el valor del flete.

### fact_reviews

Representa las reseñas de clientes asociadas con las órdenes.

Usos principales:

- Analizar la satisfacción del cliente.
- Calcular el puntaje promedio de reseñas.
- Comparar la satisfacción del cliente con el desempeño logístico.

## Tablas de Dimensión

### dim_customers

Contiene información de los clientes, como el ID único del cliente, ciudad y estado.

Usos principales:

- Analizar clientes por ubicación geográfica.
- Estimar recurrencia de clientes.
- Segmentar clientes.

### dim_products

Contiene información de los productos, como categoría, dimensiones y peso. Las categorías de producto se enriquecen usando la tabla de traducción de categorías.

Usos principales:

- Analizar ventas por categoría de producto.
- Comparar características del producto con métricas de ventas o logística.

### dim_sellers

Contiene información de los vendedores, como ciudad y estado del vendedor.

Usos principales:

- Analizar el desempeño de los vendedores.
- Comparar vendedores por ingresos, volumen de órdenes e indicadores logísticos.

### dim_date

Tabla calendario creada en Power BI usando DAX.

Usos principales:

- Analizar tendencias por año, mes y trimestre.
- Calcular medidas de inteligencia de tiempo.

## Estrategia de Relaciones

Las relaciones se crean manualmente para evitar relaciones automáticas incorrectas.

Relaciones principales:

- dim_customers[customer_id] → fact_orders[customer_id]
- fact_orders[order_id] → fact_order_items[order_id]
- fact_orders[order_id] → fact_payments[order_id]
- fact_orders[order_id] → fact_reviews[order_id]
- dim_products[product_id] → fact_order_items[product_id]
- dim_sellers[seller_id] → fact_order_items[seller_id]
- dim_date[Date] → fact_orders[order_purchase_date]

Todas las relaciones deben usar filtrado en una sola dirección, salvo que una necesidad analítica específica justifique el uso de filtrado bidireccional.