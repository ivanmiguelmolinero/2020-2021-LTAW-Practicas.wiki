# Star Chat

![](https://github.com/ivanmiguelmolinero/2020-2021-LTAW-Practicas/blob/15269f747751183554ecf6f49a8bb4390707965b/P3/wiki/portada.PNG)

## Índice

* [Star Chat](#Star-Chat)
* [Puesta en marcha](#Puesta-en-marcha)
* [Funcionamiento](#Funcionamiento)
* [Extras](#Extras)
* [Aclaraciones](#Aclaraciones)
* [Autor](#Autor)
* [Licencia](#Licencia)

## Puesta en marcha

Para iniciar el servidor, basta con ejecutar la orden `node Chat_server.js` en un terminal situado en la carpeta P3 y acceder a _localhost:8080/chat_client.html_ (también sirve _127.0.0.1:8080/chat_client.html_ o ignorar el _chat_client.html_) en un navegador (o varios) y empezar a chatear. Se entiende, por tanto, que el servidor está escuchando en el puerto 8080.

## Funcionamiento

El chat funciona mediante el uso de _websockets_ y las librerías de _express_ y _socket.io_. Cuando un usuario envía un mensaje, este llega al servidor que lo reenvía a todos los clientes conectados. No así si se trata de un comando, ya que el servidor solo enviará la información al usuario que la ha solicitado. Si un usuario se conecta, el servidor manda un aviso a los demás clientes y da la bienvenida al nuevo usuario.

## Extras

Se han implementado los siguientes extras:

  * **Nuevos comandos `/img` y `/music`**: al introducir el comando `/img` se mandará una imagen al chat y si se introduce el comando `/music` el usuario que lo ha introducido disfrutará de música de fondo. 
  * **Sonido al recibir un mensaje**: Cuando un usuario recibe un mensaje, se reproduce un sonido a modo de notificación.
  * **Añadida la funcionalidad _Un usuario está escribiendo..._**: Cuando un usuario empieza a escribir, aparece en el chat de los demás clientes el mensaje _Un usuario está escribiendo..._
  * **Aviso de comando incorrecto**: Si se introduce un comando que no existe, se nos avisa con un mensaje de error.
  * **Aviso de que un usuario ha abandonado el chat**: Si un cliente abandona el chat, se avisa a los demás por medio de un mensaje.
  * **Añadido estilo mediante CSS**

## Aclaraciones

Para la reproducción de los diferentes sonidos se debe habilitar el permiso para la reproducción de sonidos en páginas web en _Firefox_ y hacer _click_ en cualquier parte de la tienda antes en _Google Chrome_ debido a su política de _autoplay_.

## Autor

* [Iván Miguel Molinero](https://github.com/ivanmiguelmolinero)

## Licencia

![](https://github.com/ivanmiguelmolinero/2020-2021-LTAW-Practicas/raw/main/P0/wiki/CC-BY-SA.png)
