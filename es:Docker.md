Una versión Docker está disponible en [Docker Hub](https://hub.docker.com/r/abadia/abadia/)

Esta versión tiene como _entrypoint_ un bucle infinito para levantar VigasocoSDL en caso de caída y tener siempre un  motor disponible para el agente

Si prefieres montar tu propia imagen el código está disponible en https://github.com/luzbel/VigasocoSDL/tree/pruebasAbadIA/extra/Docker

El directorio _runtime_ genera una imagen mínima con el ejecutable listo para ser invocado por el agente de la IA

El directorio _dev_ genera una imagen pensada para desarrollar y modificar VigasocoSDL y contiene las herramientas necesarias sobre una imagen base Ubuntu

Recuerda al ejecutar mapear el puerto donde escucha el servidor web:

`docker run --rm -it -p 4477:4477 abadiadev`