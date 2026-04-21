## 🚀 8. Evolución del Proyecto

* **Fase 1: Organización y planificación**
```
Definición de roles dentro del equipo, asignación de tareas, creación de repositorio del proyecto y creación del proyecto colaborativo en GitHub Projects
```
* **Fase 2: Preparación del entorno**

1. Configuración del Entorno de Trabajo:
```
Aislamiento de dependencias: Creación del entorno virtual .venv para garantizar la reproducibilidad.

Instalación del Stack Técnico: Carga de librerías base mediante el archivo requirements.txt (Pandas, Seaborn, Matplotlib, etc.).

Carga de Datos: Importación del dataset penguins_raw.csv para el inicio del procesamiento.
```
* **Fase 3: Diagnóstico inicial**

2. Diagnóstico Inicial (EDA):
```
Análisis inicial: Ejecución de métodos .info() y .type() para entender tipos de datos y rangos.

Identificación de Valores Faltantes: Localización de nulos críticos (NaN) en columnas morfológicas y de categorización.
```
* **Fase 4: Limpieza de datos**

3. Primeras Decisiones de Limpieza:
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

* **Fase 5: Análisis y visualización**
```
Durante esta fase nos hemos centrado en analizar cómo se comportan las distintas variables mediante la realización del análisis univariado, análisis bivariado y finalmente una visualización final que engloba los cuatro gráficos que nos resultan más representativos para posteriormente extraer las conclusiones de nuestro estudio. Hemos utilizado distintos tipos de gráficos (histograma, scatterplot, boxplot, y piechart) 
```
* **Fase 6: Conclusiones**
```
En esta última fase del estudio hemos extraído las conclusiones finales y resumido los 5 hallazgos principales detectados a través del estudio del dataset, centrándonos únicamente en el alcance del scope indicado por el cliente al inicio del proyecto.
```