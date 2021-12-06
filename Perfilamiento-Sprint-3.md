# Samsung S9 Plus

Se corre la aplicación en un Samsung S 9 plus el cual tiene 6 gigas de RAM y 64 gigas de almacenamiento se ejecutan las siguientes pruebas se abre la aplicación se ingresa al album buscando a América se revisa el detalle luego se entra al botón tracks allí se ingresa el track todos vuelven con 2 minutos y 5 segundos se crea el track se regresa se va al botón crear álbum se crea el álbum buen día se ingresa a la descripción la URL,l la fecha se va a crear album se valida que esté dentro de los álbumes referencia, se va al panel de artistas se valida el detalle del artista luego se va a coleccionistas y se validó detalle coleccionista. 

Se revisó la mejora del consumo de memoria en el momento de abrir la aplicación en el dispositivo Samsumg antes y después de realizar el cambio de la funcion de create albumbotom desde onViewCreated a onActivityCreated.
Como se puede observar en las imagenes, esto nos ayudó a que las clases disminuyeran desde 1954 a 1890 al momento de iniciar la aplicación los allocations pasaron de 106927 a 54763 y por último el tamaño de la memoria retenida pasó de 36014501 a 31918133 lo cual representó una mejora significativa en el uso de la memoria.

<img src="images/sprint3avance/crearalbumantesoptimizarprofilerantes.JPG">
<img src="images/sprint3avance/crearalbumantesoptimizarprofilerdespues.JPG">

El uso de cpu al principio de la aplicación se redujo de 55 a 33 threads con un consumo promedio del apps del 0% esto muestra la optimización de la CPU, sto se debe a que no hay llamados al rest cuando inicia la aplicación. 

<img src="images/sprint3avance/iniciocpusamsungdespues.JPG">
<img src="images/sprint3avance/iniciomemoriasamsungdespues.JPG">

También podemos observar que el consumo de red desaparece al momento de abrir la aplicación esto debido al cambio realizado para que se almacene el caché cuando se hace un cambio o se agrega un álbum en lugar de hacer llamados cada vez que entra al fragmento del álbum 
<img src="images/sprint3avance/inicioredsamsungdespues.JPG">

Se puede observar que después de los cambios realizados en el crear algo separando las funciones de llamar y postear logramos una reducción en las en el tamaño retenido de 100 a 37 millones y las location de 160,000 a 50,000 lo cual indica  mejoramiento en el consumo de memoria 
<img src="images/sprint3avance/crearmemoriasamsungantes.JPG">
<img src="images/sprint3avance/crearmemoriasamsungdespues.JPG">

Queremos resaltar que los llamados de red solo se realizan cuando se requieren lo cual optimiza el consumo de recursos y evita ANR y OOM.
<img src="images/sprint3avance/consumoredsamgsung.JPG">

Por último se puede observar que al finalizar la navegación después de recorrer todas las historias en todas las funcionalidades podemos ver que no hay leaks reportados solamente hay 1856 clases y la memoria retenida es de 33,100,000 esto debido a la solicitud realizada para el manejo de memoria lo cual hace que no se acumule tanta basura en la memoria y libere memoria regularmente esto ayudará para que la aplicación no genere out of memory errors. 
<img src="images/sprint3avance/finsamsungdespues.JPG">

# ZTE Blade A3 2020

Se hace pruebas en un teléfono ZTE Blade A3 version 2020, El cual tiene un sistema operativo Android 9 1 gigabyte de memoria RAM y 32 gigas de almacenamiento. 

En este dispositivo se corren las mismas pruebas en el mismo orden del anterior con el fin de validar cuál es el comportamiento de la aplicación bajo unas circunstancias con recursos reducidos.

<img src="images/sprint3avance/iniciozte.JPG">
Se puede observar que al tener la estrategia de manejo de memoria, cuando esta intenta subir más de lo permitido inmediatamente orden un garbage collector con el fin de evitar OOM.
Se puede observar que este dispositivo inicia con 1254 clases y 11 millones de memoria retenida lo cual se explica teniendo en cuenta que tiene una capacidad reducida en contraste con el Samsung S 9. 

<img src="images/sprint3avance/inicioztememoria.JPG">
 

No ha llamado la red al inicio de la aplicación debido a las políticas de manejo de caché. 
<img src="images/sprint3avance/inicioredzte.JPG">

 

Al ingresar a los tracks se ve un llamado de red luego al crear el track se vuelve a haber llamado de red esto no impacta el funcionamiento del dispositivo y luego de hacer el verificar la memoria se puede observar que la memoria retenía subió de 11 a 18 millones no hay leaks de memoria cómo se  reportan en el Samsung .

 <img src="images/sprint3avance/creartrackzte.JPG">
 <img src="images/sprint3avance/memoriaztetrack.JPG">

Evidencia con uso de zpu del 50% lo cual es alto teniendo en cuenta que no se están utilizando llamadas a apis pero se pueden observar 53 hilos abiertos de ejecución. 
<img src="images/sprint3avance/cpuzte.JPG">

Se puede observar que al final de la revisión luego de ejecutar todas las pruebas podemos evidenciar una memoria retenida de 15 millones con 1491 clases comparado contra la iteracción antes de hacer todos los cambios el cual reportaba 1632 clases con 16 millones esto muestra una mejora significativa en el uso de los recursos de la aplicación debido a los cambios ya mencionados anteriormente. 

 <img src="images/sprint3avance/zteantes.JPG">
 <img src="images/sprint3avance/ztememoriafinal.JPG">

# Samsung Galaxy A71 

Se ejecutan las pruebas en un dispositivo Samsung Galaxy A71 que tiene una versión de Android 11 una memoria de 128 gigas y una RAM de una 6 GB. Se identifica uso de CPU del 20% al iniciar la aplicativo una memoria del 65.4 la que incrementa cuando carga el aplicativo completamente a 214 megas el uso que se produce mantiene un 25% cuando se inicia navegar.

Se puede analizar que al tener más capacidades este dispositivo, la memoria usada se incrementa con relación a los dispositivos anteriores donde en el ZTE era de 64 MB y el samsung 130 MB. 

Este es el estado de la aplicación al abrirla. 

<img src="images/sprint3avance/memoriainiciogalaxy.JPG">

En este dispositivo, desde el comienzo se está optimizando la aplicación, incluyendo el uso de memoria caché. A continuación, se muestra el estado de la aplicación al detallar dos álbumes diferentes, el primero que ya se había visto anteriormente para que se guardará en caché la imagen, y el segundo abierto por primera vez en el dispositivo: 

<img src="images/sprint3avance/memoriainiciogalaxy2.JPG">


Se ve un incremento considerable en el tamaño retenido al entrar al detalle del álbum que no tiene su imagen guardada en memoria caché, en particular un aumento de dos millones en el bitmap. 

<img src="images/sprint3avance/memoriainiciogalaxy3.JPG">


Se puede observar un consumo de memoria alto en el arranque de la app, esto corresponde a la renderización de las imágenes por parte de Glide, este es controlado por el garbage collector y la estrategia de manejo de memoria, los cuales de no existir podriamos tener OMM.

<img src="images/sprint3avance/consumos.JPG">

Se puede observar los llamados de red después de crear un track los cuales descienden y se cierran al terminar el llamado esto teniendo como base los viewmodelScope de las corrutinas.

<img src="images/sprint3avance/red.JPG">

