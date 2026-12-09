# Proyecto 1 — Análisis y Predicción de Rentabilidad en una Tienda de Retail

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ClauBCh/Git/blob/main/proyectos/proyecto-1-retail/notebooks/clasificacion_rentabilidad_arboles.ipynb)

## Descripción
Análisis exploratorio, preprocesamiento y benchmarking de modelos de machine learning para predecir si una venta en una tienda de retail será **rentable o no**, según descuento, categoría de producto, segmento de cliente y región. Incluye una presentación one-page con los resultados.

## Estructura
| Carpeta | Contenido |
|---|---|
| [`notebooks/`](notebooks) | `clasificacion_rentabilidad_arboles.ipynb` (proyecto final) y `parte_v_eda_avanzada.ipynb` (EDA y visualización avanzada) |
| [`data/`](data) | `superstore.csv` — [Superstore Dataset (Kaggle)](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final) |
| [`models/`](models) | `modelo_xgboost_retail.pkl` — modelo final entrenado |
| [`reports/`](reports) | Reporte de clasificación, matriz de correlación, curva ROC e importancia de variables |
| [`presentation/`](presentation) | Presentación de resultados (PDF) |

## Modelo final
- **Algoritmo:** XGBoost Classifier (mejor F1_macro entre 7 modelos)
- **Hiperparámetros:** `learning_rate=0.2`, `max_depth=7`, `n_estimators=100`

| Métrica | Valor |
|---|---|
| Accuracy | 94.4% |
| F1_macro | 0.917 |
| ROC-AUC | 0.99 |
| Recall clase "no rentable" | 82% |

**Variable clave:** `Discount` es el predictor más importante de la rentabilidad.

| Curva ROC | Matriz de confusión |
|---|---|
| ![Curva ROC](reports/curva_roc.png) | ![Matriz de confusión](img/matriz_confusion.png) |

## Cómo ejecutar
1. Abrir el notebook con el botón *Open in Colab*.
2. Ejecutar las celdas en orden; el dataset se descarga automáticamente desde Kaggle con `kagglehub`.
3. Para reutilizar el modelo: `joblib.load('models/modelo_xgboost_retail.pkl')`.

> La Parte V lee `ecommerce_products_killer.csv` desde Google Drive; sube el archivo a `MyDrive/Colab Notebooks/` o ajusta la ruta.

## Autora
**Claudia Barahona Chang** — Bootcamp Data Science & Machine Learning, Skillnest / SONDA (2026)
