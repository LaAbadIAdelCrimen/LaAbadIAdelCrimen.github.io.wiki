VigasocoSDL tiene como única dependencia un compilador c++ moderno y SDL1.2
La versión específica para el proyecto abadIA necesita adicionalmente ser compilada con clang y boost

`apt-get update && apt-get install -y git libsdl1.2-dev clang libboost-all-dev`
`export CXX=clang (edited)`
`export LD=clang`
`git clone`
`cd VigasocoSDL`
`mkdir VigasocoSDL/audio`
`mkdir VigasocoSDL/video`
`mkdir VigasocoSDL/input`
`make clean`
`make`

Hay un intento de imagen Docker en https://github.com/luzbel/VigasocoSDL/blob/pruebasAbadIA/Dockerfile

Se compila con AppVeyor la versión Linux . Ver https://github.com/luzbel/VigasocoSDL/blob/pruebasAbadIA/.appveyor.yml
Está pendiente generar con AppVeyor y Travis versiones para Windows y Mac. Si alguien se anima hay versión preliminar de la versión básica en https://github.com/luzbel/TestTravis/tree/TravisAndAppVeyor aunque faltaría adaptar y añadir las dependencias de clang y boost que requiere abadIA