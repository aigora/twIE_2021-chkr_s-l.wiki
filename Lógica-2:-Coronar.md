Coronar es una función corta que busca en el las dos filas extremas del tablero fichas que salgan del extremo contrario:
-si las amarillas salen de un extremo  o fila extrema, cuando una llegue al extremo contrario esta función lo detecta y lo mismo pasa para las fichas moradas.
Una vez se detectan estas fichas que han alcanzado la fila del extremo contrario se les cambia el valor para que pasen de ser peones a damas.

```c
void coronar(int tablero[])
{
    int n=0;
    while(n<4)
    {
        if (tablero[n]==0)
        {
            tablero[n]=3;
        }
        n+=1;
    }
    n=28;
    while(n<32)
    {
        if (tablero[n]==1)
        {
            tablero[n]=4;
        }
        n+=1;
    }
}
```
