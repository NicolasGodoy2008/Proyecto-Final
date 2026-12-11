# El impacto de las nuevas tecnologías en la sociedad: desarrollo y proyección de soluciones informáticas

##  Información general
* **Nombre del proyecto:** Juego de la Serpiente en Python
* **Institución:** Universidad Internacional del Ecuador (UIDE)
* **Carrera:** Ingeniería en Software
* **Asignatura:** Lógica de Programación
* **Docente:** Lilian Marlene Aman Ramos
* **Integrante:** Nicolás Godoy
* **Fecha:** 11 de diciembre de 2026


##  Objetivo del sistema
### Objetivo General: 

Desarrollar un porgrama del juego de la serpiente aplicando las estructuras logicas y funcionales aprendidas en las horas de clases.

### Objetivos Especificos:

-Utilizar estructuras como condicionales y bucles para controlar el transcurso de la partida, teniendo en cuenta la sumatoria de puntos y los choques contra la cola o los muros.

-Fortalecer las hailidades de resolucion de problemas y pensamiento logico mediante la creacion de un sistema funcional con el lenguaje de programacion Python


## Problemática
Al seleccionar el programa de la serpiente me surgieron algunas preguntas:

* **¿Cuántas personas podrían jugarlo?** Una sola persona.
* **¿De qué va a tratar el videojuego?** Consistirá en mover a una serpiente para conseguir la mayor cantidad de puntos.
* **¿Selección de dificultad?** Habrá 3 modos de dificultad: Fácil, Medio, Difícil.
* **¿Cuáles serán los controles?** Los controles serán arriba (8), abajo (2), derecha (6), izquierda (4) y volver al menú (5).
* **¿Cuándo se pierde?** El juego terminará cuando la serpiente toque un muro o con su propia cola.


## Procedimiento
Antes de comenzar con la codificación del programa, utilice diagramas de flujo que explican el funcionamiento del sistema como los movimientos de la serpiente, el menú principal, el funcionamiento del puntaje y cuando el usuario pierde la partida. Luego comencé con el desarrollo del programa basándome en los diagramas de flujo, adaptando el funcionamiento en líneas de código y corrigiendo errores de logica.


##  Dificultades y cómo las solucionamos

### Limitaciones
* Al trabajar con la consola de Python, no se lograba observar en una pantalla el movimiento de la serpiente, la obtención del punto o cuando se perdía en el juego.
* Si el jugador escribía mal alguna opción, no le permitía continuar con el juego y aparecía un error de ejecución.
* Cuando se ingresaba al bucle para comenzar a jugar, nunca terminaba el ciclo a pesar de obtener **Game Over**.

### Soluciones
* Para resolver el problema, decidimos realizar el juego por turnos, dividiendo el juego en dos partes: el programa le pedirá escribir la tecla para el movimiento y en la consola se verá hacia dónde se moverá la serpiente.
* Utilicé el método `.lower()` para que la palabra que escribiera el usuario sea en minúsculas siempre.
* Utilizamos sentencias `break` para romper el ciclo cuando se obtenía un **Game Over**.

##  Tecnologías y herramientas utilizadas
* **Lenguaje de programación:** Python 3.15.2
* **Editor de código:** Visual Studio Code
* **Diagramas de Flujo:** Raptor Avalonia
* **Sistema operativo:** Windows 11


