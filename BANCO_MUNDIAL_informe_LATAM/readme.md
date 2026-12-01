# Pobreza y dinámica económica en Latinoamérica y el Caribe (2020–2025)

Pieza de periodismo de datos y análisis socioeconómico construida a partir de indicadores oficiales del **Banco Mundial (WDI)** para la región de Latinoamérica y el Caribe (`LCN`). El proyecto recorre todo el ciclo de producción periodística basada en datos: extracción automatizada mediante API, transformación y consolidación de bases, consultas analíticas en SQL, visualización en Python y redacción de hallazgos verificables.

---

## Hallazgo principal (corte 2025)

Entre los **8 países de la región con dato de pobreza nacional disponible para 2025** en la base consolidada, la evolución interanual muestra trayectorias marcadas por contrastes:

* **Argentina (`-9,9 pp`, de `38,1%` a `28,2%`):** Encabeza la caída interanual de pobreza nacional en 2025 dentro del grupo analizado.
* **Ecuador (`-6,6 pp`, de `28,0%` a `21,4%`) y Paraguay (`-4,1 pp`, de `20,1%` a `16,0%`):** Completan el podio de mayores reducciones en el año.
* **Bolivia (`+6,6 pp`, de `38,1%` a `44,7%`):** Es el único país de este corte donde la pobreza nacional subió en 2025.

---

## Pipeline de datos y estructuración

1. **Extracción desde la API del Banco Mundial (`wbgapi`):**
   Se consultaron los países miembros de la región `LCN` (42 países y territorios) con ventana `mrv=5` y etiquetas legibles (`labels=True`), exportando 7 archivos CSV individuales:
   * `pib_latinoamerica_banco_mundial.csv` (`NY.GDP.MKTP.CD` — PIB en USD corrientes)
   * `pib_per_capita_latinoamerica.csv` (`NY.GDP.PCAP.CD` — PIB per cápita en USD corrientes)
   * `inflacion_latinoamerica_banco_mundial.csv` (`FP.CPI.TOTL.ZG` — Inflación anual, IPC %)
   * `desocupacion_latinoamerica_banco_mundial.csv` (`SL.UEM.TOTL.ZS` — Desocupación %)
   * `educacion_pib_latinoamerica.csv` (`SE.XPD.TOTL.GD.ZS` — Gasto público en educación como % del PIB)
   * `pobreza_latinoamerica_banco_mundial.csv` (`SI.POV.DDAY` — Pobreza extrema internacional)
   * `pobreza_nacional_latinoamerica.csv` (`SI.POV.NAHC` — Pobreza nacional %)

2. **Transformación y consolidación (`pandas`):**
   * Cada tabla se convirtió de **formato ancho** (`YR2020`–`YR2025` como columnas) a **formato largo** (`Anio` y columna específica del indicador) mediante `melt()`.
   * Se estandarizaron las claves (`Codigo_Pais`, `Pais`, `Anio`) y se unieron los 7 conjuntos mediante `merge(..., how='outer')` para generar **`base_maestra_latam_2020_2025.csv`** (252 filas × 10 columnas).

---

## Consulta SQL y depuración de nulos

Para calcular la variación interanual de la pobreza nacional en puntos porcentuales (`pp`) y cruzarla con variables macroeconómicas, se cargó la base maestra en SQLite y se aplicó una Expresión Común de Tabla (`CTE`) con función de ventana `LAG()`:

```sql
WITH evolucion_pobreza AS (
    SELECT
        Pais,
        Anio,
        Pobreza_Nacional_Pct,
        Inflacion_Anual_Pct,
        Desocupacion_Pct,
        LAG(Pobreza_Nacional_Pct) OVER (PARTITION BY Pais ORDER BY Anio) AS Pobreza_Anio_Anterior
    FROM indicadores_latam
    WHERE Pobreza_Nacional_Pct IS NOT NULL
)
SELECT
    Pais,
    Anio,
    Pobreza_Nacional_Pct AS Pobreza_Actual,
    ROUND(Pobreza_Nacional_Pct - Pobreza_Anio_Anterior, 2) AS Variacion_Pobreza_PP,
    ROUND(Inflacion_Anual_Pct, 2) AS Inflacion_Pct,
    ROUND(Desocupacion_Pct, 2) AS Desocupacion_Pct
FROM evolucion_pobreza
WHERE Anio IN (2024, 2025)
  AND Pobreza_Anio_Anterior IS NOT NULL
ORDER BY Variacion_Pobreza_PP ASC;
```

* **Criterio de nulos:** Se filtran los registros sin valor previo (`Pobreza_Anio_Anterior IS NOT NULL`) para evitar variaciones interanuales indefinidas, y se depuran valores faltantes según las variables específicas de cada consulta o gráfico sin descartar filas válidas de otros indicadores.

---

## Visualización y metodología

* **Gráfico principal (`pobreza_2025_con_argentina.png`):** Gráfico de barras horizontales divergentes generado con `matplotlib` que ordena los países según la variación interanual en puntos porcentuales (`pp`) respecto a 2024, mostrando además el nivel porcentual alcanzado en 2025.
* **Salvedades metodológicas:**
  * La pobreza nacional (`SI.POV.NAHC`) refleja definiciones y encuestas de hogares de cada país reportadas al Banco Mundial, por lo que no todos los territorios de `LCN` tienen cobertura anual homogénea ni disponibilidad inmediata para 2025.
  * El corte de variación 2025 incluye los 8 países con dato de pobreza nacional en 2025 y registro previo comparable (`Argentina`, `Ecuador`, `Paraguay`, `Costa Rica`, `Honduras`, `Perú`, `República Dominicana` y `Bolivia`).

---
## Gráfico principal

Gráfico de barras horizontales divergentes generado con `matplotlib` que ordena los países según la variación interanual en puntos porcentuales (`pp`) respecto a 2024, mostrando además el nivel porcentual alcanzado en 2025.

![Pobreza en América Latina 2025](pobreza_2025_con_argentina.png)


