# 📊 Desempeño Comercial 2024–2025 — Andes Retail Group

🌐 **Idioma:** **Español** | [English](README.en.md)

![Power BI](https://img.shields.io/badge/Power_BI-Desktop-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Power Query](https://img.shields.io/badge/ETL-Power_Query-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Data Storytelling](https://img.shields.io/badge/Storytelling-Modelo_SCQA-1B365D?style=for-the-badge)
![Estado](https://img.shields.io/badge/Estado-Completado-0F766E?style=for-the-badge)

---

## 1. Resumen Ejecutivo (BLUF)

* **Veredicto operativo:** Entre 2024 y 2025, **Andes Retail Group** facturó **USD 5,53 millones** (`USD 5.531.994`) y generó **USD 1,94 millones** (`USD 1.941.749,33`) en ganancia bruta a través de **5.000 pedidos** (**3.821 clientes únicos** y **57.601 unidades vendidas**), conservando un margen bruto estable de **35,10 %**.
* **Problema central identificado:** En 2025 los ingresos totales retrocedieron **-6,80 %** (`-USD 194.774`), pasando de `USD 2,86 M` a `USD 2,67 M`. Esta contracción no responde a una pérdida de margen unitario, sino a una caída focalizada en pedidos de **Venta Alta** ($\ge$ USD 1.000: **-9,06 %**) dentro del segmento **Premium (-14,04 %)** durante la temporada de **Verano (-16,60 %)**, con mayor severidad en **Perú Centro (-18,93 %)**, la macrozona **Sur** y la categoría **Electrónica (-11,28 %)**.
* **Oportunidad inmediata:** Focalizar incentivos de compra cruzada y retención de ticket alto en clientes **Premium** durante el pico estacional de diciembre a febrero, replicar las prácticas operativas de las regiones **Norte** de Perú (`+2,04 %`) y Colombia (`+1,36 %`) en las plazas del **Sur**, y apalancar la expansión de **Hogar (+3,33 %)** y el segmento **Económico (+5,89 %)**.

---

## 2. Estructura y Datos

### Arquitectura del Repositorio

```text
├── assets/
│   ├── overview_ejecutivo.png                                    # Captura Vista 1: Overview Ejecutivo
│   └── analisis_detallado.png                                    # Captura Vista 2: Análisis Detallado
├── data/
│   └── Andes_Retail_Group_2024_2025.xlsx                         # Dataset transaccional (5.000 registros)
├── proyecto9_alexander_ortiz.pbix                                # Informe interactivo en Power BI Desktop
├── S10 Proyecto_VersionEstudiante_Desempeno_Comercial.ipynb      # Notebook de planificación y narrativa SCQA
└── README.md                                                     # Documentación ejecutiva del proyecto
```

### Fuente de Datos y Esquema Analítico

El modelo se sustenta en la tabla transaccional `Andes_Retail_Group_2024_2025` (**5.000 filas**, sin valores nulos ni duplicados de pedido, cobertura enero 2024 – diciembre 2025):

| Variable | Tipo | Origen | Descripción y Regla de Negocio |
| :--- | :--- | :--- | :--- |
| `ID_Pedido` / `ID_Cliente` | Texto | Original | Identificadores únicos de transacción (`5.000`) y cliente (`3.821`). |
| `Fecha_Pedido` | Fecha | Original | Marca temporal normalizada en configuración regional español (Latinoamérica). |
| `País` / `Región` | Texto | Original | Cobertura geográfica en Perú, Chile y Colombia (regiones `Norte`, `Centro`, `Sur`). |
| `Segmento_Cliente` | Texto | Original | Clasificación comercial de cartera: `Premium`, `Estándar` y `Económico`. |
| `Categoría_Producto` | Texto | Original | Líneas de negocio: `Deportes`, `Electrónica`, `Hogar` y `Ropa`. |
| `Estación` | Texto | Original | Temporada del hemisferio sur (`Verano`, `Otoño`, `Invierno`, `Primavera`). |
| `Ingresos` / `Costo` / `Precio_Unitario` | Decimal | Original | Variables monetarias en USD (`Unidades_Vendidas` en formato entero). |
| `Ganancia` | Decimal | **Power Query** | Columna personalizada de utilidad bruta por pedido (`[Ingresos] - [Costo]`). |
| `Nivel_Venta` | Texto | **Power Query** | Columna condicional de ticket: `Venta Alta` ($\ge$ USD 1.000) vs. `Venta Baja` ($<$ USD 1.000). |
| `Orden_Estacion` | Entero | **Power Query** | Índice cronológico (`Verano=1`, `Otoño=2`, `Invierno=3`, `Primavera=4`) para ordenamiento de ejes. |

### Reproducibilidad y Ejecución

* **Informe interactivo (`.pbix`):** Abrir `proyecto9_alexander_ortiz.pbix` en **Power BI Desktop** (versión 2024 o superior). Todos los filtros inician sin selección activa para visualizar el consolidado bienal.
* **Notebook de documentación (`.ipynb`):** Ejecutar o visualizar `S10 Proyecto_VersionEstudiante_Desempeno_Comercial.ipynb` en **Jupyter Notebook** o **Google Colab**.

---

## 3. Metodología

El proyecto se desarrolló bajo un enfoque de **Business Intelligence nativo** (sin fórmulas DAX), estructurado en cuatro fases:

1. **Auditoría y Perfilado ETL (Power Query):** Validación de calidad de datos mediante *Vista Perfil de Columna*, estandarización de tipos numéricos y fechas en español (Latinoamérica) y creación de columnas derivadas (`Ganancia`, `Nivel_Venta`, `Orden_Estacion`).
2. **Modelado Semántico y Ordenamiento:** Vinculación de `Estación` mediante *Ordenar por columna* (`Orden_Estacion`) y configuración de agregaciones nativas (`Suma`, `Recuento`, `Recuento distintivo`) con separadores de miles (`#,0`) y formato decimal uniforme.
3. **Arquitectura Visual de Dos Niveles (16:9):**
   * **Página 1 (`Overview Ejecutivo`):** Encabezado corporativo (`#1B365D`) con selector horizontal de `Año`, cuatro tarjetas KPI (`28 pt`), serie temporal mensual (`2024 vs. 2025`) con línea de promedio y comparativas por `País` y `Segmento_Cliente`.
   * **Página 2 (`Análisis Detallado`):** Barra superior de segmentadores sincronizados (`Fecha de Pedido`, `País`, `Nivel de Venta`), matriz jerárquica desplegable por `País` y `Región` con barras de datos condicionales en `Ingresos`, y gráficos de columnas agrupadas por `Estación` y `Categoría_Producto`.
4. **Comunicación Ejecutiva (SCQA):** Síntesis de hallazgos estructurada en *Situación, Complicación, Pregunta y Respuesta* para la toma de decisiones de stakeholders comerciales.

---

## 4. Hallazgos Clave

### Comparativa Consolidada 2024 vs. 2025

| Métrica | 2024 | 2025 | Acumulado Bienal | Variación YoY |
| :--- | :---: | :---: | :---: | :---: |
| **Ingresos Totales (USD)** | 2.863.384 | 2.668.610 | **5.531.994** | **-6,80 %** |
| **Ganancia Bruta (USD)** | 1.005.811,62 | 935.937,71 | **1.941.749,33** | **-6,95 %** |
| **Margen Bruto (%)** | 35,13 % | 35,07 % | **35,10 %** | **-0,06 pp** |
| **Total de Pedidos** | 2.550 | 2.450 | **5.000** | **-3,92 %** |
| **Unidades Vendidas** | 29.426 | 28.175 | **57.601** | **-4,25 %** |
| **Clientes Únicos** | — | — | **3.821** | — |

### Diagnóstico Analítico por Dimensión

* **Estacionalidad concentrada en Verano:** El **Verano** representa el **40,52 %** de la facturación bienal (`USD 2,24 M`), pero cayó **-16,60 %** en 2025 (`USD 1,22 M` a `USD 1,02 M`), con descensos críticos en **enero (-15,45 %)** y **diciembre (-17,97 %)**. En contraste, **Primavera (+6,28 %)** e **Invierno (+1,05 %)** mostraron resiliencia.
* **Erosión en el segmento Premium y pedidos de ticket alto:** `Premium` (`46,97 %` del ingreso) y `Estándar` (`44,05 %`) sostienen el **91,02 %** del negocio; sin embargo, **Premium cayó -14,04 %** en 2025 mientras **Económico creció +5,89 %**. En paralelo, los pedidos de **Venta Alta** ($\ge$ USD 1.000, `71,94 %` del ingreso) retrocedieron **-9,06 %**, frente a apenas **-0,77 %** en **Venta Baja**.
* **Asimetría geográfica (Norte vs. Centro/Sur):** **Perú** lidera el volumen total (`39,02 %`, `USD 2,16 M`), pero registró la mayor contracción nacional (**-10,36 %**), arrastrado por **Perú Centro (-18,93 %)** y toda la macrozona **Sur** (`Perú Sur -13,29 %`, `Colombia Sur -13,27 %`, `Chile Sur -10,14 %`). Por el contrario, **Perú Norte (+2,04 %)** y **Colombia Norte (+1,36 %)** expandieron su facturación.
* **Desempeño por línea de producto:** Retrocedieron **Electrónica (-11,28 %)**, **Ropa (-9,68 %)** y **Deportes (-8,73 %)**, mientras **Hogar** fue la única categoría con crecimiento interanual (**+3,33 %**).

### Vistas del Dashboard

![Overview Ejecutivo](assets/overview_ejecutivo.png)

![Análisis Detallado](assets/analisis_detallado.png)

---

## 5. Limitaciones Metodológicas

1. **Ausencia de medidas DAX dinámicas:** Por restricción metodológica del proyecto (uso exclusivo de herramientas nativas sin DAX), los cálculos de rentabilidad y clasificación de ticket se resolvieron como columnas calculadas en Power Query y agregaciones directas. Esto impide incorporar medidas de inteligencia de tiempo dinámicas (como variaciones `YoY %` automáticas ante selecciones parciales de fechas) dentro de las tarjetas KPI.
2. **Falta de variables comerciales externas en el dataset:** La base transaccional no incluye inversión en marketing, campañas promocionales, precios de la competencia, quiebres de inventario ni costos de adquisición de clientes (CAC). Por ello, el diagnóstico identifica *dónde* y *en qué magnitud* ocurre la contracción, pero no permite establecer causalidad operativa sin cruzar fuentes comerciales adicionales.
3. **Corte estático de datos:** El modelo opera sobre un archivo plano histórico (`2024–2025`) sin conexión directa a un data warehouse ni actualización incremental automatizada.
4. **Umbral fijo de segmentación de ticket (`Nivel_Venta`):** El corte en `USD 1.000` se aplica de manera uniforme a todos los países y categorías, sin ajustar por diferencias de ticket promedio entre líneas como `Electrónica` y `Ropa`.

---

## 6. Próximos Pasos Estratégicos

### Acciones de Negocio (Corto Plazo)
1. **Plan de choque para Verano y segmento Premium:** Diseñar paquetes de venta cruzada (*bundling*) y beneficios escalonados para pedidos $\ge$ USD 1.000 dirigidos a clientes **Premium** entre noviembre y febrero, buscando recuperar el volumen perdido en los meses pico.
2. **Intervención regional focalizada en Perú Centro y macrozona Sur:** Auditar surtido, disponibilidad de inventario y fuerza de ventas en **Perú Centro (-18,93 %)** y en las regiones **Sur** de los tres países, tomando como *benchmark* operativo las prácticas comerciales de **Perú Norte** y **Colombia Norte**.
3. **Rebalanceo del portafolio comercial:** Utilizar la tracción de **Hogar (+3,33 %)** y la temporada de **Primavera (+6,28 %)** como ancla promocional para reactivar la conversión en **Electrónica** y **Ropa**.

### Evolución Técnica del Producto Analítico (Mediano Plazo)
1. **Migración a modelo estrella con medidas DAX:** Incorporar una tabla calendario dedicada (`Dim_Calendario`) y medidas DAX de inteligencia de tiempo (`Ingresos YoY %`, `Margen Bruto %`, `Ticket Promedio`, `Acumulado YTD`).
2. **Integración de datos comerciales y de inventario:** Conectar el reporte a fuentes SQL/ERP para cruzar transacciones con niveles de stock y gasto promocional por región.
3. **Automatización de alertas ejecutivas:** Publicar el informe en **Power BI Service** con actualización programada y alertas automáticas cuando el ticket promedio de `Venta Alta` caiga por debajo del umbral mensual esperado.

---

## 👤 Autor

**Rafael Alexander Ortiz Montañez**  
*PhD en Pensamiento Complejo · Data Analyst & EdTech Specialist*  
GitHub: [@PhDAlexanderOrtiz](https://github.com/PhDAlexanderOrtiz)
