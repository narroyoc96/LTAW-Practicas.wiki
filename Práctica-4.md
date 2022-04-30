![](https://github.com/narroyoc96/LTAW-Practicas/raw/main/P3/wiki/portada_P3.jpg)

# Índice
 * [Documentación técnica](#Documentación-técnica)
   * [Mejoras](#Mejoras)
 * [Manual de Usuario](#Manual-de-usuario)
 * [Autor](#Autor)
 * [Licencia](#Licencia)

## Documentación técnica
En esta práctica hemos realizado un Server-Chat con electron, el cual está formado por:
  * **_main.js_** --> Archivo que funciona como servidor, 
  * **_index.js_** --> Archivo que gestiona la interfaz gráfica de la aplicación
  * **_index.html_** --> Archivo que da la estructura a la interfaz gráfica
  * **_index.css_** --> Archivo que da el estilo a la interfaz gráfica
  * **_package.json_** y **_package-lock.js_** --> archivos que contienen las dependencias de la aplicación
  * La carpeta **_public_** contiene todos los archivos necesarios que pertencen al cliente

La aplicación se divide en dos procesos:
1. Proceso principal
   * **_main.js_** se encarga de arrancar la aplicación, así como de lanzar los navegadores y gestionar los procesos de renderizado.
    Partimos del servidor que creamos en la P3, el archivo **_chat-server.js_**  en el que se le añade lo siguiente:
       * Importamos las nuevas dependencias necesarias:
           * electron
           * ip 
           * process
       * Creamos una variables para la ventana principal
       * Creamos el punto de entrada donde se ejecuta la función ready cuando electron está listo
       * Creamos la ventana principal y permitimos que tenga acceso al sistema
       * Cargamos la interfaz gráfica en html (nuestro caso, archivo _index.html_)
       * Obtenemos los elementos de la interfaz
         * Versión code
         * Versión chrome
         * Versión electron
         * Arquitectura
         * Plataforma
         * Directorio
         * ip`
         * qrcode
         * Archivo _chat.html_ para mostrar la url en la interfaz

       * Enviamos toda esta información al proceso de renderizado para que lo muestre en la interfaz gráfica.
       * Recibimos los mensajes del renderizador, gracias a _electron.ipcMain.handle_
     
2. Proceso de renderizado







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