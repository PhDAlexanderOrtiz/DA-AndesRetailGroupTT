# 📊 Commercial Performance 2024–2025 — Andes Retail Group

🌐 **Language:** [Español](README.md) | **English**

![Power BI](https://img.shields.io/badge/Power_BI-Desktop-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Power Query](https://img.shields.io/badge/ETL-Power_Query-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Data Storytelling](https://img.shields.io/badge/Storytelling-SCQA_Framework-1B365D?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-0F766E?style=for-the-badge)

---

## 1. Executive Summary (BLUF)

* **Operational Verdict:** Between 2024 and 2025, **Andes Retail Group** generated **USD 5.53 million** (`USD 5,531,994`) in revenue and **USD 1.94 million** (`USD 1,941,749.33`) in gross profit across **5,000 orders** (**3,821 unique customers** and **57,601 units sold**), maintaining a stable gross margin of **35.10%**.
* **Core Problem Identified:** In 2025, total revenue declined by **-6.80%** (`-USD 194,774`), dropping from `USD 2.86M` to `USD 2.67M`. Rather than unit margin erosion, this contraction stems from a targeted drop in **High-Value Sales** (`Venta Alta` $\ge$ USD 1,000: **-9.06%**) within the **Premium segment (-14.04%)** during the **Summer season (-16.60%)**, hitting **Peru Central (-18.93%)**, the **South macro-region**, and the **Electronics category (-11.28%)** hardest.
* **Immediate Opportunity:** Deploy cross-selling incentives and high-ticket retention campaigns targeting **Premium** customers during the December–February peak season, replicate the operational practices of the **North** regions in Peru (`+2.04%`) and Colombia (`+1.36%`) across Southern territories, and capitalize on the growth momentum in **Home (`Hogar`: +3.33%)** and the **Economy segment (`Económico`: +5.89%)**.

---

## 2. Structure and Data

### Repository Architecture

```text
├── assets/
│   ├── overview_ejecutivo.png                                    # Screenshot View 1: Executive Overview
│   └── analisis_detallado.png                                    # Screenshot View 2: Detailed Analysis
├── data/
│   └── Andes_Retail_Group_2024_2025.xlsx                         # Transactional dataset (5,000 records)
├── proyecto9_alexander_ortiz.pbix                                # Interactive Power BI Desktop report
├── S10 Proyecto_VersionEstudiante_Desempeno_Comercial.ipynb      # Planning & SCQA storytelling notebook
├── README.md                                                     # Executive documentation (Spanish)
└── README.en.md                                                  # Executive documentation (English)
```

### Data Source and Analytical Schema

The data model is built on the transactional table `Andes_Retail_Group_2024_2025` (**5,000 rows**, zero null values or duplicate order IDs, covering January 2024 – December 2025):

| Field | Data Type | Source | Description & Business Rule |
| :--- | :--- | :--- | :--- |
| `ID_Pedido` / `ID_Cliente` | Text | Original | Unique identifiers for orders (`5,000`) and customers (`3,821`). |
| `Fecha_Pedido` | Date | Original | Order timestamp standardized under Spanish (Latin America) locale settings. |
| `País` / `Región` | Text | Original | Geographic coverage across Peru, Chile, and Colombia (`Norte`, `Centro`, `Sur` regions). |
| `Segmento_Cliente` | Text | Original | Customer portfolio tiers: `Premium`, `Estándar` (Standard), and `Económico` (Economy). |
| `Categoría_Producto` | Text | Original | Product lines: `Deportes` (Sports), `Electrónica` (Electronics), `Hogar` (Home), and `Ropa` (Apparel). |
| `Estación` | Text | Original | Southern Hemisphere seasons (`Verano`, `Otoño`, `Invierno`, `Primavera`). |
| `Ingresos` / `Costo` / `Precio_Unitario` | Decimal | Original | Monetary metrics in USD (`Unidades_Vendidas` formatted as whole numbers). |
| `Ganancia` | Decimal | **Power Query** | Custom column calculating order-level gross profit (`[Ingresos] - [Costo]`). |
| `Nivel_Venta` | Text | **Power Query** | Conditional ticket segmentation: `Venta Alta` ($\ge$ USD 1,000) vs. `Venta Baja` ($<$ USD 1,000). |
| `Orden_Estacion` | Integer | **Power Query** | Chronological index (`Verano=1`, `Otoño=2`, `Invierno=3`, `Primavera=4`) used via *Sort by Column*. |

### Reproducibility and Execution

* **Interactive Report (`.pbix`):** Open `proyecto9_alexander_ortiz.pbix` in **Power BI Desktop** (2024 release or newer). All slicers default to an unselected state to display the full two-year baseline upon opening.
* **Documentation Notebook (`.ipynb`):** View or run `S10 Proyecto_VersionEstudiante_Desempeno_Comercial.ipynb` in **Jupyter Notebook** or **Google Colab**.

---

## 3. Methodology

The solution was engineered using **100% native Business Intelligence tools** (no DAX formulas), structured across four stages:

1. **ETL Auditing and Profiling (Power Query):** Data quality validation using *Column Profile*, locale standardization for dates and numeric types, and feature engineering (`Ganancia`, `Nivel_Venta`, `Orden_Estacion`).
2. **Semantic Modeling and Custom Sorting:** Chronological sorting of `Estación` via *Sort by Column* (`Orden_Estacion`) and configuration of native aggregations (`Sum`, `Count`, `Distinct Count`) with thousand separators (`#,0`) and consistent decimal formatting.
3. **Two-Tier Visual Architecture (16:9):**
   * **Page 1 (`Overview Ejecutivo`):** Corporate navy header (`#1B365D`) with a horizontal `Year` slicer, four KPI cards (`28 pt`), a monthly revenue trend line (`2024 vs. 2025`) with a historical average line, and comparative breakdowns by `País` and `Segmento_Cliente`.
   * **Page 2 (`Análisis Detallado`):** Top synchronized slicer bar (`Fecha de Pedido`, `País`, `Nivel de Venta`), expandable hierarchical matrix by `País` and `Región` with conditional data bars on `Ingresos`, and clustered column charts by `Estación` and `Categoría_Producto`.
4. **Executive Storytelling (SCQA):** Findings synthesized under the *Situation, Complication, Question, Answer* framework to support commercial stakeholder decision-making.

---

## 4. Key Findings

### Consolidated Performance Comparison (2024 vs. 2025)

| Metric | 2024 | 2025 | Biennial Total | YoY Change |
| :--- | :---: | :---: | :---: | :---: |
| **Total Revenue (USD)** | 2,863,384 | 2,668,610 | **5,531,994** | **-6.80%** |
| **Gross Profit (USD)** | 1,005,811.62 | 935,937.71 | **1,941,749.33** | **-6.95%** |
| **Gross Margin (%)** | 35.13% | 35.07% | **35.10%** | **-0.06 pp** |
| **Total Orders** | 2,550 | 2,450 | **5,000** | **-3.92%** |
| **Units Sold** | 29,426 | 28,175 | **57,601** | **-4.25%** |
| **Unique Customers** | — | — | **3,821** | — |

### Analytical Diagnosis by Dimension

* **Seasonality Concentrated in Summer:** **Summer (`Verano`)** accounts for **40.52%** of biennial revenue (`USD 2.24M`), yet contracted by **-16.60%** in 2025 (`USD 1.22M` to `USD 1.02M`), driven by sharp drops in **January (-15.45%)** and **December (-17.97%)**. Conversely, **Spring (`Primavera`: +6.28%)** and **Winter (`Invierno`: +1.05%)** demonstrated positive resilience.
* **Erosion in Premium Segment and High-Ticket Orders:** `Premium` (`46.97%` of revenue) and `Estándar` (`44.05%`) generate **91.02%** of total sales; however, **Premium fell by -14.04%** in 2025 while **Económico grew by +5.89%**. Simultaneously, **High-Value Sales** (`Venta Alta` $\ge$ USD 1,000, representing `71.94%` of revenue) declined by **-9.06%**, compared to a minimal **-0.77%** shift in **Low-Value Sales** (`Venta Baja`).
* **Geographic Asymmetry (North vs. Central/South):** **Peru** leads total volume (`39.02%`, `USD 2.16M`) but experienced the steepest country-level contraction (**-10.36%**), dragged down by **Peru Central (-18.93%)** and the entire **South macro-region** (`Peru South -13.29%`, `Colombia South -13.27%`, `Chile South -10.14%`). In contrast, **Peru North (+2.04%)** and **Colombia North (+1.36%)** expanded their revenue.
* **Product Line Performance:** Declines occurred in **Electronics (-11.28%)**, **Apparel (-9.68%)**, and **Sports (-8.73%)**, whereas **Home (`Hogar`)** stood out as the sole growing category (**+3.33%** YoY).

### Dashboard Views

![Executive Overview](assets/overview_ejecutivo.png)

![Detailed Analysis](assets/analisis_detallado.png)

---

## 5. Methodological Limitations

1. **Absence of Dynamic DAX Measures:** By project design constraints (strictly native Power BI and Power Query features without DAX), profitability and ticket-tier logic were implemented as calculated columns and direct aggregations. Consequently, dynamic time-intelligence measures (such as automated `YoY %` KPI cards under custom date filtering) are not included.
2. **Lack of External Commercial Variables:** The transactional dataset excludes marketing spend, promotional campaigns, competitor pricing, stockouts, and customer acquisition cost (CAC). Thus, the analysis pinpoints *where* and *by how much* revenue contracted, without establishing operational causality across external commercial drivers.
3. **Static Data Snapshot:** The report operates on a flat historical extract (`2024–2025`) without a live data warehouse connection or automated incremental refresh.
4. **Fixed Ticket Segmentation Threshold (`Nivel_Venta`):** The `USD 1,000` cutoff is applied uniformly across all countries and product categories without adjusting for baseline price differences between lines such as `Electronics` and `Apparel`.

---

## 6. Strategic Next Steps

### Commercial Actions (Short Term)
1. **Summer & Premium Recovery Plan:** Launch product bundling and tiered volume incentives for orders $\ge$ USD 1,000 aimed at **Premium** customers between November and February to recapture peak-season demand.
2. **Targeted Regional Intervention in Peru Central & South:** Audit assortment availability, inventory levels, and sales execution in **Peru Central (-18.93%)** and across the **South** regions of all three countries, benchmarking operational best practices from **Peru North** and **Colombia North**.
3. **Commercial Portfolio Rebalancing:** Leverage momentum in **Home (+3.33%)** and the **Spring (+6.28%)** season as promotional anchors to stimulate cross-category conversion in **Electronics** and **Apparel**.

### Analytical Product Evolution (Medium Term)
1. **Star Schema Migration with DAX:** Introduce a dedicated calendar dimension (`Dim_Calendario`) and time-intelligence DAX measures (`Revenue YoY %`, `Gross Margin %`, `Average Order Value`, `YTD Revenue`).
2. **ERP & Inventory Data Integration:** Connect the semantic model to SQL/ERP data sources to cross-reference sales transactions with regional stock levels and promotional spend.
3. **Automated Executive Alerts:** Publish the dashboard to **Power BI Service** with scheduled refreshes and automated alerts whenever the average ticket for `Venta Alta` drops below monthly targets.

---

## 👤 Author

**Rafael Alexander Ortiz Montañez**  
*PhD in Complex Thought · Data Analyst & EdTech Specialist*  
GitHub: [@PhDAlexanderOrtiz](https://github.com/PhDAlexanderOrtiz)
