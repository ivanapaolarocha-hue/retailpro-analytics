# 📊 RetailPro — Análisis de Ventas y Rentabilidad (2025–2026)

Proyecto integral de **Data Analytics** enfocado en la limpieza de datos (ETL), modelado estrella, consultas SQL optimizadas y visualización ejecutiva en **Power BI Desktop** sobre un dataset comercial de **4.819 operaciones**.

---

## 🎯 Objetivos del Proyecto
* **Saneamiento de Datos (ETL):** Deduplicación de registros, estandarización de tipos de datos y validación de integridad referencial.
* **Modelado Dimensional:** Implementación de un esquema en estrella (*Star Schema*) con relaciones `1:*` y una tabla calendario dedicada (`Calendario`).
* **Cálculo de KPIs (DAX):** Creación de una tabla centralizada de medidas (`_Medidas`) para monitorear ingresos, rentabilidad bruta, volumen operativo y ticket promedio.
* **Inteligencia de Negocios:** Diseño de un tablero ejecutivo interactivo para identificar estacionalidad, canales más rentables y desempeño por categoría y zona geográfica.

---

## 📈 Indicadores Clave (KPIs Globales)
| Indicador | Valor Global | Fórmula / Descripción |
| :--- | :---: | :--- |
| **Ingresos Totales** | **$2,12 mill.** | Facturación bruta acumulada del período 2025–2026. |
| **Margen Bruto $** | **$620,41 mil** | Ganancia neta de costos directos (`Ingresos Totales - Costo Total`). |
| **Margen Bruto %** | **29,20 %** | Rentabilidad porcentual sobre ventas (`DIVIDE([Margen Bruto $], [Ingresos Totales])`). |
| **Total Operaciones** | **4.819** | Cantidad total de transacciones válidas procesadas (`COUNTROWS(tblVentas)`). |
| **Ticket Promedio** | **$440,88** | Facturación media por operación (`DIVIDE([Ingresos Totales], [Total Operaciones])`). |

---

## 💡 Principales Hallazgos e Insights
* **Estacionalidad y Ticket Promedio:** Se observa un pico pronunciado de facturación y ticket promedio hacia el cierre de año (**noviembre–diciembre 2025**), seguido de una contracción en el valor del ticket promedio entre **julio y septiembre de 2026**.
* **Desempeño por Canal y Segmento:** Los canales **Online** y **Tienda** concentran el mayor volumen de ingresos, impulsados principalmente por el segmento **Minorista**, mientras que el canal **Corporativo** presenta mayor especialización.
* **Rentabilidad por Categoría y Zona:** Las categorías **Accesorios** (~38,99%) y **Almacenamiento** (~31,24%) lideran el margen bruto porcentual en todas las regiones, destacando la zona **Patagonia Sur** y **NEA**.
* **Pareto de Productos:** *Notebook Gamer 15* y *Workstation X* encabezan el ranking de facturación total.

---

## 🛠️ Herramientas y Tecnologías Utilizadas
* **Power BI Desktop:** Power Query (M), Modelado Estrella, DAX y diseño de reportes ejecutivos.
* **SQL (SQL Server):** Consultas analíticas, agregaciones, `JOIN` y expresiones de tabla común (`CTE`).
* **GitHub:** Control de versiones y documentación técnica.

---

## 📂 Estructura del Repositorio
* `RetailPro_Dashboard.pbix`: Archivo editable del tablero interactivo en Power BI Desktop.
* `RetailPro_Dataset.xlsx`: Base de datos fuente del proyecto.
* `dashboard_general.png`: Captura de pantalla de la vista ejecutiva del dashboard.
* `README.md`: Documentación técnica y resumen de hallazgos.

---

## 🖥️ Vista Previa del Dashboard

![Dashboard RetailPro](dashboard_general.png)
