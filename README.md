
# Análisis Predictivo y Pronóstico de Series Temporales

[![Abrir en Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/1811603c-hiram/predictive-analytics-time-series-forecasting/blob/main/notebooks/forecasting_analysis.ipynb)

## 1. Descripción del proyecto

Este proyecto desarrolla un análisis estadístico y predictivo de una serie temporal mediante diferentes métodos de pronóstico. Su propósito es estudiar el comportamiento histórico de una variable a lo largo del tiempo, aplicar modelos matemáticos básicos para estimar valores futuros y evaluar su desempeño mediante métricas de error.

Se utiliza el conjunto de datos **AirPassengers**, que contiene registros mensuales del número de pasajeros de una aerolínea internacional durante el periodo 1949–1960.

El proyecto aborda un problema fundamental del análisis de datos: utilizar observaciones históricas para identificar patrones temporales y construir estimaciones sobre el comportamiento futuro de una variable.

## 2. Objetivos

### Objetivo general

Aplicar métodos estadísticos y modelos básicos de pronóstico para analizar una serie temporal, generar predicciones y comparar su precisión mediante métricas cuantitativas.

### Objetivos específicos

- Explorar el comportamiento histórico de una serie temporal mediante herramientas estadísticas y visualizaciones.
- Calcular medidas descriptivas como media, varianza y desviación estándar.
- Comprender los componentes y patrones presentes en una serie temporal.
- Implementar diferentes métodos de pronóstico utilizando Python.
- Separar los datos cronológicamente en conjuntos de entrenamiento y prueba.
- Evaluar los modelos mediante métricas de error.
- Comparar los resultados e identificar las limitaciones de cada método.

## 3. Conjunto de datos

Se utiliza el conjunto de datos **AirPassengers**, que registra el número mensual de pasajeros de una aerolínea internacional.

| Característica | Descripción |
|---|---|
| Nombre | AirPassengers |
| Periodo | 1949–1960 |
| Frecuencia | Mensual |
| Observaciones | 144 |
| Variable analizada | Número de pasajeros |
| Unidad | Miles de pasajeros |
| Tipo de datos | Serie temporal univariada |

Los datos permiten estudiar una variable con comportamiento creciente y patrones estacionales, lo que resulta útil para comparar diferentes métodos de pronóstico.

**Fuente de los datos:**

Rdatasets – AirPassengers.

https://vincentarelbundock.github.io/Rdatasets/csv/datasets/AirPassengers.csv

El archivo CSV también se encuentra incluido en el repositorio para facilitar la reproducción del análisis.

## 4. Metodología

El desarrollo del proyecto se divide en cinco etapas principales.

### 4.1 Exploración y análisis descriptivo

Se realiza una exploración inicial para comprender la estructura y el comportamiento de los datos.

Se calculan las siguientes medidas estadísticas:

- Media aritmética.
- Varianza muestral.
- Desviación estándar.
- Valor mínimo y máximo.

Estas medidas permiten describir la distribución de las observaciones y obtener una primera aproximación a la variabilidad de la serie.

También se construyen visualizaciones para observar su evolución a través del tiempo.

### 4.2 División de los datos

Los datos se dividen cronológicamente en dos conjuntos:

- **Entrenamiento:** primeras 132 observaciones.
- **Prueba:** últimas 12 observaciones.

El conjunto de entrenamiento se utiliza para construir los pronósticos, mientras que el conjunto de prueba permite comparar las predicciones con los valores reales.

Se conserva el orden temporal de los datos para evitar utilizar información futura durante la construcción de los modelos.


## 5. Resultados

Los modelos se evaluaron utilizando las últimas 12 observaciones de la serie temporal.

Los resultados obtenidos fueron los siguientes:

| Modelo | MAE | MSE | RMSE |
|---|---:|---:|---:|
| Promedio móvil (12 meses) | 57.64 | 6323.79 | 79.52 |
| Regresión lineal | 58.66 | 6213.02 | 78.82 |
| Suavizamiento exponencial | 66.07 | 8496.62 | 92.18 |
| Pronóstico estacional ingenuo | **47.83** | **2571.33** | **50.71** |

### Interpretación

El pronóstico estacional ingenuo obtuvo los menores valores de MAE, MSE y RMSE durante el periodo de evaluación.

Esto indica que, para este conjunto de datos y este horizonte de pronóstico, utilizar el valor del mismo mes del año anterior produjo estimaciones más cercanas a las observaciones reales.

Los resultados también muestran que la regresión lineal y el promedio móvil presentaron errores relativamente similares, mientras que el suavizamiento exponencial simple obtuvo un error superior en esta evaluación.

Estos resultados no implican que el pronóstico estacional ingenuo sea universalmente superior. Su desempeño depende de las características de la serie temporal y del periodo utilizado para evaluar los modelos.

## 6. Herramientas y tecnologías

El proyecto fue desarrollado utilizando las siguientes herramientas:

| Herramienta | Uso |
|---|---|
| Python | Lenguaje de programación |
| NumPy | Operaciones numéricas y matemáticas |
| Pandas | Manipulación y análisis de datos |
| Matplotlib | Visualización de datos |
| Google Colab | Entorno de desarrollo y ejecución |
| Jupyter Notebook | Organización del análisis y documentación del código |
| GitHub | Control de versiones y publicación del proyecto |

### Versiones del entorno probado

- Python 3.13.18
- NumPy 2.4.6
- Pandas 2.2.3
- Matplotlib 3.10.0

Las dependencias se encuentran especificadas en el archivo `requirements.txt`.

## 7. Requisitos

Para ejecutar el proyecto localmente se requiere:

- Python 3.13 o una versión compatible con las dependencias.
- Conexión a internet para obtener los datos si no se utiliza el CSV incluido.
- Las bibliotecas especificadas en `requirements.txt`.
- Jupyter Notebook para ejecutar el archivo interactivo.

No es necesario instalar Python localmente si se utiliza Google Colab.

## 8. Reproducibilidad y ejecución

### Entorno recomendado: Google Colab

El notebook puede ejecutarse directamente en Google Colab sin configurar un entorno local.

1. Haz clic en el botón **Abrir en Google Colab** que aparece al inicio de este documento.
2. Selecciona **Entorno de ejecución → Ejecutar todas**.
3. El notebook buscará primero el archivo CSV localmente y, si no está disponible, lo obtendrá automáticamente desde GitHub.
4. Ejecuta todas las celdas para reproducir el análisis, los pronósticos, las visualizaciones y la comparación de modelos.

Se requiere conexión a internet para recuperar los datos desde GitHub cuando no se dispone del archivo local.

### Ejecución local (opcional)

Si prefieres ejecutar el proyecto en tu computadora:

1. Clona el repositorio:

   ```bash
   git clone https://github.com/1811603c-hiram/predictive-analytics-time-series-forecasting.git
   ```

2. Accede al directorio:

   ```bash
   cd predictive-analytics-time-series-forecasting
   ```

3. Instala las dependencias:

   ```bash
   python -m pip install -r requirements.txt
   ```

4. Instala Jupyter si todavía no está disponible:

   ```bash
   python -m pip install notebook
   ```

5. Inicia Jupyter:

   ```bash
   python -m notebook
   ```

6. Abre el archivo `notebooks/forecasting_analysis.ipynb` y ejecuta todas las celdas.

## 9. Limitaciones del proyecto

Este proyecto tiene un alcance introductorio y se enfoca en la aplicación de fundamentos estadísticos y matemáticos al análisis de series temporales.

Entre sus principales limitaciones se encuentran:

- Se trabaja con una sola variable, por lo que no se consideran factores externos que puedan influir en la demanda.
- Los métodos utilizados son modelos básicos y no capturan necesariamente todas las características de la serie.
- La evaluación se realiza sobre un único periodo de prueba de 12 observaciones.
- No se realiza optimización sistemática de hiperparámetros.
- Los resultados obtenidos no garantizan el mismo desempeño en otros conjuntos de datos.

Estas limitaciones permiten identificar posibles extensiones, como la incorporación de modelos más avanzados, análisis de estacionalidad, validación temporal con múltiples periodos y comparación con otros métodos de pronóstico.

## 10. Fundamentos académicos y referencias

El desarrollo del proyecto toma como referencia los siguientes materiales:

- Box, G. E. P., Jenkins, G. M., Reinsel, G. C., & Ljung, G. M. (2015). *Time Series Analysis: Forecasting and Control* (5th ed.). Wiley.
- Hyndman, R. J., & Athanasopoulos, G. (2021). *Forecasting: Principles and Practice* (3rd ed.). OTexts. https://otexts.com/fpp3/
- National Institute of Standards and Technology. *NIST/SEMATECH e-Handbook of Statistical Methods*. https://www.itl.nist.gov/div898/handbook/

## 11. Aprendizajes y competencias aplicadas

A través del desarrollo de este proyecto se aplicaron conocimientos relacionados con:

- Análisis exploratorio y descriptivo de datos.
- Estadística descriptiva y medidas de dispersión.
- Fundamentos matemáticos de regresión lineal.
- Métodos básicos de pronóstico de series temporales.
- División temporal de datos para entrenamiento y evaluación.
- Métricas cuantitativas de error.
- Manipulación y visualización de datos con Python.
- Interpretación de resultados y comparación de modelos.

El proyecto demuestra la aplicación de herramientas matemáticas, estadísticas y computacionales para abordar un problema de análisis predictivo de datos temporales.

---

**Autor:** Hiram

**Repositorio:** https://github.com/1811603c-hiram/predictive-analytics-time-series-forecastinghttps://otexts.com/fpp3/
- NIST/SEMATECH. *e-Handbook of Statistical Methods*. https://www.itl.nist.gov/div898/handbook/

## Alcance académico

Este repositorio es un ejercicio educativo, su propósito es comprender conceptos y comparar métodos básicos, no presentar un sistema avanzado de pronóstico
