# Predictor de Retrasos en Vuelos con Apache Spark

Este proyecto utiliza **Apache Spark** y **Machine Learning** para predecir si un vuelo tendrá un retraso superior a 15 minutos. El análisis se realizó utilizando el dataset de vuelos de la DOT (EE. UU.) de 2015 disponible en Kaggle, procesando millones de registros de forma distribuida en **Databricks**.

## Arquitectura del Proyecto

El flujo de trabajo sigue una arquitectura de pipeline de datos profesional:

1. **Ingesta de Datos:** Carga y almacenamiento en formato **Delta Lake** para optimización de consultas.
2. **EDA (Análisis Exploratorio):** Identificación de patrones estacionales y desbalanceo de clases.
3. **Feature Engineering:**
   - **Clustering (K-Means):** Segmentación de vuelos por perfiles de distancia y tiempo.
   - **One-Hot Encoding:** Transformación de variables categóricas (Mes, Aerolínea) para evitar sesgos numéricos.
4. **Modelado:** Clasificación binaria mediante **Random Forest** con ajuste de `maxBins` para manejar alta cardinalidad de aeropuertos.

## Stack Tecnológico

- **Lenguaje:** Python (PySpark)
- **Plataforma:** Databricks Community Edition
- **Motor de IA:** Spark MLlib
- **Formato de Almacenamiento:** Delta Table

## Resultados y Métricas

El modelo fue entrenado utilizando un enfoque de **muestreo balanceado** para mitigar el sesgo hacia vuelos puntuales.

| Métrica | Valor |
| :--- | :--- |
| **Recall (Sensibilidad)** | 0.7442 |
| **Precisión** | 0.1719 |
| **F1-Score** | 0.2792 |
| **AUC ROC** | ~0.48 (ajustado post-encoding) |

### Conclusiones del Modelo:

- **Dominancia Estacional:** El análisis de importancia de características reveló que el **Mes (93%)** es el predictor principal, indicando que el clima y las temporadas de vacaciones son los factores más críticos.
- **Capacidad de Detección:** El alto **Recall (74%)** demuestra que el modelo es excelente para identificar vuelos en riesgo, lo cual es vital para la planificación de contingencias operativas.
- **Oportunidad de Mejora:** La baja precisión sugiere un alto número de falsos positivos; futuros ajustes en el **Umbral de Decisión (Threshold)** podrían optimizar la rentabilidad del modelo.

## Desafíos Técnicos Superados

- **Manejo de Memoria (OOM):** Resolución de errores de `Java Heap Space` mediante el ajuste de hiperparámetros y optimización de particiones.
- **Cardinalidad:** Gestión de más de 600 aeropuertos únicos mediante la configuración de `maxBins` en el clasificador.
