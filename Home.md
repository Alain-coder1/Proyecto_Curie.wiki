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
* Identificar patrones en la distribución geográfica
* Evaluar la calidad de los datos


---

## 🐧 2. Caracterización Biológica y Morfológica


**Adelie Penguin (Pygoscelis adeliae)**  
          

**Gentoo penguin (Pygoscelis papua)**   
   

**Chinstrap penguin (Pygoscelis antarctica)** 
  
---

## ⚙️ 3. Setup e Instalación

### Requisitos

* Python 3.11 / 3.12

### Instalación

```bash
pip install -r requirements.txt
```

### Ejecución

```bash
python main.py
```

---

## 📂 4. Estructura del Repositorio

```
PROYECTO-CURIE/
├── README.md
├── requirements.txt
├── .gitignore
├── app.py
├── data/
│   └── penguins_raw.csv
├── notebook/
│   └── proyecto-curie-penguins.ipynb
├─── src/
	└── penguins_pipeline_guia.py
```

---

## 🔄 5. Workflow de Git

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