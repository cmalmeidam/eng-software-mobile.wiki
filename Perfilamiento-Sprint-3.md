## Cambio realizado en AlbumFragment
Se revisó la mejora del consumo de memoria en el momento de abrir la aplicación en el dispositivo Samsumg antes y después de realizar el cambio de la funcion de create albumbotom desde onViewCreated a onActivityCreated.
Como se puede observar en las imagenes, esto nos ayudó a que las clases disminuyeran desde 1954 a 1890 al momento de iniciar la aplicación los allocations pasaron de 106927 a 54763 y por último el tamaño de la memoria retenida pasó de 3014501 a 31918133 lo cual representó una mejora significativa en el uso de la memoria.

<img src="images/sprint3avance/crearalbumantesoptimizarprofilerantes.JPG">
<img src="images/sprint3avance/crearalbumantesoptimizarprofilerdespues.JPG">
