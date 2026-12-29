# Trabajo Final Integrador: Análisis de Siniestros Viales en CABA

* **Integrantes:** Barisoini, Roxana; Ortiz, Barbara; Spagnuolo, Sebastián
* **Curso / Cohorte:** Herramientas Básicas para Análisis de Datos (UTN)
* **Fuente de datos:** [Portal de Datos Abiertos de la Ciudad de Buenos Aires - Víctimas de Siniestros Viales (Hechos)](https://buenosaires.gob.ar)

## 1. Objetivo y Preguntas de Investigación
El presente trabajo analiza la siniestralidad vial en la Ciudad Autónoma de Buenos Aires (CABA) a partir de un dataset oficial compuesto por **65.818 registros y 21 variables**.
* **Pregunta principal:** ¿Cómo evolucionaron los siniestros viales en CABA según la franja horaria, el tipo de vía y los vehículos involucrados, y qué comunas concentran la mayor cantidad de hechos?
* **Subpregunta (KPI):** ¿Cuál es la proporción de siniestros según la gravedad de la lesión y qué modo de desplazamiento presenta la mayor cantidad de víctimas?

## 2. Estructura del Repositorio
* [`/data/raw/`](./data/raw/): Dataset original descargado de la fuente oficial.
* [`/notebooks/eda_siniestros.ipynb`](./notebooks/eda_siniestros.ipynb): Cuaderno de Python con la auditoría, limpieza de datos y análisis exploratorio visual.
* [`/dashboard/dashboard_siniestros.pbix`](./dashboard/dashboard_siniestros.pbix): Archivo editable de Power BI con el tablero interactivo.

## 3. Proceso de Limpieza y Principales Hallazgos
Durante el procesamiento en Python (`pandas`), se auditaron valores nulos, registros duplicados y valores atípicos. Se convirtieron las fechas y el total de víctimas a formatos numéricos y temporales válidos, se normalizaron las coordenadas geográficas y se estandarizaron las categorías de texto para evitar inconsistencias.

A partir del análisis exploratorio (`matplotlib` / `seaborn`) y el dashboard en Power BI, se destacan tres conclusiones clave:
1. **Evolución anual:** Se registra una fuerte caída de hechos en 2020 producto de las restricciones de movilidad, seguida por una tendencia creciente hasta alcanzar los niveles previos.
2. **Vulnerabilidad vial:** Los motociclistas representan el grupo con mayor cantidad de víctimas, seguidos por peatones y ciclistas.
3. **Concentración horaria y geográfica:** La mayor frecuencia de siniestros ocurre durante las horas pico laborales (franja diurna y vespertina) y se concentra en las comunas de mayor flujo vehicular (Comunas 1, 14 y 15).

![Vista previa del Dashboard](./dashboard/dashboard_preview.png)

