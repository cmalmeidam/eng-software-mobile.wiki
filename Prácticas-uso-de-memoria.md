# Refactorizar/Reestructurar código 

Se encontró dentro de album fragment en la función onViewCreated que se asignaba el btn crear y un setOnClickListener esto hacia que se crearan múltiples objetos antes de acceder a la vista.

La optimización que hicimos fue trasladar la funcion de  create albumbotom desde onViewCreated a onActivityCreated de modo que la asignación de la responsabilidad se hace hasta cuando la vista ya ha sido creada. Esto nos ayudó como se puede observar en las imágenes a que las clases disminuyeran desde 1954 a 1890 al momento de iniciar la aplicación los allocations pasaron de 106927 a 54763 y por último el tamaño de la memoria retenida pasó de 3014501 a 31918133 lo cual representó una mejora significativa en el uso de la memoria.

Abajo se puede observar los cambios realizados.

<img src="images/sprint3avance/crearalbumantesoptimizarcodigoantes.JPG">
<img src="images/sprint3avance/crearalbumantesoptimizarcodigodespues.JPG">