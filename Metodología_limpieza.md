### 🧹 Metodología de Procesamiento de Datos

En esta sección detallamos el protocolo de limpieza y normalización seguido para garantizar la integridad estadística del análisis.

**1. Selección de Variables**
Se filtró el dataset original penguins_raw.csv para trabajar exclusivamente con las variables críticas para el análisis morfológico y demográfico:

- Identificadores: Species, Island, Individual ID.

- Métricas Morfológicas: Culmen Length (mm), Culmen Depth (mm), Flipper Length (mm), Body Mass (g).

- Demografía: Sex.

**2. Normalización y Limpieza de Ruido**
- Simplificación de Especies: Los nombres científicos largos se normalizaron a nombres comunes (Adelie, Chinstrap, Gentoo) para mejorar la legibilidad de las gráficas.

- Corrección de la columna Sex: Se detectaron y corrigieron registros erróneos (sustituyéndolos por 'unknown'.) identificados durante el EDA inicial.

**3. Tratamiento de Valores Nulos (Imputación)**
Tras analizar la distribución de nulos (2 casos en variables morfológicas, 11 en sexo), el equipo decidió imputar los valores numéricos utilizando la mediana agrupada por especie.

Justificación: Esta técnica evita sesgos biológicos, ya que las medidas de un Gentoo (especie grande) no deben promediarse con las de un Adelie (especie pequeña).