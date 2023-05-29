![](https://github.com/agutig/LTAW-Practicas/blob/main/P2/wiki/header.png)
![](https://github.com/agutig/LTAW-Practicas/blob/main/P2/wiki/f1.png)

# Introducción
En esta práctica se pide que se realice una extensión de la [Pŕactica 1](https://github.com/agutig/LTAW-Practicas/wiki/Pr%C3%A1ctica-1) en la que se pide que se incorporen una base de datos que contenga registrados los productos de la tienda, un sistema de sesión de usuarios que les permita realizar pedidos y una barra de búsqueda de los productos que realice sugerencias.


#### **Mejoras**
- Se mantienen todas las mejoras de la p1.

- Se ha alargado el numero de productos en la web hasta 12.

- Al hacer click en las sugerencias de la barra de búsqueda puedes ir diectamente a la página de producto.

- La barra de búsqueda y el footer siguen una estructura de componentes reutilizables, esto permite que puedan ser reutilizados en todas las vistas con sencillez. De esata forma, la barra de búsqueda funciona también en el header del la página del producto, la cesta de la compra y el perfil del usuario...

- Se ha añadido una página intermedia en el buscador cuando se busca sin utilizar la recomendacion de un articulo:
    - Si solo hay un resultado posible, lleva directamente a esa página
    - La busqueda coincide con algunos elemenos --> Se muestran
    - La busqueda no coincide, sale un mensaje de error

- Desde el carrito de la compra se permite modificar la cantidad y eliminar productos

- 4 usuarios añadidos : root, guti, jbalvin, Guillermo del toro. Todos menos root (que se considera una cuenta especial) son clientes de la página web y han dejado comentarios acordes al contexto. Toda la información relativa a los usuarios esta contenida en la base de datos, incluidos los comentarios.

- Las cookies del carrito se guardan cuando el usuario desloguea, de esta manera cuando vuelve a iniciar sesión conserva los items en el carrito.

- El carrito de la compra tiene tres vistas muy diferenciadas que se manejan inyectando html desde el servidor:
    - No has iniciado sesión
    - No tienes ningun producto en la lista
    - La cesta de la compra en si


- Introducidos un control de stock completo:
    - Cuando se hace una compra se actualiza el stock del JSON
    - No te deja comprar más del stock disponible
    - La página de producto tiene un contador de stock que se va reduciendo segun va añadiendo productos al carrito, si tienes cookies de ese producto se tienen en cuenta (se reserva esa cantidad de productos hasta que se realice la compra o elimine ese producto del carrito).

    - Dar varias veces al boton de añadir al carrito, SI aumenta el numero de productos en el carrito

# Manual de usuario

## **Descarga del codigo e inicio de la aplicación**
Para poder abrir la aplicación, primero deberás descargarte el siguiente software/codigo:

1. Instala nodejs en tu ordenador, puedes hacerlo a través del siguiente [enlace](https://nodejs.org/es)

2. Descarga la carpeta P2 del repositorio en local, abre una terminal en ella y escribe "node tienda.js". Esto abrirá el servidor.

3. Por ultimo, puedes acceder a la aplicación introduciendo en cualquier navegador moderno (Chrome,Firefox,etc...) la URL: http://localhost:9000/

## **Demostración de las diversas caracteristicas de la web**
De manera similar a la practica anterior, al cargar el recurso raiz aparece tras una animacion de desvanecimiento, los cuatro productos más lujosos de la tienda junto a un header que incluye una barra de busqueda, un boton para hacer login y un carrito de la compra. Si navegamos a lo largo de la web, podemos encontrar que se han expandido hasta 12 productos en dos categorias nuevas: gama media y gama baja
![](https://github.com/agutig/LTAW-Practicas/blob/main/P2/wiki/g1.gif)

Desde la barra de búsqueda, podremos buscar productos que nos interesen. Segun vayamos escribiendo los productos empezarán a surgirnos recomendaciones.
Como se puede ver en el siguiente video, existen 4 comportamientos de la barra de buqueda:

![](https://github.com/agutig/LTAW-Practicas/blob/main/P2/wiki/g2.gif)

* Se reciben varias sugerencias, se pulsa sobre una --> Se va a la página de producto directamente
* Se reciben varias sugerencias, se pulsa el boton lupa --> Se va una página intermedia con los resultados
* Se recibe solo una sugerencia, si se pulsa la lupa --> Se va directamente a la página de producto
* No hay ninguna sugerencia y se pulsa la lupa --> La página intermedia devuelve una foto de un gato triste indicando que no se tiene el producto.

Como se puede ver, la barra de busqueda funciona en todas las vistas en las que se encuentra. También, cabe destacar que se puede realizar una busqueda por **categoria** pulsando los distintos botones localizados en el subheader , y en el apartado de categorias de la página principal.

![](https://github.com/agutig/LTAW-Practicas/blob/main/P2/wiki/f2.png)
![](https://github.com/agutig/LTAW-Practicas/blob/main/P2/wiki/f3.png)

Una vez explicado el mecanismo de busqueda se puede pasar a la compra de los distintos productos y la realizacion de pedidos. Si intentamos realizar un pedido sin más, ¡el carrito nos alertará de que no hemos iniciado sesión! (como se puede ver en el siguiente gif).

![](https://github.com/agutig/LTAW-Practicas/blob/main/P2/wiki/g3.gif)

Para iniciar sesión, podemos acceder a una página login pulsando en el boton "login" en el header, necesitaremos un nombre y contraseña por lo que hay que utilizar cualquiera de las siguientes propuestas.

* Nombre: guti    || contraseña: password
* Nombre: root    || contraseña: root
* Nombre: jbalvin || contraseña: jbalvinMejorQueMaluma
* Nombre: deltoro || contraseña: pinocho
 
![](https://github.com/agutig/LTAW-Practicas/blob/main/P2/wiki/g4.gif)

Una vez iniciado sesión, el usuario podrá recuperar su carrito actual y terminar la compra que desea. La página del carrito habrá cambiado y ahora nos permite hacer ajustes en las cantidades del pedido siempre y cuando el stock maximo del producto lo permita (por ejemplo, solo hay dos unidades de Oppo y no nos deja comprar más). También se le pedirá que introduzca dirección y tarjeta de crédito como requisito indispensable para poder finalizar la compra correctamente. Cabe subrayar que como mejora, se ha añadido una funcion boton "X" que permite eliminar los productos del carrito. También si el usuario se desconecta, el servidor almacenará sus cookies en la base de datos y las recuperará cuando el usuario vuelva a iniciar sesión aunque cambie de dispositivo.

Por ultimo, se presenta el siguiente gif mostrando un flujo de uso de la tienda mencionando las mejoras previas con el fin de dar una vision global, destacando además que gracias al header, se puede acceder tanto al carrito como a las busquedas en todas las vistas de la página.

![](https://github.com/agutig/LTAW-Practicas/blob/main/P2/wiki/g5.gif)

¡Te envito a que te descargues el codigo y lo pruebes tu mismx! La página esta llena de pequeños detalles y secretos que harán tu experiencia más amena. Como por ejemplo: Tanto en la base de datos como en main, se puede ver que JBalvin afirma haber comprado todo el stock de un movil. Si inicias sesión con su cuenta, puedes ver el pedido de verdad.

# Documentación técnica

Coge aire...

A diferencia de la P1, el peso tecnico de la aplicación recae en el back ya que destaca por tener que gestionar la gran cantidad de peticiones AJAX de los usuarios, manejar en tiempo real la base de datos (representada con un JSON) y manejar las correspondientes vistas a través de HTML inyectable. Empezemos explicando el directorio:

* "front" : Es una carpeta que contiene todo el contenido accesible por el cliente, destacando los html de las distintas vistas, su corresponiente codigo  y estilo (subcarpetas code y style) e imagenes. En general, los html en esta carpeta destacan por ser "minimalistas" y aparentemente sin sentido, pero esto se debe a que presentan una arquitectura de html dinámico manejado *principalmente* por el servidor (Hay excepciones que estos elementos dinamicos son majeados desde el front).

* "tienda.js" : Es el fichero javascript que contiene el codigo del servidor. Destaca por tener tres tipos de funciones distintas: Puntos de escucha a urls, manejadores de datos y manejadores de vistas. Estos serán explicados y desglosados posteriormente.

* "tienda.json": Es un fichero JSON que hace funciones de base de datos. Este es leido (de manera sincrona) desde el servidor nada más iniciar y contiene la informacion relativa a los distintos productos (array products) y a los clientes (array clients). Cada array esta formado principalmente por objetos del tipo producto o cliente respectivamente que siguien la siguiente estructura:

  * product --> { "name" , "id" , "category" , "marca" , "stock", "slogan", "descripcion" , "characteristics" , "img":[]}   
  * cliente --> { "userName" , "password" , "name" , "email" , "image", "cart", "review" , "pedidos":[ {productos:[[]] , dta:{direccion ,card, user} }} 


## Back-end (tienda.js) 
Como se ha explicado anteriormente, aunque tienda pueda aparentar que tiene muchas funciones distintas, principalmente se basa en tres tipos de bloques de codigo:

* Punto de escucha: El servidor escuchará distintas URL con peticiones especificas realizadas por el usuario. Estas pueden ser desde páginas dinamicas que requieran la intervención del server o peticiones AJAX. También, se ha mantenido un punto de escucha automatico para archivos estáticos como se hizo en la p1. En la siguiente foto muestro algunos ejemplos (no estan todos)


![](https://github.com/agutig/LTAW-Practicas/blob/main/P2/wiki/f4.png)


A su vez, estas dos péticiones se dividen en dos tipos:

* Utilizan un método GET: Para peticiones de páginas con html dinámico (página de inicio, producto, carrito...) y peticiones AJAX simples cuya información se puede pasar a través de los parámetros de la URL porque no ocupan mucho o no son datos sensibles (Barra de busqueda)

* Utilizan el método POST: Para comunicaciones desde el cliente al servidor que contienen gran cantidad de datos y son pasados en formato JSON (por ejemplo "/purchase" a la hora de realizar la compra) o son datos sensibles que por protección NO deberían ir en la URL (por ejemplo, el envio de datos de log in)


Dentro de estos puntos de escucha, se analizará y procesará la información de las distintas peticiones realizadas por los clientes a través de las funciones de manejo de datos, y en caso de necesitar ser utilizada en una vista dinamica del html, se utilizrá esta información para modificar el html antes de ser respondido al usuario.

* Manejo de datos: Dentro del coódigo de los puntos de escucha, gran parte del código se destina a procesar la peticion (cabeceras, cookies, contenido...) para posteriormente formular una respuesta en forma de texto, html o JSON. Si la petición formulada se puede procesar con sencillez es posible que se escriba todo su código dentro del punto de escucha, sin embargo, lo más habitual es encontrarlo organizado en funciones específicas que se repiten a lo largo de las distintas peticiones y mantienen el código organizado. Aqui te muestro las más importantes.

   * Acceso a los contenidos de la petición: La peticion contiene la información que el usuario manda al servidor, antes de manejarla hay que extraerla.Para ello, dependiendo de si se ha utilizado un método GET (la iformación esta contenida en la URL) o un POST, utilizaremos:

       * url.searchParams.get(parametro) --> Se utiliza con el GET y busca si en la URL contiene información asociada a un parámetro en concreto.

       * req.on('data', (content)=> { //Código }) --> Se utiliza con el POST,  se encarga de obtener el contenido de la petición y funciona de forma asíncrona ya que a nivel telemático, la información puede ser enviada en varios paquetes. Suelen ser en formato JSON convertido a string, por lo que hay que hacerle una desconversion con "JSON.parse".


       * getCookies: Esta función es de clave importancia ya que, en combinacion de "convert2Dic", extrae de la cabecera todas las peticiones y las convierte en formato diccionario (Clave valor) para manejarlas con comodidad.

    <pre>
    <code>
    function convert2Dic(params , split){
      const dict = {};
      for (let i = 0; i < params.length; i++){
        param = params[i].split(split)
        dict[param[0]] = param[1];
      }
      return dict
    }

    function getCookies(req){
      let cookie = req.headers.cookie
        if (cookie) {
          cookie = cookie.replace(/\s/g, "");
          cookie = cookie.split(";")
          cookie = convert2Dic(cookie,"=")
          return cookie
        }else{
          return {}
        }
      }
    </code>
    </pre>

 
    Se presentán dos cookies, una para gestionar la sesión a través del nombre de usuario y una segunda opcional que guarda los productos y cantidades que se estan almacenado en el carrito. Ambas separadas por un espacio, ejemplo: 

                                                      `userName=root; cart=2_3:6_1`

   La cookie del carrito (cart) almacena los productos siguiendo la estructura:

                      `id del producto 1 _  cantidad del producto : id del producto 2 _  cantidad del producto ...`

De esta manera, posteriormente se puede gestionar la vista del carrito separándo la información de cada producto con ":" , volver a realizar una separación con "_"  y finalmente indentificar el producto y stock existosamente.

  * **Funciones de acceso a la base de datos**: Funciones varias que a través de la informacion obtenida en la petición hacen consultas a la base de datos y responden en forma de estructura.

      * checkUser: Comprueba si las credenciales del usuario (nombre y contraseña son correctos)
      * findUserByTag: Devuelve todos los datos de un usuario cuando se le pasa su userName
      * findProduct: Se utiliza en la barra de busqueda, se le pasa un string y devuelve un array con los productos cuyo nombre comienza con ese string.
      * findProductByCategory: Lo mismo que la función anterior pero realiza una busqueda de productos por categorias y no por nombre.
      * findProductById: Localiza un producto por su ID y devuelve todos sus datos
      * checkIDExists: Devuelve un booleano indicando si el producto que se busca (por id) existe en la base de datos.


* **Funciones de manejo de vistas**: Estas funciones son llamadas cuando el usuario quiere acceder a una vista y sus datos tienen que ser cargados dinámicamente. Se caracterizan por manejar el HTML en formato "plantilla" localizados en la carpeta "front" e inyectarles código html de acuerdo a los datos  enviados en la petición. De este tipo de funciones destacan:

    * _manageCart_ (Asincrona): Maneja la vista del carrito "cart.html", inyectando como componentes html cargados desde "cartProduct.html", los distintos productos.A continuación muestro el codigo de ambos archivos html, junto con un ejemplo de las componentes inyectadas.

    ![](https://github.com/agutig/LTAW-Practicas/blob/main/P2/wiki/f6.png)   
    ![](https://github.com/agutig/LTAW-Practicas/blob/main/P2/wiki/f6_2.png)

    ![](https://github.com/agutig/LTAW-Practicas/blob/main/P2/wiki/f5.png)

     Luego en la función, se leen ambos archivos html y se modífican dinámicamente reemplazando la información correspondiente o insertando dinamicamente más elementos html definidos en javascript.
 
    ![](https://github.com/agutig/LTAW-Practicas/blob/main/P2/wiki/f7.png)

    * _manageProfilePage_: Maneja la página de usuario (profile.html), cargando sus datos personales y además gestiona los diversos pedidos desde la base de datos introduciendolos como componentes inyectables del archivo "orderTemplates.html" .

     ![](https://github.com/agutig/LTAW-Practicas/blob/main/P2/wiki/f8.png)

    * _manageSearchPage_: Manejan los datos de la página intermedia de busqueda, actualizandola con los resultados y sugerencias a los inputs del usuario. Principalmente gestiona dos tipos de vistas: Cuando la busqueda coincide con algun producto y cuando no.

    ![](https://github.com/agutig/LTAW-Practicas/blob/main/P2/wiki/f9.png)

    * _manageMain_: Manejan los datos página principal (index.html), especialmente los bloques de los 12 divs que contienen a los 12 productos ya que su informacion (Nombre del producto, slogan , imagen e id) son cargados desde la base de datos

    ![](https://github.com/agutig/LTAW-Practicas/blob/main/P2/wiki/f10.png)

    * _manageProductData_: Maneja la vista de los diversos productos cogiendo el html "product.html" y reemplazando la informacion correspondiente con los datos de producto asociados, extraidos de la base de datos. También, a través de las cookies, es capaz de reservar una cantidad de stock para ser comprado cuando esta presente en el carrito, impidiendo asi comprar más de las unidades necesarias. La reserva de stock se reinicia si se eliminan productos del carrito.

    ![](https://github.com/agutig/LTAW-Practicas/blob/main/P2/wiki/f11.png)


Además, como habrás podido comprobar, todas las vistas presentan las siguientes líneas de codigo. 

<pre>
<code>
  data = data.toString()
  data = data.replace("<!--INSERTSEARCHBAR-->",SEARCHBAR);
  data = data.replace("<!--INSERTFOOTER-->",FOOTER);
  if(cookies['userName'] != null){
    data = data.replace("Log in",cookies['userName']);
    data = data.replace("login.html", "profile.html");
  }
</code>
</pre>


Esto se debe a que el header y el footer también siguen una estructura de componentes reutilizables que son inyectados en todas las vistas. Su html (searchbar.html , footer.html)  es leído de manera sincrona nada más iniciar el server y es almacenado en las constantes SEARCHBAR y FOOTER. El codigo especialmente maneja la información relativa al header ya que su apariencia y funcionalidad debe cambiar segun el estado de la sesión del usuario ,además de mantenerse funcional en todas las vistas, ya que lo contienen. La complejidad del header hace que su estructura de componente vaya más allá de su estructura html y también presente un código js propio y separado en un fichero aparte (searchbar.js).Esta arquitectura permite que el header sea completamente funcional en todas las vistas facilitando su desarrollo al ser reutilizable y no tener que ser introducido a meno. A continuación muestro tanto su estructura html.

![](https://github.com/agutig/LTAW-Practicas/blob/main/P2/wiki/f12.png)
![](https://github.com/agutig/LTAW-Practicas/blob/main/P2/wiki/f13.png)
![](https://github.com/agutig/LTAW-Practicas/blob/main/P2/wiki/f14.png)


## **FRONT-END**
El front end principalmente se caracteriza por realizar peticiones AJAX al servidor y manejar la respuesta de forma adecuada, llevando a otras vistas. modificando/insertando los elementos html, etc... Todo se maneja desde los archivos js en el lado del cliente que podemos encontrar en la carpeta front>code:

* **index.js**: Maneja la página principal. Es símilar al explicado en la práctica 1.
* **login.js**: Contiene una única función encargada de enviar al servidor los datos de login del usuario a través de una petición AJAX POST
* **cart.js**: Maneja las funciones asociadas a la vista carrito entre las cuales se encuentran:
 
    * _loadDOMdata_: función que se encarga de actualizar las referencias a los distintos objetos contenidos en el DOM, es llamada cuando la página añade/elimina distintas componentes del html. Simplemente evita errores menores

    * _updateTotal_: Actualiza el precio total a pagar segun se maneja el stock de los productos desde la página

    * _deleteProduct_: Realiza una peticion Ajax al servidor con el fin de actualizar la cookie del carrito y eliminar el producto de ella. Tambien elimina el codigo html asociado al componente producto a eliminar.

    * _sendPurchase_: Maneja toda la acción de realizar la compra, desde forzar al usuario a introducir todos los datos correctamente, enviar la petición AJAX, mostrar al usuario la correspondiente respuesta.

* **product_page.js**: Es el código js asociado a la página de producto. Contiene diversas funciones relacionadas con el manejo del carrusel de fotos como se explicó en la wiki de la P1 y también presenta una funcion "buyButton" que envia una petición AJAX con el fin de que el servidor actualice las cookies de carrito con el nuevo stock del producto comprado. Esto es especialmente importante ya que al hacer esto, reserva ese stock hasta que libere eliminando el producto en la vista carrito o se realice la compra y actualice la base de datos.

* **profile.js**: Contiene una única y pequeña función asociada al boton "cerrar sesión" que envia una peticion AJAX al usuario con el fin de cerrar la sesión del usuario a través de actualizar las cookeies de userName.


* **searchbar.js**: Contiene dos funciones principales relacionadas con la barra de busqueda:

    * _searchPreview_: Es una funcion asociada a el evento de cambio de la barra y se encarga de realizar peticiones AJAX al servidor cada vez que el usuario escriba algo con más de tres carácteres. El servidor responderá con un JSON con una lista de los nombres e id de los productos relacionados con esa busqueda (comparando el nombre) . Finalmente, esta función gestiona la respuesta inyectando código html (botones) que muestre las sugerencias al usuario debajo de la barra de busqueda.

    * _productSearch_: Se activa cuando el usuario clickea el boton lupa, realizando asi una petición ajax al servidor que busca los productos correspondientes. Dependiendo de la respuesta se maneja dos comportamientos: Te lleva a la página intermedia de búsqueda y te muestra los resultados o solo hay un resultado posible por lo que te lleva directamente a su página de producto.


Se que ha tenido que ser duro leer toda esta documentación técnica pero lo he intentado cubrir todo de la manera más amena 😅

## Licencia  
Este proyecto tiene una licencia CC-By-SA

![](https://github.com/agutig/LTAW-Practicas/blob/main/P0/wiki/licencia.png)
 
