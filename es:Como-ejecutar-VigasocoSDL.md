Lo primero es obtener un ejecutable, bien [compilando](https://github.com/LaAbadIAdelCrimen/LaAbadIAdelCrimen.github.io/wiki/es:Instrucciones-para-compilar-VigasocoSDL), descargando una [_release_](pending) o usando [Docker](es:Docker)

Vigasoco es un framework genérico para emular diferentes juegos, por lo que el primer argumento es el _driver_ del juego simulado. 

`./VigasocoSDL abadia`

Adicionalmente se tiene un sistema de _plugins_ para manejar audio, video y entrada. En el caso de abadIA se busca un entorno lo más _headless_ posible para que un agente pueda jugar muchas partidas por lo que el motor de juego podría estar ejecutándose en remoto (máquina virtual, contenedor en la nube, etc.) dónde no siempre tenemos (ni queremos) tarjeta gráfica ni tarjeta de sonido ni un entorno de escritorio gráfico. 

`./VigasocoSDL abadia -video

## Audio

Para poder ejecutarse en un entorno sin tarjeta de sonido podemos usar el plugin NULLAudioPlugin contenido en la librería dinámica audio/NULLAudioPlugin.so. 

`./VigasocoSDL -audio:NULLAudioPlugin.so,NULLAudioPlugin`

## Entrada

El _driver_ por defecto de entrada es input/libVigasocoSDLInputPlugin.so el cual espera ordenes por teclado. Para que el agente pueda enviar ordenes en remoto, abadIA añade un [servidor web]() al código de VigasocoSDL y el plugin libVigasocoFakeInputPlugin.so

`./VigasocoSDL -audio:NULLAudioPlugin.so,NULLAudioPlugin -input:libVigasocoFakeInputPlugin.so,FakeInputPlugin`

Al contrario que los otros plugins de los cuales solo puede haber uno de video y otro de audio, se pueden encadenar varios plugins de entrada.  Esto te permite que aunque el agente de la IA controle al juego desde _FakeInputPlugin_ , también puedas realizar acciones desde el teclado y ayudar a una IA atascada o para ver como se comporta ante determinada situación.

`./VigasocoSDL -audio:NULLAudioPlugin.so,NULLAudioPlugin -input:libVigasocoFakeInputPlugin.so,FakeInputPlugin -input:libVigasocoSDLInputPlugin.so,SDLInputPlugin`

## Video

A falta de implementar un NULLVideoPlugin tenemos varias opciones, cada una con un mayor grado de independencia

### X-Windows

Si te estás planteando entrenar a la IA usando los pixeles de la pantalla puedes evitarte cierto preprocesado usando el _plugin_ de escala de grises de la librería dinámica libVigasocoSDLDrawPlugin.so (otras opciones son win32,win24,win16,win8 y full32, full24,full16 y full8)

`./VigasocoSDL -audio:NULLAudioPlugin.so,NULLAudioPlugin  -video:libVigasocoSDLDrawPlugin.so,wingris8`

Si quieres disminuir el número de pixeles a procesar, la imagen en realidad es de 320x200 y es escalada a 640x400. Para la versión de DreamCast se hicieron estos cambios en VigasocoSDL. No están subidos a GitHub pero las fuentes están disponibles en https://sites.google.com/site/vigasocosdl/home/dreamcast para extraer los parches necesarios.

### Xvfb y VNC

En nuestras primeras partidas con la IA querremos ir viendo el progreso. Una opción es usar un _virtual framebuffer_ como Xvfb y sacar la salida por VNC (o hacer redirección SSH de las X)

Un ejemplo de uso sería:
`Xvfb -screen 0 800x600x16 &`
`x11vnc &`
`DISPLAY=:0 ./VigasocoSDL -audio:NULLAudioPlugin.so,NULLAudioPlugin -input:libVigasocoFakeInputPlugin.so,FakeInputPlugin`

### libcaca

Si nuestra versión de SDL tiene soporte para libcaca (la versión distribuida con Ubuntu lo tiene), podemos sacar la salida por ASCII y dar un vistazo a la pantalla.

`SDL_VIDEODRIVER=caca ./VigasocoSDL -audio:NULLAudioPlugin.so,NULLAudioPlugin -input:libVigasocoFakeInputPlugin.so,FakeInputPlugin`

Asegurate de no tener ningún valor asociado a la variable DISPLAY para que libcaca saque por consola y no intenta ir también por X-Windows o fuerza el valor del _driver_ con la variable [http://caca.zoy.org/doxygen/libcaca/libcaca-env.html](CACA_DRIVER)

### dummy

Por último y aunque sigamos usando SDL y dependiendo de tener las librerías de X-Windows instaladas, se puede desactivar la salida de SDL.
 
`SDL_VIDEODRIVER=dummy ./VigasocoSDL -audio:NULLAudioPlugin.so,NULLAudioPlugin -input:libVigasocoFakeInputPlugin.so,FakeInputPlugin`

Esta es la línea de comando que usa por defecto la versión [Docker](es:Docker)