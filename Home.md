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

ADELIE

CHINSTRAP

GENTOO


---

## 📈 3. Control de Calidad y Sesgos

### 3.1 Diagnóstico de integridad

* Identificación de valores nulos
* Registros incompletos
* Posibles errores de medición


## ⚙️ 4. Setup e Instalación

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

## 📂 6. Estructura del Repositorio

```
├── data/
├── notebooks/
├── roles
└── README.md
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
Variables Numéricas (Morfología): Se han sustituido los valores NaN en columnas de Culmen Length (mm), Culmen Depth (mm), Flipper Length (mm) y Body Mass (g) utilizando la mediana.

Justificación:La mediana es más robusta frente a posibles valores extremos (outliers) que la media en este dataset.
```
```
Variable Categórica (Sexo): Los valores nulos en la columna Sex se han etiquetado como "unknown".

Justificación: Evitamos la pérdida de filas valiosas para el análisis físico, manteniendo la trazabilidad de que el dato original no estaba disponible.
```

* **Fase 5:** Análisis y visualización
* **Fase 6:** Conclusiones

---

## 📊 9. Visualizaciones

Herramientas:

* Seaborn
* Matplotlib

Ejemplos:

* Distribuciones por especie
* Comparativas entre variables
* Detección de outliers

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

## 🛠️ 14. Stack Tecnológico

* Python 3.11 / 3.12
* Pandas
* Seaborn
* Matplotlib
* YData-Profiling
* Git & GitHub Projects

## 📋 15. Recursos

