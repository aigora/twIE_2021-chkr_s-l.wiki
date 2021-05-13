En el proyecto desarrollado, para poder tener outputs por pantalla era necesario el uso de la librería SDL. De esta manera, el proyecto es portable a varios sistemas operativos. Los pasos para la instalación son los siguientes:

1. Descargar la librería SDL a partir del siguiente [enlace](http://libsdl.org/release/SDL2-devel-2.0.14-mingw.tar.gz), si este no funcionase o estuviera desactualizado descargar la developmente library MinGW en este [enlace](http://libsdl.org/download-2.0.php).

2. Una vez descargado el zip, se descomprime y copia la carpeta x86_64-w64-mingw32. 

3. Posteriormente, se copia esta carpeta en la del proyecto (si no funcionase con esta carpeta que es la instalación de 64 bits emplear la otra)

4. Entramos en la configuración del proyecto, (click derecho en el icono en workspace y posteriormente en properties)

<a href="https://imgbb.com/"><img src="https://i.ibb.co/3pDfKQF/captura-1.jpg" alt="captura-1" border="0"></a>

5. Entramos en Project´s build options:

<a href="https://ibb.co/S796x9w"><img src="https://i.ibb.co/0VdnXdy/captura-2.jpg" alt="captura-2" border="0"></a>

6. Entramos en linker settings y pegamos el siguiente comando: -lmingw32 -lSDL2main -lSDL2

<a href="https://ibb.co/WfFr1Qq"><img src="https://i.ibb.co/rHMBJgT/captura-3.jpg" alt="captura-3" border="0"></a>

7. Entramos en Search directories donde enlazaremos el Code blocks con la libreria, enlazando la carpeta include con el compiler y las carpetas bin y lib con el linker:

<a href="https://ibb.co/pZ66JS4"><img src="https://i.ibb.co/NpggZMW/captura-4.jpg" alt="captura-4" border="0"></a>

<a href="https://ibb.co/0XL3RDg"><img src="https://i.ibb.co/j5YFP6c/captura-5.jpg" alt="captura-5" border="0"></a>

8. Si la instalación mediante nuestros pasos no funciona, [aquí](https://lazyfoo.net/tutorials/SDL/01_hello_SDL/index.php) hay un tutorial en inglés de instalación para todos los sistemas operativos y para otros compiladores.

9. IMPORTANTE, todos los miembros deberán incluir estas carpetas de manera local porque hay archivos como los .dll que GITHUB no no sincroniza bien.

10. Si el proceso no funcionará también es posible instalarlo dentro de la propia ruta de instalación de CodeBlocks aunque no es recomendable.



