Informe de segmentación de clientes con K-Means















Benjamín Riveros
Machine learning
MATIAS EZEQUIEL ARRIOLA ARAVENA














1. Introducción
En este trabajo se aplicó K-Means para agrupar clientes según distintos datos financieros y personales. La idea principal fue encontrar patrones que permitieran diferenciar niveles de riesgo y entender mejor el comportamiento de los clientes dentro del dataset.

2. Preparacion de los Datos
2.1 Datos faltantes y limpieza
Al revisar el dataset se encontraron columnas con bastantes valores faltantes, especialmente las que describen áreas comunes de viviendas, algunas con cerca de un 70% de ausencia.
Para preparar los datos:
Se rellenaron los valores numéricos con la mediana.
Se completaron las variables categóricas con la moda.
Se aplicó One-Hot Encoding a las columnas categóricas.
Se escalaron todas las variables numéricas para que tuvieran una escala comparable.


Después del preprocesamiento, el dataset final quedó compuesto por 246 columnas.

2.2 Elección del número de clusters
Mediante el método del codo, se observó que K=3 o K=4 eran opciones adecuadas. Se decidió utilizar K=3, ya que ofrecía una segmentación clara y fácilmente interpretable.
La distribución final fue:
Cluster 1: 231,599 clientes
Cluster 0: 52,074 clientes
Cluster 2: 23,838 clientes






3. Caracterización de los Clusters
Cluster 0 que tiene Ingresos bajos, posible desempleo y bajo riesgo
Este grupo presenta:
Ingresos y créditos más bajos.
Una tasa de incumplimiento baja (0.0544).
Valores extremadamente altos en DAYS_EMPLOYED, lo cual en este dataset suele representar desempleo o una situación laboral particular.
Bajo número de hijos.


A pesar de las limitaciones económicas se observa un comportamiento crediticio estable.
Cluster 1 – Ingresos medios, personas jóvenes y mayor riesgo
Características principales:
Ingresos y montos de crédito intermedios.
Es el grupo más joven.
Presenta el mayor número de hijos.
Su antigüedad laboral indica empleo activo.
Tiene la tasa de incumplimiento más alta (0.0893).


El riesgo elevado podría relacionarse con la combinación de edad, cargas familiares y presión financiera.
Cluster 2 – Ingresos altos, créditos altos y bajo riesgo
En este cluster se observan:
Los ingresos y créditos más altos del conjunto.
Una tasa de incumplimiento baja (0.0551).
Valores altos en DAYS_EMPLOYED, aunque no tan extremos como en el Cluster 0.


El grupo muestra estabilidad financiera.





4. Preguntas y respuestas del análisis
1. ¿Qué segmentos fueron identificados?
El Cluster 0 corresponde a clientes de bajos ingresos, con créditos pequeños y posibles situaciones de desempleo, pero que presentan un riesgo bajo. El cluster 1 agrupa a personas más jóvenes, con ingresos medios y con hijos, siendo el segmento con mayor riesgo de incumplimiento. Por ultimo el cluster 2 reúne a clientes con ingresos altos, créditos más elevados y un riesgo bajo, mostrando una mayor estabilidad financiera.


2. ¿Qué conclusiones generales se obtuvieron?
El riesgo de incumplimiento no sigue una relación directa con los ingresos.
El grupo de ingresos intermedios es el de mayor riesgo, mientras que los ingresos bajos y altos se comportan de manera similar y con riesgo reducido.
Factores como la estabilidad laboral y el número de hijos parecen influir más en el riesgo que el nivel de ingresos.
Conclusión
Dividir el mercado nos dejó ver tres grupos de compradores con distinciones marcadas en cuánto ganan, su seguridad en el trabajo y la posibilidad de no pagar. Dichos hallazgos son útiles para crear planes de préstamo más exactos y hechos a la medida de cada clase de persona, optimizando así el manejo de peligros y la comprensión de sus hábitos de dinero.