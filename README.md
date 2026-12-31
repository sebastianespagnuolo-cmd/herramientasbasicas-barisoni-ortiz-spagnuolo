# Trabajo Final Integrador: Siniestros Viales en CABA

* **Integrantes:** Barisoini, Roxana; Ortiz, Barbara; Spagnuolo, Sebastián
* **Curso:** Herramientas Básicas para Análisis de Datos (UTN)
* **Fuente:** [Datos Abiertos GCBA](https://buenosaires.gob.ar)

## 1. Objetivo y Preguntas
Este proyecto estudia los hechos viales en CABA sobre una base oficial de **65.818 filas y 21 variables**.
* **Pregunta principal:** ¿Cómo variaron los siniestros según hora, tipo de vía y vehículos, y qué comunas concentran más casos?
* **Subpregunta (KPI):** ¿Cuál es la distribución por gravedad de lesión y qué modo de traslado acumula más víctimas?

## 2. Estructura del Repositorio
* [`/data/raw/`](./data/raw/): Base cruda original (`siniestros_viales_hechos.csv`).
* [`/data/processed/`](./data/processed/): Base depurada para visualización (`siniestros_limpio.csv`).
* [`/notebooks/`](./notebooks/): Código en Python con auditoría, limpieza justificada y gráficos (`eda_siniestros.ipynb`).
* [`/dashboard/`](./dashboard/): Tablero interactivo en Power BI (`dashboard_siniestros.pbix`).

## 3. Limpieza y Hallazgos Clave
En Python (`pandas`) se filtraron **3.276 registros** (4,98%) por fechas inválidas (`NaT`) o sin víctimas válidas (`<= 0`), quedando **62.542 registros** limpios con coordenadas y categorías normalizadas.

Del análisis visual y el tablero surgen tres puntos principales:
1. **Tendencia anual:** Caída marcada en 2020 por menor circulación, con recuperación progresiva en los años siguientes.
2. **Grupos más afectados:** Los motociclistas lideran el total de víctimas, seguidos por peatones y ciclistas.
3. **Picos horarios y zonas:** La mayor siniestralidad se da en horarios laborales (tarde) y en las Comunas 1, 14 y 15.

## 4. Limitaciones y Próximos Pasos
* **Limitaciones:** La base solo incluye hechos con heridos o fallecidos y contiene valores `SIN DATO` en algunas variables.
* **Próximos pasos:** Incorporar datos de flujo vehicular por comuna, red de ciclovías y clima para estimar tasas de riesgo.

![Vista previa del Dashboard](./dashboard/Grafico.png)
