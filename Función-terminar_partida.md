La función terminar partida puede devolver uno de cuatro valores: continúa la partida=0, ganan amarillas=1, ganan moradas=2, empate=3.
La partida puede terminar de tres maneras:
# Gana un jugador
 La función cuenta en cada turno las fichas que hay en el tablero, separando por colores.

´´´c
for (i=0; i<32; i++) //Cuenta el número de fichas de cada color.
    {
        if (tablero[i] % 3 == 0) { amarillas++; } else if (tablero[i] % 3 == 1) { moradas++; }
    }
```

Y si no hay fichas de un color devueleve el valor que corresponde a la victoria del oponente.

´´´c
if(moradas==0) { return 1; } else if(amarillas==0) { return 2; }
```