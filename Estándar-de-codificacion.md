#*Estándar de Codificación*

Este estándar sera utilizado para los códigos que sean generados durante la realización de este proyecto .

----------
Tabla de Contenidos
-----------------
1. [Nombres de Variables](##Nombres de Variables)
1. [Asignación De Variables](##Asignación De Variables)
1. [Condicionales y bucles](##Condicionales y bucles)
1. [Identación](##Identación)
1. [Alineación](##Alineación)
1. [Espaciado](##Espaciado)
1. [Comillas](##Comillas)
1. [Comentarios](##Comentarios)
1. [Notas](##Notas)

## *Nombres de Variables*

Clases: PalabrasCapitalizadas, la primera letra debe ir en mayúscula.
```sh
MiClase() 
```

Variables y funciones: deben ir en minúscula, pero si esta  conformada por dos palabras la primera letra de la segunda palabra ira en mayúscula.
```sh
var miVariable = 1355;
miPrimeraFuncion(){}
```

Constantes: MAYÚSCULAS_CON_GUIONES_BAJOS.
```sh
const MI_CONSTANTE = 100;
```

## *Asignación De Variables*
No asignar múltiples variables en la misma linea.
Para el proyecto, siempre se debe asignar variables en una nueva línea, no separado por comas:

```sh
// Mal
var a = 1, b = 'fallo', c = 'fun';

var a = 1,
    b = 2,
    c = 3;
    
// Bien
var a = 1;
var b = 2;
var c = 3;
```

##*Condicionales y bucles*

```sh
// Mal
if (condicion) hacerAlgo()

// Bien
if (condicion) {
    hacerAlgo();
}
```

## *Identación*

Se debe identar con 4 espacios.

Ejemplo:

```sh
//Mal
		var aux = true;
		if (condicion) {
	    hacerAlgo();
	}

//Bien
var aux = true;
if (condicion) {
	hacerAlgo();
}
```
##*Alineación*

No alinear los nombres de las variables.

Ejemplo:

```sh
//Mal
var aux     = true;
var inicial = false;

//Bien
var aux = true;
var inicial = false;
```



##*Espaciado*

Espacios después de una palabra clave y antes del corchete.
```sh
if (condicion) {

}
```

##*Comillas*

Siempre se usara comillas simples: ```'no dobles'```.

##*Comentarios* 

Se proveerá de comentarios claros con el siguiente formato:

```sh
/* 
    Explicación breve de lo que hace el código.
 */
```

```
// Comentarios cortos, y deben terminar con punto.
``` 
-------------

> 
> ##*Notas*

> - Los documentos y carpetas creadas en el repositorio serán nombrados de forma clara y con la siguiente estructura:

> <i class="icon-file"></i> Bandeja_Entrada
> <i class="icon-folder-open"></i> Códigos_Realizados

>-  Los mensajes entre los miembros del grupo iniciarán con una etiqueta que permitirá diferenciar mejor los intereses que se expresen en los mensajes, dichas etiquetas serán:
    * [Importante]
    * [Ayuda]
    * [Error]
    * [Pregunta]
    * [Tarea]
    * [Invalido]
    * [Duplicado]
    * [Solución]    
        
_____________________
