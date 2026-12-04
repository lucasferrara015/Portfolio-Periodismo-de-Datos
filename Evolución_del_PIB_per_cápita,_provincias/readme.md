# Evolución del PIB per cápita por provincia en Argentina (1895–2023)

Análisis periodístico y visualización de datos sobre las asimetrías económicas regionales y la trayectoria histórica del Producto Bruto Interno (PBI) per cápita en las 24 jurisdicciones de Argentina, expresado en pesos constantes de 2004.

---

## 📊 Visualizaciones publicadas

1. **Comparativa territorial / provincial (2023) — Datawrapper**  
   * **Enlace:** [Ver gráfico interactivo en Datawrapper](https://datawrapper.dwcdn.net/JnLPA/1/)
   * **Enfoque:** Fotografía de la brecha estructural actual entre jurisdicciones, mostrando la distancia entre distritos de altos ingresos por habitante (CABA, Neuquén, Tierra del Fuego) y las provincias del norte argentino (NEA y NOA).

2. **Evolución histórica de provincias seleccionadas (1895–2023) — Flourish (*Line Chart*)**  
   * **Enlace:** [Ver gráfico interactivo en Flourish](https://public.flourish.studio/visualisation/31149784/)
   * **Enfoque:** Seguimiento de largo plazo para **Neuquén, CABA, Santa Fe, Córdoba, Buenos Aires y Mendoza**. Destaca el salto histórico de Neuquén, que pasó de ocupar el último puesto en 1895 (\$1.710,29) a ubicarse en el segundo lugar nacional en 2023 (\$33.454,53), multiplicando por 19,6 su nivel inicial.

3. **Carrera histórica de trayectorias (1895–2023) — Flourish (*Line Chart Race*)**  
   * **Enlace:** [Ver animación en Flourish](https://flourish-user-preview.com/31149899/eiLZlJ2ISr9CiIHNjbMylVEZG-8VBkwfB73a6fy7AyTNNItWxywwx8f5SlpBphC-/) *(Nota: enlace de vista previa; reemplazar por el enlace público definitivo al publicar desde Flourish).*
   * **Enfoque:** Visualización animada que permite reproducir cronológicamente los cambios de liderazgo y la convergencia o divergencia entre las jurisdicciones seleccionadas a lo largo de 128 años.

---

## 🔍 Principales hallazgos del análisis

* **El salto estructural de Neuquén:** En 1895 registraba el PBI per cápita más bajo del país (\$1.710,29). Tras la expansión hidrocarburífera y energética de la segunda mitad del siglo XX y el desarrollo reciente, alcanzó \$33.454,53 en 2023.
* **Asimetría territorial en 2023:** Mientras el promedio simple de las 24 jurisdicciones es de \$13.496,37, la mediana se ubica en \$10.154,61, reflejando el peso de unas pocas jurisdicciones en el extremo superior (**CABA**: \$38.759,01; **Neuquén**: \$33.454,53; **Tierra del Fuego**: \$29.940,92) frente al extremo inferior (**Misiones**: \$6.078,79; **Formosa**: \$6.130,68; **Tucumán**: \$6.627,69).
* **Divergencia histórica:** Provincias como **Mendoza** (\$5.156,46 en 1895) o **Santa Fe** (\$5.771,17 en 1895) partieron de niveles similares o superiores a **Buenos Aires** (\$4.413,34), pero mostraron un crecimiento acumulado mucho más moderado a lo largo del siglo XX y comienzos del XXI.

---

## 🛠️ Flujo de trabajo y procesamiento en Python

El procesamiento, limpieza y remodelación de datos se realizó en **Google Colab / Python** utilizando la librería `pandas`:

1. **Auditoría exploratoria (`provincia_pib_pc.csv`):**
   * Verificación de integridad sobre **696 registros** y **5 columnas** (`geocodigoFundar`, `geonombreFundar`, `region_pbg`, `anio`, `pib_pc`), comprobando ausencia de valores nulos o duplicados en las 24 jurisdicciones a lo largo de 29 cortes temporales.
2. **Generación de tabla en formato ancho (*wide format*) para Flourish *Line Chart* (`flourish_evolucion_pib_pc_provincias.csv`):**
   * Filtrado de las 6 provincias clave (`Neuquén`, `CABA`, `Santa Fe`, `Córdoba`, `Buenos Aires`, `Mendoza`).
   * Transformación mediante `.pivot(index="anio", columns="geonombreFundar", values="pib_pc")` y redondeo a 2 decimales, dejando `Año` como eje temporal (`Date/Time` en Flourish para respetar los intervalos reales previos a 2004).
3. **Transposición para Flourish *Line Chart Race* (`flourish_line_chart_race_provincias.csv`):**
   * Reestructuración inversa con `.pivot(index="geonombreFundar", columns="anio", values="pib_pc")`, ubicando las provincias como filas y los 29 cortes anuales como columnas, e incorporando la variable `Region` para habilitar la segmentación por color.

---

## 📁 Estructura del repositorio

```text
├── provincia_pib_pc.csv                         # Dataset original (696 filas, 1895–2023)
├── flourish_evolucion_pib_pc_provincias.csv     # Tabla wide (años en filas) para Line Chart
├── flourish_line_chart_race_provincias.csv      # Tabla transpuesta (provincias en filas) para Line Chart Race
├── analisis_pib_provincial.ipynb                # Cuaderno de Python con limpieza y exportación
└── README.md                                    # Documentación metodológica del proyecto
```

---

## 📚 Fuentes y notas metodológicas

* **Fuente de datos:** [Argendata (Fundar) — Biblioteca de datos](https://argendatafundar.github.io/biblioteca/), en base a Aráoz et al. (2020), CEPAL, Ministerio de Economía y Fundación Norte y Sur.
* **Unidad de medida:** Pesos constantes de 2004.
* **Frecuencia temporal:** La serie contiene **10 cortes históricos** entre 1895 y 2004 (1895, 1914, 1937, 1946, 1953, 1965, 1975, 1986, 1993 y 2004) y **frecuencia anual continua** desde 2004 hasta 2023 (20 puntos).