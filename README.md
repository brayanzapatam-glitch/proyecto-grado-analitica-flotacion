# Analítica de datos y aprendizaje automático para la predicción de la calidad del concentrado en un proceso minero industrial

Proyecto de grado de la Especialización en Analítica de Datos, Corporación Unificada Nacional de Educación Superior (CUN).

**Autores:** Brayan Estevan Zapata Mesa, Andrea Yizeth Vasquez Moreno y Oscar David Jiménez Ruiz
**Docente:** Andrés Felipe Solis Pino

## De qué trata

En una planta de flotación inversa de hierro, el porcentaje de sílice del concentrado se conoce con al menos una hora de retraso, cuando llega el análisis de laboratorio. El proyecto evalúa si la dosis de amina y almidón y las variables de operación permiten anticipar ese valor, y cuánto pesa cada reactivo en la predicción. Se sigue CRISP-DM en tres etapas, una por objetivo específico y un cuaderno por etapa.

**Resultado principal.** El mejor modelo fue ARIMA(2,1,2): RMSE de prueba de 0,685 puntos de sílice frente a 0,740 de la persistencia (diferencia -0,055; IC 95 %: -0,079 a -0,032). La historia reciente de la sílice explica casi toda la predicción; los reactivos aportan muy poco, porque el operador ajusta la dosis según la calidad. La ficha del modelo está en [`models/model_card.md`](models/model_card.md).

## Datos

- **Conjunto:** Quality Prediction in a Mining Process (Magalhães Oliveira, 2017).
- **Fuente:** [Kaggle](https://www.kaggle.com/datasets/edumagalhaes/quality-prediction-in-a-mining-process) · réplica en [OpenML (ID 43311)](https://www.openml.org/d/43311). Descargado el 27 de octubre de 2026.
- **Licencia:** CC0 1.0 Universal (dominio público). No contiene datos personales.

Los datos crudos no se guardan en el repositorio por su tamaño: el cuaderno 01 los descarga de OpenML. El conjunto horario limpio (`data/processed/flotacion_horaria.csv`, 3.787 horas) es la entrada de los cuadernos 02 y 03.

## Estructura

```
├── notebooks/
│   ├── 01_ETL_EDA_flotacion.ipynb              # objetivo 1: adquisición, ETL y análisis exploratorio
│   ├── 02_modelado.ipynb                       # objetivo 2: variables, 14 modelos, Optuna, ablación y robustez
│   └── 03_evaluacion_interpretabilidad.ipynb   # objetivo 3: pruebas estadísticas, IC, ablación, SHAP y costo
├── data/processed/flotacion_horaria.csv        # conjunto horario limpio
├── results/
│   ├── tables/                                 # todas las tablas en CSV (incluye ablacion.csv y metricas_por_particion.csv)
│   ├── figures/                                # figuras de los objetivos 2 y 3
│   ├── experiments.csv                         # una fila por corrida: fecha, modelo, parámetros, semilla y métricas
│   ├── resumen_aca2.json, resumen_final.json   # cifras que se citan en el documento
│   └── versiones_aca2.json, versiones_final.json
├── models/model_card.md                        # ficha del modelo final
├── requirements.txt
└── README.md
```

## Cómo regenerar los resultados

Todo corre en Google Colab, en orden. Cada cuaderno se abre en Colab (*Archivo → Subir cuaderno*, o cambiando `github.com` por `colab.research.google.com/github` en la dirección del archivo) y se ejecuta con *Entorno de ejecución → Ejecutar todas*. La semilla es `42` en los tres.

| Paso | Cuaderno | Máquina de Colab | Tiempo aproximado | Qué produce |
|---|---|---|---|---|
| 1 | `01_ETL_EDA_flotacion.ipynb` | CPU | pocos minutos | `data/processed/flotacion_horaria.csv`, tablas y figuras del objetivo 1 |
| 2 | `02_modelado.ipynb` | GPU T4 (la usa la LSTM) | alrededor de 1 hora | `results/` del objetivo 2 (batería de modelos, Optuna, robustez) |
| 3 | `03_evaluacion_interpretabilidad.ipynb` | CPU | 2 minutos | `results/` del objetivo 3 y `models/model_card.md` |

El cuaderno 03 no vuelve a optimizar: lee la partición, las variables y los hiperparámetros del cuaderno 02 (versión v0.2) y comprueba al inicio que las predicciones coinciden con las guardadas.

**Protocolo.** Prueba = 20 % final del periodo, separada antes de cualquier transformación y con 24 h de purga; `TimeSeriesSplit` con 5 cortes y `gap` de 24 h; preprocesamiento dentro de un `Pipeline`; 20 pruebas de Optuna por modelo; métrica principal RMSE; línea base de persistencia.

### Entorno de cómputo

- Google Colab, Python 3.13.18 (cuaderno 03) y 3.13.16 (cuadernos 01 y 02).
- Cuaderno 03: scikit-learn 1.6.1, statsmodels 0.15.0, XGBoost 3.4.1, LightGBM 4.6.0, SHAP 0.54.1, SciPy 1.16.3, pandas 2.2.3, NumPy 2.4.6; máquina: 2 núcleos de CPU, 12.7 GB de RAM.
- Cuaderno 02: además, Optuna 5.1.0 y TensorFlow 2.21.0, con GPU T4.
- Versiones exactas en `results/versiones_aca2.json` y `results/versiones_final.json`; mínimos en `requirements.txt`.

### Tiempo de entrenamiento por modelo (segundos por pliegue, cuaderno 02)

| Modelo | Tiempo (s) |
|---|---|
| ARIMA | 2,50 |
| Lasso | 0,07 |
| Regresión lineal | 0,07 |
| SVR (kernel RBF) | 0,14 |
| Random Forest | 0,90 |
| Ridge | 0,11 |
| Árbol de decisión | 0,07 |
| LightGBM | 0,14 |
| XGBoost | 0,19 |
| Perceptrón multicapa (MLP) | 0,40 |
| KNN | 0,08 |
| Persistencia (línea base) | 0,01 |
| LSTM | 6,51 |
| Media de entrenamiento | 0,01 |

## De dónde sale cada tabla y figura del documento

| Tabla o figura del documento | Cuaderno | Archivo |
|---|---|---|
| Figura 1, Tablas 1 a 3 | Texto del documento (ruta metodológica, protocolo, cronograma y presupuesto) | — |
| Tablas 4 a 10, Figuras 2 a 10 | 01_ETL_EDA_flotacion.ipynb | Carpeta de resultados del objetivo 1 (enlace en la sección 11 del documento) |
| Tabla 11 | 02_modelado.ipynb | results/tables/tabla_regimen_por_mes.csv |
| Figura 11 | 02_modelado.ipynb | results/figures/fig12_reactivos_por_regimen.png |
| Tabla 12 | 02_modelado.ipynb | results/tables/tabla_reactivos_por_regimen.csv |
| Figura 12 | 02_modelado.ipynb | results/figures/fig13_deriva_mensual.png |
| Tabla 13 | 02_modelado.ipynb | results/tables/tabla_deriva_entrenamiento_vs_prueba.csv |
| Tabla 14 y Anexo D | 02_modelado.ipynb | results/tables/tabla_variables_creadas.csv |
| Figura 13 y Tabla 15 | 02_modelado.ipynb | results/figures/fig14_informacion_mutua.png, results/tables/tabla_seleccion_variables.csv |
| Figura 14 y Tabla 16 | 02_modelado.ipynb | results/figures/fig11_esquema_validacion.png, results/tables/tabla_particion.csv |
| Tablas 17 y 18 | 02_modelado.ipynb | results/tables/tabla_resultados_modelos_documento.csv, metricas_por_particion.csv |
| Figuras 15 y 16 | 02_modelado.ipynb | results/figures/fig15_comparacion_modelos.png, fig16_mejor_modelo.png |
| Figura 17 | 02_modelado.ipynb | results/figures/fig17_robustez_orden_modelos.png, results/tables/tabla_robustez*.csv |
| Tabla 19 y Figura 18 | 03_evaluacion_interpretabilidad.ipynb | results/tables/ablacion.csv, results/figures/fig21_ablacion.png |
| Tabla 20 y Figura 19 | 02_modelado.ipynb | results/tables/tabla_ablacion_grupos.csv, results/figures/fig18_ablacion_grupos.png |
| Tabla 21 y Figura 20 | 03_evaluacion_interpretabilidad.ipynb | results/tables/tabla_friedman_nemenyi.csv, tabla_wilcoxon_holm.csv, tabla_nemenyi_pares.csv, results/figures/fig19_diferencia_critica.png |
| Tabla 22 y Figura 21 | 03_evaluacion_interpretabilidad.ipynb | results/tables/tabla_intervalos_confianza.csv, tabla_diebold_mariano.csv, results/figures/fig20_intervalos_confianza.png |
| Tabla 23 | 03_evaluacion_interpretabilidad.ipynb | results/tables/tabla_arima_coeficientes.csv |
| Tabla 24 y Figuras 22 a 24 | 03_evaluacion_interpretabilidad.ipynb | results/tables/tabla_shap_lasso.csv, tabla_shap_casos.csv, results/figures/fig22 a fig24 |
| Tabla 25 y Figura 25 | 03_evaluacion_interpretabilidad.ipynb | results/tables/tabla_reactivos_lineal_vs_no_lineal.csv, tabla_shap_grupos_no_lineales.csv, tabla_shap_interacciones*.csv, results/figures/fig25_shap_no_lineales_reactivos.png |
| Figura 26 | 03_evaluacion_interpretabilidad.ipynb | results/tables/tabla_shap_vs_permutacion.csv, tabla_concordancia_shap_permutacion.csv, results/figures/fig26_shap_vs_permutacion.png |
| Tabla 26 | 02_modelado.ipynb | results/tables/tabla_lectura_operativa.csv |
| Figura 27 | 03_evaluacion_interpretabilidad.ipynb | results/tables/tabla_errores_por_grupo.csv, results/figures/fig27_errores_por_grupo.png |
| Tabla 27 y Figura 28 | 03_evaluacion_interpretabilidad.ipynb | results/tables/tabla_costo_error.csv, tabla_costo_por_umbral_validacion.csv, tabla_sensibilidad_costo.csv, results/figures/fig28_costo_error.png |
| Anexo A (filas de los objetivos 2 y 3) | 02 y 03 | results/tables/bitacora_aca2.csv, results/tables/bitacora_final.csv |
| Anexo E | 02_modelado.ipynb | results/tables/tabla_hiperparametros.csv, optuna_pruebas.csv |

## Versiones

| Versión | Fase | Contenido |
|---|---|---|
| v0.1 | Objetivo específico 1 | Adquisición, ficha, diccionario, ETL y análisis exploratorio |
| v0.2 | Objetivo específico 2 | Ingeniería de características, 14 modelos con Optuna, ablación y robustez |
| v1.0 | Objetivo específico 3 y versión final | Friedman, Nemenyi, Wilcoxon-Holm, Diebold-Mariano, IC por bootstrap por bloques, tabla de ablación, SHAP, importancia por permutación, costo del error y ficha del modelo |
