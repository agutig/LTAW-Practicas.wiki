# TODO
![](https://github.com/agutig/LTAW-Practicas/blob/main/P2/wiki/f1.png)
# Intro
En esta práctica se pide que se realice una extension de la [Pŕactica 1](https://github.com/agutig/LTAW-Practicas/wiki/Pr%C3%A1ctica-1) en la que se pide que se incorporen una base de datos que contenga registrados los productos de la tienda, un sistema de sesion de usuarios que les permita realizar pedidos y una barra de busqueda de los productos que realice sugerencias.


#### Mejoras
- Se mantienen todas las mejoras de la p1

- Se ha alargado el numero de productos en la web hasta 12

- Al hacer click en las sugerencias puedes ir diectamente a la pagina de producto

- La barra de busqueda y el footer siguen una estructura de componentes reutilizables, esto permite que puedan ser reutilizados en todas las vistas con sencillez.

- La barra de busqueda funciona tambien en el header del la pagina del producto, la cesta de la compra y el perfil del usuario

- Se ha añadido una pagina intermedia en el buscador cuando se busca sin utilizar la recomendacion de un articulo:
    - Si solo hay un resultado posible, lleva directamente a esa pagina
    - La busqueda coincide con algunos elemenos --> Se muestran
    - La busqueda no coincide, sale un mensaje de error

- Desde el carrito de la compra se permite modificar la cantidad de elementos que se va a compar

- 4 usuarios añadidos : root, guti, jbalvin, Guillermo del toro. Todos menos root (que se considera una cuenta especial) siguen el lore de la pagina web ya que han dejado comentarios.

- Las cookies del carrito se guardan cuando el usuario desloguea, de esta manera cuando vuelve a iniciar sesion, recuerda que estaba guardado en el carro

- El carrito de la compra tiene tres vistas:
    - No has iniciado sesion
    - No tienes ningun producto en la lista
    - La cesta de la compra en si

- Dar varias veces al boton de añadir al carrito, SI aumenta el numero de productos en el carrito

- Introducidos pequeños detalles de control de stock
    - Cuando se hace una compra se actualiza el stock del JSON
    - No te deja comprar mas del stock disponible
    - La pagina de producto tiene un contador de stock que se va reduciendo segun va añadiendo productos al carrito,
      si tienes cookies de ese producto se tienen en cuenta.

# Manual de usuario

## Descarga del codigo e inicio de la aplicacion
Para poder abrir la aplicacion, primero deberás descargarte el siguiente software/codigo:

1. Instala nodejs en tu ordenador, puedes hacerlo a traves del siguiente [enlace](https://nodejs.org/es)

2. Descarga la carpeta P2 del repositorio en local, abre una terminal en ella y escribe "node tienda.js". Esto abrirá el servidor.

3. Por ultimo, puedes acceder a la aplicacion introduciendo en cualquier navegador moderno (Chrome,Firefox,etc...) la URL: http://localhost:9000/

## Demostracion de las diversas caracteristicas de la web
De manera similar a la practica anterior, al cargar el recurso raiz aparece tras una animacion de desvanecimiento, los cuatro productos mas lujosos de la tienda junto a un header que incluye una barra de busqueda, un boton para hacer login y un carrito de la compra. Si navegamos a lo largo de la web, podemos encontrar que se han expandido hasta 12 productos en dos categorias nuevas: gama media y gama baja
![](https://github.com/agutig/LTAW-Practicas/blob/main/P2/wiki/g1.gif)

Desde la barra de busqueda, podremos buscar productos que nos interesen. Segun vayamos escribiendo los productos empezarán a surgirnos recomendaciones.
Como se puede ver en el siguiente video, existen 4 comportamientos de la barra de buqueda:

![](https://github.com/agutig/LTAW-Practicas/blob/main/P2/wiki/g2.gif)

* Se reciben varias sugerencias, se pulsa sobre una --> Se va a la pagina de producto directamente
* Se reciben varias sugerencias, se pulsa el boton lupa --> Se va una pagina intermedia con los resultados
* Se recibe solo una sugerencia, si se pulsa la lupa --> Se va directamente a la pagina de producto
* No hay ninguna sugerencia y se pulsa la lupa --> La pagina intermedia devuelve una foto de un gato triste indicando que no se tiene el producto.

Como se puede ver, la barra de busqueda funciona en todas las vistas en las que se encuentra. Tambien, cabe destacar que se puede realizar una busqueda por **categoria** pulsando los distintos botones localizados en el subheader , y en el apartado de categorias de la pagina principal.

![](https://github.com/agutig/LTAW-Practicas/blob/main/P2/wiki/f2.png)
![](https://github.com/agutig/LTAW-Practicas/blob/main/P2/wiki/f3.png)

Una vez explicado el mecanismo de busqueda se puede pasar a la compra de los distintos productos y la realizacion de pedidos. Si intentamos realizar un pedido sin mas, ¡el carrito nos alertará de que no hemos iniciado sesion! (como se puede ver en el siguiente gif).

![](https://github.com/agutig/LTAW-Practicas/blob/main/P2/wiki/g3.gif)

Para iniciar sesión, podemos acceder a una pagina login pulsando en el boton "login" en el header, necesitaremos un nombre y contraseña por lo que hay que utilizar cualquiera de las siguientes propuestas.

* Nombre: guti    || contraseña: password
* Nombre: root    || contraseña: root
* Nombre: jbalvin || contraseña: jbalvinMejorQueMaluma
* Nombre: deltoro || contraseña: pinocho
 
![](https://github.com/agutig/LTAW-Practicas/blob/main/P2/wiki/g4.gif)

Una vez iniciado sesión, el usuario podrá recuperar su carrito actual y terminar la compra que desea. La pagina del carrito habrá cambiado y ahora nos permite hacer ajustes en las cantidades del pedido siempre y cuando el stock maximo del producto lo permita (por ejemplo, solo hay dos unidades de xiaomi y no nos deja comprar más). Tambien se le pedirá que introduzca dirección y tarjeta de crédito como requisito indispensable para poder finalizar la compra correctamente. Cabe subrayar que como mejora, se ha añadido una funcion boton "X" que permite eliminar los productos del carrito. También si el usuario se desconecta, el servidor almacenará sus cookies en la base de datos y las recuperará cuando el usuario vuelva a iniciar sesión aunque cambie de dispositivo.

Por ultimo, se presenta el siguiente gif mostrando un flujo de uso de la tienda mencionando las mejoras previas con el fin de dar una vision global, destacando ademas que gracias al header, se puede acceder tanto al carrito como a las busquedas en todas las vistas de la pagina.

![](https://github.com/agutig/LTAW-Practicas/blob/main/P2/wiki/g5.gif)

¡Te envito a que te descargues el codigo y lo pruebes tu mismx! La pagina esta llena de pequeños detalles y secretos que harán tu experiencia mas amena. Como por ejemplo: Tanto en la base de datos como en main, se puede ver que JBalvin afirma haber comprado todo el stock de un movil. Si inicias sesion con su cuenta, puedes ver el pedido de verdad.

#Documentación técnica