![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L01/Portada/Portada.png)

# Sesión Laboratorio 1: Práctica 1-2

* **Tiempo**: 2h
* **Fecha**: Lunes, 1 de Febrero de 2020
* **Objetivos de la sesión**: 
  * Módulo fs: acceso a ficheros
  * Aprender más sobre el módulo http  
  * Continuar con la práctica 1
  
## Contenido 

* [Actividades guiadas](#actividades-guiadas)
  * [Ejemplo 1: Lectura de un fichero de texto](#ejemplo-1-lectura-de-un-fichero-de-texto)
  * [Ejemplo 2: ¡Javascript es un lenguaje orientado a eventos!](#ejemplo-2-javascript-es-un-lenguaje-orientado-a-eventos)
  * [Ejemplo 3: Funciones como parámetros](#ejemplo-3-funciones-como-par%C3%A1metros)
  * [Ejemplo 4: Operador =>](#ejemplo-4-operador-)
  * [Ejemplo 5: Generando errores](#ejemplo-5-generando-errores)
  * [Ejemplo 6: Procesando errores](#ejemplo-6-procesando-errores)
* [Actividades guiadas: Módulo http](#actividades-guidas-m%C3%B3dulo-http)
  * [Ejemplo 7: Creando un servidor "nulo"](#ejemplo-7-creando-un-servidor-nulo)
  * [Ejemplo 8: Servidor nulo más compacto](#ejemplo-8-servidor-nulo-m%C3%A1s-compacto)
  * [Ejemplo 9: Mensaje de petición](#ejemplo-9-mensaje-de-petici%C3%B3n)
  * [Ejemplo 10: Accediendo a objetos en Javascript](#ejemplo-10-accediendo-a-objetos-en-javascript)
  * [Ejemplo 11: Accediendo a TODAS las propiedades de un objeto](#ejemplo-11-accediendo-a-todas-las-propiedades-de-un-objeto)
  * [Ejemplo 12: Accediendo a la cabecera](#ejemplo-12-accediendo-a-la-cabecera)
  * [Ejemplo 13: Accediendo al recurso solicitado (URL)](#ejemplo-13-accediendo-al-recurso-solicitado-url)
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Actividades guiadas

Actividades **guiadas** por el profesor. Haremos lo siguiente:

### Ejemplo 1: Lectura de un fichero de texto

Los **ficheros** se leen desde los programas de node.js usando el [módulo fs](https://nodejs.org/api/fs.html)

* Crea un fichero de texto: **test.txt** y guardalo
* Ejecuta este programa en node fs_test1.js. Simplemente abre el fichero e imprime en pantalla su contenido

```javascript
//-- Acceso al módulo fs, para lectura de ficheros
const fs = require('fs');

//-- Funcion llamada cuando se ha terminado de leer el fichero
function show_file(err, data) {

    //-- Mostrar el contenido del fichero
    console.log(data)
}

//-- Leer el fichero. Al terminar se invoca a la función show_file
fs.readFile('test.txt', 'utf8', show_file);
```

Esta es la **salida** del programa:

```
$ node fs_test1.js 
En un laboratorio de la URJC, de cucyo nombre no quiero acordarme...
(contenido del fichero de prueba)

$
```

El fichero se lee con la **función readFile()**. Se le pasan como argumentos el nombre del fichero a leer y opcionalmente la codificación. Para ficheros de texto usamos **UTF8**. El último parámetro es la función que se llamará una vez que se ha **terminado** de leer el fichero

**RECORDATORIO**: Javascript es un lenguaje **orientado a eventos**. El código de los programas javascript lo forman funciones de **retrollamda** (callbacks) que se invocan cuando ocurre determinado evento. En este ejemplo, el evento es el fin de la lectura del fichero, y la función de retrollamada es la que hemos llamado **show_file()**

El módulo fs invoca a esta función y le pasa dos parámetros:

* **Err**: es un objecto que tiene información sobre el error producido. Cuando es NULL significa que NO hay error
* **Data**: Los datos que se han leido del fichero. Si le hemos indicado el parámetro "UTF8", estos datos serán una cadena (string)

### Ejemplo 2: ¡Javascript es un lenguaje orientado a eventos!

No hay que perder de vista que javascript es un lenguaje **orientado a eventos**. ¿Qué ocurre si modificamos el programa anterior de la siguiente manera? ¿En qué orden aparecerán los mensajes en la consola?

```javascript
const fs = require('fs');

console.log("Este mensaje está AL COMIENZO del código")

//-- Leer el fichero. Al terminar se invoca a la función show_file
fs.readFile('test.txt', 'utf8', show_file);

//-- Funcion llamada cuando se ha terminado de leer el fichero
function show_file(err, data) {
    console.log("---> Comienzo del fichero leido")
    console.log(data)
    console.log("---> Final del fichero")
}

console.log("Este mensaje está al FINAL del código")
```

* **Ejecutar el código** y probarlo. La salida es así:

```
$ node fs_test2.js 
Este mensaje está AL COMIENZO del código
Este mensaje está al FINAL del código
---> Comienzo del fichero leido
En un laboratorio de la URJC, de cucyo nombre no quiero acordarme...
(contenido del fichero de prueba)

---> Final del fichero
$
``` 

¿¿¿COMO???. El funcionamiento cobra sentido si se tienen en cuenta los eventos. Al arrancar el programa se importa la biblioteca fs y se imprimer el primer mensaje. A continuación se invoca a la función **readFile()** para leer el fichero. Pero leer el fichero requiere algo de tiempo. El módulo fs no espera a que se lea el fichero, sino que se deja configurada la llamada a la función **show_file()**. Cuando se termine de leer el fichero se llamará a esta función.

Mientras tanto, nodejs sigue ejecutando el resto de instrucciones. La siguiente es la declaración de **show_file()**, que no se ejecuta. Y se llega a la última instrucción que imprime el mensaje de que se ha llegado al final del código. 

Por ello, los **dos primeros mensajes** que aparecen son:

```
Este mensaje está AL COMIENZO del código
Este mensaje está al FINAL del código
``` 

Cuando node llega al final del código no se detiene porque fs.readFile() se está ejecutando (está leyendo el fichero). Cuando termina, emite el **evento** de fichero leido e invoca a la función **show_file()** que muestra el último mensaje

```
---> Comienzo del fichero leido
En un laboratorio de la URJC, de cucyo nombre no quiero acordarme...
(contenido del fichero de prueba)

---> Final del fichero
```

### Ejemplo 3: Funciones como parámetros

Como la **invocación de funciones de retrollamda** cuando ocurren eventos es **parte central** de javascript, la función que **emite el evento** y la función de **retrollamada** se puede agrupan. El ejemplo anterior se puede **reescribir** así. Y es equivalente:

```javascript
const fs = require('fs');

console.log("Este mensaje está AL COMIENZO del código")

//-- Leer el fichero
fs.readFile('test.txt', 'utf8', function (err, data) {
    console.log("---> Comienzo del fichero leido")
    console.log(data)
    console.log("---> Final del fichero")
});

console.log("Este mensaje está al FINAL del código")
```

En el **tercer** parámetro de readFile() se ha incluido directamente la **función** de retrollamada completa. En javascript las funciones son objetos, y se pueden definir directamente en la zona de los prámetros. Tiene la ventaja de que **no es necesario ponerle un nombre**. La línea se lee así:

**Lanzar la lectura** del fichero test.txt y **seguir ejecutando instrucciones**. Cuando el fichero se haya leido, ejecutar las instrucciones que están entre llaves

Por supuesto la **salida** es exactamente la misma que en el ejemplo anterior

```javascript
$ node fs_test3.js 
Este mensaje está AL COMIENZO del código
Este mensaje está al FINAL del código
---> Comienzo del fichero leido
En un laboratorio de la URJC, de cucyo nombre no quiero acordarme...
(contenido del fichero de prueba)

---> Final del fichero
```

### Ejemplo 4: Operador => 

Se puede simplificar todavía un poco más usando el **operador =>**, pero **el funcionamiento es exactamente igual**. Estamo definiendo una función que será ejecutada cuando se termine de leer el fichero. El programa quedaría así (Se han quitado la impresión de los mensajes inicial y final)

```javascript
var fs = require('fs');

//-- Leer el fichero
fs.readFile('test.txt', 'utf8', (err, data) => {
    console.log("---> Comienzo del fichero leido")
    console.log(data)
    console.log("---> Final del fichero")
});
```

### Ejemplo 5: Generando errores

En los ejemplos anteriores **NO** estamos procesando **errores**. Vamos a **forzar un error** para ver qué ocurre. Intentaremos leer un fichero que NO existe: **test2.txt**

```javascript
var fs = require('fs');

//-- Leer el fichero test2.txt, que NO existe
fs.readFile('test2.txt', 'utf8', (err, data) => {
    console.log("---> Comienzo del fichero leido")
    console.log(data)
    console.log("---> Final del fichero")
});
```

Al **ejecutarlo** obtenemos esto:

```
$ node fs_test5.js 
---> Comienzo del fichero leido
undefined
---> Final del fichero
```

A diferencia de otros lenguajes, **no aparece ninguna excepción**, ni se genera ningún tipo de **error en tiempo de ejecución**. Lo que ocurre es que se invoca la función de retrollamada con el **parámetro data** sin definir (porque NO hay datos), y la información sobre el error en el **parámetro err**

Pero como nuestro programa no lo tiene en cuenta, simplemente **imprime** el contenido de **data**, que es **indefinido**.

### Ejemplo 6: Procesando errores

Es muy importante gestionar los errores. Para detectar si hay algún error al leer el fichero, hay que comprobar si el **parámetro err** está definido. En caso contrario todo habrá ido bien y los datos estarán en el parámetro data

El **objeto err** tiene la **propiedad message** que contiene la cadena con el **mensaje de error**, para tener una pista de qué es lo que lo ha originado

```javascript
const fs = require('fs');

//-- Leer el fichero
fs.readFile('test2.txt', 'utf8', (err, data) => {
    if (err) {
      console.log()
      console.log("-------> ERROR!!")
      console.log(err.message)
      console.log()
    }
    else { //-- Lectura normal, cuando no hay errores
      console.log("---> Comienzo del fichero leido")
      console.log(data)
      console.log("---> Final del fichero")
    }
});
```

Si **ejecutamos** el programa haciendo que lea un **archivo inexistente**, obtendremos lo siguiente:

```
$ node fs_test6.js 

-------> ERROR!!
ENOENT: no such file or directory, open 'test2.txt'

$
``` 

## Actividades guidas: módulo http

Actividades **guiadas** por el profesor, para entender el [Módulo http](https://nodejs.org/api/http.html) de node.js

### Ejemplo 7: Creando un servidor "nulo"

Vamos a entender mejor el funcionamiento del **módulo http**, y de los **servidores** que creamos con él. Empezaremos por un **servidor** todavía más **básico**: No responde a las peticiones, simplemente nos notifica por la consola cada vez que llega una

```javascript
const http = require('http');
const PUERTO = 8080

console.log("Arrancando servidor...")

//-- Configurar el servidor. Cada vez que llegue una peteicion se emite un
//-- evento y se invoa a la funcion server_req
server = http.createServer(server_req)

//-- Funcion de retrollamada de servicio de las peticiones
//-- No se devuelve mensaje, se indica en consola que ha llegado
//-- una peticion
function server_req(req, res) {
  console.log("---> Peticion recibida")
}

//-- Queremos que el servidor escuche peticiones en puerto 8080
server.listen(PUERTO);

console.log("Puerto: " + PUERTO)
```

* Al **ejecutarlo** obtenemos esta salida:

```
$ node http-test1.js 
Arrancando servidor...


```

y se queda **esperando** a que lleguen peticiones. Si nos conectamos a [esta URL local](http://localhost:8080) desde nuestro navegador, en la consola aparecerá el mensaje de **petición recibida**:

```
$ node http-test1.js 
Arrancando servidor...
---> Peticion recibida
---> Peticion recibida
---> Peticion recibida


```

### Ejemplo 8: Servidor "nulo" más compacto

Modificamos el ejemplo anterior para que tenga el mismo comportamiento, pero usando una **notación más compacta**: incorporamos la función de retrollama en el argumento de **createServer()**

```javascript
const http = require('http');
const PUERTO = 8080

console.log("Arrancando servidor...")

//-- Configurar el servidor. Cada vez que llegue una peteicion
//-- se notifica en la consola
server = http.createServer( (req, res) => {
  console.log("---> Peticion recibida")
});

//-- Queremos que el servidor escuche peticiones en puerto 8080
server.listen(PUERTO);

console.log("Puerto: " + PUERTO)
```

Y todavía se podría **compactar más** sabiendo que lo que devuelve la función createServer() es un servidor, al que se puede invocar directamente a su método listen()

```javascript
const http = require('http');
const PUERTO = 8080

//-- Configurar el servidor. Cada vez que llegue una peteicion
//-- se notifica en la consola
http.createServer( (req, res) => {
  console.log("---> Peticion recibida")
}).listen(PUERTO);

console.log("Arrancando servidor...")
console.log("Puerto: " + PUERTO)

```
El **funcionamiento es exactamente el mismo** que en el ejemplo anterior


### Ejemplo 9: Mensaje de petición

Cada vez que se recibe una petición, llega un [mensaje de entrada](https://nodejs.org/api/http.html#http_class_http_incomingmessage), con los datos de la petición (incoming message). Desde la página con la API del módulo http encontramos más información: [Class http_incomingmessage](https://nodejs.org/api/http.html#http_class_http_incomingmessage)

Modificamos nuestro mini-servidor para **procesar el mensaje recibido**. Simplemente vamos a algunos campos del objeto req. Por ejemplo su **cabecera**:

```javascript
const http = require('http');
const PUERTO = 8080

//-- Configurar el servidor
http.createServer( (req, res) => {
  console.log("---> Peticion recibida")
  console.log("---> Cabecera de la petición:")
  console.log(req.headers)
}).listen(PUERTO);

console.log("Servidor corriendo...")
console.log("Puerto: " + PUERTO)

```

Por cada **respuesta** que recibidos, imprimimos el atributo **headers**, que contiene información sobre la **cabecera**. Este es un ejemplo de lo recibido:

```
$ node http-test4.js
Servidor corriendo...
Puerto: 8080
---> Peticion recibida
---> Cabecera de la petición:
{
  host: 'localhost:8080',
  'user-agent': 'Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:72.0) Gecko/20100101 Firefox/72.0',
  accept: 'text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8',
  'accept-language': 'en-GB,en;q=0.5',
  'accept-encoding': 'gzip, deflate',
  connection: 'keep-alive',
  'upgrade-insecure-requests': '1'
}

```

### Ejemplo 10: Accediendo a objetos en Javascript

Los objetos en javascript se definen en el formato JSON. Un **objeto** consta de **propiedades**, que tienen un nombre y su valor. Los valores, a su vez, pueden ser objetos

Así definiriamos un **objeto** que tenga las siguientes tres propiedades: nombre, x,y:

```js
let mi_objeto = {
  nombre: "mi-elemento",
  x : 10,
  y : 20
}
```

Para **acceder** a estas propiedades se puede hacer de dos formas: Usando un **punto** tras el objeto y especificando el nombre de la propiedad, o bien metiendo el nombre de la propiedad entre **corchetes**, en formato de cadena. En este **ejemplo** se declara el objeto *mi_objeto* y se imprimen sus propiedades usando las dos formas de acceso:

```js
//-- Crear un objeto con varias propiedades
let mi_objeto = {
  nombre: "mi-elemento",
  x : 10,
  y : 20
}

//-- Acceder a las propiedades del objeto
//-- usando formas equivalentes
console.log("Nombre: " + mi_objeto.nombre)
console.log("Nombre: " + mi_objeto['nombre'])
console.log()

console.log("X: " + mi_objeto.x)
console.log("X: " + mi_objeto['x'])
console.log()

console.log("Y: " + mi_objeto.y)
console.log("Y: " + mi_objeto['y'])
```

Al ejecutar este programa obtenemos esto:

```
$ node obj-test1.js
Nombre: mi-elemento
Nombre: mi-elemento

X: 10
X: 10

Y: 20
Y: 20
```

### Ejemplo 11: Accediendo a TODAS las propiedades de un objeto

También podemos **recorrer todas las propiedades** que tiene un objeto. En este ejemplo usando el mismo objeto anterior. Mediante un **bucle **recorremos todas sus propiedades e **imprimimos** sus valores

```js
//-- Crear un objeto con varias propiedades
let mi_objeto = {
  nombre: "mi-elemento",
  x : 10,
  y : 20
}

//-- Recorrer todas las propiedades
//-- del objeto
for (prop in mi_objeto) {
  console.log("Propiedad: " + prop + " --> Valor: " + mi_objeto[prop])
}
```

Al **ejecutarlo** obtenemos lo siguiente:

```
$ node obj-test2.js 
Propiedad: nombre --> Valor: mi-elemento
Propiedad: x --> Valor: 10
Propiedad: y --> Valor: 20
```

### Ejemplo 12: Accediendo a la cabecera

Como hemos visto antes, **req.headers** es es un **objecto**. Por tanto podemos **acceder** a sus atributos para obtener información sobre la **cabecera** del **mensaje de solicitud** que se recibe del cliente

```javascript
const http = require('http');
const PUERTO = 8080

//-- Configurar el servidor
http.createServer( (req, res) => {
  console.log("---> Peticion recibida")
  console.log("---> Cabecera de la petición:")
  console.log("HOST: " + req.headers.host)
  console.log("USER AGENT: " + req.headers['user-agent'])
  console.log("ACCEPT:" + req.headers['accept-language'])
  console.log("ACCEPT-ENCODING:" + req.headers['accept-encoding'])
  console.log("CONNECTION: " + req.headers.connection)
  console.log("UPGRADE-INSECURE-REQUEST: " + req.headers['upgrade-insecure-requests'])
}).listen(PUERTO);

console.log("Servidor corriendo...")
console.log("Puerto: " + PUERTO)
```

Al **ejecutarlo** obtendremos algo como esto:

```
$ node http-test5.js 
Servidor corriendo...
Puerto: 8080
---> Peticion recibida
---> Cabecera de la petición:
HOST: localhost:8080
USER AGENT: Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:72.0) Gecko/20100101 Firefox/72.0
ACCEPT:en-GB,en;q=0.5
ACCEPT-ENCODING:gzip, deflate
CONNECTION: keep-alive
UPGRADE-INSECURE-REQUEST: 1
```

### Ejemplo 13: Accediendo al recurso solicitado (URL)

Al introducir la **URL** se está indicando **qué recurso** del servidor se quiere. Si no se indica nada, por defecto la URL recibida será "/", indicando que se quiere el **fichero raíz**. El **recurso solicitado** se encuentra dentro del **mensaje de solicitud**, en el **atributo url**:

```javascript
var http = require('http');

console.log("Arrancando servidor...")

//-- Configurar y lanzar el servidor. Por cada peticion recibida
//-- se imprime un mensaje en la consola
http.createServer((req, res) => {
  console.log("---> Peticion recibida")
  console.log("Recurso solicitado (URL): " + req.url)
}).listen(8080);
```

Lo **ejecutamos** y solicitmos diferentes **recursos**. Podemos probar con estas URLs: [Raíz](http://localhost:8080/), [Hola](http://localhost:8080/hola), [tienda/producto1.html](http://localhost:8080/tienda/producto1.html). En la **consola** aparecerá lo siguiente:

```
$ node http-test6.js 
Arrancando servidor...
---> Peticion recibida
Recurso solicitado (URL): /
---> Peticion recibida
Recurso solicitado (URL): /hola
---> Peticion recibida
Recurso solicitado (URL): /tienda/producto1.html
```

## Actividades NO guiadas

* Continúa con la creación del servidor web para tu tienda
* Para devolver el recurso solicitado tendrás que acceder al sistema de ficheros, leer los ficheros pedidos y meterlos en el mensaje de respuesta. La API sobre el mensaje de respuesta está en [este enlace](https://nodejs.org/api/http.html#http_class_http_serverresponse)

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
