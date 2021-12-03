# Corrutinas
Se implementa corrutinas en el llamado API rest de la aplicación. Se puede observar en el NetworkServiceAdapter donde se utilizó una función suspendida para un llamado asíncrono al API rest, de esta manera si el API Rest no responde por alguna razón, aún la aplicación va a renderizarse y se evitaría un ANR en tal caso. Esto se aplicó para el post de asociar un track a un álbum, y al get de traer los tracks de un álbum.

Cambios NetworkServiceAdapter

<img src="images/sprint3avance/networkserviceget.JPG">
<img src="images/sprint3avance/networkservicepost.JPG">

TracksRepository 

<img src="images/sprint3avance/tracksrepositoryget.JPG">
<img src="images/sprint3avance/tracrepositorypost.JPG">

Cambios viewmodels

<img src="images/sprint3avance/viewmodelrefreshdataget.JPG">
<img src="images/sprint3avance/viewmodelrefreshdatapost.JPG">

# Cachig

Se utiliza un sharedpreference con el fin de qué la aplicación se pueda correr sin necesidad de acceder a la red se hizo este cambio debido al que al ejecutar la aplicación sin wifi o sin red móvil podíamos evidenciar que el aplicativo no respondía se bloqueaba y se cerraba inmediatamente. 

Para el caso de los tracks los cuales si se actualizan regularmente utilizamos una estrategia que es primero validar que haya red puede ser de wifi o red de datos después de validar si hay esta red si la encuentra entonces va hacer la actualización del cache en el caso de que no tenga acceso a la red va a validar si  dentro de la memoria caché tiene esa información, de no tenerla va a entregarnos una lista vacía, de encontrarlo traer a la lista del cache de esa forma se asegura que el aplicativo no nos genere una application no respond y soporte escenarios fuera de linea. 

<img src="images/sprint3avance/cachemanager.JPG">
<img src="images/sprint3avance/tracksrepositoryget.JPG">

# Imagen almacenada

En el detalle de coleccionista se puede observar que hay una imagen que aunque es la misma siempre se está trayendo de una url , por lo cual consume red y cpu al traerla. Esta imagen se puede almacenar como imagen vector para que lo consulte de la aplicación y no la tenga que traer y transformar siempre.
<img src="images/sprint3avance/colectorimagen.JPG">
<img src="images/sprint3avance/colectorimagen2.JPG">

# Error Monkey

Se evidenciaba al ejecutar un monkey errores aleatorios durante la navegación de fragmentos que paraban la ejecución del monkey, como se ve a continuación:

<img src="images/sprint3avance/safenavigation_pre1.jpg">

<img src="images/sprint3avance/safenavigation_pre2.jpg">

Para evitar que el monkey finalizará su ejecución, se creó una función auxiliar que ignorará ese error asociado a dar click a dos links al mismo tiempo, de la siguiente forma:

<img src="images/sprint3avance/safenavigation_post1.jpg">

<img src="images/sprint3avance/safenavigation_post2.jpg">

<img src="images/sprint3avance/safenavigation_post3.jpg">

Se reemplezaron todos los métodos de navegación existentes por navigateSafe en las siguientes clases:

AlbumDetailFragment.kt, AlbumFragment.kt, AlbumsAdapter.kt, CollectorsAdapter.kt, MusiciansAdapter.kt