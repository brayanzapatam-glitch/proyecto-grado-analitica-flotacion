# Analítica de datos y aprendizaje automático para la predicción de la calidad del concentrado en un proceso minero industrial

Proyecto de grado de la Especialización en Analítica de Datos, Corporación Unificada Nacional de Educación Superior (CUN).

**Autores:** Brayan Estevan Zapata Mesa, Andrea Yizeth Vasquez Moreno y Oscar David Jiménez Ruiz
**Docente:** Andrés Felipe Solis Pino

## Objetivo

Evaluar el efecto de la dosificación de reactivos y de las variables operativas sobre la calidad del concentrado (porcentaje de sílice) en un proceso industrial de flotación, mediante analítica de datos y modelos de aprendizaje automático. Metodología: CRISP-DM.

## Datos

- **Conjunto:** Quality Prediction in a Mining Process (Magalhães Oliveira, 2017).
- **Fuente:** [Kaggle](https://www.kaggle.com/datasets/edumagalhaes/quality-prediction-in-a-mining-process) · réplica en [OpenML (ID 43311)](https://www.openml.org/d/43311).
- **Licencia:** CC0 1.0 Universal (dominio público). No contiene datos personales.

Los datos crudos no se guardan en el repositorio por su tamaño: el cuaderno 01 los descarga desde OpenML y guarda una copia con la fecha en `data/raw/`. El conjunto horario ya limpio (`data/processed/flotacion_horaria.csv`, 3.787 horas) sí está en el repositorio desde la versión v0.2, y es la entrada del cuaderno 02.

## Estructura

```
├── notebooks/
│   ├── 01_ETL_EDA_flotacion.ipynb     # Objetivo 1: adquisición, ficha, diccionario, ETL y EDA
│   └── 02_modelado.ipynb         # Objetivo 2: ingeniería de características, batería de modelos y Optuna
├── data/
│   ├── raw/                           # copia de los datos con fecha de descarga (no versionada)
│   └── processed/
│       └── flotacion_horaria.csv      # conjunto horario limpio (entrada del cuaderno 02)
├── results/
│   ├── tables/                        # variables creadas, resultados, hiperparámetros, ablación,
│   │                                  # metricas_por_particion.csv, predicciones_prueba.csv, bitácora
│   ├── figures/                       # figuras 11 a 18
│   ├── experiments.csv                # una fila por corrida (fecha, modelo, parámetros, semilla, métricas)
│   └── resumen_aca2.json              # cifras clave del objetivo 2
├── reports/                           # salidas del objetivo 1 (tablas, figuras y resumen)
├── requirements.txt
└── README.md
```

## Cómo reproducir

1. **Objetivo 1:** abrir `notebooks/01_ETL_EDA_flotacion.ipynb` en Google Colab y ejecutar todo (*Entorno de ejecución → Ejecutar todo*). Genera `data/processed/flotacion_horaria.csv`.
2. **Objetivo 2:** abrir `notebooks/02_modelado.ipynb` en Colab, elegir *GPU T4* (*Entorno de ejecución → Cambiar tipo de entorno*) y ejecutar todo. Lee el conjunto horario del repositorio (o lo reconstruye desde OpenML con el mismo ETL) y deja todas las salidas en `results/`. Tarda alrededor de una hora.

Protocolo del objetivo 2: prueba = 20 % final del periodo, separado antes de cualquier transformación; `TimeSeriesSplit` con 5 cortes y `gap` de 24 h (igual a la ventana máxima de rezagos); preprocesamiento dentro de un `Pipeline`; 20 pruebas de Optuna por modelo; métrica principal RMSE.

Semilla aleatoria fija: `42`.

## Versiones

| Versión | Fase | Contenido |
|---|---|---|
| v0.1 | Objetivo específico 1 | Adquisición, ficha, diccionario, ETL y EDA multivariado |
| v0.2 | Objetivo específico 2 | Ingeniería de características, batería de 14 modelos (línea base, clásicos, convencionales, ensambles y redes neuronales) con Optuna, ablación y robustez |
