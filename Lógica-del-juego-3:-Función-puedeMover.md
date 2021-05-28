<head>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<style>
img {
  max-width: 100%;
  height: auto;
}
</style>
</head>

```c
int puedeMover(int tablero[], int pieza, int movimientosPosibles[]);
```
<h1>Argumentos:</h1>
<p>La función puede comer toma como argumentos el tablero (almacena que tipo de ficha se encuentra en cada casilla en todo momento), la pieza pulsada en este turno y el array movimientos_posibles que utilizará como salida.</p>
<h1>Salida:</h1>
<p>Esta función devuelve las posiciones que a las que puede mover la ficha pasada en los argumentos en el array movimientosPosibles y el numero de movimientos que esta puede hacer (dimensión del vector movimientosPosibles).</p>
<h1>¿Como lo hace?</h1>
<p>Lo primero que ocurre en la función es la compensación por el desfase; que aparece al convertir el tablero, de dos dimensiones, al array tablero, de una dimensión por culpa del movimiento diagonal de las damas. Esto hace que para mover a la casilla de abajo a la derecha en una fila par haya que sumarle 5 a la posición de la que partimos, pero para hacer lo mismo desde una fila impar hay que sumarle solo 4. Esto se ve claramente en la imagen inferior.</p>
<img src="https://i.ibb.co/fdKdVPT/Desfase-puede-Mover.png" alt="Desfase-puede-Mover">