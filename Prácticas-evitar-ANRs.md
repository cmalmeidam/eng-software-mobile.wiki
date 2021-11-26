# Sprint 2
## Corrutinas
Se implementa corrutinas en el llamado API rest de la aplicación.
Se puede observar en el NetworkServiceAdapter donde se utilizó una función suspendida para un llamado asíncrono al API rest, de esta manera si el API Rest no responde por alguna razón, aún la aplicación va a renderizarse y se evitaría un ANR en tal caso.
Esto se aplicó para la obtención de listado de artistas, álbumes y coleccionistas. Abajo algunas imágenes de lo realizado para álbumes.

Cambios NetworkServiceAdapter

<img src="images/sprint2avance/networkservice.JPG">

Cambios Repository

<img src="images/sprint2avance/repository.JPG">

Cambios viewmodels

<img src="images/sprint2avance/viewmodelrefreshdata.JPG">

# Sprint 3

## Corrutinas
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