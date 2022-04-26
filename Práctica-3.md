![](https://github.com/narroyoc96/LTAW-Practicas/raw/main/P3/wiki/portada_P3.jpg)

# Índice
 * [Documentación técnica](#Documentación-técnica)
   * [Back End](#Back-End)
   * [Front End](#Front-End)
   * [Mejoras](#Mejoras)
 * [Manual de Usuario](#Manual-de-usuario)
 * [Autor](#Autor)
 * [Licencia](#Licencia)

## Documentación técnica
En esta práctica hemos realizado un Mini-Chat, para dicha práctica hemos implementado un servidor(**chat-server.js**), un cliente(**chat-client.js**), la página donde visualizamos el chat(**chat.html**) y el diseño de la misma(**chat.css**).

### Back End
#### Servidor
Dentro del servidor importamos las siguientes dependencias:
 * http
 * express
 * colors
 * socket.io

Declaramos el puerto donde escucha dicho servidor, en este caso, el puerto 9090. Además, declaramos las variables de los mensajes de respuesta del servidor y del contador de usuario. Creamos el servidor websockets y definimos los puertos de entrada a la aplicación web.

Si se conecta un nuevo usuario se suma uno al contador de usuarios creado y se envía un mensaje de bienvenida al usuario que entra en el chat por primera vez, mientras que se envía un mensaje al resto de usuarios conectados informandoles de que hay un nuevo usuario en el chat.

Se analiza el mensaje recibido, si empieza por "/" se enviará un mensaje de respuesta solo al usuario que introdujo ese comando especial, los comandos especiales son:
 * /help: Mostrará una lista con todos los comandos soportados
 * /list: Devolverá el número de usuarios conectados 
 * /hello: El servidor nos devolverá el saludo 
 * /date: Nos devolverá la fecha

> NOTA: si no se introducen ninguno de estos comandos, se enviará este mensaje: _Comando no reconocido, escribe /help para que te muestre los comandos permitidos en este chat_
     
Si el mensaje no empieza por "/" se envía al resto de usuarios.

#### Cliente
En la parte del cliente hemos obtenido los elementos de la interfaz, hemos declarado la variable _audio_ con el sonido que se reproducirá cada vez que llegue un mensaje y la variable _user_, que es el nombre del usuario que está en el chat, por defecto si no se introduce ningún nombre es 'Anónimo'.

Después creamos el websocket, recibimos el mensaje, lo muestra por pantalla y ejecuta el sonido. Al pulsa intro, se envía mensaje al servidor y el mensaje actual se borra del display para seguir mandando mensajes.

### Front End
Está formado por los archivos _chat.html_ y _chat.css_, este último define el estilo del archivo html. El archivo html está dividido en:
 * Cabecera (**head**) la cual contiene:
   * Formato de texto
   * Hoja de estilo css
   * Diferentes fuentes utilizadas para el chat
   * El título
   * La biblioteca socket.io
   * El fichero javascript del cliente (_chat-client.js_)

 * Cuerpo (**body**) la cual contiene:
   * Título del chat
   * Caja de texto para escribir el nombre de usuario
   * Caja de texto para escribir los mensajes
   * El display que se encarga de mostrar los mensajes recibidos

### Mejoras
Como mejoras se han introducido:
 1. Sonido cada vez que se recibe un mensaje
 2. Los usuarios pueden tener su propio nombre de usuario
 3. Funcionalidad de 'Usuario X está escribiendo..'

## Manual de usuario
¡Hola! Bienvenid@ al Chat :)

Para poder chatear tienes que seguir los pasos que te indico a continuación:
1. Descargarte de mi repositorio la carpeta P3 donde encontraras todos los archivos necesarios para la implementación del chat. 
> NOTA: La carpeta S8, S9 y wiki no te sirven para nada, puedes eliminarlas.

2. Antes de la puesta en marcha, introduce en la máquina de comandos la ruta donde se encuentran los archivos descargados,  instala los siguientes paquetes de node:
    * npm i websocket
    * npm i express
    * npm i socket.io
    * npm i colors

3. En ese mismo terminal, ejecutas: _node chat-server.js_
   Con eso se inicia el servidor de la aplicación chat.

   > NOTA: Yo utilizo Visual Studio Code para ejecutar todos mis proyectos, tiene terminal integrado. A continuación, te muestro una animación de como ejecutar los pasos 2 y 3.

     ![](https://github.com/narroyoc96/LTAW-Practicas/blob/main/P3/wiki/inicio.gif?raw=true)

4. Abre un navegador, yo te recomiendo Mozilla Firefox, e introduce la dirección: _localhost:9090_

5. Debería aparecerte en la pantalla, lo siguiente:

![](https://github.com/narroyoc96/LTAW-Practicas/blob/main/P3/wiki/inicio.png?raw=true)

6. Pincha en **ACCESO AL CHAT** y ya estarías dentro del chat donde podrás chatear con todos los usuarios que estén dentro del chat.

![](https://github.com/narroyoc96/LTAW-Practicas/blob/main/P3/wiki/chat.png?raw=true)

7. INFORMACIÓN ADICIONAL
   * Abre tantos navegadores como usuarios quieras que estén en el chat
   * Puedes elegir el nombre de usuario que quieras, se guarda si pulsas **ENTER**. Si no escribes ningún nombre, por defecto se asigna _Anónimo_.
   * Escribe todos los mensajes que quieras, se enviarán cuando pulses **ENTER**. Los mensajes se envían a todos los usuarios conectados en el chat. Además, suena un sonido cada vez que se envía un mensaje.
   * Puedes utilizar los recursos especiales integrados en el chat, escribiendo en la caja de mensajes:
      * /help: Mostrará una lista con todos los comandos soportados
      * /list: Devolverá el número de usuarios conectados 
      * /hello: El servidor nos devolverá el saludo 
      * /date: Nos devolverá la fecha

   * El chat también te notificará de:
      * Las nuevas conexiones de usuarios
      * Los usuarios que abandonen el chat
      * Cada vez que un usuario esté escribiendo

8. Aquí te dejo una animación para que veas como puedes chatear, no te olvides de los primeros pasos.. 

![](https://github.com/narroyoc96/LTAW-Practicas/blob/main/P3/wiki/animacion.gif?raw=true)

> Con todo esto, puedes empezar a chatear. **¡DISFRUTA!**
> IMPORTANTE: ¡No te olvides de seguirme en mis redes sociales! :)

## Autor

* [Noelia Arroyo Castaño](https://github.com/narroyoc96)

## Licencia

![](https://github.com/narroyoc96/LTAW-Practicas/raw/main/P0/Wiki/licencia.png)

_Puedes usar todo lo que necesites, siempre y cuando reconozcas la autoría.  
Si tienes alguna duda puedes consultarla aquí: [LICENCIA](https://creativecommons.org/licenses/by-sa/4.0/)_