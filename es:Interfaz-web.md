abadIA escucha en el puerto 4477 ( la primera letra de cuatro y la septima QR)... quizás debería escuchar en el equivalente ASCII a QR (high byte Q, low byte R) y la implementación con crow deja mucho que desear y hay que darle cariño

Los comandos implementados actualmente son:

* dump
Vuelca un JSON con la información visible en pantalla. Se intenta que la IA tenga la misma info que tendría un jugador humano.
* cmd/[ADI_BEeFQR\0]
  * A Avanzar, equivalente a un jugador humano pulsando el cursor arriba
  * D Girar derecha, equivalente a un jugador humano pulsando el cursor derecho
  * I Girar izquierda, equivalente a un jugador humano pulsando el cursor izquierdo
  * B Mover a Adso en la dirección a la que mira Guillermo. Equivalente a un jugador humano pulsando el cursor abajo
  * _ Coger o dejar objetos. Equivalente a un jugador humano pulsando la barra espaciadora. Creo que hay un bug y se queda pulsado indefinidamente
  * E
  * e activar y desactivar el volcado de estado. Esto lo debería documentar JT
  * Q
  * R Equivalente a un jugador humano pulsando las teclas Q y R
  * \0 NOP
  * F de fin. Equivalente a un jugador humano pulsando la tecla ESC para abortar el juego.  ¿funciona?
* fin
Terminar la partida. No está implementado del todo correctamente aún.
* save
Grabar la partida. ~~Ahora mismo deja el archivo abadia0.save en local y es responsabilidad del agente recogerlo.
En el futuro debería devolver el archivo en la respuesta HTTP~~
* load
Grabar la partida. ~~Ahora mismo deja el archivo abadia0.save en local y es responsabilidad del agente copiar previamente la partida a cargar. En el futuro debería ser un POST y recibir el archivo en la petición HTTP~~
* saveJSON Igual que save pero el snapshot viene embebido en un JSON.
* loadJSON Igual que load pero el snapshot viene embebido en un JSON.
    es necesario que se respeten los cambios de línea del snapshot. Ejemplo de uso
`curl http://localhost:4477/saveJSON > crow.save.json`
`curl -v -X POST  -T crow.save.json http://localhost:4477/loadJSON`

* reset
Reinicia la partida. Hay varios problemas por resolver.

Ejemplo:
`curl http://localhost:4477/dump`