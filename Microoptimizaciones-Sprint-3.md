# Microoptimizaciones 

  
Con todo el código ya desarrollado de la aplicación procedemos a hacer una revisión de código usando la herramienta de análisis estático lint de android. 

Al ejecutarla, nos reporta el siguiente resultado. 

<img src="images/sprint3avance/lintandroid.JPG"> 

Tenemos dos strings que ya no se usan, el de cancelar y fecha edición por lo cual se eliminan.

<img src="images/sprint3avance/stringsnousados.JPG"> 
<img src="images/sprint3avance/stringsnousados2.JPG"> 

También encontramos un linearlayout anidado que es innecesario, por lo cual transferimos la responsabilidad al padre.

<img src="images/sprint3avance/linearlayout.JPG"> 
<img src="images/sprint3avance/linearlayout2.JPG"> 

Esto también se encuentra en el detalle del coleccionista, donde hay varios layouts anidados, por lo cual se cambia a un constraint layout para evitar tantos layouts y así reducir el consumo.

<img src="images/sprint3avance/linearlayout3.JPG"> 
<img src="images/sprint3avance/linearlayout4.JPG"> 

También se encuentra un repintado en el collector detail fragment a blanco el cual se retira.
<img src="images/sprint3avance/repintado.JPG"> 

Se encuentra una declaración en un xml que no se usa.
<img src="images/sprint3avance/declaracionxml.JPG"> 
<img src="images/sprint3avance/declaracionxml2.JPG"> 

Se eliminan algunas variables no usadas.
<img src="images/sprint3avance/variablenousada.JPG"> 

Finalmente se encuentran imports no necesarios.
<img src="images/sprint3avance/imports.JPG"> 
<img src="images/sprint3avance/imports2.JPG"> 

Se corrigen algunos constructores redundantes.
<img src="images/sprint3avance/redundantconstructor.JPG">


