# Samsung S9 Plus

## Cambio realizado en AlbumFragment
Se revisó la mejora del consumo de memoria en el momento de abrir la aplicación en el dispositivo Samsumg antes y después de realizar el cambio de la funcion de create albumbotom desde onViewCreated a onActivityCreated.
Como se puede observar en las imagenes, esto nos ayudó a que las clases disminuyeran desde 1954 a 1890 al momento de iniciar la aplicación los allocations pasaron de 106927 a 54763 y por último el tamaño de la memoria retenida pasó de 36014501 a 31918133 lo cual representó una mejora significativa en el uso de la memoria.

<img src="images/sprint3avance/crearalbumantesoptimizarprofilerantes.JPG">
<img src="images/sprint3avance/crearalbumantesoptimizarprofilerdespues.JPG">

Haciendo los cambios realizados Se puede observar que las clases se redujeron de 1278 a 1244 Esto se atribuye a los cambios realizados en la creación de objetos en el álbum fragment. 
<img src="images/sprint3avance/crearalbumantesoptimizarprofilerantes.JPG">
El uso de cpu al principio de la aplicación se redujo de 55 a 33 threads con un consumo promedio del apps del 0% esto muestra la optimización te lo hizo de la CPU. 

<img src="images/sprint3avance/iniciocpusamsungdespues.JPG">
<img src="images/sprint3avance/iniciomemoriasamsungdespues.JPG">
También podemos observar que el consumo de red desaparece al momento de abrir la aplicación esto debido al cambio realizado para que se almacene el caché cuando se hace un cambio o se agrega un álbum en lugar de hacer llamados cada vez que entra al fragmento del álbum 
<img src="images/sprint3avance/inicioredsamsungdespues.JPG">

Se puede observar que después de los cambios realizados en el crear algo separando las funciones de llamar y postear logramos una reducción en las en el tamaño retenido de 81 a 37 millones y las location de 174,000 a 50,000 lo cual indica  mejoramiento en el consumo de memoria 

<img src="images/sprint3avance/crearmemoriasamsungdespues.JPG">

Por último se puede observar que al finalizar la navegación después de recorrer todas las historias en todas las funcionalidades podemos ver que no hay leaks reportados solamente hay 1856 clases y la memoria retenida es de 33,100,000 esto debido a la solicitud realizada para el manejo de memoria lo cual hace que no se acumule tanta basura en la memoria y libere memoria regularmente esto ayudará para que la aplicación no genere out of memory errors. 
<img src="images/sprint3avance/finsamsungdespues.JPG">

