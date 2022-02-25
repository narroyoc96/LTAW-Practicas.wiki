
![](https://github.com/narroyoc96/LTAW-Practicas/raw/main/P1/im%C3%A1genes/portada_P1.jpg)

# Índice
 * [Documentación técnica](#Documentación-técnica)
   * [Servidor Web](#Servidor-Web)
   * [Navegador (Front-End)](#Navegador-(-Front-End-))
   * [Mejoras](#Mejoras)
 * [Manual de Usuario](#Manual-de-usuario)

## Documentación técnica
### Servidor Web (Back-end)

   El servidor web se ha implementado utilizando _nodejs_. Dicho servidor se encuentra en el archivo _tienda.js_. Además se lleva a cabo la siguiente estructura:

    * Implementación de los módulos: url, http y fs.
    * Declaración del puerto 9090 donde escucha el servidor.
    * El servidor ha sido creado con createServer en función de retro llamada.
    * Se analiza el recurso que el cliente solicita, donde se comprueba su extensión  y así poder asignarle el mime correspondiente. Además, estos datos son mostrados por pantalla.
    * Con _fs.readFile_ se lleva a cabo la lectura asíncrona de los ficheros, donde devuelve 404 Not Found si no encuentra la página o 200 OK si la recibe, para esto se utiliza _res.writeHead()_
    * Activamos el servidor con _server.listen(PUERTO)_.


### Navegador (Front-end)

### Mejoras

## Manual de usuario