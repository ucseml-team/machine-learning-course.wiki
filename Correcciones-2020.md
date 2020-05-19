# Feedback general

Parece que todos los grupos generaron sus requirements.txt corriendo el comando `pip freeze` y guardando eso como requirements. Eso está bastante mal, porque de esa forma no solo están agregando las dependencias de sus proyectos, sino también TOOOODAS las dependencias de las dependencias de las dependencias… etc. 

Un problema de esto es que cuando quieran cambiar la versión de algo que ustedes usan, pip se les va a quejar que eso que piden no es compatible con las demás cosas que tienen en el requirements (porque las dependencias de esa lib seguro van a haber cambiado), y van a empezar a tener mil problemas porque no van a saber qué de todo lo demás pueden tocar, etc. Y también tiene problemas como que si lo hacen en windows, la lista de paquetes es diferente a lo que necesitarían si lo hacen en linux, porque alguna lib puede tener dependencias diferentes dependiendo del sistema operativo. Entonces generan un requirements que les anda a ustedes y no a nosotros, o incluso no les anda en distintas máquinas de ustedes.

Ustedes tienen que armar un txt que solo incluya los paquetes que ustedes necesitan usar, las cosas que ustedes importan en su código (con la versión que usaron). De lo demás, pip se encarga de buscar las dependencias al hacer `pip install` de ese requirements.

# Feedback por grupo

## Grupo 1

* En el notebook sería importante que arranquen describiendo el problema y lo que van a intentar predecir, que no haya que deducirlo leyendo el resto. Algo super breve, un párrafo o menos, diciendo “tenemos tales datos, y lo que vamos a intentar predecir es tal cosa”.

* También sería útil que aclaren qué pasos hay que correr para tener el dataset listo, o agregar una celda que los haga (es solo una pavada, descomprimir, pero la idea es que funcione todo sin tener que andar adivinando).

* Hay 2 variables que dejaron fuera que no justificaron del todo el motivo. Dejan fuera el método por el cual el prestatario recibiría el dinero y su título de trabajo, argumentando que no impactan en la variable de salida. Pero cómo saben que no tienen impacto? De hecho suenan a que sí podrían tenerlo, así que si consideran que no, deberían demostrar por qué no.

* La forma en la que convierten el target a binario es un poco lenta, se podría hacer directamente comparando por igualdad, sin usar regexes. No es grave, pero puede interesarles saberlo.

<!---**Nota**: Aprobado-->

## Grupo 2

* El requirements.txt tiene requerimientos innecesarios que solo funcionan en Windows y versiones super específicas de python. Esto es consecuencia de lo que mencionamos en el feedback general, de que probablemente lo generaron haciendo un pip freeze, cosa que no es correcta. Limpienlo para dejar solo las cosas de las que ustedes dependen, y que de esa forma funcione también en otros sistemas operativos.

* En el notebook sería importante que arranquen describiendo el problema y lo que van a intentar predecir, que no haya que deducirlo leyendo el resto. Algo super breve, un párrafo o menos, diciendo “tenemos tales datos, y lo que vamos a intentar predecir es tal cosa”.

* Falta indicar que procesamiento se aplicaría a determinadas variables de entrada como "occupation_type".

<!---**Nota**: Distinguido-->

## Grupo 3

* En el notebook sería importante que arranquen describiendo el problema y lo que van a intentar predecir, que no haya que deducirlo leyendo el resto. Algo super breve, un párrafo o menos, diciendo “tenemos tales datos, y lo que vamos a intentar predecir es tal cosa”.

* Sería importante explicar qué es lo que se ve en los gráficos, no solo dejar el gráfico suelto sin nada que lo explique (como las correlaciones), o texto que solo dice “los porcentajes son estos, que se ven en el gráfico”.
Conclusiones, como “como puede verse, la variable X tiene un gran impacto en la variable de salida, ya que es muy diferente la proporción de fakes en tal y tal otro valor”.

* Faltaría explicar si tienen o no que hacerle algún preprocesamiento a las variables de entrada.

<!---**Nota**: Aprobado-->

## Grupo 4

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

<!---**Nota**: Aprobado-->

## Grupo 5

* Sería importante que agreguen un README en el repo, explicando cómo instalar las dependencias extras que no son de pip, o explicarlo al inicio del notebook. Porque tuvimos que investigar por nuestra cuenta cómo hacerlo (era fácil, pero la idea es que funcione todo sin tener que andar adivinando).

* Es muy bueno el trabajo de investigación que realizaron para poder generar variables a partir de las cuales construir un dataset útil para el problema.

<!---**Nota**: Distinguido-->

## Grupo 6

* El requirements.txt tiene requerimientos innecesarios que solo funcionan en Windows. Esto es consecuencia de lo que mencionamos en el feedback general, de que probablemente lo generaron haciendo un pip freeze, cosa que no es correcta. Limpienlo para dejar solo las cosas de las que ustedes dependen, y que de esa forma funcione también en otros sistemas operativos.

* En el notebook sería importante que arranquen describiendo el problema y lo que van a intentar predecir, que no haya que deducirlo leyendo el resto. Algo super breve, un párrafo o menos, diciendo “tenemos tales datos, y lo que vamos a intentar predecir es tal cosa”.

* No explican por qué no usarían algunas variables, como "fecha de primer actividad". En clases les dimos algunos consejos respecto a esto, como por ejemplo utilizarla combinada con la fecha de registro (en una feature “tiempo entre registro y primera actividad”). Por otra parte, no está realmente justificado que signup_flow o affiliate_channel no tengan relación con la variable de salida, por lo que no queda claro por qué es bueno no utilizarlas.

* Pregunta: por qué calcularon la salida (si realizó reserva o no) a partir del país de la reserva, y no de la variable que da la fecha de la primera reserva (date_first_booking)? 

* Falta explicar el por qué hacen el preprocesado de determinadas variables, como por ejemplo hot encoding, etc. Un caso raro de esto es la decisión de binarizar género, sin justificar, ya que podría ser que las personas de género no binario tengan comportamiento diferente, y ustedes están forzando a que eso quede asociado a géneros a los que la data no pertenecía.

* No aclaran problemas o inconvenientes de tener el target desbalanceado.

<!---**Nota**: Aprobado-->