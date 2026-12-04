# Proyectos Mineros Metalíferos y de Litio en Argentina (SIACAM)

Análisis geográfico y limpieza de datos sobre la cartera de **235 proyectos mineros metalíferos y de litio** en Argentina, con visualización interactiva en mapa de símbolos (*Symbol map*) publicada en Datawrapper.

## 📊 Visualización publicada

* **Mapa interactivo de proyectos (Datawrapper — *Symbol map*):** [Ver mapa en Datawrapper](https://datawrapper.dwcdn.net/5ZcL8/1/)
* **Enfoque:** Ubicación georreferenciada (`lat` y `lon`) de cada proyecto sobre el territorio argentino, coloreada según su **mineral principal** (`Litio`, `Cobre`, `Oro/Plata`, `Otros minerales`) y enriquecida con información de **etapa** (`En producción` vs. `En exploración/construcción`), provincia, estado original del SIACAM y controlante principal al interactuar con cada punto.

## 🔍 Panorama del dataset procesado

* **Cobertura:** 235 proyectos con coordenadas geográficas válidas dentro de Argentina.
* **Clasificación por mineral principal (`mineral_principal`):**
  * **Oro/Plata:** 88 proyectos (incluye proyectos de oro y plata).
  * **Litio:** 66 proyectos.
  * **Cobre:** 39 proyectos.
  * **Otros minerales:** 42 proyectos (uranio, plomo, hierro, manganeso, cesio, estaño, entre otros).
* **Agrupación por etapa (`etapa`):**
  * **En producción:** 28 proyectos.
  * **En exploración/construcción:** 206 proyectos (reúne prospección, exploración inicial/avanzada, evaluaciones económicas, factibilidad, construcción y reingeniería).
  * **Cese de operaciones / Otros:** 1 proyecto.

## 🛠️ Procesamiento de datos en Python

El script en Python (`pandas`) toma la hoja `MetalIferos y litio` del archivo Excel original del SIACAM y normaliza los campos para facilitar su visualización y consulta:

1. **Limpieza de cadenas y coordenadas:** Eliminación de espacios sobrantes en nombres, minerales, estados, provincias y controlantes; conversión numérica de `LATITUD` y `LONGITUD` redondeada a 6 decimales.
2. **Normalización de mineral principal (`map_mineral`):** Agrupa los valores de `MINERAL PRINCIPAL` en cuatro categorías principales (`Litio`, `Cobre`, `Oro/Plata` y `Otros minerales`), conservando el valor original en `mineral_detalle`.
3. **Agrupación de etapas (`map_etapa`):** Condensa los estados detallados de `ESTADO` en categorías comparables (`En producción`, `En exploración/construcción` y `Cese de operaciones / Otros`), conservando la etiqueta original en `estado_siacam`.
4. **Exportación:** Genera `siacam_proyectos_mineros_datawrapper.csv` listo para cargar en Datawrapper.

## 📁 Estructura del repositorio

```text
├── Cartera-de-Proyectos-Mineros-Metaliferos-y-Litio-del-SIACAM.xlsx  # Fuente original en Excel
├── siacam_proyectos_mineros_datawrapper.csv                          # Dataset limpio y estructurado para Datawrapper
├── procesar_proyectos_mineros.ipynb                                  # Cuaderno de Python con la limpieza y exportación
└── README.md                                                         # Documentación del proyecto
```

## 📚 Fuente de datos

* **Fuente:** SIACAM — Secretaría de Minería (Ministerio de Economía de la Nación), *Cartera de Proyectos Mineros Metalíferos y de Litio*.
* **Portal oficial:** [Secretaría de Minería — Argentina.gob.ar](https://www.argentina.gob.ar/economia/energia-y-mineria/mineria)