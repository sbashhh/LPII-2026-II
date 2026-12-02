# Vanguardia Estelar: Horizonte Zero

* **Modelo:** Modelo B - Cazadores del espacio (juego de naves)

* **Integrantes y usuarios de GitHub:**

  * Sebastian Hernandez (`@sbashhh`)

  * Rafael Cabello (`@rafael-2807`)

* **Asignatura:** Lenguaje de Programacion II (C++) - Seccion A (2026-II)

## Descripcion del proyecto

**Vanguardia Estelar: Horizonte Zero** es un minijuego de consola del genero *shoot 'em up* desarrollado en C++ estructurado para una ventana de $80 \times 25$ caracteres. El jugador pilota una nave en la parte inferior de la pantalla disparando hacia arriba mientras esquiva o destruye amenazas en el espacio.

El **Modo Campana (10 niveles)** es una aventura para un jugador con 3 vidas iniciales, puntaje acumulable, registro del record de la sesion y escalada progresiva de dificultad. Se supera cada nivel al eliminar a toda la formacion enemiga (incluyendo enemigos de 1 y 2 impactos, descensos al tocar bordes, ataques en picada en los niveles 7-9 y el Jefe Final con 2 escoltas y ataque *Rayo barredor* en el nivel 10); se pierde la partida si las vidas llegan a `0`, mostrandose la pantalla final con el nivel alcanzado y el puntaje obtenido, o la pantalla de victoria total si se derrota al Jefe Final.

El **Modo Duelo (2 jugadores)** permite enfrentar en un mismo teclado a un jugador controlando la nave (3 vidas) contra otro jugador controlando al jefe (20 impactos de vida) en dos mapas seleccionables: *Espacio abierto* y *Cinturon de asteroides* (con asteroides destructibles tras 3 impactos). Gana la nave si reduce a `0` la vida del jefe antes de quedarse sin vidas, y gana el jefe si agota las 3 vidas de la nave; al concluir se muestra el ganador y se regresa al menu.

## Controles de cada jugador

### Modo 1: Campana (1 jugador)

* **Mover nave a la izquierda:** `A` o `Flecha Izquierda`

* **Mover nave a la derecha:** `D` o `Flecha Derecha`

* **Disparar:** `W` o `Barra espaciadora`

* **Volver al menu principal:** `ESC`

### Modo 2: Duelo (2 jugadores en un mismo teclado)

* **Jugador 1 (Nave - 3 vidas):**

  * **Mover izquierda / derecha:** `A` / `D`

  * **Disparar:** `W`

* **Jugador 2 (Jefe - 20 impactos):**

  * **Mover izquierda / derecha:** `Flecha Izquierda` / `Flecha Derecha`

  * **Disparo normal:** `Flecha Arriba`

  * **Ataque especial (rafaga de 3 tiros, enfriamiento de 8 s):** `Flecha Abajo`

* **Volver al menu principal:** `ESC`

## Como compilar y ejecutar

1. Abre el archivo fuente del juego (por ejemplo, `minijuego_3.cpp`) en **Dev-C++** o en tu IDE/terminal configurado con `g++` para Windows.

2. Asegurate de que la consola tenga dimensiones de $80 \times 25$ caracteres para una visualizacion limpia.

3. Compila y ejecuta presionando **F11** en Dev-C++ (o compilando con `g++ minijuego_3.cpp -o minijuego.exe` y ejecutando `minijuego.exe` en consola de Windows).

## Link del video pitch en YouTube

* **Enlace del video pitch:** `https://youtu.be/QDoS8j_Jnqo?si=0VGZpd0e5lNPN9wF`

## Tabla de pruebas

| N.° | Modo | Accion o entrada | Resultado esperado | Resultado obtenido | ¿Paso? (Si / No) | 
| ----- | ----- | ----- | ----- | ----- | ----- | 
| 1 | Menu | Escribir `x` en la opcion | Mensaje de error y vuelve a pedir la opcion | `leerOpcionMenu` detecta el fallo de `cin`, limpia el buffer, muestra mensaje de entrada invalida y reintenta la lectura | Si | 
| 2 | Menu | Escribir `0` o `9` en la opcion | Mensaje de opcion fuera de rango y vuelve a pedir la opcion | `leerOpcionMenu` detecta valor fuera de `[1, 4]`, muestra aviso de rango y solicita nuevamente la opcion | Si | 
| 3 | Menu | Seleccionar `3` (Instrucciones) y pulsar una tecla | Muestra las reglas/controles y regresa al menu principal | `mostrarInstrucciones` despliega los controles y reglas de ambos modos y vuelve al menu tras `getch()` | Si | 
| 4 | Campana | Mantener la flecha izquierda o `A` en el borde izquierdo | La nave se detiene en el limite izquierdo y no sale de la pantalla | `moverJugadorHorizontal` limita `nuevaX` a `LIM_IZQ` (`2`) y detiene el desplazamiento en el borde | Si | 
| 5 | Campana | Mantener la flecha derecha o `D` en el borde derecho | La nave se detiene en el limite derecho y no sale de la pantalla | `moverJugadorHorizontal` limita `nuevaX` a `LIM_DER - anchoSprite + 1` (`73`) y no supera el margen | Si | 
| 6 | Campana | Pulsar teclas no asignadas (por ejemplo `Q` o `Z`) durante un nivel | El juego continua con normalidad sin errores ni cierres | Las teclas no asociadas a movimiento, disparo o `ESC` son ignoradas y el bucle sigue operando normal | Si | 
| 7 | Campana | Disparar a un enemigo tipo 2 (`{#}#`) dos veces | Recibe 2 impactos, se destruye y suma los puntos correspondientes | El primer impacto resta 1 de `evida` y suma `50` pts; el segundo elimina al enemigo y suma `150` pts | Si | 
| 8 | Campana | Pulsar `ESC` durante una partida de campana | Sale del nivel y regresa al menu principal | Se activa `salioMenu = true`, se interrumpe el bucle del nivel y se retorna al menu principal | Si | 
| 9 | Jefe final | Quedarse debajo del rayo barredor activo | La nave pierde una vida | Al coincidir `navX` con el rango del rayo activo, se descuenta `1` vida y se actualiza el HUD | Si | 
| 10 | Jefe final | Reducir la vida del jefe a `0` en el nivel 10 | Muestra la pantalla de victoria total con el puntaje final | Al llegar `vidaJefe <= 0`, se marca `superado = true`, `ganoTodo = true` y `pantallaFinal` muestra Victoria Total | Si | 
| 11 | Duelo | J2 pulsa flecha abajo dos veces seguidas | El segundo especial no sale hasta que pasen 8 s | El primer pulso dispara 3 proyectiles y reinicia `ultimoEspecialJ2`; el segundo es bloqueado mientras `restante > 0` | Si | 
| 12 | Duelo | Elegir mapa 2 y disparar 3 veces al mismo asteroide | El asteroide bloquea los disparos y se destruye al tercer impacto | Cada disparo absorbe el proyectil y resta `1` a `aVida`; al llegar a `0`, se borra el asteroide de pantalla | Si | 
| 13 | Duelo | Agotar las 3 vidas de J1 o los 20 impactos de J2 | Se muestra la pantalla final indicando el ganador y vuelve al menu | `jugarDuelo` asigna ganador `2` (si `vidasJ1 <= 0`) o `1` (si `vidaJ2 <= 0`) y `pantallaFinal` muestra el ganador | Si | 
| 14 | Menu | Seleccionar `4` (Salir) | Muestra mensaje de despedida y finaliza el programa limpiamente | Se limpia la pantalla, se muestra el mensaje de despedida y el `do-while` termina retornando `0` | Si | 

## Ideas para escalar el juego

1. **Sistema de potenciadores (power-ups) y municion especial:** Agregar capsulas que caigan al destruir enemigos (por ejemplo, disparo doble, escudo temporal o recuperacion de vida) usando arreglos unidimensionales paralelos.

2. **Mas mapas y mecanicas en el modo Duelo:** Incorporar un tercer mapa con campos de escombros moviles o zonas de gravedad, ademas de un modo cooperativo o marcador de mejores puntuaciones por modo.

3. **Patrones de movimiento y fases adicionales en jefes:** Anadir fases intermedias en el jefe con cambios de velocidad, proyectiles teledirigidos simples o escoltas que reaparezcan tras un tiempo.