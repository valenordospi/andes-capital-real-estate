# 🏢 Estrategia Comercial Inmobiliaria – Andes Capital Real Estate

## 🎯 Objetivo
Construir un modelo analítico y un tablero interactivo en **Power BI** para evaluar el desempeño comercial, la evolución temporal (YTD y YoY), los canales y segmentos de venta, y la recurrencia de clientes por cohortes en una operación inmobiliaria[cite: 4].

## 🛠️ Herramientas y Metodología
* **Power BI Desktop & Power Query:** validación de tipos de datos, fechas y claves, y carga de tablas de hechos y dimensiones[cite: 4].
* **Modelado Dimensional (Esquema Estrella):** relación 1:* con filtro simple y activo desde `dim_clientes`, `dim_propiedades` y la tabla calendario `dim_fecha` hacia `hecho_ventas_propiedades`[cite: 4].
* **DAX e Inteligencia de Tiempo:** tabla calendario dinámica (`CALENDAR` y `ADDCOLUMNS`), medidas de ingresos, cantidad de ventas, ticket promedio, comisiones, participación porcentual (`CALCULATE` / `ALL`), acumulados YTD, crecimiento YoY y columnas calculadas de cohortes[cite: 4].

## 🔍 Análisis Realizado
1. **Preparación y Calendario:** estandarización de campos y creación de `dim_fecha` (`Año`, `Mes`, `Mes Numero`, `Año-Mes`) a partir del rango mínimo y máximo de fechas de venta[cite: 4].
2. **Modelo y Medidas DAX:** estructuración en esquema estrella y desarrollo de KPIs base, medidas de participación (%) y métricas de inteligencia de tiempo[cite: 4].
3. **Reporte en 3 Vistas:** diseño de **Resumen Ejecutivo**, **Análisis Comercial** (con formato condicional y análisis por tipo de propiedad y canal) y **Análisis de Cohortes** (matriz de mes de cohorte vs. mes de venta)[cite: 4, 5, 6, 7].

## 📈 Hallazgos Principales
* **Desempeño por tipo de propiedad:** **Casa** encabeza los ingresos acumulados frente a *Comercial* y *Departamento*, mientras que *Comercial* registra el ticket promedio más alto ($1.79M)[cite: 4, 7].
* **Peso por canal de venta:** El canal **Corredor** concentra la mayor proporción de las ventas (72.48%) frente al canal **Directo** (27.52%)[cite: 4, 7].
* **Recurrencia en cohortes:** La actividad se concentra principalmente en el mes de adquisición inicial de cada cohorte, con baja recompra en los meses posteriores[cite: 4, 5].

## 💡 Recomendaciones de Negocio
1. **Balancear estrategia por producto:** Capitalizar el volumen acumulado de **Casa** y aprovechar el ticket elevado de **Comercial** con propuestas a medida[cite: 4, 7].
2. **Optimizar canales y comisiones:** Evaluar incentivos y eficiencia de costos entre el canal **Corredor** y el canal **Directo** para cuidar el margen neto[cite: 4, 7].
3. **Impulsar seguimiento posventa y referidos:** Activar campañas de fidelización y referidos tras el cierre inicial para mejorar la recurrencia observada en la matriz de cohortes[cite: 4, 5].
