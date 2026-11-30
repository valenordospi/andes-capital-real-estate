# Estrategia Comercial de Andes Capital Real Estate


## 1. De qué trata el proyecto
Evaluación del desempeño comercial del sector inmobiliario para analizar ventas, propiedades, canales, segmentos de clientes, evolución temporal y recurrencia mediante cohortes, con el fin de apoyar decisiones estratégicas basadas en datos.

## 2. Mi contribución personal
* Realicé la validación y limpieza inicial de datos y construí la tabla calendario dinámica (`dim_fecha`) utilizando `CALENDAR` y `ADDCOLUMNS`.
* Estructuré el modelo de datos en esquema estrella conectando `hecho_ventas_propiedades` con las tablas dimensionales correspondientes.
* Creé medidas base (Ingreso Total, Cantidad de Ventas, Ticket Promedio, Comisión Total), medidas de participación (%) con modificación de contexto de filtro, inteligencia de tiempo (YTD y YoY) y columnas para el análisis de cohortes.
* Diseñé el reporte de 3 páginas (Overview Ejecutivo, Análisis Comercial y Análisis de Cohortes) y redacté el resumen ejecutivo con hallazgos y recomendaciones estratégicas.

## 3. Habilidades y herramientas utilizadas
* **Power BI y DAX:** `CALENDAR`, `ADDCOLUMNS`, `CALCULATE`, `ALL`, inteligencia de tiempo (YTD / YoY), formato condicional y tooltips dinámicos.
* **Modelado de datos:** esquema estrella, relaciones 1:* y preparación de cohortes por mes de primera compra vs. mes de venta.
* **Comunicación y análisis de negocio:** síntesis ejecutiva, métricas clave y recomendaciones comerciales.

## 4. Resultado y entregables
* **Dashboard ejecutivo en Power BI** estructurado en tres vistas y **resumen ejecutivo** con hallazgos clave, métricas y recomendaciones *(borrador en portafolio: pendiente subir capturas de las vistas al repositorio y aplicar mejoras sugeridas en revisión, como depurar duplicados únicamente por clave primaria en la tabla de hechos y completar dimensiones/participaciones)*.

## 5. Evidencia concreta
* **Notebook en este repositorio:** `S11 Estudiante_Proyecto_InmobiliarioGrupoAndes.ipynb`
* **Archivo del proyecto en Google Drive:** https://drive.google.com/file/d/1ACmZhyjJUvwud4wjOZSm0fw3neBeb7oh/view?usp=sharing
