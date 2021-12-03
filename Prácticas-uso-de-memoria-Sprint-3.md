# Refactorizar/Reestructurar código 

## Refactorizar botón crear álbum

Se encontró dentro de album fragment en la función onViewCreated que se asignaba el btn crear y un setOnClickListener esto hacia que se crearan múltiples objetos antes de acceder a la vista.

La optimización que hicimos fue trasladar la funcion de  create albumbotom desde onViewCreated a onActivityCreated de modo que la asignación de la responsabilidad se hace hasta cuando la vista ya ha sido creada. 
Abajo se puede observar los cambios realizados.

<img src="images/sprint3avance/crearalbumantesoptimizarcodigoantes.JPG">
<img src="images/sprint3avance/crearalbumantesoptimizarcodigodespues.JPG">

## Refactorizar envío aplicación en el trackviewmodel 

En el fragmento de track estábamos enviando la actividad como un parámetro de process information que va al viewmodel, por otro lado, también le estabamos enviando  el biding el cual es una responsabilidad exclusiva de la vista por lo cual refactorizamos y trasladábamos todo lo que tenía que ver a la vista al fragmento y solo dejamos en el viewmodel el procesamiento de la información para enviar al repositorio. 

<img src="images/sprint3avance/processinformationantes.JPG">
<img src="images/sprint3avance/processinformationantes1.JPG">

Esto nos permite cuidar la arquitectura de la aplicación y evitar memory leaks. 

<img src="images/sprint3avance/processinformationdespues.JPG">

## Una sola función PostRequest en NetworkServiceAdapter

En el Network Service adapter teníamos dos funciones especializadas para post request una para album y otra para track refactorizamos el código de modo que las dos funciones apuntarán a la misma función postrequest, esto nos permite hacer más fácil la lectura del código y evitar que los cambios se propaguen. Así mismo evita creación de objetos innecesaria. 

<img src="images/sprint3avance/antiguopostrequest.JPG">
<img src="images/sprint3avance/nuevopostrequest.JPG">

# Adaptar consumo de memoria
Se agrega una función para que aún cuando la aplicación no esté con memoria baja,haga un trim de memoria baja, esto con el fin de liberar memoria y evitar OOM.
<img src="images/sprint3avance/getmemoryinfo.JPG">

# Cerrar corrutinas 
Se estaban dejando abiertas corrutinas las cuales hacían llamados constantes a la red, por lo cual se agregó un cancelAndJoin job, para asegurar que esta corrutina se cierra y no siga consumiendo recursos luego de consumida.
<img src="images/sprint3avance/cancelandjoin.JPG">



