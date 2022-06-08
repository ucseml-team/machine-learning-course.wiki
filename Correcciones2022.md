# Feedback por grupo

## Grupo 1

Integrantes.

* Paula Cassina
* Florencia Giay
* Gonzalo Knoll.

### TP1

**Nota**: Aprobado

**Observaciones**:

* Los histogramas se deben usar con variables continuas.
* El documento es muy prolijo. 
* Hablan de desbalance en las variables de entrada con conclusiones no muy acertadas.
* Para la parte de hallazgos podrían haber nombrado cuestiones mas cercanas a una mirada de negocios (por ejemplo, el 85% de los clientes terminó la facultad, esto significa que los clientes de la agencia no son una representación del resto de la comunidad. El "desbalanceo" en sí no es la mejor forma de contar el hallazgo (de paso, no es cierta la conclusión que sacan al respecto))

### TP2

**Nota**: Aprobado

**Observaciones**:

* La elección de la métrica está bien, aunque no mencionan nada respecto al problema que podría generar el desbalanceo (que en su caso es menor).
* El procesamiento aplicado a la variable "anual_income" no es del todo incorrecto, pero la variable 'social_class' que crean es de tipo ordinal (podrían haberla dejado como estaba en lugar de hacer OHE). Hubiese estado bueno probar otras técnicas de FE sobre esa misma variable, u otras.
* Recuerden que para la exploración de hiper-parámetros pueden usar grid_search.


### TP3

**Nota**: Destacado

**Observaciones**:

* Excelente trabajo, muy bien organizado y estructurado. Las conclusiones son claras y acertadas. 
* Hubiese estado bueno que incorporen en cada experimento la medida final para el dataset de train y test, de forma que sea más fácil evaluar analíticamente los valores. 
* La normalización no hubiese sido del todo necesaria dado que todas las imágenes están en el mismo rango.

## Grupo 2

Integrantes.

* Carena Pablo
* Cominotti Mauro
* Buffet Emiliano

### TP1

**Nota**: Aprobado

**Observaciones**:

* En algunas situaciones analizaron las variables con histogramas, diviendo por clase. Esto está bien, pero hubiese sido interesante que analicen la distribución también (tal como lo hicieron con la variable job en el segundo gráfico.)
* En el segundo gráfico de la variable job, que presenta 3 sub-gráficos, resulta un poco confuso que se cambie el orden de los valores en el eje x.
* Revisar conclusiones de la variable loan y housing! Los datos parecieran no decir lo mismo. Prueben graficar los valores relativos por cada clase, para ver si se mantienen las proporciones o no.
* La justificación de scaling está bien, pero tendrían que tener cuidado con el valor final de esa variable respecto a las otras (por ejemplo, las que se van a generar con one hot encoder).
* El gráfico de barras del punto 4.1 es un tanto confuso, no se suelen utilizar barras dobles con valores complementarios (hay información redundante).
* Faltó aclarar que acción tomarían con los valores faltantes de las variables mencionadas en el punto 4.2)
* Revisar conclusión sub-hipótesis 1 de la hipótesis 2 planteada. Contrastar respecto a distribución original de los datos.

### TP2

**Nota**: Aprobado

**Observaciones**:

* El formato de entrega se respetó, pero ojo que post-entrega rompieron el requirements (tiene **collections** y **warnings**, que no son paquetes de pip).
* La elección de la métrica está bien, se podría mencionar también que utilizar esa sola podría ser confuso (si bien algo mencionan, no aclaran el motivo de manera precisa). La justificación es que si el modelo tiene una precisión perfecta, no nos dice nada respecto a cuántos casos está encontrando realmente (si lo hace con muy pocos, tal vez el modelo no sirve).
* La justificación que dieron no es correcta respecto a por qué no hicieron "feature engineering". Podrían haber probado la utilización de QuantileTransformer incluso con datos que no sean decimales. También podrían haber pensando en extraer features a partir de otras, utilizando las hipótesis del TP 1 por ejemplo. Por qué decidieron no utilizar la variable "default"?
* La sección "OVERFITTING" tiene varios errores: lo que muestran en el eje **y** es accuracy, y no precision. Esto deberían haberlo notado debido a los valores previos. Al usar accuracy en lugar de precision, las conclusiones que sacan no aportan mucho, porque lo que están viendo en muchos casos es que el modelo predice siempre la clase mayoritaria (al igual que pasaba antes). En todos los gráficos también está mal el eje **x** (dice cantidad de vecinos pero eso es válido solo para kNN). En el punto "Curva para Árbol de decisión" hay un error, se menciona que el modelo es KNN pero en realidad son árboles. En ese mismo gráfico el valor no cae a 0 como dicen, está en 0.89 que es cercano al valor inicial en términos numéricos.
* La selección del mejor modelo se hizo mirando el conjunto de test, recuerden que para evitar introducir un sesgo se debería evitar esto y usar solo train y validation (luego test únicamente para informar un valor final esperado).
* Recuerden que para la exploración de hiper-parámetros pueden usar grid_search.

### TP3

**Nota**: Aprobado

**Observaciones**:

* El trabajo está bastante bien, aunque no respetaron lo que se pedía de subir el último commit con las salidas del notebook. Además de eso, rompieron el requeriments.txt nuevamente (sklearn). 
* La normalización no hubiese sido del todo necesaria dado que todas las imágenes están en el mismo rango. 
* Faltan algunas conclusiones respecto a las comparativas de modelos, y lo que se veía en las gráficas daba para argumentar decisiones de qué convenía explorar, etc. Si bien exploraron variar el dropout, también se podrían haber explorado más combinaciones de capas, filtros, tamaños de filtros, etc.

## Grupo 3

Integrantes.

* Ignacio Busso
* Lucas Copes
* Jesica Heit.

### TP1

**Nota**: Aprobado

**Observaciones**:

* One hot no debiera usarse en variables booleanas.
* La sección de hipótesis y las hipótesis mismas no son muy claras. (que dos variables se correlacionan no es una buena hipótesis, quizas aventurar el porqué sucede si). En esta sección los gráficos no se condicen con los expresa en palabras.
* Los hallazgos no son interesantes desde un punto de vista de negocios.

### TP2

**Nota**: Aprobado

**Observaciones**:

* Realizaron la separación de los distintos conjuntos, pero en su caso el dataset ya tenía un conjunto de test. Podrían haberlo utilizado y partir train en 2 simplemente.
* Recuerden que para la exploración de hiper-parámetros pueden usar grid_search.


### TP3

**Nota**: Destacado

**Observaciones**:

* Excelente trabajo, muy bien con la profundidad que trataron y pensaron las distintas alternativas. Muy bien también por explorar conceptos y teorías no mencionadas en clase. 
* La teoría dice que se puede aproximar cualquier función con una sola capa, no una sola neurona. 
* Faltaría la conclusión sobre qué learning_rate es más conveniente utilizar. 
* Hay algunos typos y textos en las conclusiones que no corresponden. 
* Cuando van a probar el tamaño del filtro, por qué no se utilizó el número de filtros que mejores resultados dió?. 
* Tiene sentido un kernel de (1, 1)?.

## Grupo 4

Integrantes.

* Manuel Musso
* Jose Manzo
* Andrés Spahn

### TP1

**Nota**: Aprobado

**Observaciones**:

* Estaría bueno que muestren una descripción general del conjunto de datos al principio: cantidad de filas y columnas, mostrar algunos ejemplos, etc.
* Es recomendable respetar los mismos colores para las clases en distintos gráficos
* En algunas situaciones analizaron las variables con histogramas, diviendo por clase. Esto está bien, pero hubiese sido interesante que analicen la distribución también.
* En las transformaciones, para el caso de Credit_Product mencionan que "También se eliminan los valores en Null.". En qué valores quedarían esos nulls? Es eso lo que quieren?
* La correlación con variables categóricas nominales no es del todo correcta, por esa misma razón mencionan previamente que harán transformaciones del estilo one hot encoder.
* Alguna conclusión sobre la validación de la hipótesis realizada?

### TP2

**Nota**: Aprobado

**Observaciones**:

* La elección de la métrica está bien, pero no aclaran nada de que mirar solamente precision puede ser confuso. Si el modelo dice muy pocas veces True y acierta, la métrica podría dar muy alta a pesar de que tal vez no es útil.
* Para realizar la ingeniería de variables, se podría haber utilizado el QuantileTransformer que provee sklearn directamente. La distribución resultante es uniforme en la mayoría de los casos, a pesar de que dicen que podría ser normal o uniforme.
* Las conclusiones sobre los experimentos en general están bien, pero la exploración de hiper-parámetros se puede hacer para intentar mejorar los resultados y no corregir "problemas" del modelo únicamente.
* La selección del mejor modelo se hizo mirando el conjunto de test, recuerden que para evitar introducir un sesgo se debería evitar esto y usar solo train y validation (luego test únicamente para informar un valor final esperado).
* Recuerden que para la exploración de hiper-parámetros pueden usar grid_search.

### TP3

**Nota**: Aprobado

**Observaciones**:

* El trabajo en general está bien, pero las conclusiones son muy breves. Tampoco se exploraron distintas configuraciones para cada arquitectura. 
* La normalización no hubiese sido del todo necesaria dado que todas las imágenes están en el mismo rango.
* Hay errores en la redacción. 
* No se incluyó la visualización de 2 imágenes de cada tipo con aciertos y errores, tal como se pedía en el enunciado. Tampoco hay una comparativa de cómo funcionaron los modelos por cada clase.

## Grupo 5

Integrantes.

* Yacovino, Juan M

### TP1

**Nota**: Aprobado

**Observaciones**:

* Los histogramas se deben usar con variables continuas.
* El notebook está desprolijo, los gráficos de torta no ayudan a ver relaciones y la ausencia de labels "humanos" en los ejes hacen ilegible cada uno de los gráficos.
* El tratamiento de las variables categoricas es incorrecto, debieras usar OHE o similar. Esto seguramente es el motivo de que no existan correlaciones. (btw, correlation is not causation)
* Muy buenos los hallazgos e hipótesis.

### TP2

**Nota**: Aprobado (entregado fuera de plazo)

**Observaciones**:

* Se respetó el formato de entrega, aunque había un error un una celda que no permitía la ejecución completa.
* La elección de la métrica está bien, pero no se aclara nada de que mirar solamente recall puede ser confuso. Si el modelo dice siempre True, la métrica podría dar muy alta a pesar de que tal vez no es útil.
* La comprobación entre la utilización o no de las técnicas de FE se hace mirando los resultados en el conjunto de entrenamiento. Se debería analizar mirando validation, para ver si la técnica no hace que el modelo sobre-entrene.
* Para comparar los distintos modelos ssucede algo similar a lo que ocurrió con la comparativa de usar o no FE: se sacan conclusiones mirando el conjunto de train únicamente. Además de esto, cuando se analizan los valores de los distintos hiper-parámetros, se verifica los resultados contra el conjunto de test. Esto no es correcto tampoco, debería usarse para reportar los valores finales únicamente.

### TP3

**Nota**: Destacado

**Observaciones**:

* Muy buen trabajo!. Las conclusiones son en general acertadas y elaboradas. Bien con la justificación de la métrica seleccionada!
* Hubo un error en la descripción de las imágenes, son de 28x28 y no de 25x25. 
* Hay que tener cuidado al sacar algunas conclusiones (ejemplo: "Si se seguiria entrenando problamente se mejore la métrica pero no mucho mas."), en todo caso hay que justificar por qué.
