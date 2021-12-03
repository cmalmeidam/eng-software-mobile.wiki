# Accesability Checker

https://uniandes-my.sharepoint.com/:f:/g/personal/c_almeidam_uniandes_edu_co/EhcUdgdxgwRLhd2eVsXpCzIBAQSUlypId8Q10MLhziw9EQ?e=9lmVfs

Se ejecuta el accessibility checker en el dispositivo encuentra 24 pantallas revisamos cada una de las funcionalidades descritas y encontramos las siguientes issues: 
1. Título en el toolbar coincidente con la barra de navegación.
com.example.vinilosandroid:id/albumFragment
El texto hablado de este elemento en el que se puede hacer clic: "Albumes" es idéntico al de otros 1 elementos.

com.example.vinilosandroid:id/musicianFragment
El texto hablado de este elemento en el que se puede hacer clic: "Artistas" es idéntico al de otros 1 elementos.

com.example.vinilosandroid:id/collectorFragment
El texto hablado de este elemento en el que se puede hacer clic: "Coleccionistas" es idéntico al de otros 2 elementos.

Cambiamos en el toolbar el nombre de álbumes, artistas y coleccionistas a lista de álbumes, artistas y coleccionistas con el fin de que los nombres no sean idénticos. 

<img src="images/sprint3avance/albumesantes.JPG">

## Corrección

<img src="images/sprint3avance/albumesdespues.JPG">

2. Repetido Nombres y género en las lista de álbumes

[540,210][1038,485]
El texto hablado de este elemento en el que se puede hacer clic: "Angles, Angles, Classical" es idéntico al de otros 3 elementos.
cambiamos la descripción del nombre del álbum a imagen del álbum para que la descripción de la imagen sea diferente, esto lo hicimos para el detalle de álbum, lista de artista, detalle de artista y detalle de coleccionista

Excluímos el género de la lista.

<img src="images/sprint3avance/coleccionistaantes.JPG">

## Corrección

<img src="images/sprint3avance/coleccionistadespues.JPG">

3. Relación contraste en los formularios

com.example.vinilosandroid:id/txtTrackName
La relación de contraste del texto del elemento es 2.68. Esta cifra se basa en una estimación del color #9E9E9E del primer plano y del color #FFFFFF del segundo plano. Te recomendamos que uses colores que aumenten la relación de contraste más de 4.50 para textos de pequeño tamaño o a 3.00 para textos de gran tamaño. Es posible que este elemento solo sea parcialmente visible en un contenedor desplazable.

<img src="images/sprint3avance/asociarsantes.JPG">


<img src="images/sprint3avance/asociarsdespues.JPG">

cambiamos el color default del edittext a un color más oscuro #535153 para que aumente el contraste.

Finalmente se vuelve a ejecutar el accesability checker y encontró 0 problemas de accesabilidad.
En el siguiente enlace se pueden ver los resultados.

https://uniandes-my.sharepoint.com/:f:/g/personal/c_almeidam_uniandes_edu_co/EhsO3lLze2BBk38ChfpaDxkB9JsSzJGR7OhvxaA7y8mulw?e=56F4cN

## Talkback

Se ejecutó el talback en un teléfono y se empezaron a leer todas las vistas y a hacer pruebas funcionales de todas las historias de usuario para identificar problemas con el screenreader que no se identician con el accesibility checker.
Allí encontramos que al ingresar a los fragmentos no lee el título del mismo, por lo cual procedimos a identificarlos, ingresando en todos los onViewCreated un binding.root.announceForAccessibility(getString(R.string....)) con el fin de que se pueda indicar al usuario donde está situado en la aplicación.

<img src="images/sprint3avance/lecturatitulo.JPG">

Se identifica que cuando entra a un fragmento que tiene in spinner el no lee el nombre del fragmento sino el primer dato del dropdown, no pudimos identificar como solucionarlo, lo reportamos como un issue para siguientes iteraciones.

Finalmente en crear album el input text fecha de lanzamiento tiene un hint dd/mm/yyyy el cual el reader lo lee inaudible por lo cual se cambia el hint a dia/mes/año.

<img src="images/sprint3avance/fecha.JPG">

También identiicamos que las descripciones de los contenidos de los botones no eran adecuados por lo cual lo cambiamos a un texto más descriptivo

<img src="images/sprint3avance/contentboton.JPG">

## Robo
Robo de testlab nos indicó un warning weak para mejorar el ratio de contratse en la barra de navegación por lo cual se aclara para mejorar el contraste.
<img src="images/sprint3avance/ratio.JPG">
<img src="images/sprint3avance/ratio2.JPG">

## Lint

Al ejecutar el analizador de lint este no encontró ningún problema de accesabilidad.

<img src="images/sprint3avance/lintacces.JPG">

