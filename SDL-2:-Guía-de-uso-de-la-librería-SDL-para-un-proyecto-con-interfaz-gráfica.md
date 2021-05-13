En el desarrollo de nuestro proyecto hemos seguido [la guía de Lazyfooo](https://lazyfoo.net/tutorials/SDL/) sobre SDL aunque los inconvenientes de esta son que el lenguaje con el se programa en este tutorial es C++ y está en inglés.

La primera parte de un proyecto de SDL consiste en la inicialización de la aplicación. En primer lugar, es importante que la función main quede definida de la siguiente forma, pues así se puede portar a otros sistemas operativos.

```c
int main(int argv, char** args)
{
   ...

  return 0;
}

```

Cabe destacar, que para emplear las funciones que se emplean a continuación hay que incluir las funciones de la librería y para ello, en función de como se halla instalado hay que escribir un comando distinto. **Solo se usará uno de los dos.**

```c

#include <SDL.h>

#include <SDL2/SDL.h>

```

Posteriormente, lo que se debe hacer es crear una ventana donde alojaremos nuestros elementos gráficos. Para ello, primero declararemos nuestras variables:

```c
SDL_Window *Ventana= NULL;
SDL_Renderer *Render = NULL;
SDL_Texture *Textura = NULL;

```

Se han declarado estas tres variables porque la imagen se cargara como una textura para poder luego dibujar en ella mediante el render que es como una especie de lienzo en blanco. Es importante que la inicialización de estos se haga en main pues sino, es posible que los punteros no apunten bien a la dirección de memoria que deberían.

1. Se comprueba si se ha inicializado correctamente la librería y sino se le pide que nos imprima un error por consola:

```c
if( SDL_Init( SDL_INIT_EVERYTHING ) < 0 ) //Se compureba si se ha iniciado correctamente SDL
  {
    printf( "SDL no pudo iniciarse: %s\n", SDL_GetError() );
  }
else
  { ... }
```

2. Se comprueba si la calidad de las texturas es la adecuada:

```c
if(!SDL_SetHint( SDL_HINT_RENDER_SCALE_QUALITY, "1" )) //Se compureba la calidad de texturas
        {
          printf("Aviso: Filtración linear de texturas no disponible");
        }
```

3. Se crea la ventana, asignándole una dirección de memoria al puntero y se comprueba que la ventana haya iniciado de manera adecuada:

```c
Ventana = SDL_CreateWindow( "Damas.exe", SDL_WINDOWPOS_CENTERED, SDL_WINDOWPOS_CENTERED, 1920, 1080, SDL_WINDOW_SHOWN ); //Se crea la ventana
      if( Ventana == NULL ) //Se comprueba si la ventana ha inicializado bien
          {
           printf( "No se pudo crear la ventana: %s\n", SDL_GetError() );
           return -1;
          }
```

4. Se le asigna al render la dirección de memoria de la ventana para que de esta manera se pueda dibujar por pantalla (ya sea importando fondos o formas geométricas). Además, mediante el comando RENDER_ACELERATED se emplea la aceleración de software, es decir, usaremos la tarjeta gráfica para los elementos gráficos del programa.

```c
Render= SDL_CreateRenderer( Ventana, -1, SDL_RENDERER_ACCELERATED ); //Se crea el render que será donde pintaremos y se le añade aceleración de sowftware
    if( Render == NULL ) //Se comprubea si ha inicializado bien el render
         {
           printf( "El render no se pudo crear SDL Error: %s\n", SDL_GetError() );
           return -1;
         }
```




