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

#Documentación técnica