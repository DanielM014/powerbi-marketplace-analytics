# Insights Report

## Power BI Marketplace Analytics Dashboard

Este reporte resume los principales hallazgos del dashboard de análisis de marketplace/e-commerce construido en Power BI. El objetivo del proyecto es demostrar habilidades de analítica de datos aplicadas a un caso de negocio: preparación de datos, modelado, construcción de KPIs, visualización ejecutiva e interpretación de resultados.

---

## 1. Objetivo del análisis

El dashboard busca responder preguntas clave sobre el desempeño comercial y operativo del marketplace:

- ¿Cuál es el volumen total de pedidos?
- ¿Cuánto ingreso genera la operación?
- ¿Qué proporción de pedidos se entrega correctamente?
- ¿Qué tan eficiente es el proceso logístico?
- ¿Cómo se comporta la satisfacción del cliente?
- ¿Qué regiones, productos o vendedores concentran mayor actividad?
- ¿Qué oportunidades existen para mejorar ingresos, entregas y experiencia?

---

## 2. Alcance del proyecto

El análisis integra información de pedidos, productos, pagos, clientes, vendedores, reseñas y fechas.  
El modelo permite evaluar el negocio desde tres perspectivas principales:

1. **Comercial:** ingresos, pedidos, ticket promedio, categorías y evolución temporal.
2. **Operativa:** entregas, tiempos logísticos, pedidos tardíos y cancelaciones.
3. **Experiencia del cliente:** reseñas, calificación promedio y relación entre logística y satisfacción.

---

## 3. Modelo de datos

El proyecto utiliza un modelo analítico con tablas de hechos y dimensiones.

### Tablas de hechos

| Tabla | Descripción |
|---|---|
| `fact_orders` | Información principal de pedidos, estado y fechas logísticas |
| `fact_order_items` | Detalle de productos, precios, fletes y vendedores |
| `fact_payments` | Información de pagos y valor pagado |
| `fact_reviews` | Calificaciones y reseñas de los pedidos |

### Tablas de dimensión

| Tabla | Descripción |
|---|---|
| `dim_dates` | Calendario para análisis temporal |
| `dim_customers` | Información de clientes y ubicación |
| `dim_products` | Información de productos y categorías |
| `dim_sellers` | Información de vendedores y ubicación |

El uso de un modelo relacional permite construir medidas DAX reutilizables, segmentar por dimensiones de negocio y reducir errores de agregación.

---

## 4. KPIs principales

Los indicadores principales del dashboard son:

| KPI | Propósito |
|---|---|
| Total Orders | Medir volumen total de pedidos |
| Delivered Orders | Evaluar pedidos completados exitosamente |
| Gross Revenue | Medir ingreso bruto generado |
| Average Order Value | Evaluar valor promedio por pedido |
| Delivery Rate | Medir proporción de pedidos entregados |
| Late Delivery Rate | Identificar problemas logísticos |
| Average Delivery Days | Medir velocidad promedio de entrega |
| Average Review Score | Evaluar satisfacción del cliente |
| Negative Review Rate | Identificar riesgo de mala experiencia |

---

## 5. Principales insights

### 5.1 El desempeño comercial debe analizarse junto con la entrega

Un volumen alto de pedidos no necesariamente implica buen desempeño si una proporción relevante presenta cancelaciones, retrasos o bajas calificaciones. Por eso el dashboard no se limita a ingresos y pedidos, sino que cruza desempeño comercial con indicadores logísticos y de satisfacción.

**Implicación:** el negocio debe monitorear ingresos y experiencia de forma conjunta. Crecer en ventas sin controlar entregas puede deteriorar la percepción del cliente.

---

### 5.2 El ticket promedio permite identificar segmentos de mayor valor

La medida `Average Order Value` permite comparar el valor promedio de compra por región, categoría, cliente o periodo. Esta métrica ayuda a identificar dónde se concentran pedidos de mayor valor y dónde existe potencial de crecimiento.

**Implicación:** los segmentos con alto ticket promedio pueden priorizarse para campañas, retención o estrategias comerciales.

---

### 5.3 Los retrasos logísticos son un riesgo directo para la satisfacción

El análisis de `Late Delivery Rate` y `Average Review Score` permite evaluar si los pedidos entregados tarde tienden a recibir peores calificaciones. Esta relación es clave porque convierte un problema operativo en un problema de experiencia del cliente.

**Implicación:** reducir retrasos puede impactar positivamente la satisfacción y la reputación del marketplace.

---

### 5.4 Las reseñas negativas deben tratarse como señal temprana de riesgo

La calificación promedio es útil, pero puede ocultar problemas si solo se analiza como promedio general. Por eso se incluyen medidas como `Negative Review Rate` y `Positive Review Rate`.

**Implicación:** una región, vendedor o categoría con alta proporción de reseñas negativas debe revisarse aunque su volumen de ventas sea alto.

---

### 5.5 El análisis temporal permite detectar estacionalidad y cambios de tendencia

Las medidas de variación mensual, como `Revenue MoM %` y `Orders MoM %`, permiten identificar meses de crecimiento, caída o comportamiento atípico.

**Implicación:** estas variaciones ayudan a separar tendencias reales de movimientos puntuales y facilitan preguntas de negocio más profundas.

---

## 6. Hallazgos por dimensión de análisis

### 6.1 Análisis comercial

El dashboard permite identificar:

- Categorías con mayor contribución a ingresos.
- Productos con mayor volumen de venta.
- Evolución mensual de pedidos e ingresos.
- Ticket promedio por segmento.
- Concentración de ingresos por región o vendedor.

**Lectura de negocio:** no todos los pedidos tienen el mismo valor. El análisis debe priorizar tanto volumen como rentabilidad aproximada o valor promedio.

---

### 6.2 Análisis logístico

El dashboard permite evaluar:

- Tiempo promedio entre compra y entrega.
- Pedidos entregados tarde.
- Porcentaje de entregas a tiempo.
- Diferencias logísticas por estado, ciudad o vendedor.
- Relación entre flete, distancia aproximada y experiencia.

**Lectura de negocio:** los retrasos no son solo un problema operativo; también pueden afectar recompra, reseñas y confianza.

---

### 6.3 Análisis de satisfacción

El dashboard permite analizar:

- Calificación promedio.
- Proporción de reseñas positivas.
- Proporción de reseñas negativas.
- Diferencias de satisfacción por categoría, vendedor o ubicación.
- Posible relación entre retrasos y baja calificación.

**Lectura de negocio:** las reseñas funcionan como indicador de calidad percibida y deben analizarse junto con tiempos de entrega y estado del pedido.

---

## 7. Recomendaciones de negocio

### Recomendación 1: Priorizar categorías de alto valor y buen desempeño operativo

Las categorías con alto ingreso, buen ticket promedio y buenas reseñas deberían priorizarse en campañas comerciales.

**Acción sugerida:** crear una matriz de categorías cruzando ingresos, volumen, calificación promedio y tasa de retraso.

---

### Recomendación 2: Identificar vendedores con problemas recurrentes de entrega

Los vendedores con altos retrasos o baja calificación pueden afectar la experiencia general del marketplace.

**Acción sugerida:** monitorear vendedores por `Late Delivery Rate`, `Average Review Score` y volumen de pedidos.

---

### Recomendación 3: Usar reseñas negativas como alerta operativa

Una alta tasa de reseñas negativas puede anticipar problemas de logística, producto o atención.

**Acción sugerida:** revisar reseñas negativas por categoría, vendedor y región para detectar patrones.

---

### Recomendación 4: Separar crecimiento real de efectos estacionales

Los cambios mensuales en pedidos e ingresos deben interpretarse considerando calendario, campañas, promociones o comportamiento estacional.

**Acción sugerida:** complementar el dashboard con comparaciones mensuales y, si hay datos suficientes, variaciones interanuales.

---

### Recomendación 5: Revisar flete como componente de experiencia

El flete puede afectar la percepción de valor del cliente, especialmente si se combina con entregas lentas o productos de bajo precio.

**Acción sugerida:** analizar `Freight Share` por categoría y región para detectar segmentos donde el flete pesa demasiado sobre la compra.

---

## 8. Limitaciones del análisis

Este proyecto tiene algunas limitaciones importantes:

- El ingreso se calcula con base en los valores disponibles en las tablas de pagos y/o productos.
- Algunas métricas dependen de que las relaciones entre tablas estén correctamente configuradas.
- El análisis de satisfacción se basa en calificaciones numéricas; no incluye procesamiento de texto de reseñas.
- No se modela causalidad. Por ejemplo, una baja calificación puede coincidir con retrasos, pero no necesariamente ser causada solo por ellos.
- Si existen duplicados por la granularidad de pagos, productos o ítems, deben controlarse en Power Query o mediante el modelo.

---

## 9. Trabajo futuro

El proyecto puede fortalecerse con las siguientes extensiones:

- Incorporar análisis de texto sobre comentarios de reseñas.
- Crear segmentación de clientes por valor y frecuencia.
- Construir una página de análisis de vendedores.
- Agregar predicción simple de riesgo de retraso.
- Comparar desempeño por cohortes mensuales.
- Crear un tablero de alertas para vendedores, categorías o regiones críticas.
- Publicar una demo o video corto explicando el dashboard.

---

## 10. Conclusión

El dashboard permite evaluar el marketplace desde una perspectiva integral: ventas, operación logística y satisfacción del cliente. La principal fortaleza del análisis es que no se limita a mostrar gráficos, sino que conecta indicadores de negocio con posibles decisiones accionables.

Desde una perspectiva de portafolio, el proyecto demuestra competencias relevantes para un rol de Analista de Datos o BI Analyst Junior:

- Limpieza y transformación de datos.
- Modelado relacional.
- Creación de medidas DAX.
- Diseño de KPIs.
- Visualización ejecutiva.
- Interpretación de insights.
- Comunicación orientada a negocio.

Este enfoque convierte el dashboard en una pieza defendible para hoja de vida, entrevistas y GitHub.
