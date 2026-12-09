# Predicción de Precios de Vehículos Usados

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ClauBCh/Git/blob/main/regresion/vehiculos-usados/vehiculos_usados.ipynb)

## Descripción
Implementación y evaluación de modelos de regresión para predecir el precio de vehículos usados publicados en Craigslist, seleccionando el mejor modelo según sus métricas.

## Dataset
- **Fuente:** [Used Cars Dataset (Craigslist) — Kaggle](https://www.kaggle.com/datasets/austinreese/craigslist-carstrucks-data) (descarga automática con `kagglehub`; se usa una muestra de 50.000 filas)
- **Registros:** 43.119 tras limpieza · 12 variables

## Técnicas utilizadas
- EDA, filtrado de outliers extremos (precios y kilometraje imposibles)
- Comparación de modelos de regresión y optimización de hiperparámetros

## Resultados
- ✅ **Random Forest optimizado:** R² = 0.845 · RMSE = $5.847
- Variables más correlacionadas con el precio: `cylinders` (0.34), `year` (0.32), `odometer` (−0.19)

## Visualizaciones
| Precio real vs. predicho | Comparación de modelos |
|---|---|
| ![](img/real_vs_predicho.png) | ![](img/comparacion_modelos.png) |

## Autora
**Claudia Barahona Chang** — Bootcamp Data Science & Machine Learning, Skillnest / SONDA (2026)
