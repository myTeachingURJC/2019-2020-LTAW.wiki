![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L01/Portada/Portada.png)

# Sesión Laboratorio 3: Práctica 1-3

* **Tiempo**: 2h
* **Fecha**: Lunes, 10 de Febrero de 2020
* **Objetivos de la sesión**: 
  * TODO
  
## Contenido 

* [Analizando la URL: Módulo URL](#analizando-la-url-m%C3%B3dulo-url)
* [Actividades guiadas](#actividades-guiadas)
* TODO  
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

```javascript
var http = require('http');
var url = require('url');

console.log("Arrancando servidor...")

//-- Configurar y lanzar el servidor. Por cada peticion recibida
//-- se imprime un mensaje en la consola
http.createServer((req, res) => {
  console.log("---> Peticion recibida")
  console.log("Recurso solicitado (URL): " + req.url)

  //-- Analisis de la URL recibida:
  var q = url.parse(req.url, true);

  console.log("Pathname: " +  q.pathname)
  console.log("search: " + q.search)
  console.log("Búsqueda:")
  var qdata = q.query
  console.log(qdata)

  //-- Acceso al objeto
  console.log("Artículo: " + qdata.articulo)
  console.log("Color: " + qdata.color)

}).listen(8080);
```
Si desde el navegador le pasamos la **URL** anterior:

```
http://localhost:8080/mi_tienda/listados.html?articulo=pendrive&color=blanco
```
, en la **consola del servidor** obtendremos lo siguiente:

```
node url-02.js 
Arrancando servidor...
---> Peticion recibida
Recurso solicitado (URL): /mi_tienda/listados.html?articulo=pendrive&color=blanco
Pathname: /mi_tienda/listados.html
search: ?articulo=pendrive&color=blanco
Búsqueda:
[Object: null prototype] { articulo: 'pendrive', color: 'blanco' }
Artículo: pendrive
Color: blanco
```


## Actividades guiadas

Actividades **guiadas** por el profesor. Haremos lo siguiente:

### Ejemplo 1: TODO


## Actividades NO guiadas

* TODO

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
