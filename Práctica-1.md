
![](https://github.com/narroyoc96/LTAW-Practicas/raw/main/P1/wiki/im%C3%A1genes/portada_P1.jpg)

# Índice
 * [Documentación técnica](#Documentación-técnica)
   * [Servidor Web](#Servidor-Web)
   * [Navegador (Front-End)](#Navegador)
 * [Manual de Usuario](#Manual-de-usuario)
 * [Autor](#Autor)
 * [Licencia](#Licencia)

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
También hay un fichero para la página de error, tanto en html como css específico.

## Manual de usuario
Hola!! Bienvenido a mi tienda de ropa online. Estos son los pasos que tienes que seguir para poder verla:

1. Instalar nodejs en tu ordenador
2. Descargarte la carpeta P1 de este mismo repositorio (las carpetas S3 y wiki no te sirven para nada) para tener todos los archivos.
3. Abrir el terminal, donde tendrás que escribir: node tienda.js (Tal y como se muestra en la animación)
> Te saldrá este mensaje: _Servidor de la tienda escuchando en puerto: 9090_

         ![](https://github.com/narroyoc96/LTAW-Practicas/blob/main/P1/wiki/animacion2.gif?raw=true)


4. Abrir cualquier navegador, yo te recomiendo Mozilla Firefox, y escribir: localhost:9090
5. ¡Ya estás dentro de mi tienda online! Ahora tan solo debes navegar por las distintas funcionalidades que tiene. Dichas funcionalidades son:
   * Hay cuatro productos a elegir:
     * Camisetas
     * Pantalones
     * Vestidos
     * Bolsos
   * Eliges un articulo, y automáticamente pasas a la página que contiene esos artículos que buscas.
   * En cada una de las páginas tienes acceso a:
      * Volver a la página principal, pulsando en el botón Inicio de la barra de arriba o pulsando sobre la imagen de la cabecera.
      * Saber sobre nosotros, el servicio que ofrecemos, nuestro contacto e información sobre aviso legal.
      * Puedes navegar para ver los diferentes artículos de cada tipo, **PERO** si pinchas en el botón de compra, te aparecerá una página de error.
         > Actualmente estamos teniendo un problema con la opción de compra, si quiere algún producto, tan solo debe ponerse en contacto a través de las redes sociales.
      * En la siguiente animación puedes ver el funcionamiento de la tienda:
       ![](https://github.com/narroyoc96/LTAW-Practicas/blob/main/P1/wiki/animacion.gif?raw=true)
## Autor

* [Noelia Arroyo Castaño](https://github.com/narroyoc96)

## Licencia

![](https://github.com/narroyoc96/LTAW-Practicas/raw/main/P0/Wiki/licencia.png)

_Puedes usar todo lo que necesites, siempre y cuando reconozcas la autoría.  
Si tienes alguna duda puedes consultarla aquí: [LICENCIA](https://creativecommons.org/licenses/by-sa/4.0/)_
