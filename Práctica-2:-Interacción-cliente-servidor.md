# Star Shop: ¡Ahora puedes realizar pedidos!

![](https://github.com/ivanmiguelmolinero/2020-2021-LTAW-Practicas/blob/ebc8c5d609f14848bd631cc9a308baf9797c97b9/P1/wiki/paginaprincipal.PNG)


## Puesta en marcha

Para iniciar el servidor, basta con ejecutar la orden `node tienda.js` en un terminal situado en la carpeta P2 y acceder a _localhost:9000_ (también sirve 127.0.0.1:9000) en un navegador. Se entiende, por tanto, que el servidor está escuchando en el puerto 9000.

## Novedades respecto a la práctica 1

Se ha añadido la función de añadir productos al carrito e iniciar sesión mediante el uso de cookies. Cuando el usuario inicia sesión con una cuenta válida, el servidor le manda una cookie `user=nombre de usuario` que hará que la página le reconozca:

![](https://github.com/ivanmiguelmolinero/2020-2021-LTAW-Practicas/blob/ebc8c5d609f14848bd631cc9a308baf9797c97b9/P1/wiki/sesioniniciada.PNG)