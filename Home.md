# 🧪 Proyecto Curie – Wiki

## 🏠 Home

Bienvenido al proyecto **Proyecto Curie: Análisis de Poblaciones de Pingüinos 🐧**.

Este proyecto consiste en un Análisis Exploratorio de Datos (EDA) sobre el dataset Palmer Penguins, realizado para la Organización de Investigación Biográfica Polar.

---

## 📌 1. Overview del Proyecto

**Objetivo general:**
Transformar los datos brutos en un informe exploratorio claro que permita la toma de decisiones científicas.

**Objetivos específicos:**

* Identificar patrones morfológicos entre especies
* Evaluar la calidad de los datos


---

## 🐧 2. Caracterización Biológica y Morfológica


**Adelie Penguin (Pygoscelis adeliae)**  
          

**Gentoo penguin (Pygoscelis papua)**   
   

**Chinstrap penguin (Pygoscelis antarctica)** 
  



---

## 📈 3. Control de Calidad y Sesgos

### 3.1 Diagnóstico de integridad

* Identificación de valores nulos
* Registros incompletos
* Posibles errores de medición


## ⚙️ 4. Setup e Instalación

### Requisitos

* Python 3.11+

### Instalación

```bash
pip install -r requirements.txt
```

### Ejecución

```bash
python main.py
```

---

## 📂 6. Estructura del Repositorio

```
PROYECTO-PINGUINO/
├── README.md
├── requirements.txt
├── .gitignore
├── app.py
├── data/
│   └── penguins.csv
├── notebooks/
│   └── proyecto-curie-pinguinos.ipynb
├── docs/
│   ├── briefing-empresa-pinguinos.md
│   ├── ALCANCE-PROYECTO-SCOPE.md
│   ├── CHECKPOINT-21.md
│   ├── PACTO-COMPROMISO-EQUIPO.md
│   └── ARQUITECTURA-BASE.md
└── src/
	└── penguins_pipeline_guia.py
```

---

## 🔄 7. Workflow de Git

### Ramas

* `main`: versión estable
* `dev`: desarrollo

### Flujo de trabajo

1. Crear rama desde `dev`
2. Trabajar en feature
3. Pull Request → `dev`
4. Revisión
5. Merge

---

## 🚀 8. Evolución del Proyecto

* **Fase 1:** Organización y planificación

* **Fase 2:** Preparación del entorno

1. Configuración del Entorno de Trabajo:
```
Aislamiento de dependencias: Creación del entorno virtual .venv para garantizar la reproducibilidad.

Instalación del Stack Técnico: Carga de librerías base mediante el archivo requirements.txt (Pandas, Seaborn, Matplotlib, etc.).

Carga de Datos: Importación del dataset penguins_raw.csv para el inicio del procesamiento.
```
* **Fase 3:** Diagnóstico inicial

2. Diagnóstico Inicial (EDA):
```
Análisis inicial: Ejecución de métodos .info() y .type() para entender tipos de datos y rangos.

Identificación de Valores Faltantes: Localización de nulos críticos (NaN) en columnas morfológicas y de categorización.
```
* **Fase 4:** Limpieza de datos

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

* **Fase 5:** Análisis y visualización
Durante esta fase nos hemos centrado en analizar cómo se comportan las distintas variables mediante la realización del análisis univariado, análisis bivariado y finalmente una visualización final que engloba los cuatro gráficos que nos resultan más representativos para posteriormente extraer las conclusiones de nuestro estudio. Hemos utilizado distintos tipos de gráficos (histograma, scatterplot, boxplot, y piechart) 
* **Fase 6:** Conclusiones
En esta última fase del estudio hemos extraído las conclusiones finales y resumido los 5 hallazgos principales detectados a través del estudio del dataset, centrándonos únicamente en el alcance del scope indicado por el cliente al inicio del proyecto.
---

## 📊 9. Visualizaciones

Herramientas:

* Seaborn
* Matplotlib
* Plotly

Ejemplos:

* Distribución de porcentaje de ejemplares muestreados por especie (Piechart)
* Comparativas entre variables (Tamaño de la aleta por especie, Masa corporal por especie y sexo, características del pico para cada especie)
* Detección de outliers (únicamente en boxplot de Masa corporal por especie y sexo)

---

## 🧠 10. Conclusiones




---

## 🚧 11. Limitaciones

* Posibles sesgos en el muestreo
* Datos incompletos

---

## 🔮 12. Próximos pasos

* Mejorar calidad de datos
* Ampliar dataset
* Automatizar análisis

---

## 👥 13. Equipo

**Equipo 1**

* Alain (Coordinación y Git Master)
* Agata (Ingeniería de Datos)
* Cheyenne (Ingeniería de Datos)
* Fran D. (Ingeniería de Datos)
* Carolina (Ingeniería de Datos)
* Lucía P. (Ingeniería de Datos)

---

## Stack tecnico del proyecto

## 14. 💻 Lenguaje y entorno

Python 3.11+  
Entorno virtual con venv  
Jupyter Notebook / JupyterLab  

## 🔍 15. Analisis de datos

pandas==2.2.3   
numpy==1.26.0   
matplotlib==3.8.4   
seaborn==0.13.2    

## 📊 16. Dashboard y visualizacion interactiva

streamlit==1.54.0    
plotly==6.0.1     

## 📝 17. Versionado y gestion de trabajo

Git   
GitHub    
GitHub Projects (seguimiento de tareas y trazabilidad)    


## 📋 18. Recursos

```
Guía Genérica de Conventional Commits

| Tipo | Propósito | Ejemplo de uso |
| :--- | :--- | :--- |
| feat | Una nueva característica o funcionalidad. | feat: add database connection |
| fix | Corrección de un error o bug. | fix: resolve null pointer exception |
| docs | Cambios solo en la documentación. | docs: update installation instructions |
| style | Cambios de formato (espacios, comas) que no afectan al código. | style: fix indentation in main.py |
| refactor | Mejora del código que no arregla un bug ni añade una función. | refactor: simplify data processing loop |
| perf | Un cambio de código que mejora el rendimiento. | perf: reduce memory usage in training |
| test | Añadir pruebas faltantes o corregir pruebas existentes. | test: add unit tests for login module |
| chore | Tareas de mantenimiento, dependencias o herramientas. | chore: update dependencies in package.json |
| build | Cambios que afectan al sistema de compilación o dependencias externas. | build: upgrade gradle version |

```

```
Flujo de Trabajo del Equipo (Git & Colaboración)
| Orden | Acción | Comando / Procedimiento | Notas de Seguridad |
| :--- | :--- | :--- | :--- |
| 1 | Preparación | git clone <url> | Solo la primera vez para bajar el proyecto. |
| 2 | Aislamiento | python -m venv venv | Cada uno crea su entorno virtual localmente. |
| 3 | Configuración | modificar .gitignore | Asegurarse de incluir /venv y .ipynb_checkpoints. |
| 4 | Salto a Rama | git switch <rama_asignada> | Te mueves a la rama específica ya creada. |
| 5 | Sincronización | git pull origin dev | Crítico: Traer los cambios de otros antes de empezar. |
| 6 | Desarrollo | Trabajo en el Notebook |  |
| 7 | Comitear | git add . + git commit -m "..." | Guardar cambios con Conventional Commits. |
| 8 | Publicación | git push| Subir los cambios a la nube (GitHub/GitLab). |
| 9 | Integración | Abrir Pull Request (PR) | Se solicita unir tu rama con la rama dev. |
| 10 | Limpieza | git switch dev + git branch -d <rama> | Solo borrar la rama local tras confirmar el merge. Esta opción es más fácil desde remoto |

```