# Propuesta de videojuego para PMDM

## Objetivo

Desarrollar un videojuego 2D completo y jugable para el resultado de aprendizaje (RA) de videojuegos de **Programación Multimedia y Dispositivos Móviles (DAM2)**. Lo haremos en **Android Studio con Java y layouts XML, sin un motor de videojuegos externo**, para que el proyecto sirva también para practicar lo que vemos en clase y preparar los exámenes.

La idea es aprovechar el juego para trabajar la lógica en Java y, según la opción elegida y la rúbrica, practicar controles táctiles, dibujo 2D, gestión de la pausa, persistencia local y audio. No hace falta meter todos estos contenidos en la primera versión.

## Opciones

| Juego | Qué haríamos | Qué practicaríamos y dónde está la dificultad |
| --- | --- | --- |
| **Snake** | Mover una serpiente por una cuadrícula, recoger comida y evitar chocar con los bordes o con su cuerpo. | Dibujo 2D, controles, actualización a intervalos y récord local. Las colisiones se comprueban por casillas. |
| **Arkanoid** | Mover una pala con el dedo para hacer rebotar una pelota y romper ladrillos. | Control táctil, animación y efectos de sonido. Lo más delicado son los rebotes, especialmente en las esquinas. |
| **Simón dice** | Mostrar una secuencia de luces y sonidos que el jugador debe repetir. | Eventos, tiempos y audio. El reto es coordinar cuándo se reproduce la secuencia y cuándo se aceptan pulsaciones. |
| **Sokoban** | Empujar cajas hasta sus destinos en un tablero con varios niveles. | Matrices, reglas de movimiento y guardado del progreso. Se juega por turnos y no necesita un temporizador para mover las piezas. |
| **2048** | Deslizar y combinar fichas del mismo valor hasta alcanzar una meta. | Gestos, matrices y guardado de puntuación. El reto es combinar las fichas en el orden correcto sin fusionar dos veces la misma ficha en un movimiento. |
| **Columns** | Colocar columnas de tres colores y formar grupos del mismo color para eliminarlos. | Caída automática y detección de combinaciones. Conserva el estilo de los bloques que caen, con un giro más sencillo: cambiar el orden de los colores. |
| **Tetris simplificado** | Mover y girar piezas que caen para completar líneas. | Matrices, temporización y colisiones. Fue la idea inicial; se puede simplificar cancelando cualquier giro que choque con el tablero o con otra pieza. |

## Propuesta de partida: Snake

**Snake es la primera opción**, pendiente de confirmar la elección y revisar la rúbrica. Permite empezar con una partida jugable en poco tiempo y reservar margen para practicar otras partes de Android. Si queremos dar más peso a la animación y al control con el dedo, la alternativa principal es **Arkanoid**. Si queremos centrarnos en audio, **Simón dice** encaja mejor.

### Primera versión jugable

- Dibujar el tablero y mover la serpiente con cuatro botones.
- Hacer que la serpiente avance a intervalos y crezca al recoger comida.
- Actualizar la puntuación y detectar el final de la partida al chocar.
- Permitir reiniciar y pausar la partida al salir de la app.

Separaremos las reglas de la partida en Java de la pantalla que dibuja el tablero y recibe las pulsaciones. Una vez que se pueda jugar de principio a fin, podremos añadir un menú, un récord guardado en el dispositivo y efectos de sonido si encajan con la rúbrica.

**Meta de entrega:** poder iniciar una partida en el móvil o emulador, completarla hasta el final y empezar otra sin cerrar la app. Si elegimos otro juego, conservaremos esa meta y adaptaremos las reglas y los controles.
