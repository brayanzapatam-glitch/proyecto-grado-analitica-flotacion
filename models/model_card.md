# Ficha del modelo final

Proyecto: *Analítica de datos y aprendizaje automático para la predicción de la calidad del concentrado en un proceso minero industrial*.
Autores: Brayan Estevan Zapata Mesa, Andrea Yizeth Vasquez Moreno y Oscar David Jiménez Ruiz. Especialización en Analítica de Datos (CUN).
Fecha de esta ficha: 2026-12-10.

## Modelo

- **Modelo recomendado para pronosticar:** ARIMA de orden (2, 1, 2), ajustado con `SARIMAX` de statsmodels. Pronostica el % de sílice de la hora siguiente a partir de la serie horaria de sílice. Cuando falta un análisis, el filtro de Kalman lo maneja sin interrumpir la serie.
- **Modelo para interpretar el proceso:** Lasso (α = 0.05597, 56 variables tras la selección por información mutua, 6 con coeficiente distinto de cero), dentro de un `Pipeline` con recorte IQR, imputación por mediana y escalado estándar.
- **Línea base:** persistencia (la sílice de la hora anterior).

## Datos

Conjunto público *Quality Prediction in a Mining Process* (Kaggle; réplica en OpenML, ID 43311), licencia CC0 1.0. Planta de flotación inversa de mineral de hierro, de marzo a septiembre de 2017. Tras el ETL quedan 3,787 horas; se modelan 3,701. Entrenamiento: 2,939 horas; prueba: las 741 horas finales (desde el 06/08/2017), separadas antes de cualquier transformación y con 24 h de purga.

## Uso previsto

Apoyo a la decisión de la sala de control: anticipar, una hora antes de que llegue el análisis de laboratorio, si la sílice del concentrado va a superar 3.68 % (percentil 90 del entrenamiento) y avisar para corregir la dosificación de reactivos. **No es un sistema de control automático**: no debe mover la dosificación por sí solo.

## Métricas (conjunto de prueba, IC 95 % por bootstrap por bloques de 24 h)

| Modelo | RMSE validación (IC 95 %) | RMSE prueba (IC 95 %) | MAE prueba |
|---|---|---|---|
| ARIMA | 0.694 (0.605 a 0.783) | 0.685 (0.610 a 0.773) | 0.471 |
| Lasso | 0.707 (0.601 a 0.812) | 0.691 (0.616 a 0.776) | 0.484 |
| Persistencia | 0.765 (0.672 a 0.857) | 0.740 (0.653 a 0.838) | 0.468 |

- Diferencia de RMSE de ARIMA frente a la persistencia en la prueba: -0.055 (IC 95 %: -0.079 a -0.032). Prueba de Diebold-Mariano: DM = -3.62, p = 0.000319.
- Friedman sobre los 5 pliegues: χ²(13) = 46.94, p = 9.88e-06; diferencia crítica de Nemenyi = 8.87 puestos.
- Con el umbral de alarma elegido en validación (3.38 %), ARIMA detecta 35 de 71 horas de sílice alta en la prueba, con 23 falsas alarmas.

## Entorno de cómputo

Google Colab (2 núcleos de CPU, 12.7 GB de RAM); Python 3.13.18; versiones de las librerías en `requirements.txt` y `results/versiones_final.json`. Tiempo de entrenamiento por pliegue: ARIMA 2.50 s; Lasso 0.07 s (cuaderno 02, con GPU T4).

## Límites

- La mejora sobre la persistencia es pequeña (7.5 % en RMSE) y el MAE de los dos modelos es casi igual (0.471 y 0.468).
- En las horas de sílice alta (más de 3.68 %), ARIMA subestima la sílice en 1.16 puntos en promedio (RMSE 1.46, frente a 1.41 de la persistencia): anticipa la tendencia, pero no la magnitud de los picos.
- El modelo depende de que el análisis de laboratorio de la hora anterior esté disponible. Si falta durante varias horas, el pronóstico tiende a la media y pierde utilidad.
- El periodo de prueba tiene mucho más flujo reducido que el entrenamiento (PSI del flujo de pulpa = 4.1). RMSE de ARIMA en la prueba: 0.687 con flujo reducido y 0.681 con flujo normal (sección 7 del cuaderno 03).
- Los datos son de una sola planta y de 2017. Antes de usar el modelo en otra planta hay que reentrenarlo y volver a validarlo.
- Con acceso a las 79 variables, XGBoost cambió su RMSE de validación en -0.2 % (0.731 a 0.729) y los reactivos explicaron solo el 2.1 % de su |SHAP|; ningún modelo con reactivos superó a ARIMA. Esto **no** prueba que los reactivos no influyan en la sílice: solo que su efecto no se separa del de la memoria de la calidad a escala horaria con estos datos, en los que el operador ajusta la dosis en respuesta a la calidad.
- El costo del error usa supuestos (diferenciales de mercado, producción de referencia de 100 t/h, fracción evitada y costo de la falsa alarma) y debe recalcularse con los datos de la planta.
