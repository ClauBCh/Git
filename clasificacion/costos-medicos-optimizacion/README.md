# Clasificación de Costos Médicos y Optimización de Hiperparámetros

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ClauBCh/Git/blob/main/clasificacion/costos-medicos-optimizacion/costos_medicos_optimizacion.ipynb)

## Descripción
Pipeline de clasificación para predecir si una persona tendrá costos médicos **altos** (sobre la mediana), con foco en la limpieza de datos y en comparar GridSearchCV y RandomizedSearchCV.

## Dataset
- **Fuente:** [Medical Cost Personal Dataset — Kaggle](https://www.kaggle.com/datasets/mirichoi0218/insurance) (descarga automática con `kagglehub`)
- **Registros:** 1.337 (tras eliminar 1 duplicado)
- **Variables:** `age`, `bmi`, `children`, `sex`, `smoker`, `region`
- **Target:** `high_cost` = `charges` sobre la mediana ($9.386), clases balanceadas 50/50

## Técnicas utilizadas
- Pipeline con ColumnTransformer (SimpleImputer + StandardScaler / OneHotEncoder)
- Benchmark de 8 modelos
- GridSearchCV (Random Forest, Árbol de Decisión) y RandomizedSearchCV (Regresión Logística)

## Resultados
| Modelo | F1 benchmark | F1 optimizado |
|---|---|---|
| ✅ Random Forest | 0.944 | 0.944 (AUC 0.949) |
| Árbol de Decisión | 0.933 | 0.937 |
| Regresión Logística | 0.903 | 0.907 (AUC 0.953) |

En seguros médicos importa minimizar los falsos negativos; por eso la Regresión Logística (11 FN) es la alternativa más conservadora. La variable más importante es `age`, seguida de `smoker`.

## Visualizaciones
| Curvas ROC de los modelos optimizados | Importancia de variables (Random Forest) |
|---|---|
| ![](img/curva_roc.png) | ![](img/importancia_variables.png) |

## Autora
**Claudia Barahona Chang** — Bootcamp Data Science & Machine Learning, Skillnest / SONDA (2026)
