# TODO
![](https://github.com/agutig/LTAW-Practicas/blob/main/P4/wiki/f1.png)

# Introducción
En esta práctica se pide al usuario dotar al servidor de la P3 de una interfaz de usuario a traves de una aplicacion de escritorio realizado con el framework/libreria "electron.js"

# Manual de usuario

## Abrir la aplicacion a traves de su empaquetado (solo Linux)
Los sistemas Linux pueden acceder a la aplicacion directamente a través de su archivo de empaquetado. Para ello:

1. Desarga la carpeta P4 del respositorio.

2. En ella encontrarás el archivo de empaquetado "P4_linux.AppImage" , dale doble click o abre una terminal y escribe el comando "./P4_linux.AppImage" para iniciar la aplicación.

## Abrir la aplicacion desde la terminal.
Para poder abrir la aplicacion, primero deberás descargarte el siguiente software/codigo:

1. Instala nodejs en tu ordenador, puedes hacerlo a traves del siguiente [enlace](https://nodejs.org/es)

2. Descarga la carpeta P4 del repositorio en local e instala la aplicacion junto a todas sus dependencias. Para ello, abre una terminal en el directorio de la carpeta y escribe "npm i".

3. Abre el servidor, esto lo puedes hacer escribiendo en la terminal "npm start". Como resultado, se deberá abrir una ventana en local con la GUI de la aplicacion.

4. Por ultimo, puedes acceder **como cliente** a la aplicacion introduciendo en cualquier navegador moderno (Chrome,Firefox,etc...) la URL: http://localhost:9000/


## Demostración de las carácterísticas de la aplicación
La aplicación es una ampliación del servidor de la P3 a la que se le añade una interfaz de usuario que permite un mejor manejo de este, por ello, la aplicación contiene todas las funciones previas de la P3 a nivel de cliente. Siendo las novedades del servidor las siguientes:


* La aplicación muestra información relativa a su desarrollo moestrando información de versiones relativas a node, chrome (ya que electron usa chromium como base), de electron y de la propia aplicación en si.

![](https://github.com/agutig/LTAW-Practicas/blob/main/P4/wiki/f2.png)

* La aplicación muestra una sección dedicada a como conectarse al server desde el front, mostrando la URL completa o facilitando la conexión a traves del QR:

<img src="https://github.com/agutig/LTAW-Practicas/blob/main/P4/wiki/g1.gif"  width="1000" >

* Tambien cuenta con una sección que muestra los usuarios conectados.

![](https://github.com/agutig/LTAW-Practicas/blob/main/P4/wiki/f3.png)

* Finalmente, muestra un panel principal que simula el chat del front. En él se recibiran todos los mensajes que lleguen al chat general (los privados entre usuarios no por cuestiones de privacidad).

![](https://github.com/agutig/LTAW-Practicas/blob/main/P4/wiki/f4.png)

Esta recreación del chat tiene la capacidad de enviar dos tipos de mensajes al chat general. Al pulsar el botón "test", se envía el mensaje "Este es un mensaje de prueba" al chat. Por otro lado, al presionar el otro botón, se envía el contenido escrito en la barra de input al chat.

<video>
  <source src="https://github.com/agutig/LTAW-Practicas/blob/main/P4/wiki/g2.mp4" type="video/mp4">
</video>


Finalmente, y como dato curioso, si se escanea el código QR que da a el icono de la aplicación, este te llevará a mi perfil de github

<img src="https://github.com/agutig/LTAW-Practicas/blob/main/P4/wiki/g3.gif"  width="1000" >

# Documentación técnica



