# Valor de Viviendas en California — Challenge Técnico

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ClauBCh/Git/blob/main/regresion/viviendas-california/viviendas_california_challenge.ipynb)

## Descripción
Competencia tipo Kaggle: predecir el valor mediano de las viviendas de cada distrito censal de California a partir de variables geográficas, demográficas y de infraestructura. Se entrenaron y compararon al menos cinco modelos, incluido SVR.

## Dataset
- **Fuente:** California Housing (`housing.csv`), disponible en [Kaggle](https://www.kaggle.com/datasets/camnugent/california-housing-prices)
- ⚠️ El notebook lee el archivo desde Google Drive (`/content/drive/MyDrive/Colab Notebooks/housing.csv`). Para ejecutarlo, sube `housing.csv` a esa carpeta de tu Drive o cambia la ruta.

## Resultados (test)
| Modelo | R² | MAE | RMSE |
|---|---|---|---|
| ✅ LightGBM tuneado | **0.848** | **$29.616** | **$44.669** |
| LightGBM base | 0.838 | $30.761 | $46.081 |
| XGBoost | 0.824 | $31.253 | $48.026 |

**Hiperparámetros finales:** `learning_rate=0.1`, `max_depth=-1`, `n_estimators=200`, `num_leaves=31`

## Visualizaciones
| Distribución del valor de las viviendas | Importancia de variables (LightGBM) |
|---|---|
| ![](img/distribucion_target.png) | ![](img/importancia_variables.png) |

## Autora
**Claudia Barahona Chang** — Bootcamp Data Science & Machine Learning, Skillnest / SONDA (2026)
