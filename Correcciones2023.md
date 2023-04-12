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
* Los hallazgos presentados no son tal cosa, están describiendo características del problema que ya introdujeron previamente.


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


## Grupo 5

Integrantes.

* Diego Bressan
* David Giovannini

### TP1

**Nota**: Reprobado

**Observaciones**:

* El tratamiento de la variable a predecir no lo hicieron, lo están tratando como si sería un problema de regresión. Todo lo que hicieron a partir de eso hace que el trabajo no tenga mucho sentido.
* Hay errores de redacción, secciones incompletas.
* Solamente muestran la distribución de las variables de entrada, pero no hay conclusiones ni análisis respecto al impacto en la variable de salida porque está mal codificada esta última. Tampoco analizaron valores raros, etc.
* Las variables numéricas que dicen que van a usar no deberían utilizarlas, dado que la suma permite predecir el target y sería información que no está disponible al momento de predecir.
* No incluyeron ningún análisis de correlaciones, por lo que las conclusiones que sacan sobre esto no tienen sustento.
* El conjunto de datos que terminaron usando es solo una parte de lo que mandaron para validar. El total de filas era de 7000 pero solamente tienen 1000, y algo similar pasa con las columnas.
* REHACER LA ENTREGA.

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