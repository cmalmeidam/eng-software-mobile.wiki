# Microoptimizaciones 

  

Con todo el código ya desarrollado de la aplicación procedemos a hacer una revisión de código usando la herramienta de análisis estático lint de android. 

Al ejecutarla, nos reporta el siguiente resultado. 

<img src="images/sprint2avance/lintAndroid1.JPG"> 

Se encuentran 8 recursos no utilizados en el archivo de strings los cuales son eliminados con el fin de evitar código innecesario y así no empaquetar e instalados en el dispositivo como parte de la aplicación. 

 

También se encuentran recursos visuales no usados cómo border XML, diferentes vectores que se habían implementado y luego se descartaron que sin duda afectan la memoria en tiempo de ejecución, estos recursos son eliminados de la aplicación. 

Se ejecutan las pruebas para validar que estos cambios no afecten el funcionamiento de la aplicación. 

Posteriormente de eliminar los recursos no utilizados que menciona al int procedemos hacer la revisión de cada 1 de los archivos para validar sea el librerías que aunque no son reportadas por link no están siendo usadas en cada 1 de los archivos de ellos encontramos múltiples líneas de código y llamados a librerías que no fueron utilizados en tiempo de ejecución eso se eliminan disminuyendo el peso del aplicativo. 

. <img src="images/sprint2avance/libreriasnousadas.JPEG"> 

En el Network Service adaptar evidencia unos constructores redundantes en cada una de las funciones, lo cual hace más pesada la lógica de las funciones y por tanto el procesamiento de las mismas, son eliminadas las redundancia haciéndolas más fáciles de procesar. 

Por seguridad corremos las pruebas nuevamente para verificar que estas modificaciones no están afectando las funcionalidades las pruebas corren ok. 

En el Network Service adapter también encontramos que dentro de cada una de las funciones teníamos un ciclo for el cual implementaba una variable a ítem en cada 1 de ellos lo cual ocupa un espacio en memoria que puede ser liberada por lo cual extrajimos en una variable fuera del ciclo for luego llamamos a esa variable y usamos getInt y getString del jsonObject.. 

También encontramos que en la función postRequest teníamos dos variables que no nunca estaban siendo usadas Asimismo un path que correspondía a una sola clase, que estaba abierto lo cual se corrige y se omiten las variables no usadas. Se corren pruebas y se verifica que los cambios no afecta a la funcionalidad. 

. <img src="images/sprint2avance/usofecha.JPEG"> 

Se evidencia en la función llamada process information en el algoritmo del se está llamando una funcion de format porque en la interfaz se tenía un tipo de dato numérico en lugar de un tipo de dato fecha vamos a proceder a hacer el cambio para que solamente se manejen fechas en esa pantalla sobre de esa forma se puede eliminar la complejidad del paso de información de string a fecha 

. <img src="images/sprint2avance/usofecha2.JPEG"> 

Se encontró en el álbum fragment create un text input layout que no tenía ningún uso por lo cual se eliminó para evitar un pintado innecesario. 

 

Se encuentran también distintas variables que llaman la mismo texto, se corrige y unifica. 

<img src="images/sprint2avance/stringsrepetidosJPEG"> 

Se encuentran funciones un create en fragmentos las cuales no son necesarias para la aplicativo entonces eliminen 

 

<img src="images/sprint2avance/funcionesnousadas.JPEG"> 

Se encuentran algunos fragmentos en los cuales no tiene un destroy view lo cual hace que se mantenga las variables después de pasar el fragmento entonces se implementan con el fin de poder liberar memoria. 

 

Se encontró una estructura if IOS que estaba anegada y hacía de la forma en que estaba implementada en recorría diferentes if cada vez que sucedía algo entonces se cambia y se implementó en la estructura gwen de kotlin con el fin de que si te era la primera vez si pasa algo resuelva eso y ya salga del ciclo así evitamos que y 3 sin necesidad 

También nos encontramos con un pintado de labels en el form muerto de crear álbum que son innecesarios afectan el rendimiento y la experiencia de usuario por lo tanto dejamos únicamente los hint de ellos 