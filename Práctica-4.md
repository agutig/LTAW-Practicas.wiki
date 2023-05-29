![](https://github.com/agutig/LTAW-Practicas/blob/main/P4/wiki/header.png)
![](https://github.com/agutig/LTAW-Practicas/blob/main/P4/wiki/f1.png)

# Introducción
En esta práctica se pide al usuario dotar al servidor de la P3 de una interfaz de usuario a traves de una aplicacion de escritorio realizado con el framework/libreria "electron.js". Además de ser funcional, se pide que el usuario muestre información relativa a la arquitectura de la aplicación (version de node, chrome y electron), además de mostrar la ULR a la que los clientes deben conectarse para chatear y un boton que envia mensajes de prueba desde el servidor al cliente. Además de todo lo indicado anteriormente, se han introducido las siguientes mejoras:

* Presenta todas las mejoras previas introducidas en la P3
* Presenta un bonito y trabajado apartado gráfico con la misma estética que la P3
* La url también se muestra en formato QR
* El servidor tiene una recreación completa del front, por lo que además de mandar el mensaje de prueba, también puede escribir sus propios mensajes y firmarlos como el servidor.

* Se ha introducido un icono a la aplicación
* Se ha generado un empaquetado de la aplicación para sistemas linux




# **Manual de usuario**

## Abrir la aplicacion a traves de su empaquetado (solo Linux)
Los sistemas Linux pueden acceder a la aplicacion directamente a través de su archivo de empaquetado. Para ello:

1. Desarga la carpeta P4 del respositorio.

2. En ella encontrarás el archivo de empaquetado "P4_linux.AppImage" , dale doble click o abre una terminal y escribe el comando "./P4_linux.AppImage" para iniciar la aplicación.

## **Abrir la aplicacion desde la terminal.**
Para poder abrir la aplicacion, primero deberás descargarte el siguiente software/codigo:

1. Instala nodejs en tu ordenador, puedes hacerlo a traves del siguiente [enlace](https://nodejs.org/es)

2. Descarga la carpeta P4 del repositorio en local e instala la aplicacion junto a todas sus dependencias. Para ello, abre una terminal en el directorio de la carpeta y escribe "npm i".

3. Abre el servidor, esto lo puedes hacer escribiendo en la terminal "npm start". Como resultado, se deberá abrir una ventana en local con la GUI de la aplicacion.

4. Por ultimo, puedes acceder **como cliente** a la aplicacion introduciendo en cualquier navegador moderno (Chrome,Firefox,etc...) la URL: http://localhost:9000/


## **Demostración de las carácterísticas de la aplicación**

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

# **Documentación técnica**

Como se ha explicado previamente, la aplicación se ha realizado utilizando la libreria "electron" que nos permite generar aplicaciones nativas utilizando tecnologías web .El código respectivo a la aplicación de la siguiente manera:

* **Carpeta "Public"**, es exactamente la misma carpeta ubicada en la p3 y corresponde con los archivos relativos al front. Si quieres conocerlo en más detalle te recomiendo que visites la [P3 wiki](https://github.com/agutig/LTAW-Practicas/wiki/Pr%C3%A1ctica-3)

* **"main.js"**, contiene el código relativo al proceso principal del servidor y es una extensión del archivo "server.js" de la P3. La extensión de código se debe a que incorpora código que permite la comunicación con el proceso render.

* **Carpeta "GUI"** , contiene todo el código relacionado con el proceso de renderizado. Incluye un archivo llamado "render.html" que contiene la estructura completa de la interfaz gráfica, así como un archivo "render.css" que define los estilos aplicados. Además, hay dos archivos JavaScript (render y render UI) que se encargan de gestionar el código (más adelante se explicará la razón detrás de esto). Adicionalmente presenta tres imagenes:

   - _QR.png_, es un placeholder de QR que se espera que sea reemplazado por el QR correcto al iniciar la aplicación.
   - _Logo.png_, contiene el logo de la aplicación, es un QR que lleva a mi página de github.
   - _loading.png_, es una imagen de cargando que por lo general no deberia ser visible. Esta esta colocada en la posición por defecto del QR y, en caso de una carga lenta del programa donde el cálculo del QR tarde, se mostrará indicando al usuario que debe esperar. Este mecanismo de seguridad esta asociado a un evento propio.

![](https://github.com/agutig/LTAW-Practicas/blob/main/P4/wiki/f5.png)

## **Proceso principal (main.js)**

La comunicación entre el proceso principal (main) y el proceso de renderizado se lleva a cabo de manera similar al sistema de eventos utilizado en los sockets. Esto significa que, por un lado, puede resultar familiar, pero por otro lado, puede generar cierta confusión. La mayor parte del código nuevo relacionado con Electron se encuentra al final del archivo, a excepción de algunos casos. Te recomendaría buscar el siguiente comentario para encontrarlo más fácilmente:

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

* "QR": Evento que envia un flag OK cuando se realiza el QR de manera que la imagen de carga es sustituida por el QR bueno.

## Proceso de renderizado(renderer.js y renderer_UI.js)

Estos dos archivos .js contienen el código principal que gestina la vista (proceso renderizado). Mientras que renderer.js contiene el código relativo a los puntos de escucha de los eventos electron, renderer_UI.js gestiona el código relacionado al manejo de los inputs y la emisión de eventos al proceso main. ¿Porqué el código esta separado en dos archivos? , la razón de esto se debe a un error poco común y puntual de electron relacionado con la manipulación del contenido html desde js al cargar. En momentos de carga lenta, electrón podía llegar a ingorar procesos background del código (como listeners) , siendo en este caso que los "onclicks" eran completamente ignorados y sus referencias debian ser actualizadas con eventos provocados por el proceso main (lo que podría llegar a saturar). Aunque la solución correcta a este problema era manipular el html en menor escala utilizando referencias al contenido de los elementos y no directamente un "replace" (como empecé haciendo a lo bruto), también encontré que tener el código separado en ficheros distintos por la naturaleza de las funciones que eran llamadas dentro de ellos, también solventaba el problema de manera mas "chapuza". Al final, me decanté por utilizar ambas prácticas como medida de seguridad extra, pero si se copia y se pega el contenido en un solo fichero **tambien** debería funcionar perfectamente.

Dentro del renderer.js encontraremos los puntos de escucha a eventos previamente mencionados en la sección del proceso main y se encargan de actualizar la información correspondiente y en tiempo real de lo que esta ocurriendo en el FRONT con los usuarios.

<pre>
const electron = require('electron');
const ip = require('ip');
electron.ipcRenderer.on('usersCon' , (event,message) => {
    document.getElementById("usersConNum").innerHTML = message.length;
    let userList = document.getElementById("usersConList")
    userList.innerHTML = ""
    for (let i = 0; i <  message.length; i++){
        userList.innerHTML += "<br> <div class='conectedDiv'> <p id='greenDot'>.</p> <p class='notGreenDot'>" + message[i].name + " </p> </div>"
    }   
})


electron.ipcRenderer.on('genChat' , (event,message) => {
    typeText = 1
    if(message[1] == "server"){typeText = 2}
    showText = "<div class='messageClassDiv"+ typeText +"'> <p class='chatTimeText'> <span class='userName'> " + message[1] + "</span> <span class='messDate'>"+ getDate() +"</span>  </p> <p class='chatText' >"+ message[2] +"</p> </div>"
    document.getElementById("smallChatDivDiv").innerHTML += showText;
    let scroll = document.getElementById('smallChatDivDiv')
    scroll.scrollTop = scroll.scrollHeight;
})


electron.ipcRenderer.on('conectionInformation' , (event,message) => {
    message = JSON.parse(message)
    document.getElementById("replaceURL").innerHTML = "http://" +  message[0] + ":" +message[1]
    document.getElementById("nodeText").innerHTML = process.versions.node
    document.getElementById("chromeText").innerHTML = process.versions.chrome
    document.getElementById("electronText").innerHTML = process.versions.electron
})

electron.ipcRenderer.on('QR' , (event,message) => {  
    if (message == "OK"){
        document.getElementById("QR").src = "QR.png"
    }
})
</pre>


Dentro de renderer_UI.js encontrarás el código correspondiente a los inputs generados por el servidor. Esto incluye la funcionalidad para enviar el mensaje de prueba y enviar el mensaje escrito en la barra de entrada. También se encuentra la función getDate(), que registra y devuelve la hora en la que se llama a esa función para asignarla a los mensajes. Además, hay un listener de la tecla "Intro" que permite al usuario enviar el contenido del mensaje introducido sin necesidad de hacer clic en el botón con el ratón.

<pre>
function getDate(){
    var date = new Date();
    var hour = date.getHours().toString().padStart(2, '0');
    var minutes = date.getMinutes().toString().padStart(2, '0');
    return hour + ":" + minutes
}

function sendMessage(message){
    showText = "<div class='messageClassDiv2'> <p class='chatTimeText'> <span class='userName'>server</span> <span class='messDate'>"+ getDate() +"</span>  </p> <p class='chatText' >"+ message +"</p> </div>"
    //"<div class='messageDiv1'> <p class='userName'>Server</p>  <p class='chatText' >" + message  + "</p>  </div>"
    document.getElementById("smallChatDivDiv").innerHTML += showText;
    electron.ipcRenderer.invoke('serverMess' , message )

    let scroll = document.getElementById('smallChatDivDiv')
    scroll.scrollTop = scroll.scrollHeight;
}

function sendComplexMessage(){
    const input = document.getElementById('inputTextServer');
    if (input.value != ""){
        sendMessage(input.value)
        input.value = ""
    }
}

document.addEventListener("keydown", function(event) {
    if (event.key === "Enter") {
        sendComplexMessage()
    }
});


let testButton= document.getElementById('testButton');
testButton.onclick = () => {
    sendMessage("Este es un mensaje de prueba.")
};


let sendButton = document.getElementById('sendButton');
sendButton.addEventListener('click', () => {
    sendComplexMessage()
});
</pre>



# Agradecimiento
Muchas gracias por tomarte el tiempo de visitar mis prácticas de la asignatura LTAW. Espero que te hayan parecido interesantes o que te hayan sido de ayuda. Recuerda que todo el código está disponible en abierto y con licencia libre para que puedas utilizarlo o inspirarte en tus propios proyectos. Además, permíteme recomendarte otros proyectos propios relacionados:

* [Minimalist Local web server](https://github.com/agutig/MLWS--Minimalist-Local-web-server-) : Es un servidor local con acceso encriptado que se utiliza para la transmisión y visualización segura de archivos entre máquinas locales. Combina node.js con la gestión de archivos, encriptación y el desafío adicional de utilizar la menor cantidad posible de librerías externas.

* [1Productivity](https://github.com/agutig/1Productivity_code)  : Es una aplicación web totalmente front-end que utiliza la librería react.js (que puede resultar un poco más compleja de utilizar en comparación con HTML, JS y CSS puros). Se trata de una aplicación para organizar tareas y proyectos rápidos de uno o varios días, con un estilo minimalista y ágil, que cuenta con muchas funcionalidades interesantes (Personalmente, la utilizo para organizar mis temporadas de exámenes). Al ser completamente front, ¡la puedes ver y utilizar [aqui!](https://agutig.github.io/1productivity/)
 
## Licencia 
Este proyecto tiene una licencia CC-By-SA
![](https://github.com/agutig/LTAW-Practicas/blob/main/P0/wiki/licencia.png)
