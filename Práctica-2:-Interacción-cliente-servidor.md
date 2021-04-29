# Star Shop: ¡Ahora puedes realizar pedidos!

![](https://github.com/ivanmiguelmolinero/2020-2021-LTAW-Practicas/blob/ebc8c5d609f14848bd631cc9a308baf9797c97b9/P1/wiki/paginaprincipal.PNG)

## Índice

* [Star Shop](#star-shop-ahora-puedes-realizar-pedidos)
* [Puesta en marcha](#Puesta-en-marcha)
* [Novedades respecto a la práctica 1](#novedades-respecto-a-la-pr%C3%A1ctica-1)
  * [Cookies y formularios](#cookies-y-formularios)
  * [AJAX] (#ajax)
* [Extras](#Extras)
* [Aclaraciones](#Aclaraciones)
* [Autor](#Autor)
* [Licencia](#Licencia)


## Puesta en marcha

Para iniciar el servidor, basta con ejecutar la orden `node tienda.js` en un terminal situado en la carpeta P2 y acceder a _localhost:9000_ (también sirve 127.0.0.1:9000) en un navegador. Se entiende, por tanto, que el servidor está escuchando en el puerto 9000.

## Novedades respecto a la práctica 1

### Cookies y formularios

Se ha añadido la función de añadir productos al carrito e iniciar sesión mediante el uso de cookies y formularios.
Para iniciar sesión, el cliente lanza una petición _GET_ con su usuario y su nombre real como parámetros. Cuando el usuario inicia sesión con una cuenta válida, el servidor le manda una cookie `user=nombre de usuario` que hará que la página le reconozca:

![](https://github.com/ivanmiguelmolinero/2020-2021-LTAW-Practicas/blob/c46aff68f038d6be404c772f426d1eff4e249724/P2/wiki/sesioniniciada.PNG)

Para añadir productos al carrito, basta con pulsar el botón de _comprar_ que aparece en la página de cada producto y el servidor mandará una cookie al cliente con los productos añadidos al carrito:

![](https://github.com/ivanmiguelmolinero/2020-2021-LTAW-Practicas/blob/9f085119fcf8c7bc073d377a6df1968f922b117f/P2/wiki/a%C3%B1adircarrito.PNG)

Finalmente, para completar el pedido, basta con pulsar el carrito de la parte superior derecha e introducir una dirección de envío y el número de tarjeta de crédito. Una vez hecho esto, el servidor leerá nuestros datos gracias a las cookies que le manda el cliente y nos aparecerá una ventana informándonos de que el pedido se ha realizado con éxito:

![](https://github.com/ivanmiguelmolinero/2020-2021-LTAW-Practicas/blob/69cb8ee5fb8975d6dd07d811faac52542246a2cc/P2/wiki/pedidorealizado.PNG)

### AJAX

Por último, se ha añadido una barra de búsqueda que basa su funcionalidad en AJAX. Cada vez que el usuario introduce una tecla en dicha barra, el JavaScript de la página manda una petición con lo introducido por el usuario como parámetro. Si coincide con el inicio del nombre de algún producto disponible en la tienda, el servidor mandará un fichero JSON con el nombre de ese producto y aparecerá como sugerencia debajo de la barra de búsqueda:

![](https://github.com/ivanmiguelmolinero/2020-2021-LTAW-Practicas/blob/343273b2e4c8fb43c4c4947c080d7efeb8acddce/P2/wiki/barrabusqueda.PNG)

Si el usuario pulsa `ENTER` o pulsa en la lupa y su búsqueda coincide con algún producto, se le redirigirá a la página de ese producto. Si, por el contrario, no coincide con ningún producto, le aparecerá la página de error.

## Extras

Como extra se ha añadido el recuento del número de unidades que se compra de cada producto a la hora de realizar el pedido, así como, el diseño mediante CSS de las páginas añadidas respecto a la práctica 1.

## Aclaraciones

Para la reproducción de los diferentes sonidos se debe habilitar el permiso para la reproducción de sonidos en páginas web en _Firefox_ y hacer _click_ en cualquier parte de la tienda antes en _Google Chrome_ debido a su política de _autoplay_.

## Autor

* [Iván Miguel Molinero](https://github.com/ivanmiguelmolinero)

## Licencia

![](https://github.com/ivanmiguelmolinero/2020-2021-LTAW-Practicas/raw/main/P0/wiki/CC-BY-SA.png)