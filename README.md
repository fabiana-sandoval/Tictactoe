# tic-tac-toe-minimax
Introducción

Para resolver juegos usando inteligencia artificial, se introduce el concepto de un árbol de juego seguido del algoritmo minimax. Los diferentes estados del juego se representan mediante nodos en el árbol del juego, muy similar a los problemas de planificación. La idea es un poco diferente.
¿Cómo funciona?

El algoritmo busca de manera recursiva el mejor movimiento que permita al jugador MAX ganar o no perder (empatar).

El algoritmo:

Analiza el estado actual del juego.
Revisa los movimientos disponibles.
Simula cada movimiento válido alternando entre MAX y MIN.
Continúa hasta encontrar un estado final:
victoria
derrota
empate
