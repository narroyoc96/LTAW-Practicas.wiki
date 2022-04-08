
![](https://github.com/narroyoc96/LTAW-Practicas/raw/main/P2/wiki/im%C3%A1genes/portada_P2.jpg)

# Índice
 * [Documentación técnica](#Documentación-técnica)
   * [Servidor Web](#Servidor-Web)
   * [Navegador (Front-End)](#Navegador)
   * [Mejoras](#Mejora)
 * [Manual de Usuario](#Manual-de-usuario)
 * [Autor](#Autor)
 * [Licencia](#Licencia)

## Documentación técnica
### Servidor Web
El servidor web se ha implementado utilizando _nodejs_. Dicho servidor se encuentra en el archivo _tienda.js_. Además se lleva a cabo la siguiente 
estructura:

 * Implementación de los módulos: http y fs.
 * Declaración del puerto 9090 donde escucha el servidor.
 * Declaración de las constantes de la página principal, página de error, formularios para login, pedido y cesta. También se declaran bases de datos de json.
 * Declaración de funciones donde se crean las cookies, tanto del usuario, del cesta y del total de productos añadidos a la cesta.
 * A través de un switch case se procesa la petición del recurso solicitado por el usuario. 
 * Activamos el servidor con _server.listen(PUERTO)_.
  
### Navegador
El front-end de la tienda, es una tienda de ropa, formado por una página principal _tienda.html_, la cual tiene su propio archivo css para así definir el estilo de la misma (_tienda.css_). Dentro de esta página principal hay cuatro productos, donde cada uno tiene su propio fichero html y un css común para todos (_articulos.css_). Además, en dicha página principal tenemos la opción de registrarnos y de buscar el articulo que busquemos. Aunque, solo puedes comprar si previamente se está registrado, es decir, la opción del carrito no aparecerá hasta que no se esté registrado. Además, tiene botones adicionales como el de inicio, sobre nosotros, servicios, contacto y aviso legal. Dichos botones tiene cada uno su propio fichero html y un fichero css en común (_estilo.css_). También hay un fichero para la página de error, tanto en html como css específico.

### Mejoras
  * Registro con usuario y contraseña
  * Tras realizar una compra se actualiza el control de stock de los productos

## Manual de usuario
Hola!! Bienvenido a mi tienda de ropa online. Estos son los pasos que tienes que seguir para poder verla:

1. Instalar nodejs en tu ordenador
2. Descargarte la carpeta P2 de este mismo repositorio (las carpetas S4, S5, S6 y wiki no te sirven para nada) para tener todos los archivos.
3. Abrir el terminal, donde tendrás que escribir: node tienda.js
> Te saldrá este mensaje: _Servidor de la tienda escuchando en puerto: 9090_
4. Abrir cualquier navegador, yo te recomiendo Mozilla Firefox, y escribir: localhost:9090
5. ¡Ya estás dentro de mi tienda online! Ahora tan solo debes navegar por las distintas funcionalidades que tiene.

Dichas funcionalidades son:
   * Hay cuatro productos a elegir:
     * Camisetas
     * Pantalones
     * Vestidos
     * Bolsos
   * Eliges un articulo, y automáticamente pasas a la página que contiene esos artículos que buscas.
   * En cada una de las páginas tienes acceso a:
     1. Volver a la página principal, pulsando en el botón Inicio de la barra de arriba.
     2. Saber sobre nosotros, el servicio que ofrecemos, nuestro contacto e información sobre aviso legal.
     3. Puedes navegar para ver los diferentes artículos de cada tipo,  si pinchas en el botón de cesta, automáticamente se te añadirá dicho artículo a la cesta.
6. Debes saber que para poder comprar en mi tienda de ropa online primero debes estar registrado. Si no te registras no te aparecerá el botón de carrito y por lo tanto no podrás finalizar el pedido.
> Actualmente en la tienda online sólo estan registrados dos usuarios, los cuales son root y narroyoc. Donde sus contraseñas son el mismo nombre de usuario respectivamente.

## Autor

* [Noelia Arroyo Castaño](https://github.com/narroyoc96)

## Licencia

![](https://github.com/narroyoc96/LTAW-Practicas/raw/main/P0/Wiki/licencia.png)

_Puedes usar todo lo que necesites, siempre y cuando reconozcas la autoría.  
Si tienes alguna duda puedes consultarla aquí: [LICENCIA](https://creativecommons.org/licenses/by-sa/4.0/)_
