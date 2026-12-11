# El impacto de las nuevas tecnologías en la sociedad: desarrollo y proyección de soluciones informáticas

##  Información general
* **Nombre del proyecto:** Juego de la Serpiente en Python (Proyecto Integrador)
* **Institución:** Universidad Internacional del Ecuador (UIDE)
* **Carrera:** Ingeniería en Software
* **Asignatura:** Lógica de Programación
* **Docente:** Lilian Marlene Aman Ramos
* **Integrante:** Nicolás Godoy
* **Fecha:** 11 de diciembre de 2026


##  Objetivo del sistema
Desarrollar una versión funcional e interactiva del clásico **Juego de la Serpiente** en consola utilizando **Python**, aplicando las estructuras lógicas, condicionales, bucles y manejo de datos aprendidos en clase para resolver problemas mediante el pensamiento lógico y el diseño algorítmico.


##  Descripción de funcionalidades
El sistema está diseñado para un jugador y cuenta con las siguientes funcionalidades principales:

* **Menú de inicio y selección de dificultad:** Al iniciar, el programa da la bienvenida y permite elegir entre jugar o salir. Si se inicia la partida, el usuario selecciona entre 3 niveles de dificultad (`fácil`, `medio`, `difícil`), validados mediante listas, el operador `in` y el método `.lower()`.
* **Sistema de movimiento por turnos:** El usuario controla la dirección de la serpiente en la consola mediante comandos numéricos (`8` arriba, `2` abajo, `4` izquierda, `6` derecha) o presiona `5` para abandonar la partida y volver al menú.
* **Puntuación y detección de colisiones:** El sistema actualiza el tablero en consola mostrando el cuerpo de la serpiente y el objetivo. Al alcanzar el punto, se incrementa el marcador; si la cabeza choca contra los muros o contra su propia cola, se activa la condición de **Game Over** mediante sentencias `break` para finalizar el ciclo del juego.


##  Diseño y arquitectura del sistema
El desarrollo del software se basó previamente en el diseño de **diagramas de flujo** que modelan la lógica del menú principal, el desplazamiento por turnos de la serpiente, el conteo de puntaje y las condiciones de derrota. *(Los archivos de los diagramas se encuentran incluidos en este repositorio).*


##  Tecnologías y herramientas utilizadas
* **Lenguaje de programación:** Python 3.15.2
* **Editor de código:** Visual Studio Code
* **Control de versiones:** Git y GitHub


