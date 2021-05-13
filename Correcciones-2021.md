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
* Se debe elegir y definir una métrica de performance a utilizar para evaluar los modelos. Fundamentar la elección de la métrica.

    * Elegir como métrica "Precision" tiene el inconveniente de que solo me cuenta una parte de la historia. Lo correcto sería buscar un balance entre Precision y Recall

* Se debe aplicar alguna técnica de feature engineering para mejorar la data de entrada a los modelos, y mostrar la comparativa de los resultados obtenidos en cada caso. Si no es posible o útil, fundamentar el motivo por el cual no se realizará.

    * Dicen aplicar binning, pero no lo hacen.
    * Aplican OneHotEncoder a features binarias
    * No comentan que utilizan predictores para la imputación de nulos, lo cual podría ser muy bueno si en el dataset existieran nulos...

* Por cada modelo, se debe entrenarlo y evaluar su comportamiento con la métrica elegida. Sacar conclusiones respecto a los motivos por los cuales el modelo funciona bien o mal.

    * Bien la interpretación de las variables en la RL. Si la detección es de usuarios falsos, lo común sería que la clase positiva sea "Usuario Falso", igual se podría aclarar mejor en algún lado.
    * Hay un typo cuando limitan los árboles a max_depth=10 dicen "84% de precision en train" y debiera decir en validation.
    * 

* Se deben utilizar técnicas que garanticen que los modelos no están sobreentrenando sin que nos demos cuenta.
    * Dividen el dataset en Train, Val, Test, 60/20/20
    * Dicen mirar la matriz de confusión y en realidad lo que se hace es comparar los resultados (quizas con la matriz de confusion) entre los datasets de train y validation
    * Muy buenos los gráficos de curvas de aprendizaje para elegir hyperparámetros (hay detalles en los nombres de los ejes...)
    

* Determinar el valor final de la métrica que podría ser informado al cliente, utilizando técnicas que permitan obtener un valor lo más realista posible. Fundamentar.
    * La elección es la correcta, pero no queda claro mirando que dataset la hacen (pareciera que eligen en base al valor de test, lo cual sería incorrecto)
    * La conclusión "va a acertar un 85% de las veces cuando prediga que una cuenta es falsa" es incorrecta; en principio debido a lo que mencionamos antes de que la clase positiva es Usuario Real. 85% de las veces que el modelo dice 1 (predigo que el usuario es REAL) está acertado. 

**Nota**: Aprobado, pero deben corregir el problema con la metrica

### TP3

**Nota**: 

## Grupo 4

### TP1

**Nota**: 

### TP2

* Se debe elegir y definir una métrica de performance a utilizar para evaluar los modelos. Fundamentar la elección de la métrica.

    * Dan 2 métricas y debieran elegir una. La explicación de F1 no es correcta.
    * Quizas recall sea interesante de analizar dado el problema...

* Se debe aplicar alguna técnica de feature engineering para mejorar la data de entrada a los modelos, y mostrar la comparativa de los resultados obtenidos en cada caso. Si no es posible o útil, fundamentar el motivo por el cual no se realizará.
    * para features binarias, sin nulos, no seria necesario un OneHotEncoder 
    * Están bien trabajadas las features categóricas ordinales, aunque eso no se llaman "binning". A estas features podría resultar conveniente standarizarlas...

* Por cada modelo, se debe entrenarlo y evaluar su comportamiento con la métrica elegida. Sacar conclusiones respecto a los motivos por los cuales el modelo funciona bien o mal.
    * Esta bien en las conclusiones que utilicen Precision y Recall junto a las observaciones del desbalanceo original
    * 

* Se deben utilizar técnicas que garanticen que los modelos no están sobreentrenando sin que nos demos cuenta.
    * Hacen split del dataset en 60/20/20. Corrijan la descripción que dice 60% train y 50% test y validación (magia, el proceso produce un 10% extra de datos :p)

* Determinar el valor final de la métrica que podría ser informado al cliente, utilizando técnicas que permitan obtener un valor lo más realista posible. Fundamentar.

    * La elección del  modelo debiera hacerse en base a validation, el reporte utilizando test es correcto.
    * Que serían "valores confiables" y porque no fueron alcanzados?


**Nota**: 

### TP3

**Nota**: 
