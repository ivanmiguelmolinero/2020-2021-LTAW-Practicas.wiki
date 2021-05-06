# Star Chat

![](https://github.com/ivanmiguelmolinero/2020-2021-LTAW-Practicas/blob/15269f747751183554ecf6f49a8bb4390707965b/P3/wiki/portada.PNG)

## Índice

## Puesta en marcha

Para iniciar el servidor, basta con ejecutar la orden `node Chat_server.js` en un terminal situado en la carpeta P3 y acceder a _localhost:8080/chat_client_ (también sirve 127.0.0.1:8080) en un navegador (o varios) y empezar a chatear. Se entiende, por tanto, que el servidor está escuchando en el puerto 8080.

## Funcionamiento

El chat funciona mediante el uso de _websockets_ y las librerías de _express_ y _socket.io_. Cuando un usuario envía un mensaje, este llega al servidor que lo reenvía a todos los clientes conectados. No así si se trata de un comando, ya que el servidor solo enviará la información al usuario que la ha solicitado. Si un usuario se conecta, el servidor manda un aviso a los demás clientes y da la bienvenida al nuevo usuario.

## Extras

Se han añadido los siguientes extras:

  * *Nuevos comandos `/img` y `/music`*: al introducir el comando `/img` se mandará una imagen al chat y si se introduce el comando `/music` el usuario que lo ha introducido disfrutará de música de fondo. 
