# Proyecto 2 — Elecciones Chile 2024 (SERVEL)

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ClauBCh/Git/blob/main/proyectos/proyecto-2-elecciones-2024/parte2_modelado_alcaldes.ipynb)

## Descripción

Este proyecto realiza un Análisis Exploratorio de Datos (EDA) inicial sobre cuatro conjuntos de datos del ciclo electoral chileno 2024, con el objetivo de diagnosticar sus características, identificar desafíos analíticos y seleccionar una problemática específica de Machine Learning para abordar en profundidad.

Todos los datasets provienen del Servicio Electoral de Chile (SERVEL) y corresponden a las elecciones de octubre-noviembre 2024 — las primeras bajo voto obligatorio desde 2012.

## Conjuntos de Datos Analizados

### Dataset 1 — Elección de Alcaldes 2024 ⭐ SELECCIONADO
- **Fuente:** SERVEL
- **Tamaño:** 2.268 filas × 13 columnas
- **Tipo de problema:** Clasificación multiclase
- **Target:** Coalición ganadora por comuna (Derecha / Izquierda / Independientes)

### Dataset 2 — Elección de Concejales 2024
- **Fuente:** SERVEL
- **Tamaño:** 14.559 filas × 15 columnas
- **Tipo de problema:** Clusterización

### Dataset 3 — Gobernadores Regionales Segunda Vuelta 2024
- **Fuente:** SERVEL
- **Tamaño:** 1.140 filas × 14 columnas
- **Tipo de problema:** Clasificación binaria

### Dataset 4 — Consejeros Regionales 2024
- **Fuente:** SERVEL
- **Tamaño:** 14.966 filas × 15 columnas
- **Tipo de problema:** Clusterización

## Problema Seleccionado
**Dataset:** Elección de Alcaldes 2024
**Tipo:** Clasificación multiclase
**Target:** Coalición del alcalde electo por comuna

## Parte II — Preprocesamiento y modelado (Alcaldes)

Se predijo la coalición ganadora (Derecha / Izquierda / Independientes) por comuna, comparando 7 modelos y optimizando con GridSearchCV y RandomizedSearchCV.

| Métrica | XGBoost base (modelo final) |
|---|---|
| Accuracy | 40.0% |
| F1_macro | 0.388 |
| AUC macro | 0.533 |

**Hallazgo principal:** con la región geográfica como predictor principal, el resultado apenas supera al azar en tres clases y la optimización no lo mejoró. Esto indica que la coalición ganadora depende de factores locales que no están en los datos; para avanzar habría que sumar variables socioeconómicas por comuna (por ejemplo, CASEN o SINIM).

## Notebooks

| Archivo | Contenido |
|---|---|
| [`parte1_eda_alcalde.ipynb`](parte1_eda_alcalde.ipynb) | EDA Alcaldes 2024 |
| [`parte1_eda_concejales.ipynb`](parte1_eda_concejales.ipynb) | EDA Concejales 2024 |
| [`parte1_eda_gobernadores.ipynb`](parte1_eda_gobernadores.ipynb) | EDA Gobernadores, 2ª vuelta |
| [`parte1_eda_consejeros.ipynb`](parte1_eda_consejeros.ipynb) | EDA Consejeros Regionales 2024 |
| [`parte2_modelado_alcaldes.ipynb`](parte2_modelado_alcaldes.ipynb) | Preprocesamiento, benchmark y optimización |

## Datos

Los archivos `.xlsx` se descargan desde la sección de resultados electorales de [servel.cl](https://www.servel.cl). Los notebooks los leen desde Google Drive (`/content/drive/MyDrive/Colab Notebooks/`), así que para ejecutarlos hay que subir ahí los archivos (por ejemplo, `2024_10_Alcaldes_Datos_Eleccion.xlsx`) o ajustar la ruta.

## Visualizaciones
| Votos por coalición — Alcaldes 2024 | Matriz de confusión del modelo |
|---|---|
| ![](img/votos_por_coalicion.png) | ![](img/matriz_confusion.png) |

## Autora
**Claudia Barahona Chang**
Fundadora — C&C Comunicaciones Estratégicas SpA
Estudiante de Ciencia de Datos — Skillnest / SONDA

## Licencia
MIT License — Datos electorales de uso público según normativa SERVEL.
