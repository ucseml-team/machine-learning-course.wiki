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

**Nota**: 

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
