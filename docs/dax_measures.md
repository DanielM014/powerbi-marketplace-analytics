# DAX Measures

Este documento consolida las principales medidas DAX utilizadas en el dashboard de análisis de marketplace/e-commerce.  
Las medidas están organizadas por bloque analítico para facilitar mantenimiento, revisión técnica y defensa del proyecto en entrevistas.

> Nota: las medidas asumen un modelo con tablas de hechos como `fact_orders`, `fact_order_items`, `fact_payments`, `fact_reviews` y dimensiones como `dim_dates`, `dim_customers`, `dim_products` y `dim_sellers`. Si algún nombre de tabla o columna cambia en el modelo, se debe ajustar la referencia correspondiente.

---

## 1. Pedidos

### Total Orders

Cuenta el número total de pedidos únicos registrados en la base.

```DAX
Total Orders =
DISTINCTCOUNT(fact_orders[order_id])
```

### Delivered Orders

Cuenta únicamente los pedidos entregados.

```DAX
Delivered Orders =
CALCULATE(
    [Total Orders],
    fact_orders[order_status] = "delivered"
)
```

### Canceled Orders

Cuenta los pedidos cancelados.

```DAX
Canceled Orders =
CALCULATE(
    [Total Orders],
    fact_orders[order_status] = "canceled"
)
```

### Shipped Orders

Cuenta los pedidos enviados pero no necesariamente entregados.

```DAX
Shipped Orders =
CALCULATE(
    [Total Orders],
    fact_orders[order_status] = "shipped"
)
```

### Delivery Rate

Mide el porcentaje de pedidos que llegaron a estado entregado.

```DAX
Delivery Rate =
DIVIDE(
    [Delivered Orders],
    [Total Orders]
)
```

### Cancellation Rate

Mide el porcentaje de pedidos cancelados sobre el total.

```DAX
Cancellation Rate =
DIVIDE(
    [Canceled Orders],
    [Total Orders]
)
```

---

## 2. Ingresos

### Gross Revenue

Calcula el ingreso bruto total a partir de los pagos registrados.

```DAX
Gross Revenue =
SUM(fact_payments[payment_value])
```

### Product Revenue

Calcula el ingreso asociado al precio de los productos, sin incluir flete.

```DAX
Product Revenue =
SUM(fact_order_items[price])
```

### Freight Revenue

Calcula el valor total cobrado por flete.

```DAX
Freight Revenue =
SUM(fact_order_items[freight_value])
```

### Average Order Value

Calcula el valor promedio por pedido.

```DAX
Average Order Value =
DIVIDE(
    [Gross Revenue],
    [Total Orders]
)
```

### Revenue per Delivered Order

Calcula el ingreso promedio considerando únicamente pedidos entregados.

```DAX
Revenue per Delivered Order =
DIVIDE(
    CALCULATE(
        [Gross Revenue],
        fact_orders[order_status] = "delivered"
    ),
    [Delivered Orders]
)
```

### Freight Share

Mide qué proporción del valor total corresponde al flete.

```DAX
Freight Share =
DIVIDE(
    [Freight Revenue],
    [Gross Revenue]
)
```

---

## 3. Clientes, vendedores y productos

### Total Customers

Cuenta clientes únicos.

```DAX
Total Customers =
DISTINCTCOUNT(fact_orders[customer_id])
```

### Total Sellers

Cuenta vendedores únicos.

```DAX
Total Sellers =
DISTINCTCOUNT(fact_order_items[seller_id])
```

### Total Products

Cuenta productos únicos vendidos.

```DAX
Total Products =
DISTINCTCOUNT(fact_order_items[product_id])
```

### Orders per Customer

Calcula el promedio de pedidos por cliente.

```DAX
Orders per Customer =
DIVIDE(
    [Total Orders],
    [Total Customers]
)
```

### Revenue per Customer

Calcula el ingreso promedio por cliente.

```DAX
Revenue per Customer =
DIVIDE(
    [Gross Revenue],
    [Total Customers]
)
```

### Revenue per Seller

Calcula el ingreso promedio por vendedor.

```DAX
Revenue per Seller =
DIVIDE(
    [Gross Revenue],
    [Total Sellers]
)
```

---

## 4. Logística y tiempos de entrega

### Average Delivery Days

Calcula el promedio de días entre la compra y la entrega al cliente.

```DAX
Average Delivery Days =
AVERAGEX(
    FILTER(
        fact_orders,
        NOT ISBLANK(fact_orders[order_delivered_customer_date])
            && NOT ISBLANK(fact_orders[order_purchase_timestamp])
    ),
    DATEDIFF(
        fact_orders[order_purchase_timestamp],
        fact_orders[order_delivered_customer_date],
        DAY
    )
)
```

### Average Estimated Delivery Days

Calcula el plazo promedio prometido entre la compra y la fecha estimada de entrega.

```DAX
Average Estimated Delivery Days =
AVERAGEX(
    FILTER(
        fact_orders,
        NOT ISBLANK(fact_orders[order_estimated_delivery_date])
            && NOT ISBLANK(fact_orders[order_purchase_timestamp])
    ),
    DATEDIFF(
        fact_orders[order_purchase_timestamp],
        fact_orders[order_estimated_delivery_date],
        DAY
    )
)
```

### Late Orders

Cuenta pedidos entregados después de la fecha estimada.

```DAX
Late Orders =
CALCULATE(
    [Total Orders],
    FILTER(
        fact_orders,
        NOT ISBLANK(fact_orders[order_delivered_customer_date])
            && fact_orders[order_delivered_customer_date] > fact_orders[order_estimated_delivery_date]
    )
)
```

### On Time Orders

Cuenta pedidos entregados dentro o antes de la fecha estimada.

```DAX
On Time Orders =
CALCULATE(
    [Total Orders],
    FILTER(
        fact_orders,
        NOT ISBLANK(fact_orders[order_delivered_customer_date])
            && fact_orders[order_delivered_customer_date] <= fact_orders[order_estimated_delivery_date]
    )
)
```

### Late Delivery Rate

Mide el porcentaje de pedidos entregados tarde.

```DAX
Late Delivery Rate =
DIVIDE(
    [Late Orders],
    [Delivered Orders]
)
```

### On Time Delivery Rate

Mide el porcentaje de pedidos entregados a tiempo.

```DAX
On Time Delivery Rate =
DIVIDE(
    [On Time Orders],
    [Delivered Orders]
)
```

---

## 5. Reseñas y satisfacción

### Average Review Score

Calcula el puntaje promedio de reseñas.

```DAX
Average Review Score =
AVERAGE(fact_reviews[review_score])
```

### Reviews Count

Cuenta el total de reseñas registradas.

```DAX
Reviews Count =
COUNTROWS(fact_reviews)
```

### Positive Reviews

Cuenta reseñas con calificación alta.

```DAX
Positive Reviews =
CALCULATE(
    [Reviews Count],
    fact_reviews[review_score] >= 4
)
```

### Negative Reviews

Cuenta reseñas con calificación baja.

```DAX
Negative Reviews =
CALCULATE(
    [Reviews Count],
    fact_reviews[review_score] <= 2
)
```

### Positive Review Rate

Mide la proporción de reseñas positivas.

```DAX
Positive Review Rate =
DIVIDE(
    [Positive Reviews],
    [Reviews Count]
)
```

### Negative Review Rate

Mide la proporción de reseñas negativas.

```DAX
Negative Review Rate =
DIVIDE(
    [Negative Reviews],
    [Reviews Count]
)
```

---

## 6. Análisis temporal

### Orders Previous Month

Calcula los pedidos del mes anterior.

```DAX
Orders Previous Month =
CALCULATE(
    [Total Orders],
    DATEADD(dim_dates[date], -1, MONTH)
)
```

### Orders MoM %

Calcula la variación mensual porcentual en pedidos.

```DAX
Orders MoM % =
DIVIDE(
    [Total Orders] - [Orders Previous Month],
    [Orders Previous Month]
)
```

### Revenue Previous Month

Calcula el ingreso bruto del mes anterior.

```DAX
Revenue Previous Month =
CALCULATE(
    [Gross Revenue],
    DATEADD(dim_dates[date], -1, MONTH)
)
```

### Revenue MoM %

Calcula la variación mensual porcentual de ingresos.

```DAX
Revenue MoM % =
DIVIDE(
    [Gross Revenue] - [Revenue Previous Month],
    [Revenue Previous Month]
)
```

### Average Review Previous Month

Calcula el puntaje promedio de reseñas del mes anterior.

```DAX
Average Review Previous Month =
CALCULATE(
    [Average Review Score],
    DATEADD(dim_dates[date], -1, MONTH)
)
```

### Review Score MoM Change

Calcula el cambio absoluto mensual en el puntaje promedio de reseñas.

```DAX
Review Score MoM Change =
[Average Review Score] - [Average Review Previous Month]
```

---

## 7. Medidas de soporte para visualizaciones

### Selected Revenue Metric

Medida base para tarjetas y gráficos de ingreso.

```DAX
Selected Revenue Metric =
[Gross Revenue]
```

### Orders Label

Etiqueta resumida de pedidos para visualizaciones tipo tarjeta.

```DAX
Orders Label =
FORMAT([Total Orders], "#,##0")
```

### Revenue Label

Etiqueta resumida de ingresos para visualizaciones tipo tarjeta.

```DAX
Revenue Label =
FORMAT([Gross Revenue], "$#,##0")
```

### Delivery Rate Label

Etiqueta porcentual de tasa de entrega.

```DAX
Delivery Rate Label =
FORMAT([Delivery Rate], "0.0%")
```

---

## 8. Recomendaciones de uso

- Usar `Gross Revenue`, `Total Orders`, `Average Order Value`, `Delivery Rate` y `Average Review Score` como KPIs principales.
- Usar `Late Delivery Rate` para explicar problemas logísticos.
- Usar `Average Review Score`, `Positive Review Rate` y `Negative Review Rate` para analizar satisfacción.
- Usar `Revenue MoM %` y `Orders MoM %` para mostrar evolución temporal.
- Validar que las relaciones entre hechos y dimensiones estén activas antes de usar medidas temporales con `DATEADD`.
- Evitar sumar columnas de tablas con granularidades diferentes sin revisar duplicados o relaciones many-to-many.

---

## 9. Medidas principales para el dashboard ejecutivo

| Bloque | Medida principal | Uso recomendado |
|---|---|---|
| Pedidos | `Total Orders` | KPI general de volumen |
| Pedidos | `Delivered Orders` | Seguimiento operativo |
| Ingresos | `Gross Revenue` | KPI financiero principal |
| Ingresos | `Average Order Value` | Calidad del ticket promedio |
| Logística | `Average Delivery Days` | Velocidad de entrega |
| Logística | `Late Delivery Rate` | Riesgo operativo |
| Satisfacción | `Average Review Score` | Experiencia del cliente |
| Satisfacción | `Negative Review Rate` | Alertas de calidad |
| Temporal | `Revenue MoM %` | Evolución mensual |
| Temporal | `Orders MoM %` | Crecimiento o caída de demanda |
