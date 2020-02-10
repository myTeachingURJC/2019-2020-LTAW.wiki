![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L01/Portada/Portada.png)

# Sesión Laboratorio 3: Práctica 1-3

* **Tiempo**: 2h
* **Fecha**: Lunes, 10 de Febrero de 2020
* **Objetivos de la sesión**: 
  * Aprender a usar el módulo URL
  * Practicar con la generación de respuestas
  * Comprobando el funcionamiento con página de test
  * El servidor debería terminarse durante esta semana
  
## Contenido 

* [Analizando la URL: Módulo URL](#analizando-la-url-m%C3%B3dulo-url)
* [Haciendo peticiones desde línea de comandos con curl](#haciendo-peticiones-desde-l%C3%ADnea-de-comandos-con-curl)  
* [Generando el mensaje de respuesta](#generando-el-mensaje-de-respuesta)
* [Tipos Mime](#tipos-mimes)
* [Probando tu servidor](#probando-tu-servidor)
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Analizando la URL: Módulo URL

Partimos del ejemplo que vimos en la sesión pasada. Cuando nuestro servidor recibe una **petición**, se nos pasa la **URL solicitada**

```js
const http = require('http');
const PUERTO = 8080

//-- Configurar el servidor
http.createServer( (req, res) => {
  console.log("---> Peticion recibida")
  console.log("Recurso solicitado (URL): " + req.url)
}).listen(PUERTO);

console.log("Servidor corriendo...")
console.log("Puerto: " + PUERTO)
```
Lo ejecutamos. Si en el navegador ponemos la **URL**:  http://localhost:8080/test1.html, lo que recibimos es lo siguiente

```
$ node url-01.js 
Arrancando servidor...
---> Peticion recibida
Recurso solicitado (URL): /test1.html
```

El **módulo URL** de node nos permite hacer un análisis de todo lo recibido en la **URL**. En el caso más genérico, una URL sería así:

![](https://github.com/myTeachingURJC/2018-19-LTAW/raw/master/wiki/L03-Practica-1/url-01.png)

Consta de tres partes:

* El host
* La ruta y nombre del recurso
* La búsqueda. Es un conjunto de pares "etiqueta=valor" separados por el carácter &

El **módulo URL** nos permite analizar cualquier URL y obtener los **campos por separado**

```js
const http = require('http');
const url = require('url');
const PUERTO = 8080

//-- Configurar el servidor
http.createServer( (req, res) => {
  console.log("---> Peticion recibida")
  console.log("Recurso solicitado (URL): " + req.url)

  //-- Analisis de la URL recibida:
  let q = url.parse(req.url, true);

  console.log("Pathname: " +  q.pathname)
  console.log("search: " + q.search)
  console.log("Búsqueda:")
  let qdata = q.query
  console.log(qdata)

  //-- Acceso al objeto
  console.log("Artículo: " + qdata.articulo)
  console.log("Color: " + qdata.color)

}).listen(PUERTO);

console.log("Servidor corriendo...")
console.log("Puerto: " + PUERTO)

```
Si desde el navegador le pasamos la **URL** anterior:

```
http://localhost:8080/mi_tienda/listados.html?articulo=pendrive&color=blanco
```
en la **consola del servidor** obtendremos lo siguiente:

```
$ node url-02.js Servidor corriendo...
Puerto: 8080
---> Peticion recibida
Recurso solicitado (URL): /mi_tienda/listados.html?articulo=pendrive&color=blanco
Pathname: /mi_tienda/listados.html
search: ?articulo=pendrive&color=blanco
Búsqueda:
[Object: null prototype] { articulo: 'pendrive', color: 'blanco' }
Artículo: pendrive
Color: blanco
```
## Haciendo peticiones desde línea de comandos con curl

Las peticiones las estamos haciendo con el navegador, pero se pueden hacer directamente desde la línea de comandos usando la herramienta **curl**. En la [web de Julia Evans](https://jvns.ca/blog/2019/08/27/curl-exercises/) se pueden encontrar ejemplos muy sencillos del uso de curl

![](https://jvns.ca/images/curl.jpeg)

En el ejemplo del apartado anterior, si queremos hacer una **petición** del recurso **hola**, simplemente escribimos esto en la **línea de comandos**:

```
$ curl localhost:8080/hola
```

En el **servidor** veremos la solicitud. Como el servidor no nos da ninguan respuesta, terminamos curl pulsando  **Control-C**

```
---> Peticion recibida
Recurso solicitado (URL): /hola
Pathname: /hola
search: null
Búsqueda:
[Object: null prototype] {}
Artículo: undefined
Color: undefined
```

Podemos solicitar una URL con varios elementos unidos por el operador &. En ese caso lo ponemos entre comillas:

```
$ curl "localhost:8080/busqueda?articulo=pen&color=rojo"
```
En el servidor veremos esto:

```
---> Peticion recibida
Recurso solicitado (URL): /busqueda?articulo=pen&color=rojo
Pathname: /busqueda
search: ?articulo=pen&color=rojo
Búsqueda:
[Object: null prototype] { articulo: 'pen', color: 'rojo' }
Artículo: pen
Color: rojo
```

## Generando el mensaje de respuesta

Cuando se recibe una **petición** a nuestro servidor web, nuestra función de **retrollamada** recibe **dos objetos**: uno contiene información sobre la **solicitud**. El otro es **mensaje de respuesta**, que tendremos que rellenar, siguiendo el **protocolo HTTP**

Las respuestas HTTP tiene dos partes: **cabecera** y **cuerpo**. Dentro de la cabecera hay que indicar **el tipo de contenido** que se devuelve. Esta descripción está estandarizada: [Tipos mime](https://developer.mozilla.org/es/docs/Web/HTTP/Basics_of_HTTP/MIME_types)

Este es un ejemplo que devuelve contenido HTML generado al vuelo:

```js
const http = require('http');
const url = require('url');
const fs = require('fs');
const PUERTO = 8080

//-- Configurar el servidor
http.createServer( (req, res) => {
  console.log("---> Peticion recibida")
  console.log("Recurso solicitado (URL): " + req.url)
  var q = url.parse(req.url, true);
  console.log("URL parseada: ")
  console.log("Host: " + q.host)
  console.log("pathname:" + q.pathname)

  //_- Crear el mensaje de respuesta. Primero la cabecera
  //-- El código 200 se usa para indicar que todo está ok
  //-- En el campo Content-Type tenemos que introducir el tipo MIME
  //-- de lo que devolvemos
  let mime = "text/html"
  res.writeHead(200, {'Content-Type': mime});

  //-- Ahora escribimos el cuerpo: los datos a enviar, en html
  //-- En este ejemplo se envia directamente el HTML
  let msg = `
   <!DOCTYPE html>
  <html lang="es" dir="ltr">
    <head>
      <meta charset="utf-8">
      <title>Mi tienda</title>
    </head>
    <body>
      <p> ¡BIENVENIDO A MI TIENDA! </p>
    </body>
  </html>
  `
  //-- Meter el mensaje en la respuesta
  res.write(msg);

  //-- Ahora terminamos la respuesta, invocando el método end
  res.end();

}).listen(PUERTO);
console.log("Servidor corriendo...")
console.log("Puerto: " + PUERTO)
```

**Lanzamos** el servidor y nos conectamos desde el **navegador** a la URL: **localhost:8080/test**. En el navegador vemos la **respuesta**:

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L03/test-01.png)

En el servidor veremos las **peticiones** del cliente:

```
$ node resp-01.js 
Servidor corriendo...
Puerto: 8080
---> Peticion recibida
Recurso solicitado (URL): /test
URL parseada: 
Host: null
pathname:/test
```
## Tipos mimes

En general, tu servidor deberá devolver **3 tipos de ficheros**, que se corresponden con los siguientes tipos mime:

* **Páginas HTML**: "text/html"
* **Páginas de estilo: CSS**: "text/css"
* **Imágenes**: "image/png", "image/jpg"

Deberás deducir el **tipo de fichero** que te piden (puedes por ejemplo acceder a la extensión del fichero pedido) y generar la cabecera correspondiente con el [tipo mime](https://developer.mozilla.org/es/docs/Web/HTTP/Basics_of_HTTP/MIME_types) adecuado

Vamos a **modificar** el ejemplo anterior, pero **cambiando el tipo mime**. En vez de decirle que es un documento HTML (text/html) vamos a decir que es un **texto plano**: text/plain


```js
...
  let mime = "text/plain"
  res.writeHead(200, {'Content-Type': mime});
...
```
Ahora en el navegdor **NO aparece** la página web renderizada, sino que se muestra como **texto**:

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L03/test-02.png)

Y si lo cambiamos por un **tipo mime desconocido**, el navegador no lo sabe interpretar y nos da la opción de **descargar** el documento

```
...
  let mime = "text/hola"
  res.writeHead(200, {'Content-Type': mime});
...
```

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L03/test-03.png)

## Probando tu servidor

Tu servidor debe ser capaz de servir **HTML**, **CSS** e **imágenes**. Lo puedes probar como se indica a continuación:

* Descárgate el fichero [server-template.zip](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L03/download/server-template.zip)
* Descomprímelo en 2019-2020-LTAW/P1/test

Contiene un **sevidor incompleto**, un fichero **índice** en html, una **hoja de estilo**, otro **fichero html** y **dos imágenes**. Si tu servidor es capaz de servir imágenes, ficheros html y hojas de estilo, desde el navegador deberías ver esto:

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L03/test-04.gif)

El **servidor plantilla** sólo devuelve el fichero **index.html**, y muestra el recurso solicitado:

```js
const http = require('http');
const url = require('url');
const fs = require('fs');
const PUERTO = 8080

//-- Configurar y lanzar el servidor. Por cada peticion recibida
//-- se imprime un mensaje en la consola
http.createServer((req, res) => {
  console.log("----------> Peticion recibida")
  let q = url.parse(req.url, true);
  console.log("Recurso:" + q.pathname)


  let filename = ""

  //-- Obtener fichero a devolver
  if (q.pathname == "/")
    filename += "index.html"

  //-- Leer fichero
  fs.readFile(filename, function(err, data) {

    //-- Fichero no encontrado. Devolver mensaje de error
    if (err) {
      res.writeHead(404, {'Content-Type': 'text/html'});
      return res.end("404 Not Found");
    }

    //-- Tipo mime por defecto: html
    let mime = "text/html"

    //-- Generar el mensaje de respuesta
    res.writeHead(200, {'Content-Type': mime});
    res.write(data);
    res.end();
  });

}).listen(PUERTO);

console.log("Servidor corriendo...")
console.log("Puerto: " + PUERTO)
```

El **HTML** de prueba (index.html) es este:

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>Mi tienda</title>
    <link rel="stylesheet" href="/css/micss.css">
  </head>
  <body>
    <img src="logo_node.png" alt="logo de node.js">
    <p>Esto es una prueba....</p>
    <a href="test1.html">Artículo 1</a>
  </body>
</html>
```

El navegador, al procesarlo, realizará una **petición al servidor** de la **hoja de estilo**. La que se usa es esta:

```css
body {
  background-color: lightblue;
}

p {
  color: green;
}

```

Al **lanzar este servidor** y conectarse con el navegador, vemos la **página principal incompleta**: tiene ni imágenes ni colores, ya que el servidor no ha atendido a ninguna de estas peticiones

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L03/test-05.png)

En la consola vemos las **3 peticiones**:

```
$ node server-image.js 
Servidor corriendo...
Puerto: 8080
----------> Peticion recibida
Recurso:/
----------> Peticion recibida
Recurso:/css/micss.css
----------> Peticion recibida
Recurso:/logo_node.png
```


Conéctate desde un navegador en **otro ordenador** del laboratorio. Debería funcionar igual

## Actividades NO guiadas

* Ya tienes todos los ingredientes para **terminar** tu práctica del servidor de la tienda
* La **prueba definitiva**, para saber que está funcionando correctamente es **acceder a la página de test** indicada en el apartado anterior, pero **desde otro ordenador**. De esta manera comprobarás si las imágenes y todos los documentos se envían correctamente (en local podría no funcionar, pero si las imágenes están cacheadas el navegador las muestra)

# Autores

* [Jose María Cañas](https://gsyc.urjc.es/jmplaza/)
* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/logos-urjc-gsyc-peloto-jderobot.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Tutoriales de node en el w3school](https://www.w3schools.com/nodejs/nodejs_get_started.asp)
* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)
