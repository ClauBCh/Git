# Exámenes de certificación

Exámenes del Bootcamp de Data Science & Machine Learning (Skillnest / SONDA, 2026).

| Notebook | Tema | Dataset |
|---|---|---|
| [`examen_intento1_churn_telco.ipynb`](examen_intento1_churn_telco.ipynb) | Análisis exploratorio de la rotación de clientes | [Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) |
| [`examen_intento1_regresion_retail.ipynb`](examen_intento1_regresion_retail.ipynb) | Regresión del precio de venta (Random Forest: R² 0.998, MAE 9.21) | [Retail Orders](https://www.kaggle.com/datasets/ankitbansal06/retail-orders) |
| [`examen_intento2_ventas_videojuegos.ipynb`](examen_intento2_ventas_videojuegos.ipynb) | Limpieza y EDA de ventas de videojuegos | [Video Game Sales 2024](https://www.kaggle.com/datasets/asaniczka/video-game-sales-2024) |

## Hallazgos destacados
- **Churn:** los clientes con fibra óptica concentran la mayor rotación (18,4% del total), y quienes se van pagan en promedio más cada mes (mediana USD 79,7 vs. 64,4).
- **Videojuegos:** las ventas tuvieron su peak en 2008-2009 y la puntuación de la crítica explica muy poco de las ventas (R² 0.06).

| Rotación según tipo de internet | Ventas de videojuegos por año |
|---|---|
| ![](img/churn_por_internet.png) | ![](img/ventas_videojuegos_anio.png) |

## Autora
**Claudia Barahona Chang** — Bootcamp Data Science & Machine Learning, Skillnest / SONDA (2026)
