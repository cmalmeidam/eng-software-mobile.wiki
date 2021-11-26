# Refactorizar/Reestructurar código 

Se encontró dentro de album fragment en la función onViewCreated que se asignaba el btn crear y un setOnClickListener esto hacia que se crearan múltiples objetos antes de acceder a la vista.

La optimización que hicimos fue trasladar la funcion de  create albumbotom desde onViewCreated a onActivityCreated de modo que la asignación de la responsabilidad se hace hasta cuando la vista ya ha sido creada. 
Abajo se puede observar los cambios realizados.

<img src="images/sprint3avance/crearalbumantesoptimizarcodigoantes.JPG">
<img src="images/sprint3avance/crearalbumantesoptimizarcodigodespues.JPG">