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

2. Repetido Nombres y género en las lista de álbumes

[540,210][1038,485]
El texto hablado de este elemento en el que se puede hacer clic: "Angles, Angles, Classical" es idéntico al de otros 3 elementos.

Excluímos el género de la lista.

