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

# Manual de usuario

## Descarga del codigo e inicio de la aplicacion
Para poder abrir la aplicacion, primero deberás descargarte el siguiente software/codigo:

1. Instala nodejs en tu ordenador, puedes hacerlo a traves del siguiente [enlace](https://nodejs.org/es)

2. Descarga la carpeta P3 del repositorio en local e instala la aplicacion junto a todas sus dependencias. Para ello, abre una terminal en el directorio de la carpeta y escribe "npm i".

3. Abre el servidor, esto lo puedes hacer escribiendo en la terminal "npm start" o si lo prefieres "node chat.js"

4. Por ultimo, puedes acceder a la aplicacion introduciendo en cualquier navegador moderno (Chrome,Firefox,etc...) la URL: http://localhost:9000/


# Documentación técnica