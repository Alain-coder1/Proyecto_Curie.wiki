### 🧹 Metodología y limpieza del dataset

* **Fase 3:** Diagnóstico inicial (EDA)

```
Análisis inicial: Ejecución de métodos .info() y .type() para entender tipos de datos y rangos.

Identificación de Valores Faltantes: Localización de nulos críticos (NaN) en columnas morfológicas y de categorización.
```
* **Fase 4:** Limpieza de datos

Primeras Decisiones de Limpieza:
```
🧹 Optimización de Variables

* Objetivo: Reducir el ruido analítico eliminando datos irrelevantes para el análisis (IDs, fechas, números de estudio) e isótopos con alta tasa de nulos.

* Criterio de inclusión: Solo se mantienen variables morfológicas (medidas físicas) y geográficas (islas), alineándose con los objetivos de investigación del briefing.

* Resultado: El dataset pasa de tener solo 7 variables clave, facilitando la interpretación de los gráficos y mejorando el rendimiento del dashboard.

```

```
Variables Numéricas (Morfología): Se han sustituido los valores NaN en columnas de Culmen Length (mm), Culmen Depth (mm), Flipper Length (mm) y Body Mass (g) utilizando la mediana. En este caso además hemos hecho el cálculo de la mediana de forma independiente para cada especie, ya que morfológicamente son muy diferentes, y así evitamos sesgar los resultados del análisis.

Justificación:La mediana es más robusta frente a posibles valores extremos (outliers) que la media en este dataset.
```
```
Variable Categórica (Sexo): Los valores nulos en la columna Sex se han etiquetado como "unknown".

Justificación: Evitamos la pérdida de filas valiosas para el análisis físico, manteniendo la trazabilidad de que el dato original no estaba disponible.
```