# TODO

# Introducción
Esta práctica consiste en la realizacion de una aplicacion web estatica compuesta por un front hecho con html,css y javascript vanila que simula una pequeña tienda con 4 productos disponibles. Este front se sostiene a traves de un simple servidor backend node.js que se encarga de leer y devolver al usuario todos los archivos estaticos que son necesarios a lo largo del flujo de la web. Esta práctica será posterioremente continuada y expandida en la [Pŕactica 2](https://github.com/agutig/LTAW-Practicas/wiki/Pr%C3%A1ctica-2)

En mi caso en concreto, elegí una tienda de moviles ya que considero que es bastante versatil a la hora de realizar su diseño web, y cumplí con todas las especificaciones indicadas y las siguientes mejoras:

#### Mejoras front end

* Pagina principal
    * Animacion de arranque (los elementos van apareciendo progresivamente cuando se carga la pagina principal)
    * Animacion de scroll : Los elementos van apareciendo segun se va haciendo scroll hasta que progresivamente son visibles en pantalla
    * Animaciones hover y activate para los botones
    * Animaciones hover y activate para divs
    * Animaciones de gradientes de colores para textos y botones
    * fav.ico añadido
    * Se ha añadido un div "categorias" para simular la apariencia de una tienda de verdad
        * Las categorias son clickeables pero solo llevan a la pagina de error 404 (Util para pobarlo)

    * Se ha añadido un header y un footer (que se mantienen en la pagina de los productos)
        * Los botones son clickeables, "inicio" lleva a la pagina principal, el resto, al igual que los apartados de categorias invocan htmls inexistentes y fuerzan un error.

    * Hacer click en el logo del header (tanto en la pagina de producto como en la principal) te permiten acceder a la pantalla principal
    * Se ha añadido un carrusel de opiniones en movimiento (ajustables con los botones) para simular una tienda mas real

* Paginas de producto

    * Carrusel de hasta 3 imagenes por producto que pueden ser ajustadas con los botones dados
    * Boton de "Añadir al carrito" con animacion que pide una pagina inaccesible, invocando un error.


# Manual de usuario

## Descarga del codigo e inicio de la aplicacion
Para poder abrir la aplicacion, primero deberás descargarte el siguiente software/codigo:

1. Instala nodejs en tu ordenador, puedes hacerlo a traves del siguiente [enlace](https://nodejs.org/es)

2. Descarga la carpeta P1 del repositorio en local, abre una terminal en ella y escribe "node tienda.js". Esto abrirá el servidor.

3. Por ultimo, puedes acceder a la aplicacion introduciendo en cualquier navegador moderno (Chrome,Firefox,etc...) la URL: http://localhost:9000/

## Demostracion de las diversas caracteristicas de la web


# Documentación técnica

## Front-end
La parte front-end del proyecto cuenta con una pagina principal "index.html" , la cual es llamada cuando se hace peticion al recurso raiz "/" y a su vez invocará al resto de recursos utilizados en la vista, entre los cuales caben destacar el estilo y el codigo de la vista y las imagenes de los distintos.

El codigo de esta vista, situado en el archivo code/index.js simplemente gestiona el efecto visual de aparicion del contenido en scroll y el movimiento de las reviews situado al final de la página.

El resto de interactividad del usuario esta centrada en 'onclicks' configurados en el propio html que redirigiran a los recursos html
estaticos donde se situan las paginas de los productos
* iphone.html
* samsung.html
* xiaomi.html

Estas vistas html presentan un codigo y estilo comun (product_page.js y .css) ya que estas paginas siguen la misma estructura, siendo especialmente desafiante a la hora de gestionar el carrusel de fotos pues a traves de codigo es necesario manejar las distintas urls asociadas a las imagenes manejadas. El truco consiste en utilizar una estructura de datos solida que te permita manipular los nombres del fichero con sencillez, siendo el caso de esta paractica:

                                                     mv_marca_producto_NumeroImagen

Esto se puede ver en diversos archivos de P1/images

![](https://github.com/agutig/LTAW-Practicas/blob/main/P1/wiki/f1.png)

El resto del codigo simplemente escucha cuando los botones del carrusel son apretador para aumentar o disminuir el "numeroImagen" de la foto e ir rotandolas.

## Back-end
Esta realizado con Node.js y escucha en el puerto 9000. Todo su codigo esta situado en el archivo tienda.js y consta de tres funciones basicas que ayudan a mantener el codigo limpio.

* OK -> Devuelve el fichero pedido ademas de un 200 OK
* NOT_OK -> Se activa cuando un recurso no puede ser encontrado, devuelve un fichero "error.html" junto con un status 404
* print_info_req -> Se activa cada vez que llega un mensaje y devuelve informacion de utilidad a traves de la terminal del servidor