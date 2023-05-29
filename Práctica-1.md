![](https://github.com/agutig/LTAW-Practicas/blob/main/P1/wiki/header.png)

![](https://github.com/agutig/LTAW-Practicas/blob/main/P1/wiki/f2.png)

# Introducción
Esta práctica implica desarrollar una aplicación web estática que simula una pequeña tienda con 4 productos disponibles. El front-end está construido utilizando HTML, CSS y JavaScript vanilla mientras que el servidor backend está basado en Node.js y se encarga de leer y entregar al usuario todos los archivos estáticos necesarios durante la navegación del sitio. Esta práctica será posteriormente continuada y expandida en la. [Práctica 2](https://github.com/agutig/LTAW-Practicas/wiki/Pr%C3%A1ctica-2)

En mi caso en concreto, elegí una tienda de móviles ya que considero que es bastante versátil a la hora de realizar su diseño web y cumplí con todas las especificaciones indicadas y las siguientes mejoras:

#### Mejoras front end

* **Página principal**
    * Animación de arranque (los elementos van apareciendo progresivamente cuando se carga la página principal)
    * Animación de scroll : Los elementos van apareciendo según se va haciendo scroll hasta que progresivamente son visibles en pantalla
    * Animaciones hover y activate para los botones
    * Animaciones hover y activate para divs
    * Animaciones de gradientes de colores para textos y botones
    * fav.ico añadido
    * Se ha añadido un apartado “categorías” para simular la apariencia de una tienda de verdad
        * Las categorías son clickeables pero solo llevan a la página de error 404 (útil para probarlo)

    * Se ha añadido un header y un footer (que se mantienen en la página de los productos)
        * Los botones son clickeables, "inicio" lleva a la página principal, el resto, al igual que los apartados de categorías invocan htmls inexistentes y fuerzan un error.

    * Hacer click en el logo del header (tanto en la página de producto como en la principal) te permiten acceder a la pantalla principal
    * Se ha añadido un carrusel de opiniones en movimiento (ajustables con los botones) para simular una tienda más real

(Se hace especial hincapié en las mejoras estéticas ya que estas se mantendrán en las siguientes prácticas y se indicarán de manera más resumida)

* **Páginas de producto**

    * Carrusel de hasta 3 imágenes por producto que pueden ser ajustadas con los botones dados
    * Botón de "Añadir al carrito" con animación que pide una página inaccesible, invocando un error.

* **Mejoras BACK**

    * Se ha añadido el recurso /ls . Al solicitarse ,se generará una página html al vuelo (dinámica) con un listado de todos los ficheros que están en la misma carpeta que nuestra página principal.

 
# Manual de usuario

## **Descarga del código e inicio de la aplicación**
Para poder abrir la aplicación, primero deberás descargarte el siguiente software/código:

1. Instala Node.js en tu ordenador, puedes hacerlo a través del siguiente [enlace](https://nodejs.org/es)

2. Descarga la carpeta P1 del repositorio en local, abre una terminal en ella y escribe "node tienda.js". Esto abrirá el servidor.

3. Por último, puedes acceder a la aplicación introduciendo en cualquier navegador moderno (Chrome,Firefox,etc...) la URL: http://localhost:9000/

## **Demostración de las diversas características de la web**
Una vez introducimos la URL, se iniciará una animación estética que irá progresivamente mostrando los elementos de la vista, tras unos pocos segundos obtendremos la siguiente pantalla de inicio:
![](https://github.com/agutig/LTAW-Practicas/blob/main/P1/wiki/f2.png)

En ella podemos localizar:
* Un header, el cual presenta varios botones ("Inicio, "alta gama", "mid range"...). Todos los botones al pulsarlos llevan a una página de error 404 excepto por el botón de "inicio" y el logotipo que al pulsarlos llevan al recurso raiz.

![](https://github.com/agutig/LTAW-Practicas/blob/main/P1/wiki/f3.png)

* Los cuatro productos principales junto con un botón "saber más", que al pulsarlo nos llevará a la página estática correspondiente.Todos los productos tienen su propia página de producto excepto "OPPO Find N2 FLip", que está pensado para forzar un error 404 en la web. En el siguiente gif se muestra todo el ciclo de vida de la aplicación desde el recurso raíz:

![](https://github.com/agutig/LTAW-Practicas/blob/main/P1/wiki/g1.gif)

Adicionalmente, la página principal cuenta con otros añadidos estéticos con la finalidad de darle un mayor realismo a la web. Haciendo scroll, y con una animación de desvanecimiento, irán apareciendo un selector de productos por categorías y una sección de reviews en carrusel que bien, van cambiando solas, o bien el usuario puede pasar de unas a otras. Esto se puede ver representado en el siguiente gif

![](https://github.com/agutig/LTAW-Practicas/blob/main/P1/wiki/g2.gif)


Por último, la web tiene una puerta trasera al solicitar el recurso "/ls", que nos devuelve la estructura del directorio en el que está situado el server.

![](https://github.com/agutig/LTAW-Practicas/blob/main/P1/wiki/f4.png)


# Documentación técnica

## **Front-end**
La parte front-end del proyecto cuenta con una página principal "index.html" , la cual es llamada cuando se hace petición al recurso raíz "/" y a su vez invocará al resto de recursos utilizados en la vista, entre los cuales caben destacar el estilo y el código de la vista y las imágenes de los distintos.

El código de esta vista, situado en el archivo code/index.js simplemente gestiona el efecto visual de aparición del contenido en scroll y el movimiento de las reviews situado al final de la página.

El resto de interactividad del usuario esta centrada en 'onclicks' configurados en el propio html que redirigirán a los recursos html
estáticos donde se sitúan las páginas de los productos

* _iphone.html_
* _samsung.html_
* _xiaomi.html_

Estas vistas HTML presentan un código y estilo común (product_page.js y .css) ya que estas páginas siguen la misma estructura, siendo especialmente desafiante a la hora de gestionar el carrusel de fotos, pues a través de código es necesario manejar las distintas urls asociadas a las imágenes manejadas. El truco consiste en utilizar una estructura de datos sólida que te permita manipular los nombres del fichero con sencillez, siendo el caso de esta práctica:

                                                     ` mv_marca_producto_NumeroImagen `

Esto se puede ver en diversos archivos de P1/images

![](https://github.com/agutig/LTAW-Practicas/blob/main/P1/wiki/f1.png)

El resto del código simplemente escucha cuando los botones del carrusel son apretador para aumentar o disminuir el "numeroImagen" de la foto e ir rotándolas.

## **Back-end**

Está realizado con Node.js y escucha en el puerto 9000. Todo su código está situado en el archivo tienda.js y consta de tres funciones básicas que ayudan a mantener el código limpio.

* **OK** -> Devuelve el fichero pedido además de un 200 OK

<pre>
<code>
function OK(res,data){
    res.statusCode = 200;
    res.statusMessage = "OK"
    res.write(data);
    res.end();
    console.log("    200 OK")
}
</code>
</pre>

* **NOT_OK** -> Se activa cuando un recurso no puede ser encontrado, devuelve un fichero "error.html" junto con un status 404

<pre>
<code>
function NOT_OK(res){
  res.statusCode = 404;
  res.statusMessage = "Not Found"
  res.setHeader('Content-Type','text/html');
  fs.readFile('error.html', (err, data) => { if(!err){
    res.write(data)
    res.end();
    console.log("    Error 404 NOT FOUND")
  }});
  
</code>
</pre>

* **print_info_req** -> Se activa cada vez que llega un mensaje y devuelve información de utilidad a través de la terminal del servidor

<pre>
<code>
function print_info_req(req) {
  console.log("");
  console.log("Mensaje de solicitud");
  console.log("====================");
  console.log("Método: " + req.method);
  console.log("Recurso: " + req.url);
  console.log("Version: " + req.httpVersion)
  console.log("Cabeceras: ");

  for (hname in req.headers)
    console.log(`  * ${hname}: ${req.headers[hname]}`);

  const myURL = new URL(req.url, 'http://' + req.headers['host']);
  console.log("URL completa: " + myURL.href);
  console.log("  Ruta: " + myURL.pathname);

  return myURL
}
</code>
</pre>


## Licencia 
Este proyecto tiene una licencia CC-By-SA
![](https://github.com/agutig/LTAW-Practicas/blob/main/P0/wiki/licencia.png)
