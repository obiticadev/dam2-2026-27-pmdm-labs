# Propuesta de videojuego para PMDM

## Objetivo

Desarrollar un videojuego 2D completo y jugable para el resultado de aprendizaje (RA) de videojuegos de **Programación Multimedia y Dispositivos Móviles (DAM2)**. Usaremos un **motor de videojuegos**, como pide la actividad, y trabajaremos en **Android Studio con Java y layouts XML** para practicar lo que vemos en clase y preparar los exámenes.

## Requisitos de la demo

- **Interfaz:** pantalla con un botón **Jugar**, indicador de objetivo o progreso durante la partida y pantalla de resultado con **Reintentar**.
- **Controles:** el jugador debe poder manejar el juego en el móvil o emulador mediante botones, toques, arrastres o inclinación, según la opción elegida.
- **Partida completa:** debe poder iniciarse, terminar al cumplir el objetivo o una condición de derrota, y reiniciarse sin cerrar la app.
- **Colisiones físicas visibles:** la demo debe mostrar cómo reaccionan los objetos al contacto, por ejemplo, rebotar, empujar, derribar o aterrizar. Las reglas basadas únicamente en ocupar o bloquear casillas no bastan para este criterio.
- **Tecnología:** usar un motor de videojuegos y trabajar en Android Studio con Java y layouts XML. Queda por confirmar en la rúbrica si se exige además un motor de física específico.

La pausa, el guardado local y el audio pueden añadirse después de tener la demo jugable, según la rúbrica.

## Opciones aptas para la demo

| Juego | Control y colisiones | Fin de partida |
| --- | --- | --- |
| **Arkanoid** | Arrastrar la pala para que la pelota rebote contra ella, las paredes y los ladrillos. | Romper todos los ladrillos o agotar las vidas. |
| **Pong** | Arrastrar la pala para devolver una pelota que rebota en las palas y paredes. | El primero en marcar cinco puntos gana. |
| **Pinball** | Pulsar los botones de los flippers para hacer rebotar la bola contra obstáculos. | Se muestra la puntuación final al perder las tres bolas. |
| **Hockey de aire** | Arrastrar el mallete para golpear el disco, que rebota contra los bordes. | El primero en marcar tres goles gana. |
| **Minigolf 2D** | Apuntar y ajustar la fuerza del golpe; la bola rebota contra las paredes. | Embocar la bola o agotar los golpes disponibles. |
| **Bolos 2D** | Deslizar el dedo para lanzar la bola, que derriba y desplaza los bolos al chocar. | Se muestra cuántos bolos se han derribado tras un máximo de dos tiros. |
| **Billar 2D** | Apuntar y ajustar la fuerza del taco para provocar choques entre bolas y rebotes en las bandas. | Embolsar todas las bolas objetivo o agotar los tiros. |
| **Laberinto de canica** | Inclinar el móvil para mover la canica, que choca contra las paredes. | Alcanzar la meta o caer en un agujero. |
| **Aterrizaje lunar** | Pulsar los controles de los propulsores para ajustar el descenso. | Aterrizar suavemente en la zona marcada o estrellarse. |
| **Plataformas 2D** | Moverse y saltar; el personaje aterriza sobre plataformas y puede chocar con enemigos. | Llegar a la meta, caer al vacío o chocar con un enemigo. |
| **Catapulta 2D** | Arrastrar y soltar para lanzar proyectiles que golpean y derriban blancos. | Derribar todos los blancos o agotar los tiros. |
| **Torre de cajas** | Tocar para soltar cajas que chocan y se apilan o se desequilibran. | Alcanzar la altura marcada o derrumbar la torre. |
| **Baloncesto de tiros libres** | Deslizar para lanzar la pelota, que rebota en el tablero y el aro. | Encestar tres veces o agotar los cinco tiros. |
| **Fútbol de chapas** | Arrastrar y soltar una chapa para golpear la pelota. | El primero en marcar dos goles gana. |
| **Carrera de obstáculos 2D** | Dirigir el coche por el circuito; los impactos contra obstáculos reducen su velocidad. | Cruzar la meta o agotar el tiempo. |
| **Fusión de frutas** | Elegir dónde soltar cada fruta. Las frutas chocan, ruedan y se fusionan al tocar otra igual. | Crear la fruta objetivo o desbordar el recipiente. |
| **Canicas fuera del círculo** | Apuntar y lanzar una canica para desplazar las demás por impacto. | Sacarlas todas del círculo o agotar los tiros. |
| **Asteroides** | Girar, acelerar y disparar; los proyectiles rompen asteroides y los impactos dañan la nave. | Eliminar todos los asteroides o perder la nave. |
| **Reparto en helicóptero** | Controlar el empuje y soltar una caja para que aterrice en la zona de entrega. | Entregar la caja suavemente o sufrir un choque o un impacto fuerte. |
| **Bola de demolición** | Mover la grúa para balancear la bola y desplazar los bloques al golpearlos. | Derribar la estructura o agotar el tiempo. |

## Propuesta de partida: Arkanoid

**Arkanoid** es la primera opción, pendiente de confirmar la elección y revisar la rúbrica. Una sola pantalla permite mostrar el control táctil y los rebotes, y jugar una partida de principio a fin.

Proponemos usar **libGDX** para la zona de juego y el layout XML de Android para la interfaz. **Pendiente:** confirmar con el profesor que libGDX cuenta para el requisito de usar un motor de videojuegos.

### Primera versión jugable

- Pulsar **Jugar** y arrastrar la pala con el dedo.
- Hacer que la pelota rebote contra la pala, las paredes y los ladrillos. Al romper un ladrillo, actualizar el marcador.
- Descontar una vida si la pelota cae por debajo de la pala. Mostrar **Victoria** al romper todos los ladrillos o **Fin de partida** al agotar las vidas.
- Pulsar **Reintentar** para restaurar los ladrillos, las vidas y el marcador sin cerrar la app.
