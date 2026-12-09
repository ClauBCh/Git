# Predicción de Calidad del Vino Tinto

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ClauBCh/Git/blob/main/clasificacion/calidad-vino/calidad_vino.ipynb)

## Descripción
Proyecto de clasificación supervisada para predecir la calidad 
del vino tinto basándose en sus propiedades físico-químicas.
Se aplican técnicas de Machine Learning para clasificar vinos 
en una escala de calidad del 3 al 8.

## Dataset
- **Fuente:** [Wine Quality Dataset — Kaggle](https://www.kaggle.com/datasets/yasserh/wine-quality-dataset)
- **Registros:** 1.018 (tras limpieza)
- **Variables:** 11 propiedades físico-químicas
- **Target:** calidad (6 clases: 3, 4, 5, 6, 7, 8)

## Técnicas utilizadas
- Análisis exploratorio (EDA) con visualizaciones
- Detección de outliers con método IQR
- Pipeline con SimpleImputer + StandardScaler
- Clasificación: KNN, Decision Tree, Random Forest, Regresión Logística
- Optimización con GridSearchCV
- Evaluación con F1_macro, Accuracy, AUC, Matriz de Confusión

## Resultados
| Modelo | Accuracy | F1_macro |
|---|---|---|
| ✅ Regresión Logística | 0.598 | 0.304 |
| Random Forest | 0.588 | 0.280 |
| KNN | 0.515 | 0.276 |
| Árbol de Decisión | 0.441 | 0.224 |

**Modelo ganador:** Regresión Logística (AUC macro: 0.80)

## Variables más importantes
1. alcohol (26.9%)
2. sulfatos (14.9%)
3. dioxido_azufre_total (11.1%)
4. acidez_volatil (9.6%)

## Cómo ejecutar
1. Abrir [`calidad_vino.ipynb`](calidad_vino.ipynb) en Google Colab (botón de arriba)
2. Ejecutar todas las celdas en orden (Ctrl+F9)
3. El dataset se descarga automáticamente con kagglehub

## Visualizaciones
| Correlación con la calidad | Importancia de variables |
|---|---|
| ![](img/correlacion_calidad.png) | ![](img/importancia_variables.png) |

## Autora
**Claudia Barahona Chang**  
Bootcamp Data Science — SkillNest/SONDA  
Junio 2026
