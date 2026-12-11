# Predictive Analytics & Time Series Forecasting

Proyecto académico introductorio de Ciencia de Datos que analiza una serie temporal mensual y compara métodos básicos de pronóstico.

## Objetivo

Estudiar la evolución del número mensual de pasajeros de aerolíneas internacionales y comparar tres métodos sencillos: promedio móvil, regresión lineal y suavizamiento exponencial simple. Se incluye un pronóstico naive estacional como referencia.

## Dataset

Se utiliza el conjunto histórico **AirPassengers**, con 144 observaciones mensuales de enero de 1949 a diciembre de 1960. La variable `passengers_thousands` representa el número de pasajeros en miles.

- Fuente de distribución consultada: [Rdatasets – AirPassengers CSV](https://raw.githubusercontent.com/vincentarelbundock/Rdatasets/master/csv/datasets/AirPassengers.csv).
- Referencia histórica: Box, Jenkins, Reinsel y Ljung, *Time Series Analysis: Forecasting and Control*.
- Copia CSV incluida: `data/air_passengers.csv`.
- Frecuencia: mensual.
- Licencia/redistribución: antes de reutilizar públicamente el archivo, consulta los términos de la fuente de distribución que elijas. Esta copia se incluye para fines educativos y debe conservar su atribución.

## Métodos

1. Promedio móvil de 12 meses.
2. Regresión lineal sobre el índice temporal.
3. Suavizamiento exponencial simple con α = 0.3.
4. Naive estacional (referencia): repetir el valor del mismo mes del año anterior.

El período de prueba son los últimos 12 meses. Los modelos se ajustan con los datos anteriores y generan pronósticos para ese período.

## Matemáticas utilizadas

- Media, varianza y desviación estándar.
- Tendencia y estacionalidad.
- Regresión lineal por mínimos cuadrados.
- Promedio móvil.
- Suavizamiento exponencial.
- MAE, MSE y RMSE.

## Requisitos

- Python 3.10 o superior.
- Jupyter Notebook.
- Bibliotecas indicadas en `requirements.txt`.

## Instalación

Desde la carpeta raíz del repositorio:

```bash
python -m venv .venv
```

Activar el entorno:

**Windows**
```bash
.venv\\Scripts\\activate
```

**macOS / Linux**
```bash
source .venv/bin/activate
```

Instalar dependencias:

```bash
python -m pip install -r requirements.txt
```

Iniciar Jupyter:

```bash
jupyter notebook
```

Abrir `notebooks/forecasting_analysis.ipynb` y ejecutar las celdas en orden.

## Resultados incluidos

- `results/model_comparison.csv`: métricas calculadas en el período de prueba.
- `results/figures/historical_series.png`: serie histórica.
- `results/figures/forecast_comparison.png`: comparación de pronósticos.

Los resultados corresponden a los cálculos ejecutados con los métodos y parámetros descritos. El desempeño depende del horizonte y de la estructura de esta serie; no implica que un método sea superior en otros conjuntos de datos.

## Limitaciones

- La serie es relativamente pequeña (144 observaciones).
- Los modelos incluidos son introductorios.
- La regresión lineal utiliza únicamente una tendencia temporal y no modela explícitamente la estacionalidad.
- El suavizamiento exponencial simple no incorpora tendencia ni estacionalidad.
- El promedio móvil recursivo puede perder capacidad de respuesta a medida que se amplía el horizonte.
- El dataset es histórico y no debe utilizarse para decisiones operativas actuales.

## Estructura

```text
.
├── README.md
├── theoretical_foundation.md
├── requirements.txt
├── data/
│   └── air_passengers.csv
├── notebooks/
│   └── forecasting_analysis.ipynb
└── results/
    ├── model_comparison.csv
    └── figures/
```

## Referencias

- Box, G. E. P., Jenkins, G. M., Reinsel, G. C., & Ljung, G. M. (2015). *Time Series Analysis: Forecasting and Control* (5th ed.). Wiley.
- Hyndman, R. J., & Athanasopoulos, G. (2021). *Forecasting: Principles and Practice* (3rd ed.). OTexts. https://otexts.com/fpp3/
- NIST/SEMATECH. *e-Handbook of Statistical Methods*. https://www.itl.nist.gov/div898/handbook/

## Alcance académico

Este repositorio es un ejercicio educativo. Su propósito es comprender conceptos y comparar métodos básicos, no presentar un sistema avanzado de pronóstico.
