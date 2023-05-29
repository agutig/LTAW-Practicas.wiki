![](https://github.com/agutig/LTAW-Practicas/blob/main/P1/wiki/header.png)

![](https://github.com/agutig/LTAW-Practicas/blob/main/P1/wiki/f2.png)

# Introducción
Esta práctica implica desarrollar una aplicación web estática que simula una pequeña tienda con 4 productos disponibles. El front-end está construido utilizando HTML, CSS y JavaScript vanilla mientras que el servidor backend esta basado en Node.js y se encarga de leer y entregar al usuario todos los archivos estáticos necesarios durante la navegación del sitio. Esta práctica será posteriormente continuada y expandida en la. [Pŕactica 2](https://github.com/agutig/LTAW-Practicas/wiki/Pr%C3%A1ctica-2)

En mi caso en concreto, elegí una tienda de moviles ya que considero que es bastante versatil a la hora de realizar su diseño web y cumplí con todas las especificaciones indicadas y las siguientes mejoras:

#### Mejoras front end

* **Página principal**
    * Animación de arranque (los elementos van apareciendo progresivamente cuando se carga la página principal)
    * Animación de scroll : Los elementos van apareciendo segun se va haciendo scroll hasta que progresivamente son visibles en pantalla
    * Animaciones hover y activate para los botones
    * Animaciones hover y activate para divs
    * Animaciones de gradientes de colores para textos y botones
    * fav.ico añadido
    * Se ha añadido un apartado "categorías" para simular la apariencia de una tienda de verdad
        * Las categorías son clickeables pero solo llevan a la página de error 404 (útil para probarlo)

    * Se ha añadido un header y un footer (que se mantienen en la página de los productos)
        * Los botones son clickeables, "inicio" lleva a la página principal, el resto, al igual que los apartados de categorias invocan htmls inexistentes y fuerzan un error.

    * Hacer click en el logo del header (tanto en la página de producto como en la principal) te permiten acceder a la pantalla principal
    * Se ha añadido un carrusel de opiniones en movimiento (ajustables con los botones) para simular una tienda mas real

(Se hace especial hincapié en las mejoras estéticas ya que estas se mantendrán en las siguientes prácticas y se indicarán de manera más resumida)

* Páginas de producto

    * Carrusel de hasta 3 imágenes por producto que pueden ser ajustadas con los botones dados
    * Boton de "Añadir al carrito" con animación que pide una página inaccesible, invocando un error.


# Manual de usuario

## **Descarga del codigo e inicio de la aplicación**
Para poder abrir la aplicacion, primero deberás descargarte el siguiente software/codigo:

1. Instala nodejs en tu ordenador, puedes hacerlo a traves del siguiente [enlace](https://nodejs.org/es)

2. Descarga la carpeta P1 del repositorio en local, abre una terminal en ella y escribe "node tienda.js". Esto abrirá el servidor.

3. Por ultimo, puedes acceder a la aplicacion introduciendo en cualquier navegador moderno (Chrome,Firefox,etc...) la URL: http://localhost:9000/

## **Demostración de las diversas caracteristicas de la web**
Una vez introducimos la url, se iniciará una animación estética que ira progresivamente mostrando los elementos de la vista, tras unos pocos segundos obtendremos la siguiente pantalla de inicio:
![](https://github.com/agutig/LTAW-Practicas/blob/main/P1/wiki/f2.png)

En ella podemos localizar:
* Un header, el cual presenta varios botones ("Inicio, "alta gama", "mid range"...). Todos los botones al pulsarlos llevan a una página de error 404 excepto por el boton de "inicio" y el logotipo que al pulsarlos llevan al recurso raiz.

![](https://github.com/agutig/LTAW-Practicas/blob/main/P1/wiki/f3.png)

* Los cuatro productos principales junto con un boton "saber mas", que al pulsarlo nos llevará a la página estática correspondiente.Todos los productos tienen su propia página de producto excepto "OPPO Find N2 FLip", que esta pensado para forzar un error 404 en la web. En el siguiente gif se muestra todo el ciclo de vida de la aplicacion desde el recurso raiz:

![](https://github.com/agutig/LTAW-Practicas/blob/main/P1/wiki/g1.gif)

Adicionalmente, la página principal cuenta con otros añadidos esteticos con la finalidad de darle un mayor realismo a la web. Haciendo scroll, y con una animacion de desvanecimiento, iran apareciendo un selector de productos por categorias y una seccion de reviews en carrusel que, bien van cambiando solas, o bien el usuario puede pasar de unas a otras. Esto se puede ver respresentado en el siguiente gif

![](https://github.com/agutig/LTAW-Practicas/blob/main/P1/wiki/g2.gif)


Por ultimo, la web tiene una puerta trasera al solicitar el recurso "/ls", que nos devuelve la estructura del directorio en el que esta situado el server.

![](https://github.com/agutig/LTAW-Practicas/blob/main/P1/wiki/f4.png)


# Documentación técnica

## **Front-end**
La parte front-end del proyecto cuenta con una página principal "index.html" , la cual es llamada cuando se hace peticion al recurso raiz "/" y a su vez invocará al resto de recursos utilizados en la vista, entre los cuales caben destacar el estilo y el codigo de la vista y las imágenes de los distintos.

El codigo de esta vista, situado en el archivo code/index.js simplemente gestiona el efecto visual de aparicion del contenido en scroll y el movimiento de las reviews situado al final de la página.

El resto de interactividad del usuario esta centrada en 'onclicks' configurados en el propio html que redirigiran a los recursos html
estaticos donde se situan las páginas de los productos

* _iphone.html_
* _samsung.html_
* _xiaomi.html_

Estas vistas html presentan un codigo y estilo comun (product_page.js y .css) ya que estas páginas siguen la misma estructura, siendo especialmente desafiante a la hora de gestionar el carrusel de fotos pues a traves de codigo es necesario manejar las distintas urls asociadas a las imágenes manejadas. El truco consiste en utilizar una estructura de datos solida que te permita manipular los nombres del fichero con sencillez, siendo el caso de esta paractica:

                                                     ` mv_marca_producto_NumeroImagen `

Esto se puede ver en diversos archivos de P1/images

![](https://github.com/agutig/LTAW-Practicas/blob/main/P1/wiki/f1.png)

El resto del codigo simplemente escucha cuando los botones del carrusel son apretador para aumentar o disminuir el "numeroImagen" de la foto e ir rotandolas.

## **Back-end**
Esta realizado con Node.js y escucha en el puerto 9000. Todo su codigo esta situado en el archivo tienda.js y consta de tres funciones basicas que ayudan a mantener el codigo limpio.

* **OK** -> Devuelve el fichero pedido ademas de un 200 OK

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

* **print_info_req** -> Se activa cada vez que llega un mensaje y devuelve informacion de utilidad a traves de la terminal del servidor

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


## License 
Este proyecto tiene una licencia CC-By-SA
![](https://github.com/agutig/LTAW-Practicas/blob/main/P0/wiki/licencia.png)
