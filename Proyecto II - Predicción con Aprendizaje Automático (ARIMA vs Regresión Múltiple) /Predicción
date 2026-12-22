## 🎯 Objetivo del Proyecto
Desarrollar un sistema analítico y predictivo integral en Python para comprender el comportamiento histórico de las ventas, segmentar el portafolio de productos y marcas de manera inteligente, y pronosticar la demanda futura con alta precisión.

Este proyecto busca transformar datos de transacciones comerciales en insights estratégicos accionables, utilizando algoritmos de aprendizaje no supervisado (**K-Means Clustering**) para la segmentación de mercado y modelos predictivos avanzados (**Regresión Lineal con Rezagos** y **ARIMA**) para predecir de forma óptima las ventas semanales por categoría de producto, optimizando la cadena de suministro y la toma de decisiones comerciales.

---

## 🛠️ Tecnologías y Librerías Utilizadas
*   🐍 **Python** (Lenguaje principal)
*   📊 **Pandas & NumPy** (Manipulación, limpieza y transformación de datos)
*   📈 **Matplotlib & Seaborn** (Visualización avanzada de datos e insights geográficos/temporales)
*   🤖 **Scikit-Learn** (Escalamiento de datos, K-Means Clustering y Regresión Lineal)
*   📉 **Statsmodels** (Prueba de estacionariedad ADF y Modelado de Series de Tiempo ARIMA)

---

## 📌 Parte 1: Integración y Limpieza de Datos (Pipeline de Datos)
Se diseñó un pipeline para unificar y limpiar fuentes de información provenientes de múltiples tablas relacionales:
*   **FACT_SALES (`Ventas`)**: Transacciones con cantidades, ingresos y regiones.
*   **DIM_CALENDAR (`Calendario`)**: Dimensión temporal organizada por años, meses y semanas.
*   **DIM_PRODUCT (`Productos`)**: Catálogo con marcas, descripciones, formatos y segmentos.
*   **DIM_CATEGORY (`Categorías`)**: Catálogos de las categorías de negocio principales.

### 🔧 Acciones de Limpieza Clave:
*   Estandarización de códigos de producto (`ITEM_CODE`) mediante expresiones regulares para extraer IDs alfanuméricos válidos.
*   Eliminación de inconsistencias, nulos y espacios en blanco en categorías y segmentos.
*   Normalización y ordenamiento cronológico de la serie de tiempo global.
*   Acotamiento del periodo global analizado a semanas con registros de ventas reales consistentes.

---

## 📊 Parte 2: Análisis Exploratorio de Datos (EDA)
*   **Análisis de Distribución**: Se identificó un sesgo pronunciado hacia la izquierda en el volumen de unidades vendidas de todas las categorías, reflejando alta frecuencia de transacciones de volumen bajo-medio con picos de demanda estacionales.
*   **Concentración Regional**: Se evidenció un liderazgo indiscutible de la región **TOTAL AUTOS SCANNING MEXICO**, concentrando la mayor parte de las unidades vendidas a nivel nacional.
*   **Dominio de Categoría**: La categoría **CLORO** y la marca **CLORALEX** representan el pilar fundamental del negocio tanto en volumen físico como en ingresos económicos.

---

## 🎯 Parte 3: Segmentación Estratégica con K-Means
Implementación del algoritmo de aprendizaje no supervisado **K-Means** sobre variables estandarizadas de rendimiento comercial (Unidades vendidas, Valor total, Promedio de ventas semanales) para categorizar de manera óptima el negocio:

*   **Clustering por Categoría (2 Grupos)**:
    *   *Cluster 1 (Líder Absoluto)*: **CLORO**, caracterizado por ventas masivas y alta rotación.
    *   *Cluster 0 (Nicho/Soporte)*: **FABRIC TREATMENT**, **SANITIZANTE** y **PRELAVADOR** (ventas estables de menor escala).
*   **Clustering por Marca (3 Grupos)**:
    *   *Cluster 0 (Soporte/Nicho)*: La gran mayoría de marcas competidoras (*Vanish*, *Clorox*, *Oxi Clean*) con volúmenes de rango bajo a medio.
    *   *Cluster 1 (Líder de Mercado)*: **CLORALEX** posicionado de forma exclusiva en volumen y valor sobresalientes.
    *   *Cluster 2 (Alta Frecuencia/Bajo Ticket)*: **CLORALUZ**, caracterizado por un alto promedio de ventas semanales por artículo, pero con ingresos totales acumulados marginales.

---

## 📉 Parte 4: Modelación Predictiva (Machine Learning vs. Series de Tiempo)
Para evaluar y pronosticar con precisión las últimas **23 semanas de prueba**, se entrenaron de forma independiente y recursiva dos metodologías por cada categoría:

1.  **Regresión Lineal Múltiple con Rezagos (Lags & Promedios Móviles)**: Incorpora inercia de corto plazo evaluando las ventas de 1, 2 y 3 semanas previas.
2.  **Modelo de Series de Tiempo ARIMA**: Configurado dinámicamente según la prueba de estacionariedad de Dickey-Fuller Aumentada (ADF) y optimizado mediante criterios de información (AIC/BIC).

### 🏆 Comparativa de Rendimiento (WAPE % - Set de Prueba):

| Categoría | WAPE Regresión Lineal | WAPE ARIMA | Modelo Ganador |
| :--- | :---: | :---: | :---: |
| **CLORO** | 13.81% | **12.43%** | 🔴 **ARIMA** |
| **FABRIC TREATMENT** | 9.67% | **8.19%** | 🔴 **ARIMA** |
| **PRELAVADOR** | 13.60% | **6.54%** | 🔴 **ARIMA** |
| **SANITIZANTE** | **22.96%** | 36.50% | 🟢 **Regresión con Rezagos** |

*   **Insight de Modelado**: Los modelos **ARIMA** capturan perfectamente la tendencia e inercia a largo plazo en categorías consolidadas con alto volumen, logrando un error sobresaliente de **6.54%** en *Prelavador*. Por otro lado, la **Regresión Lineal con Rezagos** es óptima para amortiguar la alta volatilidad y baja densidad transaccional en categorías como *Sanitizante*.

---

## 💼 Resultados e Impacto de Negocio
*   ✔️ **Estrategia de Inventario Optimizada**: Reducción de costos de almacenamiento al usar modelos predictivos especializados para prever stocks de seguridad exactos por categoría.
*   ✔️ **Mitigación de Quiebres de Stock**: Blindaje logístico del producto estrella (Cloralex) gracias al pronóstico preciso del modelo ARIMA.
*   ✔️ **Enfoque de Recursos**: Priorización de campañas de Marketing y Distribución enfocadas en el canal principal **TOTAL AUTOS SCANNING MEXICO**.
*   ✔️ **Estrategia de Portafolio**: Identificación de la viabilidad financiera de productos de alta rotación y bajo margen como *Cloraluz*.

---

## 🧠 Habilidades Demostradas
*   Data Science & Data Wrangling (Python, Pandas, NumPy)
*   Clustering No Supervisado (K-Means, Elbow Method, Silhouette analysis)
*   Predicción con Series de Tiempo (ARIMA, ADF Test, Stationary analysis)
*   Modelos de Machine Learning Supervisado (Linear Regression, Feature Engineering with Lags)
*   Evaluación de Modelos Matemáticos (MAE, RMSE, WAPE)
*   Storytelling de Datos y Visualización Comercial (Seaborn, Matplotlib)
