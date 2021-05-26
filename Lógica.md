<pre>
<h1>¿Cómo sabe el programa en que situación se encuentra la 
partida?</h1>
<pre>El tablero el nuestro programa está almacenado como un vector de enteros de dimensión 32, guardando en cada uno de 
los espacios del vector la situación de la casilla correspondiente según la imagen siguiente.
<a href="https://ibb.co/f1jCH1g"><img src="https://i.ibb.co/f1jCH1g/Numeracion-del-tablero.png" alt="Numeracion-del-tablero" border="0" ></a>
De esta manera podemos controlar que tipo de ficha hay en cada casilla en todo momento.</pre>
<h3>¿Con qué valor se almacena cada tipo de ficha en el array tablero?</h3>
<pre>    Peón amarillo: 0
    Peón morado: 1
    Casilla vacía: 2
    Dama amarilla: 3
    Dama morada: 4<br><br>
Teniendo ya todo esto fijado inicializamos el tablero justo antes de iniciar la partida.</pre>

```c 
for (k=0;k<32;k++) //Se reinicia el tablero
{
    if(k<=11)
        tablero[k]=1;
    else if(k<=19)
        tablero[k]=2;
    else if(k<=31)
        tablero[k]=0;
}
```

<h1>¿Cómo funciona el juego en sí?</h1>
<h3>El bucle principal</h3>
<pre>
El juego funciona dentro de un bucle que estará activo hasta que se acabe la partida, es decir, hasta que la función
terminar partida devuelva un numero distinto de 0. (La función terminar partida se analizara en detalle más adelante)<br><br>

Lo primero que ocurre en el bucle es un if que separa los turnos del bot del de los jugadores.</pre>
```c
if (colorBot == turno % 2)
{
    //La IA hace su turno
}
else
{
    //El jugador hace su turno
}
```
<pre>La variable colorBot toma el valor 0 si el bot juega como amarillas, 1 si juega como moradas y -1 si está desactivado. 
colorBot se asigna al seleccionar el modo de juego y sirve para anotar si el bot está activo y en caso de que lo esté, con 
que color está jugando. En caso de estar en modo multijhugador la condición del if nunca se verificaría y el juego se da
exclusivamente en la cláusula else, que comentaremos a continuación.</pre>
<h3>El juego en el turno de un jugador</h3>
<pre>Lo primero que se ejecuta en el turno de un jugador es la función pos_raton, la cual devuelve la casilla que se a pulsado
(su valor de 0 a 31 segun el array tablero) o -1 en el caso de que se haya pulsado en un lugar no jugable (fuera del tablero o en 
las casillas negras, donde no se pueden colocar fichas).
</pre>