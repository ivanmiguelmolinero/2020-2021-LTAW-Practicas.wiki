# Home Star Chat (Server)

![](https://github.com/ivanmiguelmolinero/2020-2021-LTAW-Practicas/blob/0aa67d193912de62b28f944b148f09c58e7c6d55/P4/wiki/portada.PNG)

## Índice

* [Home Star Chat](#Home-Star-Chat-Server)
* [Puesta en marcha](#Puesta-en-marcha)
* [Funcionamiento](#Funcionamiento)
* [Extras](#Extras)
* [Aclaraciones](#Aclaraciones)
* [Autor](#Autor)
* [Licencia](#Licencia)

## Puesta en marcha

En este caso, lo primero de todo es acceder al fichero _package.json_ e instalar los paquetes indicados en el campo _dependencies_ con el comando `npm i [nombre del paquete]`. Para iniciar el servidor, basta con ejecutar la orden `npm start` en un terminal situado en la carpeta P4 y acceder a _localhost:8080/chat_client.html_ (también sirve _127.0.0.1:8080/chat_client.html_ o ignorar el _chat_client.html_ o incluso acceder mediante el código QR o la dirección indicada por la interfaz gráfica) en un navegador (o varios) y empezar a chatear. Se entiende, por tanto, que el servidor está escuchando en el puerto 8080.

## Funcionamiento

La interfaz funciona gracias a Electron. Con este módulo intercambio mensajes entre el servidor y la interfaz gráfica (hecha mediante HTML, CSS y JS) para mandar mensajes de prueba a los clientes, escribir los mensajes de estos en la interfaz y poner la IP.

El resto del chat funciona igual que en la práctica 3.

## Extras

Se han implementado los siguientes extras:

  * **Código QR para acceder al chat**
  * **Empaquetado mediante Electron**  
  * **Añadido estilo mediante CSS**

## Aclaraciones

Para la reproducción de los diferentes sonidos se debe habilitar el permiso para la reproducción de sonidos en páginas web en _Firefox_ y hacer _click_ en cualquier parte de la tienda antes en _Google Chrome_ debido a su política de _autoplay_.

## Autor

* [Iván Miguel Molinero](https://github.com/ivanmiguelmolinero)

## Licencia

![](https://github.com/ivanmiguelmolinero/2020-2021-LTAW-Practicas/raw/main/P0/wiki/CC-BY-SA.png)