![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L09/Portada/Portada.png)

# Sesión Laboratorio 9: Práctica 4-1

* **Tiempo**: 2h
* **Fecha**: Lunes, 23 de Marzo de 2020
* **Objetivos de la sesión**: 
  * Explicar el enunciado de la práctica 4 
  * Utilizar express
  * Aprender a enviar mensajes entre cliente y servidor usando socket.io

## Contenido 

* [Enunciado práctica 4](#enunciado-pr%C3%A1ctica-4)  
* [Aplicaciones web con Express](#aplicaciones-web-con-express) 
  * [Instalando Express](#instalando-express)  
  * [Ejemplo 1: Mensaje de Bienvenida](#ejemplo-1-mensaje-de-bienvenida)  
  * [Accediendo desde el móvil o la tablet](#accediendo-desde-el-m%C3%B3vil-o-la-tablet)  
  * [Ejemplo 2: Accediendo a otro punto de entrada](#ejemplo-2-a%C3%B1adiendo-otro-punto-de-entrada)  
  * [Ejemplo 3: Plantilla de prueba para el chat](#ejemplo-3-plantilla-de-prueba-para-el-chat)  
* [Socket io](#socketio)  
  * [Instalación](#instalaci%C3%B3n)  
  * [Puesta en marcha](#puesta-en-marcha)  
  * [Abriendo la conexión](#abriendo-la-conexi%C3%B3n)  
  * [Detectando la conexión de un nuevo usuario](#detectando-la-conexi%C3%B3n-de-un-nuevo-usuario)  
  * [Detectando la desconexión de un usuario](#detectando-la-desconexi%C3%B3n-de-un-usuario)  
* [Comunicación entre un cliente y el servidor](#comunicaci%C3%B3n-entre-un-cliente-y-el-servidor)  
  * [Mensaje de bienvenida al Chat](#mensaje-de-bienvenida-al-chat)  
  * [Mostrando los mensajes en el cliente](#mostrando-los-mensajes-en-el-cliente)  
  * [Mensaje del cliente al servidor](#mensaje-del-cliente-al-servidor)  
* [Envío desde el servidor a todos los clientes](#env%C3%ADo-desde-el-servidor-a-todos-los-clientes)  
* TODO
* [Actividades NO guiadas](#actividades-no-guiadas)
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Enunciado Práctica 4
Hacer un **chat** en el que múltiples usuarios puedan hablar entre sí. Primero hay que lanzar el servidor (hecho con node) al que se conectarán los **usuarios**. Cada vez que un usuario se conecte el servidor le enviará un **mensaje de Bienvenida**, y anunciará al resto de participantes que se ha conectado alguien nuevo

La conexión al servidor será a través del **navegador**. Una vez conectado el servidor devuelve la página html y los ficheros javascript y de estilo necesarios

El servidor, además, responderá a estos **comandos**:

* **/help**: Mostrará una lista con todos los comandos soportados
* **/list**: Devolverá el número de usuarios conectados
* **/hello**: El servidor nos devolverá el saludo
* **/date**: Nos devolverá la fecha

Cuando el servidor detecta que llega un **mensaje** que empieza por el carácter '/', lo interpretará como un **comando** y lo procesará (pero no lo enviará al resto de usuarios del chat). El resto de mensjaes que no sean comandos sí los re-enviará a los participantes del chat

## Aplicaciones web con Express

Los **servidores** que hemos implementando hasta ahora en nodejs, estaban hechos usando el **módulo http**. Lo hemos hecho así para conocer los **detalles** de cómo funciona internamente el servidor. Sin embargo para hacer **aplicaciones web** se utilizan paquetes que nos den ya una determinada **infraestructura**, para hacer que el desarrollo sea **más rápido**

Una de esas infraestructuras ya la hemos visto: Django, para el lenguaje **Python**. Ahora veremos [Express](https://expressjs.com/es/), para **nodejs**

### Instalando Express

Dentro de la **carpeta P4** de nuestro **directorio de trabajo** en Github, creamos el **directorio L9** (porque esta es la sesión 9) y ahí instalaremos express

Dentro de la carpeta P4 coloca este archivo: [.gitignore](https://github.com/Obijuan/2019-2020-LTAW-Practicas/raw/master/P4/.gitignore). Es para evitar que las carpetas con el nombre **node_modules** se suban al github, ya que contienen las bibliotecas usadas en nodo

Entra en el directorio y **ejecuta**:

```
npm install express
```

Te saldrá una pantalla parecida a esta, con algunos **warnings**. Ignóralos, no hay problema

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L09/express-01.png)

### Ejemplo 1: Mensaje de bienvenida

Como primer ejemplo haremos una **aplicación web** que nos enviará un **mensaje de bienvenida** cuando nos conectamos a su **página principal**

* Fichero **test-express-01.js**

```js
//-- Cargar las dependencias
//-- Modulo express
const express = require('express')

//-- Crear una nueva aplciacion web
const app = express()

//-- Crear un servidor. Los mensajes recibidos
//-- los gestiona la app
const http = require('http').Server(app);

//-- Puerto donde lanzar el servidor
const PORT = 8080

//-- Punto de entrada pricipal de mi aplicación WEB
app.get('/', (req, res) => {
  res.send('Bienvenido a mi aplicación WEB!')
})

//-- Lanzar servidor
http.listen(PORT, function(){
  console.log('Servidor lanzado en puerto ' + PORT);
});
```

**Arrancamos** el servidor con:

```
node test-express-01.j
```

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L09/express-02.png)

Desde el navegador nos conectamos a la URL: [http://localhost:8080](http://localhost:8080). Y ahí veremos nuestro mensaje de bienvenida

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L09/express-03.png)

**¡Es extremadamente fácil hacer aplicaciones web con Express!**

La parte que implementa la **aplicación web** es esta:

```js
//-- Punto de entrada pricipal de mi aplicación WEB
app.get('/', (req, res) => {
  res.send('Bienvenido a mi aplicación WEB!')
})
```
Al recibir el un mensaje de solicitud de acceso a la prágina principal ("/"), se envía el mensaje de bienvenida

### Accediendo desde el móvil o la tablet

Como esto es una **aplicación Web**, se puede acceder desde cualquier otro **cliente** de la red, como por ejemplo un **móvil** o una **tablet**. Si estamos en casa, conectados a nuestra **wifi doméstica**, arrancamos el servidor en nuestro ordenador y nos conectamos desde el navegador de otro dispositivo poniendo en la URL la **dirección IP** de nuestra máquina y el puerto al que nos vamos a conectar (8080 en este ejemplo)

En el ordenador donde estoy haciendo las pruebas, mi **IP** es: **192.168.1.45** (En los sistemas linux la puedes obtener ejecutando el comando ifconfig). Desde el navegador del teléfono móvil me conecto a: [192.168.1.45:8080](http://192.168.1.45:8080) y ahí puedo ver el **mensaje de bienvenida**:

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L09/express-04.jpg)

### Ejemplo 2: Añadiendo otro punto de entrada

Añadir un nuevo **punto de entrada** es tan fácil como invocar la función **app.get()** pasándole como argumento el nombre del recurso. En este código hemos añadido el recurso **/woala**

```js
//-- Cargar las dependencias
//-- Modulo express
const express = require('express')

//-- Crear una nueva aplciacion web
const app = express()

//-- Crear un servidor. Los mensajes recibidos
//-- los gestiona la app
const http = require('http').Server(app);

//-- Puerto donde lanzar el servidor
const PORT = 8080

//-- Lanzar servidor
http.listen(PORT, function(){
  console.log('Servidor lanzado en puerto ' + PORT);
});

//-------- PUNTOS DE ENTRADA DE LA APLICACION WEB
//-- Página principal
app.get('/', (req, res) => {
  res.send('Bienvenido a mi aplicación WEB!');
  console.log("Acceso a /");
});

//-- Otra vista
app.get('/woala', (req, res) => {
  res.send('WOALA! Chuck Norris approved!! :-)');
  console.log("Acceso a /woala");
});
```

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L09/express-05.png)

Lo **ejecutamos** de nuevo y desde el navegador nos conectamos **localhost:8080/woala**

Así de fácil es añadir nuevos puntos de entrada

### Ejemplo 3: Plantilla de prueba para el chat

Para trabajar en nuestro **chat** partiremos de esta **plantilla**. Será nuestra **página principal**

* Fichero **index.html**:

```html
<!DOCTYPE html>
<html lang="en" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>MI CHAT</title>
  </head>
  <body">
    <p>Plantilla para mi chat....</p>
    <input id="msg" autocomplete="off"/>
    <button type="button" id="send">SEND</button>
    <p id="display"></p>
  </body>
</html>
```

Desde **express** podemos devolver ficheros usando el método **res.sendfile()**. Es necesario pasar el **path absoluto** del fichero como argumento. Se obtiene fácilmente usando la **variable __dirname** de node, que contiene el **path del directorio actual**. A ese path le añadimos el fichero **index.html** para obtener su path completo. Y luego llamamos a res.sendFile()

La **vista principal** nos queda así:

```js
//-- Página principal
app.get('/', (req, res) => {
  let fich = __dirname + '/index.html';
  res.sendFile(fich);
  console.log("Acceso a " + fich);
});
```

El fichero completo es este

* Fichero **test-express-03.js**:

```js
//-- Cargar las dependencias
//-- Modulo express
const express = require('express')

//-- Crear una nueva aplciacion web
const app = express()

//-- Crear un servidor. Los mensajes recibidos
//-- los gestiona la app
const http = require('http').Server(app);

//-- Puerto donde lanzar el servidor
const PORT = 8080

//-- Lanzar servidor
http.listen(PORT, function(){
  console.log('Servidor lanzado en puerto ' + PORT);
});

//-------- PUNTOS DE ENTRADA DE LA APLICACION WEB
//-- Página principal
app.get('/', (req, res) => {
  let fich = __dirname + '/index.html';
  res.sendFile(fich);
  console.log("Acceso a " + fich);
});

//-- Otra vista
app.get('/woala', (req, res) => {
  res.send('WOALA! Chuck Norris approved!! :-)');
  console.log("Acceso a /woala");
});
```

**Ejecutamos** el servidor y en el **navegador** veremos nuestra **página html**:

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L09/express-06.png)

¡Listos para hacer nuestro chat!

## Socket.io

Los [websockets](https://es.wikipedia.org/wiki/WebSocket) nos permite que haya una **comunicación bidireccional** entre **clientes** y **servidores** a través de **HTTP**. Gracias a bibliotecas como [Socket.io](https://socket.io/) es muy sencilla su implementación

### Instalación

La instalación es muy fácil. Sólo hay ejecutar el siguiente **comando**:

```
npm install socket.io
```

Al igual que con la instalación de Express, salen **warnings**, pero los ignoramos

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L09/socketio-01.png)

### Puesta en marcha

En el **cliente** se ejecuta el **programa javascript** que se **comunica** con el servidor, mediante los **websockets**. Empezaremos con un primer javascript que **sólo** escribe un **mensaje en la consola**. La idea es asegurarnos que el **servidor** envía este javascript al navegador, y que nuestro **cliente** arranca correctamente

* Fichero **chat-1-client.js**:

```js
console.log("Ejecutando cliente JS...");
```

* Fichero **chat-1.html**:

```html
<!DOCTYPE html>
<html lang="en" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>CHAT 1</title>
    <script src="/socket.io/socket.io.js"></script>
    <script src="chat-1-client.js" defer></script>
  </head>
  <body>
    <p>Plantilla para mi chat....</p>
    <input id="msg" autocomplete="off" />
    <button type="button" id="send">SEND</button>
    <p id="display"></p>
  </body>
</html>
```

En el **servidor** añadirmos esta línea para servir los **ficheros estáticos**, entre ellos el cliente javascript:

```js
//-- El resto de peticiones se interpretan como
//-- ficheros estáticos
app.use('/', express.static(__dirname +'/'));
```

* Fichero **chat-1-server.js**:

```js
//-- Cargar las dependencias
//-- Modulo express
const express = require('express')

//-- Crear una nueva aplciacion web
const app = express()

//-- Crear un servidor. Los mensajes recibidos
//-- los gestiona la app
const http = require('http').Server(app);

//-- Biblioteca socket.io en el lado del servidor
const io = require('socket.io')(http);

//-- Puerto donde lanzar el servidor
const PORT = 8080

//-- Lanzar servidor
http.listen(PORT, function(){
  console.log('Servidor lanzado en puerto ' + PORT);
});

//-------- PUNTOS DE ENTRADA DE LA APLICACION WEB
//-- Página principal
app.get('/', (req, res) => {
  let path = __dirname + '/chat-1.html';
  res.sendFile(path);
  console.log("Acceso a " + path);
});

//-- Otra vista de prueba
app.get('/woala', (req, res) => {
  res.send('WOALA! Chuck Norris approved!! :-)');
  console.log("Acceso a /woala");
});

//-- El resto de peticiones se interpretan como
//-- ficheros estáticos
app.use('/', express.static(__dirname +'/'));
```
Vamos a aprovechar para poner el [favicon.ico](https://es.wikipedia.org/wiki/Favicon) de nuestro chat. Bajar el fichero y grabarlo en el mismo directorio donde el servidor, en la carpeta P4/L9

**Lanzamos** el servidor, nos conectamos a [localhost:8080](http://localhost:8080) y abrimos la **consola** del navegador

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L09/socketio-03.png)

Vemos que nuestro **programa javascript** se ha ejecutado en el navegador y que también ha recibido el icono **favicon.ico**. Lo podemos ver en la pestaña del Chat

Si nos vamos a la pestaña de **Network**, podemos ver todas las **peticiones** que ha realizado el **navegador**
![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L09/socketio-02.png)

En total han sido **4**: la página principal, la biblioteca de los websockets, el cliente javascript y el favicon

### Abriendo la conexión

Lo primero que se hace es abrir una **conexión websocket** entre el **cliente** y el **servidor**. Esto lo hace **automáticamente** la biblioteca socket.io

En nuestro **cliente javascript** sólo hay que **crear el socket** llamando a la **función io()**

* Fichero **chat-2-client.js**

```js
console.log("Ejecutando cliente JS...");

//-- Crear un websocket. Se establece la conexión con el servidor
const socket = io();
```

En el **fichero HTML** simplemente indicamos que cargue el nuevo cliente **chat-2-client.js**. El resto lo dejamos igual

* Fichero **chat-2.html**

```html
<!DOCTYPE html>
<html lang="en" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>CHAT 2</title>
    <script src="/socket.io/socket.io.js"></script>
    <script src="chat-2-client.js" defer></script>
  </head>
  <body>
    <p>Plantilla para mi chat....</p>
    <input id="msg" autocomplete="off" />
    <button type="button" id="send">SEND</button>
    <p id="display"></p>
  </body>
</html>
```

Y en el **servidor** hacemos que sirva el nuevo html: **chat-2.html** al acceder a la página principal. El resto también lo dejamos igual

* Fichero **chat-2-server.js**

```js
//-- Cargar las dependencias
//-- Modulo express
const express = require('express')

//-- Crear una nueva aplciacion web
const app = express()

//-- Crear un servidor. Los mensajes recibidos
//-- los gestiona la app
const http = require('http').Server(app);

//-- Biblioteca socket.io en el lado del servidor
const io = require('socket.io')(http);

//-- Puerto donde lanzar el servidor
const PORT = 8080

//-- Lanzar servidor
http.listen(PORT, function(){
  console.log('Servidor lanzado en puerto ' + PORT);
});

//-------- PUNTOS DE ENTRADA DE LA APLICACION WEB
//-- Página principal
app.get('/', (req, res) => {
  let path = __dirname + '/chat-2.html';
  res.sendFile(path);
  console.log("Acceso a " + path);
});

//-- Otra vista de prueba
app.get('/woala', (req, res) => {
  res.send('WOALA! Chuck Norris approved!! :-)');
  console.log("Acceso a /woala");
});

//-- El resto de peticiones se interpretan como
//-- ficheros estáticos
app.use('/', express.static(__dirname +'/'));
```
Al probarlo y ver las peticiones que realiza el navegador, vemos que han aparecido **3 nuevas**. Son las necesarias para que se **establezca la conexión**

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L09/socketio-04.png)

¡Nuestras aplicaciones javascript, del cliente y del servidor **están enlazadas**! ¡Ya pueden hablar entre ellas!

### Detectando la conexión de un nuevo usuario

El **evento** de **conexión establecida** con un cliente se detecta en el servidor mediante la **función io.on()**, pasándole como primer argumento el identificador **'connection'** y como segundo la **función de retrollamada**:

```js
//-- Evento: Nueva conexion recibida
//-- Un nuevo cliente se ha conectado!
io.on('connection', function(socket){
  console.log('--> Usuario conectado!');
});
```

Haremos que cada vez que se conecte un nuevo usuario al chat, salga una **notificación** en la **consola del servidor**. El resto del servidor es igual, así como el cliente y el HTML

Al conectarse desde dos navegadores (o desde dos pestañas), comprobamos que el servidor detecta que hay **dos usuarios** conectados

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L09/socketio-05.png)

### Detectando la desconexión de un usuario

Cada usuario se conectame mediante un **socket diferente**, que tiene un **identificador único**. En la función de retrollamada de la conexión se pasa como argumento el **socket del usuario**

Este socket emite el evento **'disconnect'** cada vez que el cliente cierra la conexión. Establecemos su **función de retrollamada** mediante la función **socket.on()**, que tiene como primer argumento el **evento a capturar** y como segundo la **función de retrollamada** de ese evento

El **identificador** de cada socket se almacena en la **propiedad socket.id**. Es una cadena

En este **nueva versión del servidor**, imprimiremos los **identifiadores** de los socket tanto en la conexión como en la desconexión.  La nueva función de **retrollamada io.on()** de nuestro servidor queda así:

```js
//--... código anterior del servidor
//------ COMUNICACION POR WEBSOCKETS
//-- Evento: Nueva conexion recibida
//-- Un nuevo cliente se ha conectado!
io.on('connection', function(socket){

  //-- Usuario conectado. Imprimir el identificador de su socket
  console.log('--> Usuario conectado!. Socket id: ' + socket.id);

  //-- Usuario desconectado. Imprimir el identificador de su socket
  socket.on('disconnect', function(){
    console.log('--> Usuario Desconectado. Socket id: ' + socket.id);
  });
});
```

El funcionamiento se muestra en esta **animación**. Nos conectamos al servidor desde dos navegadores, y luego nos desconectamos. La desconexión se realiza bien porque se cierra la pestaña, el navegador, o se selecciona otra URL

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L09/socketio-06.gif)

Ya está todo listo para implementar nuestro chat

## Comunicación entre un cliente y el servidor

Cada vez que un **cliente** se **conecta** al servidor, dispone de su **objeto socket** para comunicarse con él, tanto para enviar como para recibir mensajes. Y el servidor tiene el **socket del otro extremo**. Uno por cada cliente conectado

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L09/socketio-07.png)

Para emitir mensajes se utiliza el método  **socket.emit()**, al que se le pasa como **primer argumento** el **nombre del evento**, y como **segundo argumento** los **datos** que queremos asociar a ese evento. Esta forma de comunicación permite **catalogar** los mensajes, y que tanto el cliente como el servidor ejecuten **funciones de retrollamada** al recibirse alguno de estos **eventos**

### Mensaje de bienvenida al chat

Cada vez que un **cliente se conecte** al chat, el servidor **enviará** un **mensaje de bienvenida**. Usaremos el **evento 'hello'** para transmitir estos mensajes de bienvenida, o cualquier otra información que se necesite enviar al cliente al conectarse inicialmente. Este **nombre de evento** lo hemos decidido **nosotros** como programadores. Ya estamos implementando nuestro chat, por lo que somos nosotros los que establecemos los nombres a usar

El **fichero HTML** es el mismo, pero cargando la versión 5 del cliente javascript

* Fichero **chat-5.html**: 

```html
<!DOCTYPE html>
<html lang="en" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>CHAT 5</title>
    <script src="/socket.io/socket.io.js"></script>
    <script src="chat-5-client.js" defer></script>
  </head>
  <body>
    <p>URJC CHAT</p>
    <input id="msg" autocomplete="off" />
    <button type="button" id="send">SEND</button>
    <p id="display"></p>
  </body>
</html>
```

En el **servidor**, dentro de la función de retrollamdada de **io.on(...)**, enviamos el mensaje de bienvenida al nuevo cliente conectado, asociado al **evento 'hello'**:

```js
//... resto del código
  //-- Le damos la bienvenida a través del evento 'hello'
  //-- ESte evento lo hemos creado nosotros para nuestro chat
  socket.emit('hello', "Bienvenido al Chat");
//... resto del código
```

Así nos queda el servidor completo, para que puedas hacer copy&paste fácilmente y probarlo:

* Fichero: **chat-5-server.js**

```js
//-- Cargar las dependencias
//-- Modulo express
const express = require('express')

//-- Crear una nueva aplciacion web
const app = express()

//-- Crear un servidor. Los mensajes recibidos
//-- los gestiona la app
const http = require('http').Server(app);

//-- Biblioteca socket.io en el lado del servidor
const io = require('socket.io')(http);

//-- Puerto donde lanzar el servidor
const PORT = 8080

//-- Lanzar servidor
http.listen(PORT, function(){
  console.log('Servidor lanzado en puerto ' + PORT);
});

//-------- PUNTOS DE ENTRADA DE LA APLICACION WEB
//-- Página principal
app.get('/', (req, res) => {
  let path = __dirname + '/chat-5.html';
  res.sendFile(path);
  console.log("Acceso a " + path);
});

//-- Otra vista de prueba
app.get('/woala', (req, res) => {
  res.send('WOALA! Chuck Norris approved!! :-)');
  console.log("Acceso a /woala");
});

//-- El resto de peticiones se interpretan como
//-- ficheros estáticos
app.use('/', express.static(__dirname +'/'));

//------ COMUNICACION POR WEBSOCKETS
//-- Evento: Nueva conexion recibida
//-- Un nuevo cliente se ha conectado!
io.on('connection', function(socket){

  //-- Usuario conectado. Imprimir el identificador de su socket
  console.log('--> Usuario conectado!. Socket id: ' + socket.id);

  //-- Le damos la bienvenida a través del evento 'hello'
  //-- ESte evento lo hemos creado nosotros para nuestro chat
  socket.emit('hello', "Bienvenido al Chat");

  //-- Usuario desconectado. Imprimir el identificador de su socket
  socket.on('disconnect', function(){
    console.log('--> Usuario Desconectado. Socket id: ' + socket.id);
  });
});
```

En el **cliente** configuramos la **función de retrollamada** asociada al **evento 'hello'** para imprimir el **mensaje recibido del servidor** en la **consola del navegador**, y comprobar así que la conexión funciona correctamente

* Fichero **chat-5-client.js**:

```js
console.log("Ejecutando cliente JS...");

//-- Crear un websocket. Se establece la conexión con el servidor
const socket = io();

//-- Se ha recibido el evento 'hello':
//-- Es el mensaje de bienvenida del servidor 
socket.on('hello', (msg) => {
  console.log("Mensaje del servidor: " + msg);
});
```
**Abrimos dos navegadores**, en los que se vea la consola, y nos conectamos a [localhost:8080](http://localhost:8080). Ahí veremos el **mensaje de bienvenida** proveniente del servidor

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L09/socketio-08.png)

En esta **animación** lo vemos en funcionamiento

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L09/socketio-08.gif)

### Mostrando los mensajes en el cliente

En el ejemplo anterior hemos mostrado el **mensaje de bienvenida** en la consola del navegador, para comprobar que todo funcionaba. Modificaremos el **cliente** para mostrarlos en la **página del chat**

En el **HTML** tenemos definido un párrafo identificado como **display**. Es ahí donde colocaremos los mensajes recibidos del servidor

* Fichero **chat-6.html**:

```html
<!DOCTYPE html>
<html lang="en" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>CHAT 6</title>
    <script src="/socket.io/socket.io.js"></script>
    <script src="chat-6-client.js" defer></script>
  </head>
  <body>
    <h1>URJC CHAT</h1>
    <input id="msg" autocomplete="off" />
    <button type="button" id="send">SEND</button>
    <h3>Mensajes recibidos:</h3>
    <p id="display"></p>
  </body>
</html>
```
El **servidor** es el mismo del ejemplo anterior. Sólo se modifica para que devuelva la **versión 6** del cliente

Este es el **nuevo cliente**

* Fichero **chat-6-client.js**:

```js
console.log("Ejecutando cliente JS...");

//-- Obtener los elementos del DOM
const display = document.getElementById("display");

//-- Crear un websocket. Se establece la conexión con el servidor
const socket = io();

//-- Se ha recibido el evento 'hello':
//-- Es el mensaje de bienvenida del servidor
socket.on('hello', (msg) => {

  //-- Mostrarlo en la consola del navegador, para
  //-- depurar
  console.log("Mensaje del servidor: " + msg);

  //-- Ponerlo en el párrafo display
  display.innerHTML = msg;
});
```

Al **conectarnos** desde los navegadores, vemos cómo aparece el **mensaje de bienvenida** que se ha recibido del servidor

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L09/socketio-09.png)

En esta **animación** lo vemos en funcionamiento

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L09/socketio-09.gif)

### Mensaje del cliente al servidor

Desde el **cliente** enviamos **mensajes al servidor** de la misma manera: con **socket.emit()**. Llamaremos a este evento **'msg'**. El servidor **imprimirá los mensajes recibidos** de los clientes en la **consola**, para comprobar que la comunicación funciona

En el **servidor** se reciben los mensajes por el **socket**, usando la **función de retrollamada** asociada al event **'msg'**. En la consola imprimimos el **identificador del socket** y el **mensaje recibido**

```js
  //-- Función de retrollamada de mensaje recibido del cliente
  socket.on('msg', (msg) => {
    console.log("Cliente: " + socket.id + ': ' + msg);
  })
```

El **código completo** del **servior** es este:

* Fichero **chat-7-server.js**:

```js
//-- Cargar las dependencias
//-- Modulo express
const express = require('express')

//-- Crear una nueva aplciacion web
const app = express()

//-- Crear un servidor. Los mensajes recibidos
//-- los gestiona la app
const http = require('http').Server(app);

//-- Biblioteca socket.io en el lado del servidor
const io = require('socket.io')(http);

//-- Puerto donde lanzar el servidor
const PORT = 8080

//-- Lanzar servidor
http.listen(PORT, function(){
  console.log('Servidor lanzado en puerto ' + PORT);
});

//-------- PUNTOS DE ENTRADA DE LA APLICACION WEB
//-- Página principal
app.get('/', (req, res) => {
  let path = __dirname + '/chat-7.html';
  res.sendFile(path);
  console.log("Acceso a " + path);
});

//-- Otra vista de prueba
app.get('/woala', (req, res) => {
  res.send('WOALA! Chuck Norris approved!! :-)');
  console.log("Acceso a /woala");
});

//-- El resto de peticiones se interpretan como
//-- ficheros estáticos
app.use('/', express.static(__dirname +'/'));

//------ COMUNICACION POR WEBSOCKETS
//-- Evento: Nueva conexion recibida
//-- Un nuevo cliente se ha conectado!
io.on('connection', function(socket){

  //-- Usuario conectado. Imprimir el identificador de su socket
  console.log('--> Usuario conectado!. Socket id: ' + socket.id);

  //-- Le damos la bienvenida a través del evento 'hello'
  //-- ESte evento lo hemos creado nosotros para nuestro chat
  socket.emit('hello', "Bienvenido al Chat");

  //-- Función de retrollamada de mensaje recibido del cliente
  socket.on('msg', (msg) => {
    console.log("Cliente: " + socket.id + ': ' + msg);
  })

  //-- Usuario desconectado. Imprimir el identificador de su socket
  socket.on('disconnect', function(){
    console.log('--> Usuario Desconectado. Socket id: ' + socket.id);
  });
});
```

En el **cliente** establecemos una **función de retrollamada** del botón de **SEND**. Al apretarlo, se lee el **texto** introducido por el usuario y se **envía** al servidor mediante **socket.emit()**

* Fichero **chat-7-client.js**

```js
console.log("Ejecutando cliente JS...");

//-- Obtener los elementos del DOM
const display = document.getElementById("display");
const msg = document.getElementById("msg");
const send = document.getElementById("send");

//-- Crear un websocket. Se establece la conexión con el servidor
const socket = io();

//-- Se ha recibido el evento 'hello':
//-- Es el mensaje de bienvenida del servidor
socket.on('hello', (msg) => {

  //-- Mostrarlo en la consola del navegador, para
  //-- depurar
  console.log("Mensaje del servidor: " + msg);

  //-- Ponerlo en el párrafo display
  display.innerHTML = msg;
});

//-- Botón de envío apretado
send.onclick = () => {

  //-- Se envía el mensaje escrito
  //-- Usamos el nombre 'msg' para los mensajes de usuario
  //-- Si no se ha introducido ningún mensaje, no se envía
  if (msg.value)
    socket.emit('msg', msg.value)

  //-- Borramos el mensaje escrito
  msg.value="";
}
```

**Lanzamos el servidor** y nos conectamos desde dos navegadores (o desde dos pestañas). Escribimos el mensaje en la entrada de texto y pulsamos SEND. Vemos cómo llega al servidor, y que está asociado al identificador de su socket

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L09/socketio-10.png)

En esta **animación** lo vemos en funcionamiento

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L09/socketio-10.gif)

## Envío desde el servidor a todos los clientes

Para tener un **primer borrador** del **chat** necesitamos que el **servidor** envíe todos los mensajes recibidos en el evento 'msg' a **todos** los **clientes** que estén conectados. Esto se hace llamando a **io.emit()**, pasando los mismos argumento que con socket.emit():

```js
//-- Enviar el mensaje a TODOS los clientes que estén conectados
    io.emit('msg', msg);
```

Con esto ya tenemos todo lo que necesitamos saber de los **websockets** para hacer el chat

* Fichero **chat-8.html**

```html
<!DOCTYPE html>
<html lang="en" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>CHAT 8</title>
    <script src="/socket.io/socket.io.js"></script>
    <script src="chat-8-client.js" defer></script>
  </head>
  <body>
    <h1>URJC CHAT</h1>
    <input id="msg" autocomplete="off" />
    <button type="button" id="send">SEND</button>
    <h3>Mensajes recibidos:</h3>
    <p id="display"></p>
  </body>
</html>
```

* Fichero **chat-8-server.js**

```js
//-- Cargar las dependencias
//-- Modulo express
const express = require('express')

//-- Crear una nueva aplciacion web
const app = express()

//-- Crear un servidor. Los mensajes recibidos
//-- los gestiona la app
const http = require('http').Server(app);

//-- Biblioteca socket.io en el lado del servidor
const io = require('socket.io')(http);

//-- Puerto donde lanzar el servidor
const PORT = 8080

//-- Lanzar servidor
http.listen(PORT, function(){
  console.log('Servidor lanzado en puerto ' + PORT);
});

//-------- PUNTOS DE ENTRADA DE LA APLICACION WEB
//-- Página principal
app.get('/', (req, res) => {
  let path = __dirname + '/chat-8.html';
  res.sendFile(path);
  console.log("Acceso a " + path);
});

//-- Otra vista de prueba
app.get('/woala', (req, res) => {
  res.send('WOALA! Chuck Norris approved!! :-)');
  console.log("Acceso a /woala");
});

//-- El resto de peticiones se interpretan como
//-- ficheros estáticos
app.use('/', express.static(__dirname +'/'));

//------ COMUNICACION POR WEBSOCKETS
//-- Evento: Nueva conexion recibida
//-- Un nuevo cliente se ha conectado!
io.on('connection', function(socket){

  //-- Usuario conectado. Imprimir el identificador de su socket
  console.log('--> Usuario conectado!. Socket id: ' + socket.id);

  //-- Le damos la bienvenida a través del evento 'hello'
  //-- ESte evento lo hemos creado nosotros para nuestro chat
  socket.emit('hello', "Bienvenido al Chat");

  //-- Función de retrollamada de mensaje recibido del cliente
  socket.on('msg', (msg) => {
    console.log("Cliente: " + socket.id + ': ' + msg);

    //-- Enviar el mensaje a TODOS los clientes que estén conectados
    io.emit('msg', msg);
  })

  //-- Usuario desconectado. Imprimir el identificador de su socket
  socket.on('disconnect', function(){
    console.log('--> Usuario Desconectado. Socket id: ' + socket.id);
  });
});
```

Y en el **cliente** recibimos los mensajes usando **socket.on()** sobre el **evento 'msg'**

* Fichero **chat-8-client.js**

```js
console.log("Ejecutando cliente JS...");

//-- Obtener los elementos del DOM
const display = document.getElementById("display");
const msg = document.getElementById("msg");
const send = document.getElementById("send");

//-- Crear un websocket. Se establece la conexión con el servidor
const socket = io();

//-- Se ha recibido el evento 'hello':
//-- Es el mensaje de bienvenida del servidor
socket.on('hello', (msg) => {

  //-- Mostrarlo en la consola del navegador, para
  //-- depurar
  console.log("Mensaje del servidor: " + msg);

  //-- Ponerlo en el párrafo display
  display.innerHTML = msg;
});

//-- Se ha recibido un mensaje
socket.on('msg', (msg) => {
  //-- Añadirlo al párrafo display
  display.innerHTML += "<br> > " + msg;
});

//-- Botón de envío apretado
send.onclick = () => {

  //-- Se envía el mensaje escrito
  //-- Usamos el nombre 'msg' para los mensajes de usuario
  //-- Si no se ha introducido ningún mensaje, no se envía
  if (msg.value)
    socket.emit('msg', msg.value)

  //-- Borramos el mensaje escrito
  msg.value="";
}
```
**Ejecutamos** el servidor y lo probamos. Ahora al **enviar un mensaje** desde cualquiera de los clientes conectados al servidor, **lo reciben todos los demás**

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L09/socketio-11.png)

**¡¡¡Ya tenemos un primer chat operativo!!!** En esta **animación** lo vemos en funcionamiento

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L09/socketio-11.gif)

## Ejercicios

Para practicar, pensar y asimilar los conceptos te proponemos los siguientes ejercicios:

* **Contador de usuario**: Cada vez que se conecta un usuario nuevo, el contador se incrementa. Al desconectarse se decrementa. El valor del contador se envía a cada nuevo usuario que se conecta, junto al mensaje: "Erer el usuario número xx"

* Crea un nuevo **evento** llamado **'cmd'** para **transmitir comandos al servidor**. Los comandos se distinguen de los mensajes normales en que empiezan por el **carácter '/'**. Cuando el servidor recibe un comando, hacer que lo muestre en su **consola** y NO lo reenvía al resto de clientes

* Implementar los **comandos** indicados en el enunciado de la práctica: /help, /date, /list y /hello

* Dedicaremos esta sesión y la siguiente a que trabajes en tu chat. **No** introduciremos conceptos nuevos en la siguiente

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
