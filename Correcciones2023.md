# Feedback por grupo

## Grupo 1

Integrantes.

* Ricardo Canavese
* Lautaro Muller
* Gastón Sorati

### TP1

**Nota**: Aprobado

**Observaciones**:

* El trabajo tiene muchos puntos para corregir, hay cuestiones del enunciado que no fueron tenidas en cuenta y errores de redacción, etc.
* El requirements es el resultado de un freeze y no está bueno. Deberían incluir solamente los paquetes instalados por ustedes.
* Las conclusiones que sacan sobre el desbalance del problema son erróneas. Es casi nulo, por lo que podrían usar accuracy en este caso por ejemplo.
* El análisis individual de cada variable de entrada solo lo hacen con una variable que es la aerolínea, deberían hacerlo con el resto también. Las conclusiones están mal redactadas. En el gráfico que muestra pareciera que lo que en realidad querían ver es el porcentaje o relación de vuelos demorados, más que la cantidad de cada uno. Por qué no graficaron eso directamente?. Tampoco analizan si tienen valores raros.
* Para calcular el one hot de una variable recuerden que lo tienen implementado como un preprocessor en sklearn, no hace falta que lo hagan a mano.
* No verificaron si había outliers en las variables de entrada, tampoco la distribución de las variables numéricas.
* La tabla con las correlaciones no es una matriz de confusión.
* Respecto a las hipótesis la mayoría son erróneas o no tienen fundamento. Para demostrar que la hipótesis es cierta, deberían haber graficado la proporción de vuelos demorados y no la cantidad. Así como está el gráfico la conclusión es incorrecta. En la segunda hipótesis, los datos están agrupados alreves. Si querían mostrar eso, deberían haber agrupado por aerolínea en los distintos días y graficar la proporción de vuelos más que la cantidad. En la tercera y cuarta hipótesis sucede lo mismo, deberían haber mostrado proporción y no cantidad absoluta. Cómo saben que de esos vuelos no se demoran más simplemente porque hay más de ese tipo?
* Crearon una variable nueva, pero no justificaron por qué tendría sentido hacerlo.


### TP2

**Nota**: Aprobado

**Observaciones**:

* El notebook tiene un error al querer mostrar uno de los árboles generados (no agregaron graphviz al requirements.txt).
* Hubiese estado bueno que exploren parámetros en gradient boosting también usando grid_search. No notaron que si aumentaban la cantidad de estimadores, los resultados podrían mejorar?.
* En general no se observa que incluyan conclusiones respecto a por qué los parámetros resultantes son los que mejor funcionan en cada modelo.
* En el caso del grid search con árboles no tiene sentido, le están pasando simplemente un valor fijo por cada parámetro. Además, eligieron random_state como un parámetro para el modelo?. Pareciera que no investigaron para que sirve cada parámetro.
* La conclusión sobre los diagramas de dispersión es correcta, no obstante se hubiese esperado que prueben hacer algo diferente para intentar ver si el modelo tenía ciertos patrones en los errores. Ejemplo: generar un gráfico por cada tipo de error, hacerlo con un porcentaje random de los datos, etc."

### TP3

**Nota**: Aprobado

**Observaciones**:

* Están los resultados con el conjunto de test y las imágenes clasificadas correcta e incorrectamente, pero no están las conclusiones finales.
* No quedó del todo claro que buscaron probar entre una configuración/arquitectura y otra.
* Usaron siempre dropout de entrada, no se les ocurrió probar sin usarlo?
* No quedó del todo claro si mirarían finalmente la métrica F1 o los valores en la matriz de confusión.

***



## Grupo 2

Integrantes.

* Facundo Manero
* Juana Sabena
* Juan Ignacio Schaberger

### TP1

**Nota**: Aprobado

**Observaciones**:

* El trabajo está muy bien organizado, prolijo y con decisiones bien fundamentadas. El trabajo previo de armado del conjunto de datos está muy bien.
* El desbalance que notan es correcto, pero no necesariamente implicaría "underfitting". Hay que tener cuidado con la métrica que van a elegir.
* Podrían haber normalizado los tiempos de vuelta por circuito para comparar valores diferentes. Por otro lado, en muchos de los gráficos cuando analizan la relación de una variable de entrada con la de salida, pareciera que lo que en realidad querían ver es el porcentaje o relación podios, más que la cantidad. Por qué no graficaron eso directamente?.
* No consideraron crear nuevas variables en base a los datos disponibles o no se les ocurrió ninguna?

### TP2

**Nota**: Aprobado

**Observaciones**:

* Muy bien usado el cumsum para calcular las features históricas.
* En un punto mencionan que hacer búsqueda de hiper parámetros es buena práctica para reducir el overfitting en los modelos. Eso no es necesariamente así, debido a que si los parámetros que se seleccionan no eliminan o incluso peor, favorecen, el sobre-entrenamiento, se estaría igualmente incluyendo dicho efecto.
* En la exploración de hiper-parámetros no contemplaron ver si dándole distintos pesos a las clases los resultados mejoran, debido al desbalanceo de los datos.
* No mencionan conclusiones respecto al uso de PCA o no, en términos de métricas, desempeño, interpretabilidad del modelo, etc.
* El uso de los distintos conjuntos de datos pareciera que no quedó del todo claro. La idea era que utilicen train y validation para entrenar y luego ver como funciona el modelo en un conjunto de datos que no vio, y a su vez poder contrastar entre los distintos modelos. Ahí podían detectar overfitting por ejemplo, que es algo que en algunos modelos se dio pero no lo destacaron. Finalmente, cuando queremos arriesgar un valor de cómo va a funcionar el modelo en general, la idea era que reporten el valor de test (dado que el valor de validation ya lo estuvieron usando para elegir el modelo).


### TP3

**Nota**: Aprobado

**Observaciones**:

* Muy bien organizada la experimentación de los distintos modelos, modificando de una cosa a la vez y seleccionando conclusiones parciales respecto a esto. Bien las conclusiones generales también.
* En una de las conclusiones parciales mencionan "diferencia significativa". Tengan cuidado con esa frase porque se interpreta generalmente como significancia estadística, para lo cual deberían haber planteado un test de hipótesis y corroborarlo objetivamente.
* Usaron siempre dropout de entrada, no se les ocurrió probar sin usarlo?
* Faltó incluir un análisis de las métricas del modelo en el dataset de test, solo lo usaron para ver algunas imágenes de aciertos y fallos.

***



## Grupo 3

Integrantes.

* Nicolás Dominguez
* Yair Lastra
* Matías Williner

### TP1

**Nota**: Aprobado

**Observaciones**:

* El desbalanceo que notan es correcto, pero no necesariamente implicaría "underfitting". Hay que tener cuidado con la métrica que van a elegir.
* Dicen que podrían eliminar filas con valores nulos, pero representan el 25% de los datos. Es un porcentaje considerable y deberían estudiar más a fondo esto antes de tomar esa determinación. 
* La correlación se pedía que se evalúe entre todos los pares de variables, no solamente con el target. Hay algunas correlaciones que se podrían destacar pero no mencionaron. La justificación de por qué creen que no hay variables correlacionadas con el target es incorrecta.
* En las hipótesis 2 y 3 la conclusión es incorrecta, debido a que si se compara el resultado de esa condición frente a la distribución original de los datos es totalmente al contrario de lo que dicen ustedes.
* Las rotaciones de las imágenes en este caso podrían no tener mucho sentido, dado que pareciera que todas las personas siempre estaban en la misma posición.
* Los hallazgos presentados no son tal cosa, están describiendo características del problema que ya introdujeron previamente.


### TP2

**Nota**: Aprobado

**Observaciones**:

* La justificación de las métricas elegidas es correcta, pero por qué no usar f1?
* Por qué se limitaron a hacer la exploración de hiper-parámetros al conjunto sin las variables creadas por ustedes?
* En la exploración de hiper-parámetros no contemplaron ver si dándole distintos pesos a las clases los resultados mejoran, debido al desbalanceo de los datos.
* En general no se observa que incluyan conclusiones respecto a por qué los parámetros resultantes son los que mejor funcionan en cada modelo.
* Hay modelos que están sobre-entrenando claramente, pero no es algo que hayan detectado.
* En un punto mencionan que hacer búsqueda de hiper-parámetros es buena práctica para reducir el overfitting en los modelos. Eso no es necesariamente así, debido a que si los parámetros que se seleccionan no eliminan o incluso peor, favorecen, el sobre-entrenamiento, se estaría igualmente incluyendo dicho efecto.
* La conclusión sobre los diagramas de dispersión es correcta, no obstante se hubiese esperado que prueben hacer algo diferente para intentar ver si el modelo tenía ciertos patrones en los errores. Ejemplo: generar un gráfico por cada tipo de error, hacerlo con un porcentaje random de los datos, etc.


### TP3

**Nota**: Aprobado

**Observaciones**:

* Por qué mencionan que van a utilizar f1, y luego guardan las métricas precision y recall en el entrenamiento?
* Las métricas las están calculando sobre 100 muestras nada más, podría sesgar un poco los resultados que están viendo.
* Faltó mencionar cual sería el mejor modelo en su opinión.
* ""Sin embargo, el modelo claramente está sobre-entrenando debido a que las métricas en el conjunto de entrenamiento tienen valor (casi) igual a 1."" -> Esto no es necesariamente cierto, depende del valor de validation. En ese caso en validation tenían 0.97, con lo cual algo de sobre-entrenamiento hay, pero es poco.
* Las rotaciones de las imágenes en este caso podrían no tener mucho sentido, dado que pareciera que todas las personas siempre estaban en la misma posición.
* Si bien al usar un batch_size las métricas empeoran, las métricas época a época se mostraron más estables, que no es algo que sucedía antes. Si bien a priori no es necesariamente malo, está bueno que lo noten y vean si pueden explotarlo de alguna otra manera. Por ejemplo, dejar ese valor y probar cambiar otra cosa, etc.
* Mencionan en las conclusiones parciales que el loss es malo o que en base a eso el modelo no es eficiente, recuerden que el loss es una forma que tenemos de medir el rendimiento del modelo y no necesariamente le damos interpretación a ese valor. Para eso justamente utilizamos las métricas como f1 o precision, que también las mencionan.

***


## Grupo 4

Integrantes.

* Alejandro Aiassa
* Pedro Fassanelli
* Ignacio Palmieri

### TP1

**Nota**: Aprobado

**Observaciones**:

* La conclusión sobre la métrica precision y el desbalanceo no es correcta, sería para accuracy lo que plantean.
* La tabla cruzada en la primera variable analizada muestran solamente algunos valores, es bueno el análisis pero deberían haber buscado alguna alternativa para cubrir todo el panorama. La conclusión que sacan prematuramente respecto a la variable de salida y los valores más comúnes de las variables de entrada no tiene sentido.
* Antes de analizar la correlación de las variables dicen que transforman variables categorías usando one_hot pero lo único que hacen es transformarlas a ordinales, lo cual no tiene sentido porque son nominales en su mayoría.
* No analizaron correlaciones altas entre pares de variables de entrada, como por ejemplo "repeated_guest" y "no_of_previous_bokings_not_canceled".
* No consideraron crear nuevas variables en base a los datos disponibles o no se les ocurrió ninguna?

### TP2

**Nota**: Aprobado

**Observaciones**:

* No termina de quedar del todo claro que métrica van a usar. La justificación de por qué accuracy no es válida está confusa.
* Los parámetros que intentan optimizar no tienen demasiado sentido: bajo que fundamento limitan la cantidad de entrenamientos del solver de la regresión logística por ejemplo?
* Al modificar el peso por clase, no se está haciendo un under-sampling (esto implicaría sacar ejemplos del dataset de la clase mayoritaria). Si bien esto lo abordaron con la regresión logística, hubiese estado bueno que lo exploren también en los otros métodos.
* La búsqueda de hiper-parámetros se debería haber repetido en los conjuntos de datos con las variables que agregaron ustedes. Al cambiar los datos, los parámetros óptimos podrían ser otros.
* El valor reportado finalmente debería ser midiendo el modelo seleccionado con el conjunto de test. En su caso, ese conjunto no lo utilizaron en ningún momento.
* Las conclusiones obtenidas a partir de los diagramas de dispersión y aciertos/errores del modelo no son correctas. Se esperaba que intenten encontrar relaciones/patrones respecto a los errores que comete el modelo.


### TP3

**Nota**: Aprobado

**Observaciones**:

* No está mal hacer el under-sampling, pero lo deberían haber hecho solamente en el dataset de train. De otra manera están cambiando la distribución original del problema, y no les va a permitir ver realmente como funciona el modelo en un escenario real (donde el desbalanceo existe como condición natural).
* Las rotaciones de las imágenes en este caso podrían no tener mucho sentido, dado que pareciera que todas las personas siempre estaban en la misma posición.
* Si bien entre modelo y modelo se mencionan algunas conclusiones, no se deja del todo claro cual fue la guía para ir probando las distintas arquitecturas o cambios que planteaban.
* Por qué seleccionaron ese modelo para hacer aumentación de datos y no otro?
* Muy bien por el armado de las tablas comparativas con los resultados por modelo, y bien también por decir explícitamente cuál es el modelo que consideraron funciona mejor. Tenía cierto overfitting que podrían haber mencionado.
* Hay una partición de los datos que no usaron nunca (validation), dado que usaron test como conjunto de validación en el entrenamiento.

***


## Grupo 5

Integrantes.

* Diego Bressan
* David Giovannini

### TP1

**Nota**: Aprobado (luego de re-entregar)

**Observaciones**:

* El tratamiento de la variable a predecir no lo hicieron, lo están tratando como si sería un problema de regresión. Todo lo que hicieron a partir de eso hace que el trabajo no tenga mucho sentido.
* Hay errores de redacción, secciones incompletas.
* Solamente muestran la distribución de las variables de entrada, pero no hay conclusiones ni análisis respecto al impacto en la variable de salida porque está mal codificada esta última. Tampoco analizaron valores raros, etc.
* Las variables numéricas que dicen que van a usar no deberían utilizarlas, dado que la suma permite predecir el target y sería información que no está disponible al momento de predecir.
* No incluyeron ningún análisis de correlaciones, por lo que las conclusiones que sacan sobre esto no tienen sustento.
* El conjunto de datos que terminaron usando es solo una parte de lo que mandaron para validar. El total de filas era de 7000 pero solamente tienen 1000, y algo similar pasa con las columnas.


### TP2

**Nota**: Aprobado (luego de re-entregar)

**Observaciones**:

* Aplican one-hot a variables que son boolenas, no tiene sentido hacer esto.
* La elección de la métrica no es apropiada, no se trata de un problema binario y las clases están desbalanceadas. En ningún momento se mencionan estas características.
* Hay errores ortográficos y de redacción en el informe.
* Para la exploración de hiper-parámetros no se utilizó la búsqueda en grilla, que permite optimizar varios hiper-parámetros a la vez. No se dan conclusiones sobre los valores que mejor funcionaron en cada método.
* El valor reportado finalmente debería ser midiendo el modelo seleccionado con el conjunto de test. En su caso, ese conjunto no lo utilizaron en ningún momento.
* No se aportan conclusiones respecto a la utilización del método PCA, ventajas/desventajas, etc.
* No se realizó el análisis propuesto del error usando los diagramas de dispersión.


### TP3

**Nota**: No aprobado

**Observaciones**:

* Incompleto, solo se incluyeron experimentos utilizando MLP.
* REHACER LA ENTREGA.

***



## Grupo 6

Integrantes.

* Ulises Cravero
* Nicolás Pautasso

### TP1

**Nota**: Aprobado

**Observaciones**:

* Se analizó la distribución de las variables de entrada, pero no se buscaron valores raros ni se estudió el impacto en la variable de salida.
* El análisis de valores anómalos se podría haber realizado utilizando gráficos de caja y métodos estadísticos tradicionales.
* No se incluyó la variable target en el análisis, están mirando m1_kddiff en lugar de kddiff que sería lo que quieren predecir.
* Lo que están planteando en las hipótesis, además de estar utilizando la variable de salida incorrecta, es lo mismo que se calcula en la correlación del análisis anterior. No aporta más conocimiento al que había previamente.
* No consideraron crear nuevas variables en base a los datos disponibles o no se les ocurrió ninguna?
* Deben rehacer los puntos que involucren a la variable target correcta.


### TP2

**Nota**: Aprobado

**Observaciones**:

* Mezclaron los conjuntos de datos cuando realizaron los distintos experimentos, a veces validación y a veces test. La idea es que para comparar siempre se use validación, y test para reportar resultados finales al cliente.
* No están visualizando los resultados en train, por lo que no pueden determinar si el modelo está sobre-entrenando o no.
* No aportan conclusiones sobre por qué los modelos funcionan mejor con los parámetros optimizados.
* Las conclusiones del primer gráfico de dispersión no son del todo correctas, se están evaluando los errores y no la distribución de la clase objetivo.


### TP3

**Nota**: Aprobado

**Observaciones**:

* Muy bien en general las conclusiones que obtuvieron de los modelos.
* Usaron accuracy como métrica general, aunque el problema estaba desbalanceado.
* No mencionaron cual sería el modelo que según ustedes funcionaría mejor.
* Hubiese estado bueno que dejen en el notebook todas las alternativas que probaron.
* Bien por probar varios modelos pre-entrenados.

***



## Grupo 7

Integrantes.

* Luis Boschetto
* Franco Fornasero

### TP1

**Nota**: Aprobado

**Observaciones**:

* La aclaración de como procesar el conjunto de datos está buena. La decisión que tomaron es correcta.
* No justifican por qué no usarían variables como el nombre del torneo o del jugador, así como el país del mismo.
* La conclusión respecto a como impacta el ranking de los jugadores en la variable de salida no es del todo precisa. Lo que se observa es que la diferencia en el ranking pareciera dar claridad respecto a quien será el ganador. Este gráfico da una buena idea de que crear una variable que sea ranking_diff podría ser una muy buena opción. Hay valores raros que llaman la atención pero no mencionaron nada al respecto, como edad de jugadres mayor a 60 años, o número de partido igual a 1701.
* Deberían considerar aplicar normalizaciones a los datos para estandarizar los rangos de las distintas variables.
* El gráfico de correlaciones no se puede generar por que hay un error en el código. Están queriendo analizar la correlación de las variables sin hacer la transformación previa.
* La validación de la hipótesis se debería haber realizado con los datos, mediante algún nuevo análisis. Si en su caso se responde con los gráficos o análisis previo, en realidad no son grandes aportes. Se podría haber intentado analizar múltiples condiciones al mismpo tiempo, como por ejemplo que jugadores con mayor edad que están en un ranking más alto suelen ganar una mayor cantidad de partidos.
* No consideraron crear nuevas variables en base a los datos disponibles o no se les ocurrió ninguna?

### TP2

**Nota**: Aprobado

**Observaciones**:

* Los parámetros que intentan optimizar no tienen demasiado sentido: bajo que fundamento limitan la cantidad de entrenamientos del solver de la regresión logística por ejemplo?
* En la elección de la métrica, faltó mencionar que el conjunto de datos está balanceado y por eso podrían usar esa métrica sin problemas.
* Entre los distintos métodos y variantes (con FE o sin, con PCA y sin) se comparan resultados, pero no se aportan conclusiones.
* El uso de los distintos conjuntos de datos pareciera que no quedó del todo claro. La idea era que utilicen train y validation para entrenar y luego ver como funciona el modelo en un conjunto de datos que no vio, y a su vez poder contrastar entre los distintos modelos. Ahí podían detectar overfitting por ejemplo. Finalmente, cuando queremos arriesgar un valor de cómo va a funcionar el modelo en general, la idea era que reporten el valor de test (dado que el valor de validation ya lo estuvieron usando para elegir el modelo).
* No se realizó el análisis propuesto del error usando los diagramas de dispersión.

### TP3

**Nota**: No entregado