```c
bool _in(int x, int n);
```

<h1>Argumentos:</h1>
<p>La función _in toma dos argumentos. El primero es el elemento que debe buscar y el segundo selecciona en que conjunto debe buscarlo.</p>

<h1>Salida:</h1>
<p>La función devuelve true si el elemento se encuentra en la lista y false si no.</p>

<h1>Conjuntos en los que la función mira si se encuentra el elemento:</h1>

<h3>Ligados a puedeComer:</h3>
<p>Se trata del default del switch y se asigna antes de este por ser el que mas elementos contiene. Recoge las casillas dentro de la selección.</p>
<img src="https://i.ibb.co/X4nqfKg/in-1.png" alt="_in -1">

<h3>Ligadas a puedeMover:</h3>
<p>Se corresponden con los valores 0, 1, 2 y 3 del switch respectivamente.<br></p>
<table style="width:100%">
  <tr>
    <th>0:</th>
    <th>1:</th>
  </tr>
  <tr>
    <td><img src="https://i.ibb.co/cDHzTQy/in-0.png" alt="_in 0"></td>
    <td><img src="https://i.ibb.co/zm7TmRL/in-1.png" alt="_in 1"></td>
  </tr>
  <tr>
    <th>2:</th>
    <th>3:</th>
  </tr>
  <tr>
    <td><img src="https://i.ibb.co/4MpYrkB/in-2.png" alt="_in 2"></td>
    <td><img src="https://i.ibb.co/DW0hbQY/in-3.png" alt="_in 3"></td>
  </tr>
</table>

<h3>Ligados a dondeCome:</h3>
<p>Se corresponden con los valores 4, 5, 6 y 7 del switch.</p>
<table style="width:100%">
  <tr>
    <th>4:</th>
    <th>5:</th>
  </tr>
  <tr>
    <td><img src="https://i.ibb.co/nfhnBPS/in-4.png" alt="_in 4"></td>
    <td><img src="https://i.ibb.co/ZB1j4Vk/in-5.png" alt="_in 5"></td>
  </tr>
  <tr>
    <th>6:</th>
    <th>7:</th>
  </tr>
  <tr>
    <td><img src="https://i.ibb.co/XWYbGVD/in-6.png" alt="_in 6"></td>
    <td><img src="https://i.ibb.co/MCDTY0y/in-7.png" alt="_in 7"></td>
  </tr>
</table>

<h1>¿Cómo lo hace?</h1>
<p>Tras cargar el array seleccionado lo recorre para ver si el valor se encuentra en este y devuelve la respuesta.

```c
while (i < j && !respuesta)
{
    if (x == array[i])
    {
        respuesta = true;
    }
    i++;
}
return respuesta;
```
</p>