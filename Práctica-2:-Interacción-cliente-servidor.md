# Star Shop: ¡Ahora puedes realizar pedidos!

![](https://github.com/ivanmiguelmolinero/2020-2021-LTAW-Practicas/blob/ebc8c5d609f14848bd631cc9a308baf9797c97b9/P1/wiki/paginaprincipal.PNG)


## Puesta en marcha

Para iniciar el servidor, basta con ejecutar la orden `node tienda.js` en un terminal situado en la carpeta P2 y acceder a _localhost:9000_ (también sirve 127.0.0.1:9000) en un navegador. Se entiende, por tanto, que el servidor está escuchando en el puerto 9000.

## Novedades respecto a la práctica 1

Se ha añadido la función de añadir productos al carrito e iniciar sesión mediante el uso de cookies.
Para iniciar sesión, el cliente lanza una petición _GET_ con su usuario y su nombre real como parámetros. Cuando el usuario inicia sesión con una cuenta válida, el servidor le manda una cookie `user=nombre de usuario` que hará que la página le reconozca:

![](https://github.com/ivanmiguelmolinero/2020-2021-LTAW-Practicas/blob/c46aff68f038d6be404c772f426d1eff4e249724/P2/wiki/sesioniniciada.PNG)

Para añadir productos al carrito, basta con pulsar el botón de _comprar_ que aparece en la página de cada producto y el servidor mandará una cookie al cliente con los productos añadidos al carrito:

![](https://github.com/ivanmiguelmolinero/2020-2021-LTAW-Practicas/blob/9f085119fcf8c7bc073d377a6df1968f922b117f/P2/wiki/a%C3%B1adircarrito.PNG)