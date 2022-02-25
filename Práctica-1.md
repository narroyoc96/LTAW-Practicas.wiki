
![](https://github.com/narroyoc96/LTAW-Practicas/raw/main/P1/im%C3%A1genes/portada_P1.jpg)

# Índice
 * [Documentación técnica](#Documentación-técnica)
   * [Servidor Web](#Servidor-Web)
   * [Navegador (Front-End)](#Navegador)
   * [Mejoras](#Mejoras)
 * [Manual de Usuario](#Manual-de-usuario)

## Documentación técnica
### Servidor Web

   El servidor web se ha implementado utilizando _nodejs_. Dicho servidor se encuentra en el archivo _tienda.js_. Además se lleva a cabo la siguiente estructura:

 * Implementación de los módulos: url, http y fs.
 * Declaración del puerto 9090 donde escucha el servidor.
 * El servidor ha sido creado con createServer en función de retro llamada.
 * Se analiza el recurso que el cliente solicita, donde se comprueba su extensión  y así poder asignarle el mime correspondiente. Además, estos datos son mostrados por pantalla.
 * Con _fs.readFile_ se lleva a cabo la lectura asíncrona de los ficheros, donde devuelve 404 Not Found si no encuentra la página o 200 OK si la recibe, para esto se utiliza _res.writeHead()_
 * Activamos el servidor con _server.listen(PUERTO)_.


### Navegador
El front-end de la tienda, es una tienda de ropa, formado por una página principal _tienda.html_, la cual tiene su propio archivo css para así definir el estilo de la misma (_tienda.css_). Dentro de esta página principal hay cuatro productos, donde cada uno tiene su propio fichero html y un css común para todos (_articulos.css_). Además, tiene botones adicionales como el de inicio, sobre nosotros, servicios, contacto y aviso legal. Dichos botones tiene cada uno su propio fichero html y un fichero css en común (_estilo.css_).

### Mejoras

## Manual de usuario