# Análisis Exploratorio de Datos (EDA) y Modelado: ComercioYA

## 1. Descripción del Proyecto
Este repositorio documenta el Análisis Exploratorio de Datos (EDA) realizado sobre una muestra histórica de 500 clientes de la plataforma ComercioYA. El objetivo del estudio fue evaluar patrones de compra, frecuencia de visitas, montos gastados y preferencias de categoría para entender los impulsores de venta del negocio. 

La conclusión principal del análisis es que las variables de interacción actuales no poseen la fuerza estadística necesaria para predecir el monto de gasto de los usuarios, lo que exige una reevaluación estratégica de las métricas recopiladas.

## 2. Calidad de Datos y Estadística Descriptiva
Durante la fase de inspección y limpieza de datos, se aplicaron las siguientes técnicas:
* **Imputación de Datos:** Se detectaron valores faltantes en las columnas `edad` (3.2%) y `categoria_favorita` (3.2%). Estos datos fueron tratados mediante técnicas de imputación utilizando la mediana para asegurar la integridad de los modelos posteriores.
* **Análisis de Dispersión:** Se comprobó la ausencia de valores extremos (outliers) mediante el cálculo del Rango Intercuartílico (IQR) y la visualización con Boxplots. La distribución de los montos no presentó anomalías.
* **Tendencia Central:** La media general del monto de compra se situó de manera uniforme a lo largo del espectro de precios.

## 3. Correlación y Modelado Predictivo
Se analizó la relación matemática entre las variables numéricas para evaluar su capacidad predictiva:
* **Análisis de Correlación (Pearson):** La matriz de correlación demostró coeficientes cercanos a 0, indicando una nula relación lineal entre factores como la frecuencia de visitas y un mayor volumen de compras.
* **Regresión Lineal Simple:** Se ajustó un modelo utilizando las visitas mensuales para predecir el monto total, arrojando un $R^{2}$ cercano a cero y un Valor P superior a 0.05 (falta de significancia estadística).
* **Regresión Múltiple:** Se incorporaron las variables de `edad` y `compras realizadas`, demostrando nuevamente que no explican la varianza en el monto de compra y arrojando altos márgenes de Error Cuadrático Medio y Error Absoluto Medio.

## 4. Insights Visuales Avanzados
Se utilizaron bibliotecas como Seaborn y Matplotlib para confirmar visualmente los resultados estadísticos:
* **Distribución por Categorías:** Mediante gráficos de Violinplot y FacetGrid, se observó que la densidad de gasto y el perfil demográfico son consistentes en todas las categorías (Electrónica, Ropa, Hogar, Deportes).
* **Densidad Conjunta:** Los gráficos hexagonales (Jointplot) mostraron una masa de clientes homogénea, confirmando la independencia de las variables demográficas frente al monto gastado.

## 5. Conclusiones y Recomendaciones Estratégicas
* **Falta de Capacidad Predictiva:** Segmentar campañas de marketing basándose únicamente en la "edad" o "cantidad de visitas" no generará un retorno de inversión óptimo.
* **Homogeneidad del Catálogo:** El comportamiento de gasto constante en todas las categorías indica una confianza generalizada de los clientes en la plataforma.
* **Recomendación Técnica:** Para construir modelos de Machine Learning efectivos a futuro, se sugiere a la Dirección Estratégica implementar nuevas herramientas de rastreo web.
* **Nuevas Métricas Propuestas:** Es necesario comenzar a medir el tiempo de permanencia por sesión, la tasa de abandono de carrito, el uso de cupones de descuento y el origen del tráfico.
