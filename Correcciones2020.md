# Feedback general

Parece que todos los grupos generaron sus requirements.txt corriendo el comando `pip freeze` y guardando eso como requirements. Eso está bastante mal, porque de esa forma no solo están agregando las dependencias de sus proyectos, sino también TOOOODAS las dependencias de las dependencias de las dependencias… etc. 

Un problema de esto es que cuando quieran cambiar la versión de algo que ustedes usan, pip se les va a quejar que eso que piden no es compatible con las demás cosas que tienen en el requirements (porque las dependencias de esa lib seguro van a haber cambiado), y van a empezar a tener mil problemas porque no van a saber qué de todo lo demás pueden tocar, etc. Y también tiene problemas como que si lo hacen en windows, la lista de paquetes es diferente a lo que necesitarían si lo hacen en linux, porque alguna lib puede tener dependencias diferentes dependiendo del sistema operativo. Entonces generan un requirements que les anda a ustedes y no a nosotros, o incluso no les anda en distintas máquinas de ustedes.

Ustedes tienen que armar un txt que solo incluya los paquetes que ustedes necesitan usar, las cosas que ustedes importan en su código (con la versión que usaron). De lo demás, pip se encarga de buscar las dependencias al hacer `pip install` de ese requirements.

# Feedback por grupo

## Grupo 1

### TP1

* En el notebook sería importante que arranquen describiendo el problema y lo que van a intentar predecir, que no haya que deducirlo leyendo el resto. Algo super breve, un párrafo o menos, diciendo “tenemos tales datos, y lo que vamos a intentar predecir es tal cosa”.

* También sería útil que aclaren qué pasos hay que correr para tener el dataset listo, o agregar una celda que los haga (es solo una pavada, descomprimir, pero la idea es que funcione todo sin tener que andar adivinando).

* Hay 2 variables que dejaron fuera que no justificaron del todo el motivo. Dejan fuera el método por el cual el prestatario recibiría el dinero y su título de trabajo, argumentando que no impactan en la variable de salida. Pero cómo saben que no tienen impacto? De hecho suenan a que sí podrían tenerlo, así que si consideran que no, deberían demostrar por qué no.

* La forma en la que convierten el target a binario es un poco lenta, se podría hacer directamente comparando por igualdad, sin usar regexes. No es grave, pero puede interesarles saberlo.

**Nota**: Aprobado

### TP2

* La elección de precision como métrica, por sí sola, puede generar un poco de ruido. Ejemplo: si tengo precisión del 99% pero recall de 0,01%, tal vez en términos generales preferiría otro modelo que tenga precisión de 95% con recall del 25%. Si bien puede ser que más allá de esto, igualmente se seleccione esa métrica, estaría bueno mencionarlo.

* El primer modelo dice como título "Regresión lineal", pero es una regresión logística. Seguro fue un typo :)

* En las conclusiones de varios de los modelos dicen "la probabilidad de que el modelo acierte sobre los prestamos que se van a pagar es...", al presentar el valor de Precision. Ojo que así como está dicho, no es cierto. Probablemente sea un error de redacción, pero vale la pena aclararlo: no es la probabilidad de acierto sobre los préstamos que se van a pagar. Es la probabilidad de acierto en los préstamos *que el modelo predice* que se van a pagar, que no es lo mismo (a pagar reales vs predichos a pagar). Algo similar pasa en la última oración del notebook, aunque solo en la primera mitad, la segunda mitad lo aclara correctamente.

* En las conclusiones habría sido interesante algún análisis un poco más detallado de las features que tuvieron más impacto en las predicciones, ya que hay algunas tendencias bastante fuertes. Por ejemplo, en el primer modelo es super interesante el hallzago de la influencia positiva de la variable de "préstamo para boda", en el caso de la regresión logística. Estaría bueno analizar si es que se trata de muchos casos y una tendencia real, o pocos casos puntuales que desviaron mucho el impacto de esa variable. Y es interesante cómo impacta el interest rate en la mayoría de los modelos!

* La visualización que muestra los coeficientes está muy buena, pero las escalas de colores confunden un poco. Tal vez se podría haber usado una escala que vaya de rojo a verde, donde un rojo intenso es un valor muy negativo y un verde intenso, un valor muy positivo.

* Cuando mencionan que para árboles "se tuvieron que especificar algunos hiperparametros para evitar el sobreentrenamiento", estaría bueno que expliquen cuáles fueron y con qué valores probaron. Lo mismo sucede en random forest y boosting.

* Interesante que usaron `%%time`! Aunque un detalle, lo están usando en un montón de celdas donde no les dice nada, porque la celda solo define una función. En esos casos están solo midiendo cuánto demora en definirse la función, y no cuánto demora la función en ejecutarse.

* "Entendemos que los primeros tres modelos no sobreentrenan, ya que los valores de train y test no presentan grandes variaciones,". Por qué suponen que boosting sí lo hace?

**Nota**: Aprobado

### TP3

* Porque usan Balanced accuracy si ya esta balanceado el dataset?
* Porque cortaron el entrenamiento en MLP? las curvas muestran que podría seguir mejorando
* No debieran usar MSE en un problema de clasificación

**Nota**: Aprobado

## Grupo 2

### TP1

* El requirements.txt tiene requerimientos innecesarios que solo funcionan en Windows y versiones super específicas de python. Esto es consecuencia de lo que mencionamos en el feedback general, de que probablemente lo generaron haciendo un pip freeze, cosa que no es correcta. Limpienlo para dejar solo las cosas de las que ustedes dependen, y que de esa forma funcione también en otros sistemas operativos.

* En el notebook sería importante que arranquen describiendo el problema y lo que van a intentar predecir, que no haya que deducirlo leyendo el resto. Algo super breve, un párrafo o menos, diciendo “tenemos tales datos, y lo que vamos a intentar predecir es tal cosa”.

* Falta indicar que procesamiento se aplicaría a determinadas variables de entrada como "occupation_type".

**Nota**: Distinguido

### TP2

* El requirements.txt tiene una linea que dice `python==3.7.0`, que impide que se instale usando pip. Recuerden que el requirements.txt lista las libs de terceros a instalar, python no es una lib de python :) Siempre prueben ustedes mismos el requirements.txt antes de entregar, simplemente instalando con pip (`pip install -r requirements.txt`, recomendado con `--user` al final si están en linux).

* En el requirements.txt falta la dependencia `sklearn-pandas` que usan en los notebooks.

* Interesante el uso que hicieron de WOEEncoding :) Pero pregunta: probaron con otros métodos de encodeo de esa información? Ya que fue tan difícil lograr un modelo que genere buenas predicciones, una de las primeras cosas que valdría la pena probar es cambiar el preprocesado de la data.

* Para un par de features numéricas usaron formatos de encodeo en los que se pierde la información de escala, y eso puede haber sido una razón importante por la cual los modelos no lograron buenos resultados. Al utilizar el WOEEncoding para cosas como el rango de ingresos, al modelo le termina llegando una especie de one-hot encoder con probabilidades, pero pierde la información de que un ingreso de 5000usd es mucho mayor a un ingreso de 1000usd, y que quizás a mayor ingreso, más chances de pagar. Estos encoders que convierten a N columnas independientes (sea one-hot, woe, etc) convienen cuando la información es categórica y no tiene una relación de escala entre las categorías posibles. Cuando se trata de números y tienen una escala, es mucho mejor usar algo como binning, para preservar esa información que puede ser muy importante.

* La elección del hiperparámetro min_leaf para árboles y ensembles es un poco exigente dado el número de casos que tienen. Probaron con menos evitando recortar el sobreentrenamiento con otros hiperparámetros diferentes?.

* Bien usado Grid Search :) Y también en general muy ordenado el tema de comparar experimentos con diferentes configuraciones.

* Me llamó la atención que en general, en los resultados validation fue siempre peor que test. Suena un poco raro, ya que en test y validation la performance debería ser similar. Mirando el notebook no logro encontrar la causa de esto, pero si tengo tiempo extra voy a volver a mirarlo con más detalle.

* Faltaría aclarar qué métrica reportarían al cliente finalmente, y qué ventajas tienen algunos modelos como árboles o regresión logística frente a otros con resultados similares.

**Nota**: Distinguido

### TP3

* No esta bueno leer todos los datos 2 veces cuando toman el dataset completo o las particiones.
* Dicen que trabajan con 50% del dataset por limitaciones de hardware... que limitación? Si usan datagenerators no debiera ser problemas de memoria
* La volumetría de todos los posibles features está en el notebook por algo en especial? No se ve que se use...
* Podrian haber probado con muchas mas neuronas en MLP
* Porque probaron mas epocas si se ve que las metricas se estancan en la segunda epoca?
* Validaron esta afirmación: "Eso último se debe a que la red es capaz de aprender mejor "los grises" (imágenes con cierto grado de relatividad a la hora de ser clasificadas (probabilidades de 0.40-0.60)) en el conjunto de datos de entrenamiento, pero no asi sus pares de test". En el notebook mirando 16 casos mal clasificados, solo 3 caen en esto (no es la mayoria)
* Muy buena la presentación del notebook

**Nota**: Distinguido

## Grupo 3

### TP1

* En el notebook sería importante que arranquen describiendo el problema y lo que van a intentar predecir, que no haya que deducirlo leyendo el resto. Algo super breve, un párrafo o menos, diciendo “tenemos tales datos, y lo que vamos a intentar predecir es tal cosa”.

* Sería importante explicar qué es lo que se ve en los gráficos, no solo dejar el gráfico suelto sin nada que lo explique (como las correlaciones), o texto que solo dice “los porcentajes son estos, que se ven en el gráfico”.
Conclusiones, como “como puede verse, la variable X tiene un gran impacto en la variable de salida, ya que es muy diferente la proporción de fakes en tal y tal otro valor”.

* Faltaría explicar si tienen o no que hacerle algún preprocesamiento a las variables de entrada.

**Nota**: Aprobado

### TP2

* En el requirements.txt falta la dependencia `sklearn-pandas` que usan en los notebooks.

* En las explicaciones de Feature Engineering, `description_length` está en el grupo equivocado :) Y habría sido interesante probar si no hacía falta hacer binning de esta feature también.

* La elección de precision como métrica, por sí sola, puede generar un poco de ruido. Ejemplo: si tengo precisión del 99% pero recall de 0,01%, tal vez en términos generales preferiría otro modelo que tenga precisión de 95% con recall del 25%. Si bien puede ser que más allá de esto, igualmente se seleccione esa métrica, estaría bueno mencionarlo.

* En las conclusiones habría sido interesante algún análisis un poco más detallado de las features que tuvieron más impacto en las predicciones, ya que hay algunas tendencias bastante fuertes.

* La visualización que muestra los coeficientes está muy buena, pero las escalas de colores confunden un poco. Tal vez se podría haber usado una escala que vaya de rojo a verde, donde un rojo intenso es un valor muy negativo y un verde intenso, un valor muy positivo.

* Respecto a las técnicas para evitar sobreentrenamiento, explican que utilizaron la matriz de confusión para ello. Pero esa matriz no les previene el sobreentrenamiento, solamente les permite visualizarlo si es que comparan resultados entre test y train. Quizás quisieron decir eso? Una técnica que sí utilizaron, fue justamente tener un set de test con el que evaluar comparando contra train. También podrían haber utilizado algo más sofisticado como validación cruzada, etc.

* En las conclusiones finales hay otro detalle que puede ser error de redacción, pero que como está dicho no es cierto: "va a acertar en un 95% de las decisiones que tome". El modelo va a acertar en el 95% de las veces que diga "es fake" (precision), no en el 95% de todas sus deciciones (accuracy).

* Estaría bien mencionar también, en la selección del modelo, que ventajas tiene regresión logística versus otros algoritmos.

* Bien usado Grid Search :)

* Fue re interesante ver los buenos resultados que se lograron en este problema, no lo esperábamos :) Igualmente como charlamos en clases, quizás se debe a un bias en el set de datos, que puede ser que se componga solo de casos muy claros (extremos), excluyendo casos difíciles.

**Nota**: Aprobado

### TP3

* Accuracy_score esta afectado por el shuffle para train
* En la selección del modelo a usar solo consideran la métrica..
* Tienen partes del código que no se están utilizando.

**Nota**: Aprobado

## Grupo 4

### TP1

* En el notebook sería importante que arranquen describiendo el problema y lo que van a intentar predecir, que no haya que deducirlo leyendo el resto. Algo super breve, un párrafo o menos, diciendo “tenemos tales datos, y lo que vamos a intentar predecir es tal cosa”.

* Falta el requirements.txt como pedía la consigna. Generaron el yaml de dependencias de conda, pero eso funciona solo para quien use conda, y los profes no lo estamos usando para correr las entregas. 
Por esta vuelta nos arreglamos usando las deps de otro grupo, pero para la entrega 2 tienen que dejarlo bien en ambas (con requirements.txt), para que la consideremos entregada.

* El notebook tiene celdas que no andan al clonar el repo en otra máquina que no sea la de Juan, porque apuntan a paths en su disco :). Arreglenlo para que use paths relativos dentro del repo.
También tiene celdas que no corren porque hacen referencia a variables que no existen (como “prueba1” en la parte de localidades). Siempre prueben el notebook antes de subirlo, porque tiene que ser ejecutable cuando nosotros lo vayamos a probar.

* Además tiene un ; al final del .head() que muestra el dataset al cargarlo, probablemente se lo olvidaron o lo pusieron sin querer? (; en notebooks es una forma de decirle que no quieren mostrar el output de esa linea)

* Para obtener los valores únicos de una columna, usen pandas. Ej: data.location.unique() les da la lista de valores únicos de esa columna. O si usan python “pelado”, usen sets! Para sacar cosas repetidas son millones de veces más rápidos que iterar sobre listas.

* Tienen que tener cuidado con la eliminación de determinadas variables, como por ejemplo "location". Pareciera que están asumiendo que eliminarlas tiene sentido porque no servirían de nada, pero esto es algo que se debe demostrar o al menos analizar justamente en esta etapa. Ejemplo: no guardar relación alguna con el target, no tienen sentido desde el punto de vista del problema, están altamente correlacionadas con alguna otra variable, etc. 

* No aclaran problemas o inconvenientes de tener el target desbalanceado.

* No aclararon que transformaciones se necesitarían aplicar a las variables de entrada.

**Nota**: Aprobado

### TP2

* Probaron el `requirements.txt` antes de subirlo? Suena a que generaron el contenido del requirements con algo que liste todas las cosas que tienen instaladas, como pip freeze. Eso no es buena idea, genera un montón de problemas al intentar instalar las deps en un entorno nuevo (como los nuestros de los profes). El requirements solo debería contener la lista de libs que ustedes importan y usan, no toooooodo el detalle de las sub-dependencias que ellas tienen, porque eso depende de cada sistema operativo y entorno. Ej: si ustedes usan libsupercool, el requirements debería decir "libsupercool==2.0.0" y nada más. Porque quizás libsupercool tiene subdependencias diferentes en linux y windows, y si ustedes ponen todas las sub-dependencias que ustedes terminaron teniendo, entonces fuerzan a que ese requirements solo funcione en un entorno igual al que ustedes usaron. Esto es algo que ya les comentamos en la entrega anterior (feedback general), porque llevó un buen rato de ir sacando cosas de a una del requirements y probando, hasta que pude instalar las deps :)

* En el requirements.txt falta la dependencia `sklearn-pandas` que usan en los notebooks.

* A la hora de definir las métricas utilizadas, hacen un par de afirmaciones que no son ciertas sobre precision y recall. Quizás es error de redacción, pero como están dichas las cosas, no son verdad. En particular: "Precission que nos interesará ser precisos en los casos en los que queremos estar seguros de hacer una predicción correcta", y "a través de recall nos permitirá que la predicción sea la correcta en la mayoría de los casos". De la forma en la que ustedes tienen el target (1=fraudulento, 0=real), precision solo les dice qué porcentaje de predicciones de tipo "es fraudulento", acertaron. Y recall les dice del total real de fraudulentos, qué porcentaje detectaron. Ambas cosas no son lo que ustedes definieron en ese párrafo, que básicamente suena en ambas medidas a "queremos acertar en la mayoría de los casos" (lo que sería simplemente accuracy).

* Sobre ese mismo párrafo: es una copia de un TP de otros alumnos del 2019.

* Similar a lo que sucedió en el TP1, tienen eliminación de varias columnas que suena a que podrían tener importancia para la predicción, como el rango de sueldo ofrecido, la industria, o la función. Para eliminar datos de ese tipo hace falta demostrar que no son útiles (cosa que tiene su dificultad). Si no está demostrado, es mejor dejar los datos y que el modelo decida si los usa o no.

* La conclusión de que la regresión logística no funciona porque no es un problema linealmente divisible no es del todo correcta. Tal vez lo que está pasando es que simplemente al estar desbalanceado, la función de optimización está llegando a un resultado que no es el que a ustedes les sirve. Podrían haber probado modificando el valor del parámetro "class_weight".

* Por qué no probaron seguir acotando los parámetros en random forest para ver si podían contrarrestar el overfitting?

* Genial la utilización de técnicas vistas en clase para procesar texto de entrada.

* Pero un tema que queda abierto es el probar las features de texto más avanzadas con el primer grupo de modelos (todos salvo KNN), en los que solamente probaron con las features de cantidad de palabras. Dado que las features de texto más avanzadas tienen muchísima más información, esos otros modelos quizás podrían haber hecho uso de esa info y aprender a realizar mejores predicciones. Incluso por la cantidad de features con las que terminan, KNN no es tan buena idea (KNN se lleva mal con features muy dispersas), mientras que árboles o regresión logística pueden andar mucho mejor.

* Utilizar una matriz de confusión no garantiza que se evite el sobreentrenamiento. En su caso el método que pareciera que utilizar para evitarlo es separar el conjunto de datos en train y test, para verificar el rendimiento del modelo en un conjunto de datos no visto previamente. También podrían haber utilizado algo más sofisticado como validación cruzada, etc.

* En las conclusiones mencionan que el 0.6 de F-1 lo informarían como un 60% de confianza en la predicción, cosa que no es real. Algo charlamos en clases, pero F-1 es realmente difícil de explicar en términos "humanos", quizás sería bueno elegir algún otro tipo de métrica o forma de expresarlo para el cliente.

* La métrica reportada al cliente debería ser la calculada con el dataset de validation. La idea es reportar una métrica que no hayan estado contemplando en fase de experimentación y contraste de modelos.

**Nota**: Aprobado

### TP3

* En lugar de borrar tantas columnas podrian haber enumerado las necesarias al leer el csv
* No hay que sacar conclusiones mirando un batch

**Nota**: Aprobado

## Grupo 5

### TP1

* Sería importante que agreguen un README en el repo, explicando cómo instalar las dependencias extras que no son de pip, o explicarlo al inicio del notebook. Porque tuvimos que investigar por nuestra cuenta cómo hacerlo (era fácil, pero la idea es que funcione todo sin tener que andar adivinando).

* Es muy bueno el trabajo de investigación que realizaron para poder generar variables a partir de las cuales construir un dataset útil para el problema.

**Nota**: Distinguido

### TP2

* La coincidencia de `evaluate_model` es super común! se dio en casi todos los grupos :)

* Muy interesante las cosas que sumaron al TP más allá de la consigna, como el simulador, tener un baseline, etc.

* Al definir la clase TradeSimulator, no hace falta que pongan todos esos atributos fuera del `__init__`. De hecho, eso no hace lo que ustedes esperan: esos son atributos de clase, no de instancia, que comparten el valor entre todas las instancias de la clase (pero después los pisan en el init).

* La definición de las métricas está bien, y es muy bueno que hayan desarrollado una métrica puntual para su problema.

* Lo charlamos en la presentación, pero la separación de los conjuntos para realizar las simulaciones no tenía del todo sentido, o al menos no como lo están justificando. Se podría utilizar igualmente el conjunto de datos de test para eso, y seguir manipulando train como les resulte más conveniente.

* Faltaría detallar qué métrica se le informaría finalmente al cliente.

**Nota**: Distinguido

### TP3

* Existe save_model y load_model en Keras, podrían usarlo en lugar de pickle
* Bien el uso de data augmentation
* La red demora mucho, probaron si es por el data augmentation?

**Nota**: Distinguido

## Grupo 6

### TP1

* El requirements.txt tiene requerimientos innecesarios que solo funcionan en Windows. Esto es consecuencia de lo que mencionamos en el feedback general, de que probablemente lo generaron haciendo un pip freeze, cosa que no es correcta. Limpienlo para dejar solo las cosas de las que ustedes dependen, y que de esa forma funcione también en otros sistemas operativos.

* En el notebook sería importante que arranquen describiendo el problema y lo que van a intentar predecir, que no haya que deducirlo leyendo el resto. Algo super breve, un párrafo o menos, diciendo “tenemos tales datos, y lo que vamos a intentar predecir es tal cosa”.

* No explican por qué no usarían algunas variables, como "fecha de primer actividad". En clases les dimos algunos consejos respecto a esto, como por ejemplo utilizarla combinada con la fecha de registro (en una feature “tiempo entre registro y primera actividad”). Por otra parte, no está realmente justificado que signup_flow o affiliate_channel no tengan relación con la variable de salida, por lo que no queda claro por qué es bueno no utilizarlas.

* Pregunta: por qué calcularon la salida (si realizó reserva o no) a partir del país de la reserva, y no de la variable que da la fecha de la primera reserva (date_first_booking)? 

* Falta explicar el por qué hacen el preprocesado de determinadas variables, como por ejemplo hot encoding, etc. Un caso raro de esto es la decisión de binarizar género, sin justificar, ya que podría ser que las personas de género no binario tengan comportamiento diferente, y ustedes están forzando a que eso quede asociado a géneros a los que la data no pertenecía.

* No aclaran problemas o inconvenientes de tener el target desbalanceado.

**Nota**: Aprobado

### TP2

* El problema que les mencionamos en el TP1 respecto al requirements.txt, sigue presente, impidiendo instalar de forma normal el entorno.

* A la hora de definir las métricas utilizadas, hacen un par de afirmaciones que no son ciertas sobre precision y recall. Quizás es error de redacción, pero como están dichas las cosas, no son verdad. En particular: "Precission que nos interesará ser precisos en los casos en los que queremos estar seguros de hacer una predicción correcta", y "a través de recall nos permitirá que la predicción sea la correcta en la mayoría de los casos". De la forma en la que ustedes tienen el target (1=hace reserva, 0=no hace reserva), precision solo les dice qué porcentaje de predicciones de tipo "hace reserva", acertaron. Y recall les dice del total real de reservas, qué porcentaje detectaron. Ambas cosas no son lo que ustedes definieron en ese párrafo, que básicamente suena en ambas medidas a "queremos acertar en la mayoría de los casos" (lo que sería simplemente accuracy).

* Sobre ese mismo párrafo: es una copia de un TP de otros alumnos del 2019.

* Hay un tema que no queda del todo claro, y es si el error de falso negativo (decir que no va a reservar, pero en realidad reservó), no es un error costoso. No es un problema dejar pasar a un usuario que potencialmente habría hecho una reserva? No es más grave eso, que hacerle publicidad a alguien que al final no reserve? Si fuese cierto, quizás Recall es una medida mucho más importante en este problema, que Precision, o que F-1 englobando a ambas.

* Relacionado a ese punto anterior, no es tan seguro que un MCC de 0.3 o un F-1 score de 0.6 sean un buen resultado, como se dice en las conclusiones (no porque queramos exigirles que logren mejores métricas, pero lo decimos porque en las conclusiones ustedes dicen que esos valores son buenos, y en realidad son relativamente bajos).

* La métrica que están reportando al cliente es sobre el conjunto de test, pero en realidad dijimos que tendría más sentido comunicar validation dado que este dataset no deberían haberlo estado mirando nunca antes en la fase de experimentación.

**Nota**: Aprobado

### TP3

* Miran solo 1 batch (como el grupo 4), pero sacan conclusiones fuertes a partir de ese batch 
* Tienen partes del código que no se están utilizando.

**Nota**: Aprobado
