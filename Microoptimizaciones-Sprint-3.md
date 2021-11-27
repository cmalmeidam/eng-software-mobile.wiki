# Microoptimizaciones 

  
Con todo el código ya desarrollado de la aplicación procedemos a hacer una revisión de código usando la herramienta de análisis estático lint de android. 

Al ejecutarla, nos reporta el siguiente resultado. 

<img src="images/sprint2avance/lintandroid.JPG"> 

Tenemos dos strings que ya no se usan, el de cancelar y fecha edición por lo cual se eliminan.

<img src="images/sprint2avance/stringsnousados.JPG"> 

También encontramos un linearlayout anidado que es innecesario, por lo cual transferimos la responsabilidad al padre.

<img src="images/sprint2avance/linearlayout.JPG"> 