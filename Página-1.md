# 1 INTRODUCCIÓN
## 1.1 Objetivo
El objetivo del trabajo es desarrollar un videojuego en red de estilo roguelike con temática de
escape room, siendo programado en java utilizando el framework libGDX.

## 1.2 Alcance
El alcance involucra la creación del juego con las tecnologías mencionadas, la versión de un
jugador, la versión multijugador (en red). En términos de jugabilidad se espera lo siguiente:

Alcance Deseable:
Se espera poder desarrollar un videojuego con niveles infinitos (o hasta donde dé la capacidad de
la máquina) donde cada habitación tengas menos tiempo y sean más los puzles que debas
resolver para avanzar al siguiente nivel.
Habrá diferentes tipos de salas de escape, desde salas convencionales (como presionar un botón
o buscar un código) hasta salas no tan convencionales (como alguna con una mecánica estilo
DDR, Osu! manía, Guitar Hero, o enfrentarse a un jefe).
El juego tendrá ítems (pasivos y activos) que se le asignarán a cada jugador (deben elegir cuál de
los dos utilizará los ítems activos y viceversa) que facilitarán (o complicarán) tus acciones o las de
tu compañero.
Habrá una customización de personaje básica que permitirá cambiar tono de piel, color y estilo de
pelo, barba, ojos, sombrero, etc.

Alcance Mínimo:
En caso de no alcanzar el alcance deseable completo, se implementará como mínimo 10 niveles
con tiempo límite definido (generados aleatoriamente desde una pool definida de habitaciones), 5
tipos de sala de escape, y la implementación de objetos pasivos para ambos jugadores.