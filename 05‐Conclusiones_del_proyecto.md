### 📑 Resumen de Hallazgos y Conclusiones - Proyecto Curie
Tras el Análisis Exploratorio de Datos (EDA) del dataset Palmer Penguins, el Equipo 1 ha identificado varios hallazgos clave que definen la morfología y distribución de las especies estudiadas.

**1. Patrones de Distribución y Muestreo**
* Dominancia de Adelie: Es la especie más robusta para análisis comparativos (44% de la muestra) y la única presente en las tres islas (Biscoe, Dream y Torgersen).

* Especialización por Isla: Los Gentoo se localizan exclusivamente en Biscoe y los Chinstrap en Dream.

* Implicación: No se pueden comparar especies entre sí en la Isla Torgersen, ya que solo cuenta con registros de Adelie.

**2. Diferenciadores Morfológicos Clave**
* La Aleta como Identificador: La longitud de la aleta en el caso de la especie Gentoo presenta una media de 217 mm, separándose drásticamente de las otras especies (~190 mm) sin solapamiento.

* El Pico para Especies Similares: Para distinguir entre Adelie y Chinstrap (similares en peso), es obligatorio medir el Culmen, ya que los Adelie tienen picos cortos/anchos y los Chinstrap largos/anchos.

**3. Dimorfismo y Calidad de Datos**
* Sesgo de Género en Masa: Existe un dimorfismo sexual constante; los machos son sistemáticamente más pesados en todas las especies. Ignorar el sexo en análisis de peso genera una visión distorsionada (bimodal).

* Integridad de la Muestra: Las medidas físicas son altamente confiables (mínimos nulos), pero existe una debilidad en el registro del sexo (11 casos faltantes), lo que limita los análisis demográficos.

### 💡 Recomendaciones Accionables
* Priorizar la Medición del pico: Es la medida más segura y rápida para clasificar individuos en campo, reduciendo el estrés del animal.

* Protocolo de Sexado: Reforzar la identificación del sexo en campo o mediante pruebas genéticas para asegurar que las comparaciones de masa corporal sean válidas.

* Grupo de Control: Utilizar a la población de Adelie como referencia para estudios comparativos entre islas, al ser la única variable constante geográficamente.

* Documentación de Muestreo: En futuras campañas, aclarar si la ausencia de ciertas especies en islas específicas es un hecho biológico o un sesgo del diseño de muestreo.