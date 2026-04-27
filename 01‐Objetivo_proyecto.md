# 🧪 Proyecto Curie - Análisis EDA: Palmer Penguins 🐧 - Wiki

## 🏠 Home

Bienvenidos a la documentación oficial del Equipo 1. Este proyecto realiza un Análisis Exploratorio de Datos (EDA) profundo sobre la población de pingüinos en el Archipiélago Palmer (Antártida), centrándose en la morfología y distribución de tres especies clave: Adelie, Chinstrap y Gentoo.

👥 Equipo 1

Integrante | Rol
:---|:---|
Alain | (Coordinador)
Agata | (Data Cleaning)
Lucia P| (EDA Visual)
Fran | (EDA Estadístico)
Carolina | (Documentación)
Cheyenne | (Despliegue/Streamlit)

---

## 📌 1. Overview del Proyecto

**Objetivo general:**
Transformar los datos brutos en un informe exploratorio claro que permita la toma de decisiones científicas.

**Objetivos específicos:**

* Identificar patrones morfológicos entre especies
* Identificar patrones en la distribución geográfica
* Evaluar la calidad de los datos


---

## ⚙️ 2. Setup e Instalación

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

## 📂 3. Estructura del Repositorio

```
PROYECTO-CURIE/
├── README.md
├── .devcontainer
├── style.css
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

## 🔄 4. Workflow de Git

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

## Stack técnico del proyecto

## 5. 💻 Lenguaje y entorno

Python 3.11+  
Entorno virtual con venv  
Jupyter Notebook / JupyterLab  

## 🔍 6. Análisis de datos

pandas==2.2.3   
numpy==1.26.0   
matplotlib==3.8.4   
seaborn==0.13.2   
scikit-learn==1.8.0 

## 📊 7. Dashboard y visualización interactiva

streamlit==1.54.0    
plotly==6.0.1    
folium==0.20.0     
streamlit-folium==0.27.1     
Pillow==12.2.0      

## 📝 8. Versionado y gestión de trabajo

Git   
GitHub    
GitHub Projects (seguimiento de tareas y trazabilidad)    

---

## 🧭 9. Referencias

Información adaptada de https://github.com/allisonhorst/palmerpenguins
Artwork by @allison_horst