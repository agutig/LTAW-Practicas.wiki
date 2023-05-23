# TODO
![](https://github.com/agutig/LTAW-Practicas/blob/main/P3/wiki/f1.png)
# Introducción
Esta practica consiste en la realizacion de un chat general accesible desde la web, para ello, se hace uso de un servidor backend que actua como intermediario utilizando la tecnologia websocket. Posteriormente, esta práctica será expandida en la [Pŕactica 4](https://github.com/agutig/LTAW-Practicas/wiki/Pr%C3%A1ctica-4) añadiendole una interfaz de usuario a la parte del servidor.

Ademas de cumplir con las especificaciones técnicas, este proyecto a introducido una serie de mejoras entre las cuales destacan:

* Un bonito apartado estetico minimalista inspirado en aplicaciones reales con temas oscuros (ejemplo: discord). Presenta elementos esteticos como hovers,transiciones, etc... ya vistos en prácticas anteriores.

* Tiene una conexion previa http que impide que el usuario entre con el nombre reservado de servidor u otros usuarios ya conectados

* Permite una comunicacion de mensajes privados entre los usuarios.

* Presenta una alerta en los chats cuando el usuario tiene mensajes pendientes de leer

* Los comandos /help funcionan en todos los chats

* La letra enter permite mandar el mensaje sin tener que pulsar el boton

* Sonido al recibir un mensaje que NO sea procedente del servidor (ya que puede llegar a ser molesto tener tener un sonido cada vez que alguien se conecta/desconecta)

# Manual de usuario

## Descarga del codigo e inicio de la aplicacion
Para poder abrir la aplicacion, primero deberás descargarte el siguiente software/codigo:

1. Instala nodejs en tu ordenador, puedes hacerlo a traves del siguiente [enlace](https://nodejs.org/es)

2. Descarga la carpeta P3 del repositorio en local e instala la aplicacion junto a todas sus dependencias. Para ello, abre una terminal en el directorio de la carpeta y escribe "npm i".

3. Abre el servidor, esto lo puedes hacer escribiendo en la terminal "npm start" o si lo prefieres "node chat.js"

4. Por ultimo, puedes acceder a la aplicacion introduciendo en cualquier navegador moderno (Chrome,Firefox,etc...) la URL: http://localhost:9000/

## Demostracion de las diversas caracteristicas de la web
Al cargar la pagina, lo primero que prodremos ver es un menu de log-in donde nos pedirá que introduzcamos un nombre de usuario. Podremos iniciar sesion con cualquier nombre menos "server,alguna variante de mayusculas/minusculas de este o un nombre ya escogido por otro usuario previamente.
![](https://github.com/agutig/LTAW-Practicas/blob/main/P3/wiki/f2.png)
![](https://github.com/agutig/LTAW-Practicas/blob/main/P3/wiki/f3.png)
![](https://github.com/agutig/LTAW-Practicas/blob/main/P3/wiki/f4.png)

Al iniciar sesion, nos encontraremos con una interfaz de usuario que por defecto se situa en el chat general. Ahi el servidor , dependiendo de la hora a la que nos conectemos nos saludará con un "Buenos dias" (6am - 13pm) , "Buenas tardes" (13pm - 21pm) o "Buenas noches" (21am - 6am)
![](https://github.com/agutig/LTAW-Practicas/blob/main/P3/wiki/f5.png)

A medida que otros usuarios se vayan conectando, estos apareceran en la barra lateral. Podremos comunicarnos con ellos tanto de manera grupal (por el grupo general) o de manera privada como se muestra en el siguiente video.
![](https://github.com/agutig/LTAW-Practicas/blob/main/P3/wiki/g1.gif)

Cabe destacar pequeños detalles como:
* Existe un aviso de mensajes no leidos al lado del chat correspondiente que desaparece cuando entras en el chat.
* Se puede utilizar la tecla "enter" para mandar el mensaje mas rápido sin tener que pulsar el boton 


Por supuesto, el servidor nos avisará por el chat general no solo cuando un usuario se conecte sino también cuando estos se desconecten.
![](https://github.com/agutig/LTAW-Practicas/blob/main/P3/wiki/f8.png)

Tambien, y en todos los chats, podremos hacer uso de los comandos "/help", donde el servidor nos mostrará la siguiente información: 
* /help: Mostrará una lista con todos los comandos soportados
* /list: Devolverá el número de usuarios conectados
* /hello: El servidor nos devolverá el saludo
* /date: Nos devolverá la fecha

![](https://github.com/agutig/LTAW-Practicas/blob/main/P3/wiki/g2.gif)
Como se puede comprobar, esta informacion es completamente invisible a los usuarios y ademas cuenta con un sistema de comandos cercano al usuario,por ejemplo

* Si el usuario utiliza un comando no reconocido, el servidor lo detecta y le da una recomendación
![](https://github.com/agutig/LTAW-Practicas/blob/main/P3/wiki/f6.png)

* El usuario esta solo en la comunicacion, el mensaje de /list cambia
![](https://github.com/agutig/LTAW-Practicas/blob/main/P3/wiki/f7.png)

En el lado del servidor, tambien podemos encontrar un apartado gráfico que muestra los distintos mensajes recibidos con colores:

* Mensajes de conexion y desconexion de usuarios.

![](https://github.com/agutig/LTAW-Practicas/blob/main/P3/wiki/f9.png)

* Mensajes al chat general.

![](https://github.com/agutig/LTAW-Practicas/blob/main/P3/wiki/f10.png)

* Mensajes privados entre usuarios (El contenido se censura por privacidad)

![](https://github.com/agutig/LTAW-Practicas/blob/main/P3/wiki/f11.png)

# Documentación técnica