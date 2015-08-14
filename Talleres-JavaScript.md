# Talleres JavaScript

Primero que todo vaya a Plunker y cree una cuenta con su cuenta de github.

Ud. debe estudiar los tutoriales de HTML, CSS y javascript que se encuentra en http://www.w3schools.com/. Adicionalmente debe crear un Plunker por cada uno de los siguientes talleres

## Taller 1 Javascript Navegación y manipulación del DOM 
1. Escribir un script que despliegue:

 a. El nombre del dominio del servidor que tiene el documento html

 b. El número de headers h1, h2 y h3 que contiene el documento

2. Escribir un script que modifique:

 a. Los headers h1 para que todos tengan el valor "Esto es un header h1"

 b.- Que remplace un párrafo identificado con (id="demo") con el texto "Esto es un nuevo texto"

## Taller 2 Javascript Validación de datos en las formas

1. Para la forma que desarrolló en el taller de HTML agregue lo necesario para que cuando se haga submit, valide que todos los campos tengan valor; de otro modo al lado de cada campo debe salir "Se requiere que ingrese un valor" (al lado no en una alerta).

## Taller 3 Javascript Variables y tipos de datos

###Mini Calculadora

Crear una forma básica que reciba dos campos de entrada "Operando 1" y "Operando 2". También debe tener un botón para cada operación básica de suma, resta, multiplicación y división (+, -, *, /) y un campo Resultado que despliegue como salida el resultado de la operación. 

En su función js declare las variables op1, op2 y resultado. Ensaye con distintos tipos de datos como entrada.   

Por favor revisar [operadores](http://www.w3schools.com/js/js_operators.asp) y [tipos de datos](http://www.w3schools.com/js/js_datatypes.asp).


## Taller 4 Funciones Javascript (lo básico)

1. Desarrolle los ejercicios que se encuentran al final de [ejercicios 1 al 5](http://www.w3schools.com/js/js_functions.asp)

2. 

## Taller 5 Objects (lo básico)

1. Cree un objeto `estudiante`  que tenga de atributos `nombre` (cuyo valor sea su nombre), `carrera` que está estudiando y `semestregrado` que es el semestre esperado para graduarse.  Agregue un atributo llamado `infoFechaGrado` cuyo valor sea una función que retorna una cadena que concatena "El estudiante <su nombre> quien está estudiando <su carrera> espera graduarse <su semestre de grado>". 

Para ver el resultado, escriba un html que contenga:

``<p>Creando un objeto javascript</p>``

``<p id="demo"></p>``
...

y luego invoque la función: 

``document.getElementById("demo").innerHTML = estudiante.infoFechaGrado();``

Ahora verifique qué sucede si invoca sin los paréntesis: 

document.getElementById("demo").innerHTML = estudiante.infoFechaGrado;