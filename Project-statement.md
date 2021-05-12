Universidad de San Carlos de Guatemala 
Facultad de Ingeniería
Introducción a la Programación y Computación 1 - Sección A
Cat. Ing. Marlon Francisco Orellana López
Aux. Ali Basem Daryousef Tahuite
Aux. Manuel Francisco Galván Reyna

#PRÁCTICA 1

![](https://firebasestorage.googleapis.com/v0/b/fitness-c3efa.appspot.com/o/imagenes_compi2%2FUsac_logo.png?alt=media&token=fabe421d-08b5-47e8-8269-24f4ccec506a)


## Serpientes y Escaleras

###Objetivos

#### Generales

* Familiarizar al estudiante con el lenguaje de programación Java.
* Elaborar la lógica que soluciona el problema planteado.
* Aplicar los conocimientos recibidos en las clases de laboratorio.

#### Especificos
                
* Aplicar conocimientos de programación modular.
* Abstraer el diagrama de flujo de las funcionalidades de la aplicación.
* Ampliar el conocimiento de estructuras de control en Java.

### DESCRIPCIÓN
Se debe desarrollar una aplicación en consola que emule la lógica del juego “Serpientes y Escaleras”. La aplicación debe ser desarrollada en el lenguaje de programación Java. El juego es multijugador, se puede contar con un máximo de 3 jugadores simultáneamente. Cada jugador debe indicar su nombre. La aplicación debe contar un un menú de configuración en el cual se definan las casillas especiales del tablero y se registren los jugadores.

### MENÚ
El menú del juego debe tener las siguientes opciones:
                
1. Aplicar conocimientos de programación modular.
2. Abstraer el diagrama de flujo de las funcionalidades de la aplicación.
3. Ampliar el conocimiento de estructuras de control en Java.

### INICIAR JUEGO
Esta opción consta de 3 fases, las cuales realizan todo el proceso necesario para iniciar una partida de serpientes y escaleras.

- ###### FASE 1 : INGRESAR JUGADORES
En esta fase se debe ingresar al menos dos jugadores (máximo 3). Cada jugador debe ingresar su nombre.
- ###### FASE 2 : CONFIGURACIÓN DEL TABLERO
Esta fase solicita las coordenadas donde se sitúan las serpientes y las escaleras. Las coordenadas serán ingresadas por medio de una cadena con el siguiente formato.“x1,y1;x2,y2;x3,y3”. Un ejemplo de este formato: “1,2;2,3;4,4”. El orden de ingreso es de serpientes primero y escaleras de segundo. Para interpretar estos datos se recomienda el uso del método String.Split o la clase StringTokenizer de Java.
- ###### FASE 1 : JUGAR

El juego inicia asignando un orden de turno aleatorio a los jugadores previamente
ingresados. Luego iniciara el primer turno. Un turno consiste en la elección entre 2
formas de avanzar:

1. Número aleatorio: se debe generar un número aleatorio entre 1 y 12. Se debe imprimir en pantalla el número que se generó.
2. Ingreso de número: se ingresa por medio del teclado.

Durante cada turno se deberá mostrar el nombre del jugador del turno actual, el número
de ronda y el tablero. Se deberá imprimir el tablero de juego antes y después de avanzar. Para terminar su turno el jugador debe presionar la letra “F”. La forma de ganar el juego es que alguno de los jugadores llegue a la casilla final. Si un jugador presiona la tecla “ESC” la aplicación regresará al menú principal, se debe guardar el estado actual del juego antes de regresar al menú principal. Si un jugador cae sobre una casilla marcada con el símbolo de Escalera, deberá moverse a la casilla ubicada en la misma columna de la fila superior. Si un jugador cae sobre una casilla marcada con el símbolo de Serpiente, deberá moverse a la casilla ubicada en la misma columna de la fila inferior. Deberán realizarse las validaciones necesarias para que no hayan Serpientes en el límite inferior del tablero y que no hayan Escaleras en el límite superior del tablero.

#### TABLERO DE JUEGO
El tablero de juego será una matriz de 10 filas por 10 columnas. Las casillas estarán
representadas de la siguiente forma:

1. Inicio del tablero: Estará representado por el símbolo “*” (asterisco).
2. Fin del tablero: Estará representada por el símbolo “$” (dólar).
3. Jugador 1: Estará representado por el número “1”.
4. Jugador 2: Estará representado por el número “2”.
5. Jugador 3: Estará representado por el número “3”.
6. Escalera: Estará representada por la letra “E”.
7. Serpiente: Estará representada por la letra “S”.

Si dos o más jugadores caen en la misma casilla deberán mostrarse los números de los
jugadores separados por coma (Ej. 1,2). De la misma forma, cuando los jugadores estén en el inicio del tablero, la casilla deberá mostrar el símbolo de inicio y los números de los jugadores separados por coma (Ej. *,1,2,3).

[![](https://firebasestorage.googleapis.com/v0/b/serpientes-y-escaleras-81974.appspot.com/o/Sin%20t%C3%ADtulo.png?alt=media&token=1552d4e2-b077-435c-8129-a2de1ba3be98)

> Imagen 1. Ejemplo de tablero de juego

##### REGRESAR AL JUEGO　
Regresa al juego que estaba en curso, cargando el estado del tablero y el estado de los turnos.
##### SALIR　
Cierra la aplicación liberando los recursos utilizados.
##### RESTRICCIONES　
* El programa debe ser desarrollado en lenguaje JAVA.
* Es válido utilizar cualquier IDE o directamente en Notepad.