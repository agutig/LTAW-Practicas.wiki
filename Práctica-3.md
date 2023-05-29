![](https://github.com/agutig/LTAW-Practicas/blob/main/P3/wiki/header.png)
![](https://github.com/agutig/LTAW-Practicas/blob/main/P3/wiki/f1.png)
# Introducción
Esta práctica consiste en la realización de un chat general accesible desde la web, para ello, se hace uso de un servidor backend que actúa como intermediario utilizando la tecnología websocket. Posteriormente, esta práctica será expandida en la [Práctica 4](https://github.com/agutig/LTAW-Practicas/wiki/Pr%C3%A1ctica-4) añadiéndole una interfaz de usuario a la parte del servidor.

Además de cumplir con las especificaciones técnicas, este proyecto a introducido una serie de mejoras, entre las cuales destacan:

* Un bonito apartado estético minimalista inspirado en aplicaciones reales con temas oscuros (ejemplo: Discord). Presenta elementos estéticos como hovers,transiciones, etc... ya vistos en prácticas anteriores.

* Tiene una conexión previa HTTP que impide que el usuario entre con el nombre reservado de servidor u otros usuarios ya conectados

* Permite una comunicación de mensajes privados entre los usuarios.

* Presenta una alerta en los chats cuando el usuario tiene mensajes pendientes de leer

* Los comandos /help funcionan en todos los chats

* La letra enter permite mandar el mensaje sin tener que pulsar el botón

* Sonido al recibir un mensaje que NO sea procedente del servidor (ya que puede llegar a ser molesto tener un sonido cada vez que alguien se conecta/desconecta)

# Manual de usuario

## Descarga del código e inicio de la aplicación
Para poder abrir la aplicación, primero deberás descargarte el siguiente software/código:

1. Instala Node.js en tu ordenador, puedes hacerlo a través del siguiente [enlace](https://nodejs.org/es)

2. Descarga la carpeta P3 del repositorio en local e instala la aplicación junto a todas sus dependencias. Para ello, abre una terminal en el directorio de la carpeta y escribe "npm i".

3. Abre el servidor, esto lo puedes hacer escribiendo en la terminal "npm start" o si lo prefieres "node server.js"

4. Por último, puedes acceder a la aplicación introduciendo en cualquier navegador moderno (Chrome,Firefox,etc...) la URL: http://localhost:9000/

## Demostración de las diversas características de la web
Al cargar la página, lo primero que podremos ver es un menú de log-in donde nos pedirá que introduzcamos un nombre de usuario. Podremos iniciar sesión con cualquier nombre menos "server, alguna variante de mayúsculas/minúsculas de este o un nombre ya escogido por otro usuario previamente.
![](https://github.com/agutig/LTAW-Practicas/blob/main/P3/wiki/f2.png)
![](https://github.com/agutig/LTAW-Practicas/blob/main/P3/wiki/f3.png)
![](https://github.com/agutig/LTAW-Practicas/blob/main/P3/wiki/f4.png)

Al comenzar sesión, nos encontraremos con una interfaz de usuario que por defecto se sitúa en el chat general. Ahí el servidor , dependiendo de la hora a la que nos conectemos, nos saludará con

* "Buenos dias" (6am - 13pm) 
* "Buenas tardes" (13pm - 21pm) 
* "Buenas noches" (21am - 6am)

![](https://github.com/agutig/LTAW-Practicas/blob/main/P3/wiki/f5.png)

A medida que otros usuarios se vayan conectando, estos aparecerán en la barra lateral. Podremos comunicarnos con ellos tanto de manera grupal (por el grupo general) o de manera privada, como se muestra en el siguiente video.
![](https://github.com/agutig/LTAW-Practicas/blob/main/P3/wiki/g1.gif)

Cabe destacar pequeños detalles como:
* Existe un aviso de mensajes no leídos al lado del chat correspondiente que desaparece cuando entras en el chat.
* Se puede utilizar la tecla "enter" para mandar el mensaje más rápido sin tener que pulsar el botón 


Por supuesto, el servidor nos avisará por el chat general no solo cuando un usuario se conecte, sino también cuando estos se desconecten.
![](https://github.com/agutig/LTAW-Practicas/blob/main/P3/wiki/f8.png)

También, y en todos los chats, podremos hacer uso de los comandos "/help", donde el servidor nos mostrará la siguiente información: 
* /help: Mostrará una lista con todos los comandos soportados
* /list: Devolverá el número de usuarios conectados
* /hello: El servidor nos devolverá el saludo
* /date: Nos devolverá la fecha

![](https://github.com/agutig/LTAW-Practicas/blob/main/P3/wiki/g2.gif)
Como se puede comprobar, esta información es completamente invisible a los usuarios y además cuenta con un sistema de comandos cercano al usuario, por ejemplo.

* Si el usuario utiliza un comando no reconocido, el servidor lo detecta y le da una recomendación
![](https://github.com/agutig/LTAW-Practicas/blob/main/P3/wiki/f6.png)

* El usuario está solo en la comunicación, el mensaje de /list cambia
![](https://github.com/agutig/LTAW-Practicas/blob/main/P3/wiki/f7.png)

En el lado del servidor, también podemos encontrar un apartado gráfico que muestra los distintos mensajes recibidos con colores:

* Mensajes de conexión y desconexión de usuarios.

![](https://github.com/agutig/LTAW-Practicas/blob/main/P3/wiki/f9.png)

* Mensajes al chat general.

![](https://github.com/agutig/LTAW-Practicas/blob/main/P3/wiki/f10.png)

* Mensajes privados entre usuarios (El contenido se censura por privacidad)

![](https://github.com/agutig/LTAW-Practicas/blob/main/P3/wiki/f11.png)

# Documentación técnica
El proyecto destaca por utilizar una comunicación de chats altamente basada en sockets, sin embargo, la página principal de log-in está establecida bajo una conexión http tradicional, por lo que el flujo de protocolos es el siguiente:

1. Vista de log-in --> Http
2. Se acepta la conexión, pasa a la vista de CHAT --> Se realiza una petición HTTP "Handover" para establecer la comunicación con sockets
3. El resto de mensajes ya utilizará el protocolo sockets.


El servidor ha sido creado usando Node.js en combinación con las librerías HTTP (para el manejo de peticiones HTTP) y fs (para la lectura de archivos), además de hacer uso de la librería Express, la cual agiliza el desarrollo y automatización de la aplicación. Además, para la comunicación de sockets se usará la librería "socket.io". También se ha empleado la biblioteca "colors" para cambiar el color de los logs en la terminal del servidor, mejorando así la interfaz de usuario de manera visual.

En el cliente se ha utilizado la combinación de html,css y js para generar y gestionar la interfaz de usuario front.

### Vista de Log in
La vista log-in como se mencionó antes, se encarga de gestionar que los nuevos usuarios que se quieran conectar no escojan un nombre de usuario que este siendo usado por otro usuario ni tampoco ninguna combinación de mayúsculas/minúsculas de "server", ya que es un nombre reservado. Para esta comunicación previa, se ha decidido utilizar el protocolo HTTP en la url "/login" como se puede ver en el siguiente código:
 
<pre>
<code>
app.post('/login', (req, res) => {
    let userName = ""
    let data = '';
    req.on('data', chunk => {
        data += chunk;
    });
    req.on('end', () => {
        const datos = new URLSearchParams(data);
        userName = datos.get('userName');
        const clientsName = clients.map(objeto => objeto.name);
        if (clientsName.includes(userName)){
            res.status(404).send("Nombre de usuario ya utilizado por otro usuario");
        }else if(userName.toLowerCase() == "server" ){
            res.status(404).send("Nombre de usuario no disponible");

        }else if(userName == "" ){
            res.status(404).send("Necesitas un nombre de usuario, este campo no puede estar vacio");

        }else{
            res.send(CHAT_HTML);
        }
    });

});
</code>
</pre>

Como se puede observar, el servidor responderá con un error en caso de que el nombre de usuario no sea válido. Sin embargo, en caso contrario, responderá con el contenido HTML de la vista del chat, el cual fue leído de forma sincrónica y almacenado previamente en una constante al iniciar la sesión. A partir de aqui, y de manera automática, se debería iniciar la conexión socket.

Los mensajes de socket con los que se comunican el cliente y el servidor se hacen a través de “eventos”, los cuales tienen la función de clasificar los mensajes de manera que puedan ser procesados correctamente, tanto en el lado del servidor como en el del cliente. Es por ello que estas comunicaciones suelen tener una estructura de:

1. Se emiten desde una de las partes a un evento
2. La otra parte escucha ese evento (punto de escucha) y genera la correspondiente respuesta.

Los eventos utilizados en la comunicación son los siguientes:

* connect: Se utiliza al inicio de la comunicación, no suele hacer nada más importante que activar los listeners al resto de eventos, ya que las funciones tradicionalmente asociadas a este evento se han movido a "connect_login"

* connect_login: Este evento sustituye en funciones al evento "connect" pero su existencia se debe a la limitación de que el handover de cambio de HTTP a SOCKET no permite la transmisión de información extra entre servidor y el cliente. Esto se tradujo en un problema para gestionar el estado de la sesión del usuario, cuya información era almacenada en el cliente desde el login http a el chat socket, ya que el primer evento que se activa cuando se hace el cambio a socket viene dado por parte del servidor y no del cliente. Para evitarlo, se ha utilizado este segundo evento que es llamado nada más se inicia la conexión (utilizando una escucha el evento "connect") emitiendo el nombre de usuario para poder iniciar la conexión correctamente. Este sería el evento desde el cliente.

`
socket.on("connect", () => {
  socket.emit('connect_login', USERNAME);
});  
`

Y este sería el evento desde el servidor, el cual recibe la información de login y actualiza la información de la lista de usuarios conectados a través del evento "chatList" y emitiendo un mensaje al chat general informando a los usuarios personalmente. La lista de los usuarios conectados es almacenado en formato dupla de manera que se contiene [nombreDeUsuario, id] ya que será importante relacionar ambos en eventos futuros.

<pre>
<code>
socket.on("connect_login", (msg)=> {
        console.log('Nueva conexión: '.green + socket.id.blue + ": " + msg.yellow)
        clients.push({name: msg , id: socket.id})
        socket.broadcast.emit("message",JSON.stringify(["general","server", "Se ha conectado: " + msg]));
        io.emit("chatList", JSON.stringify(clients));
        const fechaActual = new Date();
        const hora = Number(fechaActual.getHours().toString().padStart(2, '0'));
        hourMess = ""
        if (hora > 6 && hora <= 13) {
            hourMess = "Buenos días ";
          } else if (hora > 13 && hora < 21) {
            hourMess = "Buenas tardes ";
          } else if (hora >= 21 || hora < 6) {
            hourMess = "Buenas noches ";
          }

        socket.emit("message", JSON.stringify(["general", "server" ,hourMess + msg + ", bienvenido."]) );
    });

</code>
</pre>

* chatList: Este evento es solo emitido desde el lado del servidor y solo es escuchado desde el lado del cliente. Es una comunicación en la que solo se transmite la lista de usuarios conectados cuando se realiza alguna actualización. Cuando se activa este evento en el lado del cliente, este se encarga de actualizar el front de manera que el usuario pueda recibir el feedback en tiempo real.

![](https://github.com/agutig/LTAW-Practicas/blob/main/P3/wiki/f12.png)



* disconnect: Este evento solo es manejado desde el servidor, ya que, al no tener el cliente otra forma de cerrar sesión más que cerrar la página, nunca se le mostraría ningún tipo de feedback. Este evento maneja la lista de clientes activos a través del evento chatList e informa a los usuarios personalmente a través de un mensaje en el chat general.

<pre>
<code>
socket.on('disconnect', function(){
        console.log('CONEXIÓN TERMINADA CON: '.red  + socket.id.yellow);
        filtered_clients = []
        for (let i = 0; i <  clients.length; i++){
            if (clients[i].id == socket.id){
                io.emit("message", JSON.stringify([ "general", "server" ,"Se ha desconectado  " + clients[i].name ,"disconect" ,socket.id]));
            }else{
                filtered_clients.push(clients[i])
            }

        }
        clients = filtered_clients
        io.emit("chatList", JSON.stringify(clients));
    });  
</code>
</pre>

* message: Este evento es el de mayor importancia ya que todas las comunicaciones de mensajes se realizan a través de este evento, por lo que ha sido necesario generar y manejar una estructura un poco más compleja y relacionada con la arquitectura front:

1. El cliente, para almacenar el contenido de los distintos chats que le llegan, lo almacena en un objeto "CHAT_DATABASE" , el cual almacena el contenido de las distintas conversaciones en un formato diccionario que sigue la siguiente estructura:

                                     `ID_USUARIO : [Array con los mensajes recibidos y transmitidos]`

De forma que, globalmente, CHAT_DATABASE contenga la información almacenada en la estructura:

                                      `{ {ID1:[]} , {ID2:[]} ,{ID3:[]} ,{ID4:[]} ... }`


2. El front maneja una variable global llamada "STATE" el cual puede tomar el valor de los ID de los usuarios conectados, de manera que al seleccionar un chat u otro, este va cambiando permitiendo acceder tanto en lectura como en escritura a la variable "CHAT_DATABASE" con facilidad.

Ahora si, pasando a como se mandan los eventos "message", el contenido del mensaje tiene la siguiente forma:

`ID_DESTINO, Nombre_Usuario_Origen, Contenido_mensaje`

siendo excepcional para cuando se manda un mensaje al chat general:

`general, Nombre_Usuario_Origen, Contenido_mensaje`


De esta manera, el servidor sabe clasificar los distintos mensajes y reenviarlos correctamente, el proceso sería el siguiente:

Llega el mensaje:

   * A. Contiene la cabecera "general" -> El mensaje es emitido a los usuarios menos al que envió el mensaje (para ahorrar ancho de banda, el propio cliente maneja su input sin tener que ser devuelto por el servidor)

   * B. Contiene la cabecera de id destino

   * B.1 Se busca "Nombre_Usuario_origen" en el diccionario y se obtiene su ID

   * B.2 Se cambia el ID_DESTINO por el ID del usuario que envio el mensaje para que el cliente pueda reconocerlo (es más seguro que identificarlo solo por su nombre de usuario). Se transmite el mensaje a ID_DESTINO.

   * B.3 ID_DESTINO reconoce el mensaje, lo configura en formato HTML y lo añade en su objeto CHAT_DATABASE en el ID asociado al usuario. Si su STATE coincide con ID del mensaje, se actualizará el display, mientras que si no, se activará un contador de mensajes no leídos.

También, no todos los mensajes son re-enviables ya que el servidor está pensado para que los mensajes que comienzan "/" sean manejados como comandos especiales. Estos comandos están pensados para ser respondidos como mensajes del servidor de manera visible SOLO para el usuario que ha escrito el mensaje. Por ello, el servidor analizará solo el primer carácter de todos los mensajes que le llega para saber si tiene que introducir estas respuestas especificas. Estas son manejadas desde "spetialCommands"

<pre>
<code>

function spetialCommands(comand, socket , name ,channel){

    switch(comand){

        case "/help":
            socket.emit("message" ,JSON.stringify([channel ,"server","Comandos Disponibles: <br> - /list: Devuelve una lista con los usuarios conectados" + 
            "<br> - /hello : Devuelve el saludo <br> - /date : Da la fecha actual "]))
            break;

        case "/list":

            let response = "Lista de usuarios conectados (menos tú, claro):"
            if (clients.length <=1){
                response = "No hay nadie mas conectado a parte de ti..."
            }else{
                for (let i = 0; i <  clients.length; i++){
                    if (socket.id != clients[i].id){
                        response += "<br> - " + clients[i].name
                    }
                }
            }
            socket.emit("message" ,JSON.stringify([channel ,"server",response]))
            break;

        case "/hello":
            socket.emit("message" , JSON.stringify([channel ,"server","Hola " + name + " !"]))
            break;

        case "/date":
            socket.emit("message" , JSON.stringify([channel ,"server", getDate()]))
            break;

        default:
            socket.emit("message" , JSON.stringify([channel ,"server","Comando no reconocido, escribe /help para conocer todas las opciones"]))
            break;
    }

}


</pre>
</code>

Al ser una respuesta del servidor (como las de bienvenida, conexión y desconexión), cabe destacar que su estructura será similar a la siguiente:

`ID_DESTINO, server, Contenido_mensaje`

De manera que el front puede identificar el nombre de usuario reservado "server" y procesar el mensaje de manera diferente. En general, el punto de escucha del front presenta el siguiente código:

<pre>
socket.on("message", (msg)=>{
  msg = JSON.parse(msg)
  new_message = ""
  if (msg[1] == "server"){
    CHAT_DATABASE[msg[0]] += "<div class='messageClassDiv3'> <p class='userName'>Server</p>  <p class='chatText' >" + msg[2] + "</p> <p>"+getDate()+"</p>  </div>"
    let flag = msg[3]
    if (flag != undefined || flag !=""){
      if(flag == "disconect"){
        let discoUser = msg[4]
        if( STATE == discoUser){
          messagesDiv.innerHTML += "<div class='messageClassDiv3'> <p class='userName'>Server</p>  <p class='chatText' >" + msg[2] + " cambia de chat para seguir chateando</p> <p>"+getDate()+"</p>  </div>"
        }
      }
    }

  }else{
    SOUND.play();
    CHAT_DATABASE[msg[0]] += "<div class='messageClassDiv1'> <p class='chatTimeText'> <span class='userName'>"+ msg[1] +"</span> <span class='messDate'>"+getDate()+"</span>  </p> <p class='chatText' >"+ msg[2] +"</p> </div>"
  }

  if (STATE == msg[0]) {
    setState(msg[0])
  }else{
    var fatherDiv = document.getElementById(msg[0]);
    let counter = fatherDiv.querySelector("#unread");
    let value = Number((counter.innerHTML).slice(2, -1))
    counter.innerHTML =  " (" + String(value + 1) + ")"
    messagesDiv.scrollTop = messagesDiv.scrollHeight;
  }
});
</pre>


### Otras cuestiones y datos.

En este apartado se verán otras secciones del código asociadas a funcionalidades menores.

* Mensajes con hora: Como habrás podido comprobar, la hora de emisión de los mensajes. Esto se calcula gracias a las siguientes líneas de código presentes en los clientes:

<pre>
function getDate(){
  var date = new Date();
  var hour = date.getHours().toString().padStart(2, '0');
  var minutes = date.getMinutes().toString().padStart(2, '0');
  return hour + ":" + minutes
}

</pre>
 
* el servidor gestiona la fecha actual con la siguiente función. Esta es llamada cada vez que el usuario introduce el comando /date.

<pre>
function getDate(){
    const fechaActual = new Date();
    const dia = fechaActual.getDate().toString().padStart(2, '0');
    const mes = (fechaActual.getMonth() + 1).toString().padStart(2, '0');
    const anio = fechaActual.getFullYear();
    const hora = fechaActual.getHours().toString().padStart(2, '0');
    const minutos = fechaActual.getMinutes().toString().padStart(2, '0');
    const segundos = fechaActual.getSeconds().toString().padStart(2, '0');
    const fechaHora = `Es el dia: ${dia}/${mes}/${anio} , a las ${hora}:${minutos} y ${segundos} segundos`;
    return fechaHora
}
</pre>


* La función showMessageData, en el server, se encarga de mostrar por la consola del servidor la información relevante de los mensajes transmitidos (censurando los mensajes directos entre usuarios)


<pre>
function showMesageData(msg , id){
    console.log("________________________________________________".white)
    console.log("Mensaje recibido: ".magenta)
    console.log("origin id: ".blue + id.yellow)
    console.log("Destination id: ".blue + msg[0].yellow)
    if (msg[0] == "general"){
        console.log("Message content: ".blue + msg[2].yellow)
    }else{
        console.log("Message content: ".blue + "PRIVATE CONVERSATION")
    }
    console.log("________________________________________________".white)

}
</pre>


* Excepcionalmente, la estructura del mensaje se puede extender añadiendo una "flag" más, transmitida específicamente con los mensajes de desconexión, pero puede ser reutilizada para posibles futuras funcionalidades. Actualmente, se utiliza ocupando un valor "disconnect" para manejar un mensaje de alerta por parte del servidor cuando , el STATE del front está fijado en una conversación privada y el usuario se desconecta. Hace referencia a las siguientes líneas del punto de escucha "message" del front.

<pre>
let flag = msg[3]
    if (flag != undefined || flag !=""){
      if(flag == "disconect"){
        let discoUser = msg[4]
        if( STATE == discoUser){
          messagesDiv.innerHTML += "<div class='messageClassDiv3'> <p class='userName'>Server</p>  <p class='chatText' >" + msg[2] + " cambia de chat para seguir chateando</p> <p>"+getDate()+"</p>  </div>"
        }
      }
    }
</pre>

![](https://github.com/agutig/LTAW-Practicas/blob/main/P3/wiki/f13.png)

## Licencia 
Este proyecto tiene una licencia CC-By-SA

![](https://github.com/agutig/LTAW-Practicas/blob/main/P0/wiki/licencia.png)

