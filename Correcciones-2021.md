# Feedback general

# Feedback por grupo

## Grupo 1

### TP1

**Nota**: 

### TP2
* Se debe elegir y definir una métrica de performance a utilizar para evaluar los modelos. Fundamentar la elección de la métrica.

    * Está bien la elección, aunque el decir que no es algo critico podría ser mal-entendido; quizás decir que los errores de uno u otro tipo son de igual importancia podría ser mas claro.

* Se debe aplicar alguna técnica de feature engineering para mejorar la data de entrada a los modelos, y mostrar la comparativa de los resultados obtenidos en cada caso. Si no es posible o útil, fundamentar el motivo por el cual no se realizará.

    * Agregaron la columna Season, redondean valores numericos, desagregan dia, mes y año, agregan una columna región agrupando distintas ciudades y unificaron direcciones de los vientos...  
    * No muestran comparativas de los resultados para cada caso, la idea era mostrar que tanto impacto tuvo el haber hecho ese feature engineering. Por ejemplo, ¿fue una buena idea unificar la dirección de los vientos o quitó información útil?

* Por cada modelo, se debe entrenarlo y evaluar su comportamiento con la métrica elegida. Sacar conclusiones respecto a los motivos por los cuales el modelo funciona bien o mal.
    * Esta bueno que muestren las variables que consideran los modelos, me llama la atención que la presión atmosférica influya positiva o negativamente dependiendo de la hora del día... Los graficos de correlación indicaban que ambas variables tenían correlación en el mismo sentido
    * En árboles probaron con profundidad 3 o inf. ¿Hicieron pruebas con valores intermedios?
    * Con Random Forest usaron solo profundidad 3, con mayor profundidad hubieran encontrado mejores resultados. Resaltaron una precisión de 90% a cambio de un desmejoramiento en Accuracy.. ¿por qué sucede?
    * Simil con gradient boosting
    
* Se deben utilizar técnicas que garanticen que los modelos no están sobreentrenando sin que nos demos cuenta.
    * Utilizaron un split 60-20-20

* Determinar el valor final de la métrica que podría ser informado al cliente, utilizando técnicas que permitan obtener un valor lo más realista posible. Fundamentar.
    * La elección de gradient boosting por ser el más "completo" no es la mejor; la elección debiera basarse en los resultados y quizás en custiones de complejidad/performance. Teniendo en cuenta la métrica elegida y que LR o Gradient Boosting tienen valores muy similares, yo hubiese escogido LR dada su menor complejidad.
    
**Nota**: Aprobado

### TP3

**Nota**: 

## Grupo 2

### TP1

**Nota**: 

### TP2

* Se debe elegir y definir una métrica de performance a utilizar para evaluar los modelos. Fundamentar la elección de la métrica.

    * Ok

* Se debe aplicar alguna técnica de feature engineering para mejorar la data de entrada a los modelos, y mostrar la comparativa de los resultados obtenidos en cada caso. Si no es posible o útil, fundamentar el motivo por el cual no se realizará.

    * Eligen hacer "binning" de valores, lo cual no siempre es útil. Al margen de esto, el binning se realiza para quitar información que podría considerarse "ruido" y debe hacerse a conciencia para cada variable. Por ejemplo, hacer un *round(1)* no siempre tiene el mismo efecto, en variables como la edad no hace nada mientras que en 3PAr quita mucha variabilidad (depende mucho del rango de variación de las variables).
    * Crearon un mapper usando RobustScaler pero nunca lo usan... tenian outliers en sus datos?
    
    * Es correcto el método de comparación respecto de la aplicacion o no de la técnica de bining

* Por cada modelo, se debe entrenarlo y evaluar su comportamiento con la métrica elegida. Sacar conclusiones respecto a los motivos por los cuales el modelo funciona bien o mal.

    * Concluyen que un 67% es malo pero no dan idea del porque.
    * Utilizaron Knn con 51 variables, sin analizar outliers ni hacer algún preprocesamiento para evitarlos
    * En Gradient boosting probaron solo con max_depth=3

* Se deben utilizar técnicas que garanticen que los modelos no están sobreentrenando sin que nos demos cuenta.
    * Algunas explicaciones de parametros para que los modelos no sobreentrenen no son correctas, por ejemplo, max_iter = 3000 no es un parametro que surta efecto en este caso.
    * No mencionan que utilizaron un split en train, validation, test y que con eso se daban cuenta si habia sobreentrenamiento.

* Determinar el valor final de la métrica que podría ser informado al cliente, utilizando técnicas que permitan obtener un valor lo más realista posible. Fundamentar.
    * Esta bien elegir con Validation e informar Test; el hecho de que la métrica en test sea *mejor* que en validation debiera haberles hecho ruido... En este caso la diferencia es mínima y no hay problema, pero no es un dato a destacar...

**Nota**: Aprobado

### TP3

**Nota**: 

## Grupo 3

### TP1

**Nota**: 

### TP2

**Nota**: 

### TP3

**Nota**: 

## Grupo 4

### TP1

**Nota**: 

### TP2

**Nota**: 

### TP3

**Nota**: 
