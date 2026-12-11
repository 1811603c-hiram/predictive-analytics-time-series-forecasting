# Fundamentos teóricos: Predictive Analytics & Time Series Forecasting

## 1. Introducción

Una serie temporal es una colección de observaciones ordenadas cronológicamente. En este proyecto se estudia el número mensual de pasajeros de aerolíneas internacionales entre 1949 y 1960. El propósito es describir el comportamiento histórico y construir pronósticos sencillos para observaciones futuras.

## 2. Planteamiento del problema

Dada una secuencia de observaciones históricas \(y_1,y_2,\ldots,y_t\), queremos estimar valores posteriores \(y_{t+1},\ldots,y_{t+h}\). La estimación se representa mediante \(\hat y_{t+h}\).

La predicción no garantiza conocer el futuro: utiliza regularidades observadas en el pasado bajo el supuesto de que parte de esos patrones continúe.

## 3. Componentes de una serie temporal

Una serie puede presentar:

- **Tendencia:** movimiento general de largo plazo.
- **Estacionalidad:** patrón que se repite con una periodicidad conocida, por ejemplo, cada 12 meses.
- **Variación irregular:** fluctuaciones que los componentes anteriores no explican.

Una descomposición aditiva puede escribirse:

\[
Y_t = T_t + S_t + E_t
\]

donde \(Y_t\) es la observación, \(T_t\) la tendencia, \(S_t\) el componente estacional y \(E_t\) el componente irregular. Esta expresión es un modelo conceptual; no significa que los componentes se conozcan directamente.

## 4. Estadística descriptiva

Para \(n\) observaciones \(x_1,\ldots,x_n\), la media muestral es:

\[
\bar{x}=\frac{1}{n}\sum_{i=1}^{n}x_i
\]

Se suman las observaciones y se divide entre su cantidad. La media resume el nivel central, pero puede verse afectada por valores extremos.

La varianza muestral es:

\[
s^2=\frac{1}{n-1}\sum_{i=1}^{n}(x_i-\bar{x})^2
\]

Cada diferencia \(x_i-\bar{x}\) mide la distancia respecto de la media. El cuadrado evita que desviaciones positivas y negativas se cancelen y da más peso a diferencias grandes. Se divide entre \(n-1\) al estimar la varianza de una población a partir de una muestra.

La desviación estándar es:

\[
s=\sqrt{s^2}
\]

La raíz cuadrada devuelve la medida a las unidades originales de la variable.

## 5. Promedio móvil

Un promedio móvil de ventana \(k\) calcula el promedio de las últimas \(k\) observaciones:

\[
\hat y_{t+1}=\frac{1}{k}\sum_{i=0}^{k-1}y_{t-i}
\]

Cada observación recibe el mismo peso \(1/k\). Una ventana más grande suaviza más las fluctuaciones, pero reacciona más lentamente a cambios recientes.

En el experimento se utiliza una ventana de 12 meses. Para pronosticar varios meses hacia adelante, el pronóstico anterior se incorpora a la ventana; por ello, este pronóstico recursivo tiende a estabilizarse.

## 6. Regresión lineal sobre el tiempo

Se representa la relación entre el tiempo \(t\) y la variable observada:

\[
\hat y_t=b_0+b_1t
\]

- \(b_0\): intercepto; valor estimado cuando \(t=0\).
- \(b_1\): pendiente; cambio promedio estimado por cada período adicional.
- \(t\): índice temporal.
- \(\hat y_t\): valor estimado.

Los coeficientes se eligen por mínimos cuadrados ordinarios:

\[
\min_{b_0,b_1}\sum_{i=1}^{n}(y_i-b_0-b_1t_i)^2
\]

El error de cada observación es \(y_i-\hat y_i\). Al elevarlo al cuadrado, los errores positivos y negativos no se cancelan y los errores grandes reciben mayor penalización.

La regresión lineal de este proyecto modela una tendencia, pero no incorpora explícitamente el patrón estacional.

## 7. Suavizamiento exponencial simple

El nivel suavizado se actualiza mediante:

\[
L_t=\alpha y_t+(1-\alpha)L_{t-1}
\]

donde:

- \(L_t\): nivel suavizado después de observar \(y_t\).
- \(y_t\): observación actual.
- \(L_{t-1}\): nivel suavizado anterior.
- \(\alpha\): parámetro entre 0 y 1.

El peso \(\alpha\) determina cuánto influye el dato nuevo. Si \(\alpha\) es alto, el nivel responde más a observaciones recientes. Si es bajo, la serie suavizada cambia lentamente. Para el ejercicio se fija \(\alpha=0.3\), sin optimizarlo.

En el suavizamiento exponencial simple, el pronóstico a varios pasos es el último nivel calculado. El método no modela por separado tendencia ni estacionalidad.

## 8. Pronóstico naive estacional

Como referencia se repite el valor observado 12 meses antes:

\[
\hat y_t=y_{t-12}
\]

Esto supone que el patrón de cada mes se repite aproximadamente de un año al siguiente. Es un benchmark útil cuando existe estacionalidad anual.

## 9. Evaluación del error

Sea \(y_i\) el valor observado y \(\hat y_i\) el pronóstico. El error es \(e_i=y_i-\hat y_i\).

### Error absoluto medio (MAE)

\[
MAE=\frac{1}{n}\sum_{i=1}^{n}|y_i-\hat y_i|
\]

Promedia el tamaño absoluto de los errores. Se expresa en las mismas unidades que la variable.

### Error cuadrático medio (MSE)

\[
MSE=\frac{1}{n}\sum_{i=1}^{n}(y_i-\hat y_i)^2
\]

Penaliza con mayor fuerza los errores grandes. Sus unidades quedan elevadas al cuadrado.

### Raíz del error cuadrático medio (RMSE)

\[
RMSE=\sqrt{\frac{1}{n}\sum_{i=1}^{n}(y_i-\hat y_i)^2}
\]

Es la raíz del MSE y vuelve a las unidades originales. MAE y RMSE se interpretan mejor cuanto más pequeños sean, comparando modelos sobre exactamente las mismas observaciones.

## 10. Diseño de evaluación

Las observaciones se mantienen en orden cronológico. Los primeros 132 meses forman el conjunto de entrenamiento y los últimos 12 el conjunto de prueba.

No se mezclan aleatoriamente las observaciones porque eso permitiría que información posterior influyera indirectamente en la evaluación del pasado. Los modelos se ajustan únicamente con entrenamiento y se comparan en el mismo período de prueba.

## 11. Limitaciones e interpretación

El conjunto contiene solo 144 observaciones. Los métodos son deliberadamente sencillos y no capturan todos los patrones. En particular, una tendencia lineal y un suavizamiento exponencial simple pueden tener dificultades ante una serie con crecimiento y estacionalidad.

Un error menor en este conjunto no demuestra que un modelo sea universalmente mejor. La conclusión debe limitarse al dataset, al horizonte y a la partición utilizados.

## 12. Referencias

- Box, G. E. P., Jenkins, G. M., Reinsel, G. C., & Ljung, G. M. (2015). *Time Series Analysis: Forecasting and Control* (5th ed.). Wiley.
- Hyndman, R. J., & Athanasopoulos, G. (2021). *Forecasting: Principles and Practice* (3rd ed.). OTexts. https://otexts.com/fpp3/
- NIST/SEMATECH. *e-Handbook of Statistical Methods*. https://www.itl.nist.gov/div898/handbook/
