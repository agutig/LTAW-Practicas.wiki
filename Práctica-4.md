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

<img src="https://github.com/agutig/LTAW-Practicas/blob/main/P4/wiki/g2.gif"  width="1000" >

Finalmente, y como dato curioso, si se escanea el código QR que da a el icono de la aplicación, este te llevará a mi perfil de github

<img src="https://github.com/agutig/LTAW-Practicas/blob/main/P4/wiki/g3.gif"  width="1000" >

# Documentación técnica

Como se ha explicado previamente, la aplicación se ha realizado utilizando la libreria "electron" que nos permite generar aplicaciones nativas utilizando tecnologías web .El código respectivo a la aplicación de la siguiente manera:

* Carpeta "Public", es exactamente la misma carpeta ubicada en la p3 y corresponde con los archivos relativos al front. Si quieres conocerlo en más detalle te recomiendo que visites la [P3 wiki](https://github.com/agutig/LTAW-Practicas/wiki/Pr%C3%A1ctica-3)

* "main.js", contiene el código relativo al proceso principal del servidor y es una extensión del archivo "server.js" de la P3. La extensión de código se debe a que incorpora código que permite la comunicación con el proceso render.

* Carpeta "GUI" , contiene todo el código relacionado con el proceso de renderizado. Incluye un archivo llamado "render.html" que contiene la estructura completa de la interfaz gráfica, así como un archivo "render.css" que define los estilos aplicados. Además, hay dos archivos JavaScript (render y render UI) que se encargan de gestionar el código (más adelante se explicará la razón detrás de esto). Adicionalmente presenta tres imagenes:

   - QR.png, es un placeholder de QR que se espera que sea reemplazado por el QR correcto al iniciar la aplicación.
   - Logo.png, contiene el logo de la aplicación, es un QR que lleva a mi página de github.
   - loading.png, es una imagen de cargando que por lo general no deberia ser visible. Esta esta colocada en la posición por defecto del QR y, en caso de una carga lenta del programa donde el cálculo del QR tarde, se mostrará indicando al usuario que debe esperar. Este mecanismo de seguridad esta asociado a un evento propio.

![](https://github.com/agutig/LTAW-Practicas/blob/main/P4/wiki/f5.png)


## Proceso principal (main.js)

La comunicación entre el proceso main y el de renderizado se realiza de manera similar al sistema de eventos visto en sockets, por lo que, por un lado es conocido, pero por otro puede llegar a confundir. La gran mayoría del codigo nuevo relacionado con electron (con excepciones) se presenta al final del archivo por lo que te recomiendo que busques el siguiente comentario:

<pre>
///////////////////////////////////////////////////////////////////////////////////////////////////////////////
///////////////////////////////////////////////////////////////////////////////////////////////////////////////
/*
   ____   _   _   ___ 
  / ___| | | | | |_ _|
 | |  _  | | | |  | | 
 | |_| | | |_| |  | | 
  \____|  \___/  |___|    

*/
///////////////////////////////////////////////////////////////////////////////////////////////////////////////
///////////////////////////////////////////////////////////////////////////////////////////////////////////////
</pre>

A nivel de electron, tendremos que definir primero el tamaño de la ventana, los permisos que se cederán al proceso render, el html inicial de carga de la vista y otras cuestiones menores. El código relativo a ello son las siguientes líneas:

<pre>
    win = new electron.BrowserWindow({
        width: 1200,  //-- Anchura 
        height: 750,  //-- Altura
        webPreferences: {
            nodeIntegration: true,
            contextIsolation: false
        }
    });

    win.setMenuBarVisibility(false)
    win.setIcon("GUI/Logo.png");
    win.loadFile("GUI/renderer.html")
</pre>

El resto del código (debajo del comentario GUI), se concentra en puntos de escucha de eventos con el proceso de renderizado. Encontramos los siguientes eventos:

* 'ready-to-show': evento configurado por defecto y es activado una vez la aplicación ha sido cargada. En ella se ha contenido el código relativo a generar la url, el correspondiente QR , y ha transmitir estos datos al proceso de renderizado con el evento 'conectionInformation'. También envia a traves del evento "usersCon", la lista de clientes activos al render.

_Nota: El equivalente a "emit" en el manejo de eventos de electron es "win.webContents.send"_

<pre>
win.on('ready-to-show', () => {
        win.webContents.send('usersCon' ,clients)
        const url = "http://" + ip.address() + ":" + PUERTO;
        const qrImagePath = "./GUI/QR.png"
        qrcode.toFile(qrImagePath , url, {
            color: {
              dark: '#00b35f',  // Blue dots
              light: '#0000' // Transparent background
            }
          }, function (err) {
            if (err) {
                throw err
            }else{
                console.log('--> New QR made <--'.yellow)
                win.webContents.send('QR' , "OK")
            }
          })
        win.webContents.send('conectionInformation' , JSON.stringify([ip.address(), PUERTO, "QR.png"]))
    })
</pre>

* serverMess: Es un evento asociado a la emisión de mensajes generados en el proceso de renderizado (por ejemplo el mensaje de prueba) hasta el proceso main con el fin se gestionar un mensaje socket real del socket firmado por el servidor.

<pre>
electron.ipcMain.handle('serverMess',(event,msg) => {
        io.emit("message", JSON.stringify([ "general", "server" ,msg]));
    })
</pre>

Adiccionalmente, el código de la p3 (contenido entre el comentario GUI y SERVER DEFAULT CONFIGURATION) también ha sido ligeramente modíficado con el fin de emitir dos tipos de eventos al proceso server y asi actualizar la correspondiente información. 

* "genChat" : Evento asociado a actualizar en el display de la aplicación todos los nuevos mensajes al chat general. Solo reenvia el mensaje del proceso main al proceso de renderizado.

* "userCon": El evento, previamente mencionado, que se encarga de actualizar la lista de conexión y desconexión.

## Proceso de renderizado(main.js)
