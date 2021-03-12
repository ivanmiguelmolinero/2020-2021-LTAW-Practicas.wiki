# Star Shop: Tu tienda galáctica de confianza

![](https://github.com/ivanmiguelmolinero/2020-2021-LTAW-Practicas/blob/ebc8c5d609f14848bd631cc9a308baf9797c97b9/P1/wiki/paginaprincipal.PNG)

## Índice

* [Star Shop](#Star-Shop-Tu-tienda-galáctica-de-confianza)
* [Puesta en marcha](#Puesta-en-marcha)
* [Funcionamiento](#Funcionamiento)
* [Extras](#Extras)
* [Aclaraciones](#Aclaraciones)
* [Autor](#Autor)
* [Licencia](#Licencia)

## Puesta en marcha

Para iniciar el servidor, basta con ejecutar la orden `node tienda.js` en un terminal situado en la carpeta P1 y acceder a _localhost:9000_ (también sirve 127.0.0.1:9000) en un navegador. Se entiende, por tanto, que el servidor está escuchando en el puerto 9000.

## Funcionamiento

La tienda funciona de una forma muy simple. Inicia con la página principal donde se muestran los 3 productos que hay a la venta para que el usuario decida cuál mirar más en profundidad. Una vez seleccionado uno de los productos, se cargará la página de dicho producto donde se leerá una descripción del propio producto y podrá tanto volver a la página principal (pulsando en _Star Shop_ el logo de la tienda) como ver cualquiera de los otros dos productos gracias a la sección _Quizás le interese..._).

Si el usuario introdujera una dirección no válida en el navegador, se le mostraría la página de error.

## Extras

Se han añadido diversas funcionalidades extra con los diferentes ficheros _js_:

* El banner varía cada 10 segundos gracias a un temporizador.
* Sonido al pasar el ratón por encima de los productos.
* Sonido al hacer _click_ en el carrito y en el botón de comprar.

## Aclaraciones

Para la reproducción de los diferentes sonidos se debe habilitar el permiso para la reproducción de sonidos en páginas web en _Firefox_ y hacer _click_ en cualquier parte de la tienda antes en _Google Chrome_ debido a su política de _autoplay_.

## Autor

* [Iván Miguel Molinero](https://github.com/ivanmiguelmolinero)

## Licencia

![](https://github.com/ivanmiguelmolinero/2020-2021-LTAW-Practicas/raw/main/P0/wiki/CC-BY-SA.png)
