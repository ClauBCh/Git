# Aprobación de Préstamos con LightGBM

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ClauBCh/Git/blob/main/clasificacion/prestamos-lightgbm/prestamos_lightgbm.ipynb)

## Descripción
Pipeline completo de clasificación para predecir si un solicitante será aprobado para un préstamo bancario a partir de sus características personales y financieras. El objetivo es apoyar la evaluación crediticia y reducir el riesgo de impago.

## Dataset
- **Fuente:** [Loan Prediction Dataset](https://github.com/shrikant-temburwar/Loan-Prediction-Dataset) (se descarga automáticamente desde la URL en el notebook)
- **Target:** `Loan_Status` (aprobado / rechazado)

## Técnicas utilizadas
- EDA, imputación y codificación de variables categóricas
- Benchmark de 7 modelos de clasificación
- LightGBM optimizado con GridSearchCV
- Interpretabilidad con SHAP

## Resultados (test)
| Métrica | LGBM base | LGBM tuneado |
|---|---|---|
| Accuracy | 81.3% | **85.4%** |
| F1_macro | 0.783 | **0.802** |
| ROC-AUC | 0.797 | **0.806** |

**Hiperparámetros finales:** `learning_rate=0.01`, `max_depth=3`, `n_estimators=100`, `num_leaves=15`

**Hallazgo clave:** `Credit_History` es la variable dominante según SHAP (0.42), muy por sobre `LoanAmount` e `ApplicantIncome` (0.10 cada una).

## Interpretabilidad con SHAP
| Importancia media (SHAP) | Impacto por observación |
|---|---|
| ![](img/shap_importancia.png) | ![](img/shap_beeswarm.png) |

## Autora
**Claudia Barahona Chang** — Bootcamp Data Science & Machine Learning, Skillnest / SONDA (2026)
