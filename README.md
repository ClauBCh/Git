# 📊 Portafolio de Ciencia de Datos — Claudia Barahona Chang

Proyectos de análisis de datos y machine learning desarrollados en el **Bootcamp de Data Science & Machine Learning (Skillnest / SONDA, 2026)**.
Incluye análisis exploratorio, clasificación, regresión y optimización de hiperparámetros con Python y scikit-learn, más un proyecto con datos electorales chilenos del SERVEL.

Soy publicista con más de 20 años de experiencia en comunicación estratégica y fundadora de [C&C Comunicaciones Estratégicas](https://cycomunicaciones.com), donde integro la ciencia de datos bajo el enfoque **"Comunicación basada en datos"**.

🌐 **Sitio de ciencia de datos:** [claubch.github.io/Git](https://claubch.github.io/Git/) · **Portafolio completo (sitios web, diseño, UX/UI):** [claubch.github.io/portafolio](https://claubch.github.io/portafolio/)

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-189FDD)
![LightGBM](https://img.shields.io/badge/LightGBM-9ACD32)
![Google Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?logo=googlecolab&logoColor=white)

---

## ⭐ Proyectos destacados

| Proyecto | Problema | Modelo final | Resultado | Notebook |
|---|---|---|---|---|
| [**Proyecto 1 — Rentabilidad en retail**](proyectos/proyecto-1-retail) | Clasificación binaria: ¿la venta será rentable? (Superstore) | XGBoost | F1_macro 0.917 · ROC-AUC 0.99 | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ClauBCh/Git/blob/main/proyectos/proyecto-1-retail/notebooks/clasificacion_rentabilidad_arboles.ipynb) |
| [**Proyecto 2 — Elecciones Chile 2024**](proyectos/proyecto-2-elecciones-2024) | EDA de 4 elecciones SERVEL + clasificación de la coalición ganadora por comuna | XGBoost | F1_macro 0.39 (3 clases) | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ClauBCh/Git/blob/main/proyectos/proyecto-2-elecciones-2024/parte2_modelado_alcaldes.ipynb) |


| ¿Venta rentable? — XGBoost (AUC 0.99) | Préstamos — interpretabilidad con SHAP | Autos usados — real vs. predicho (R² 0.84) |
|---|---|---|
| ![](proyectos/proyecto-1-retail/reports/curva_roc.png) | ![](clasificacion/prestamos-lightgbm/img/shap_importancia.png) | ![](regresion/vehiculos-usados/img/real_vs_predicho.png) |

## 🔵 Clasificación

| Proyecto | Dataset | Modelo final | Resultado | Notebook |
|---|---|---|---|---|
| [Aprobación de préstamos](clasificacion/prestamos-lightgbm) | Loan Prediction | LightGBM + GridSearchCV + SHAP | Accuracy 85.4% · F1_macro 0.80 | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ClauBCh/Git/blob/main/clasificacion/prestamos-lightgbm/prestamos_lightgbm.ipynb) |
| [Costos médicos altos](clasificacion/costos-medicos-optimizacion) | Medical Cost Personal (Kaggle) | Random Forest (GridSearch / RandomizedSearch) | F1_macro 0.944 · AUC 0.949 | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ClauBCh/Git/blob/main/clasificacion/costos-medicos-optimizacion/costos_medicos_optimizacion.ipynb) |
| [Calidad del vino tinto](clasificacion/calidad-vino) | Wine Quality (Kaggle) | Regresión Logística | Accuracy 0.60 · AUC macro 0.80 | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ClauBCh/Git/blob/main/clasificacion/calidad-vino/calidad_vino.ipynb) |

## 🟢 Regresión

| Proyecto | Dataset | Modelo final | Resultado | Notebook |
|---|---|---|---|---|
| [Valor de viviendas en California](regresion/viviendas-california) | California Housing | LightGBM tuneado (vs. SVR y otros 5) | R² 0.848 · MAE $29.616 | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ClauBCh/Git/blob/main/regresion/viviendas-california/viviendas_california_challenge.ipynb) |
| [Precio de vehículos usados](regresion/vehiculos-usados) | Craigslist Used Cars (Kaggle) | Random Forest optimizado | R² 0.845 · RMSE $5.847 | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ClauBCh/Git/blob/main/regresion/vehiculos-usados/vehiculos_usados.ipynb) |

## 📝 Exámenes de certificación

| Examen | Tema | Notebook |
|---|---|---|
| Intento 1 | EDA de rotación de clientes (Telco Customer Churn) | [ver](examenes/examen_intento1_churn_telco.ipynb) |
| Intento 1 | Regresión de precio de venta en retail (Random Forest, R² 0.998) | [ver](examenes/examen_intento1_regresion_retail.ipynb) |
| Intento 2 | Limpieza y EDA de ventas de videojuegos 2024 | [ver](examenes/examen_intento2_ventas_videojuegos.ipynb) |

---

## 🗂️ Estructura del repositorio

```
├── proyectos/
│   ├── proyecto-1-retail/          # data, notebooks, modelo .pkl, reportes y presentación
│   └── proyecto-2-elecciones-2024/ # EDA de 4 elecciones + modelado de alcaldes
├── clasificacion/                  # un proyecto por carpeta, con su README
├── regresion/
├── examenes/
├── docs/                           # sitio web del portafolio (GitHub Pages)
├── requirements.txt
└── LICENSE
```

## ▶️ Cómo ejecutar

**Opción rápida:** haz clic en el botón *Open in Colab* de cualquier proyecto y ejecuta todas las celdas (`Entorno de ejecución → Ejecutar todas`). La mayoría de los notebooks descargan sus datos automáticamente desde Kaggle con `kagglehub`.

**En local:**
```bash
git clone https://github.com/ClauBCh/Git.git
cd Git
pip install -r requirements.txt
jupyter notebook
```

> ℹ️ Algunos notebooks (Proyecto 2, viviendas de California y la Parte V del Proyecto 1) leen los datos desde Google Drive. En esos casos, la ruta y la fuente de los datos están indicadas en el README de cada carpeta.

## 🛠️ Herramientas y técnicas

- **Datos:** pandas, NumPy, limpieza, imputación, detección de outliers (IQR)
- **Visualización:** Matplotlib, Seaborn, Plotly
- **Modelado:** scikit-learn (Pipelines, ColumnTransformer), XGBoost, LightGBM, SVM
- **Optimización:** GridSearchCV, RandomizedSearchCV, Optuna
- **Interpretabilidad:** feature importance, SHAP
- **Evaluación:** F1_macro, ROC-AUC, matriz de confusión, R², MAE, RMSE

## 🔗 Otros proyectos

- **Automatización con agentes IA (n8n):** [bootcamp-agentes-ia](https://github.com/ClauBCh/bootcamp-agentes-ia) — proyecto Calbuco: reclamos de proveedores con n8n, IA, APIs, PostgreSQL y Docker.
- **Portafolio completo:** [claubch.github.io/portafolio](https://claubch.github.io/portafolio/) — sitios web, diseño editorial, UX/UI, datos y automatización.

## 👩‍💻 Autora

**Claudia Barahona Chang** — Santiago, Chile
[LinkedIn](https://www.linkedin.com/in/claudia-barahona-chang-29076a26) · [C&C Comunicaciones Estratégicas](https://cycomunicaciones.com)

## 📄 Licencia

Código bajo licencia [MIT](LICENSE). Los datasets pertenecen a sus respectivas fuentes (Kaggle, SERVEL y otras) y se usan con fines educativos.
