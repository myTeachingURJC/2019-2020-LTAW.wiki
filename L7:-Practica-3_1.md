![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L07/Portada/Portada.png)

# Sesión Laboratorio 7: Práctica 3-1

* **Tiempo**: 2h
* **Fecha**: Lunes, 09 de Marzo de 2020
* **Objetivos de la sesión**: 
  * Explicar el enunciado de la práctica 3
  * Aprender a usar las cookies en node.js
  * Aprender a crear formularios en html
  * Recibir la información en nuestro servidor node.js

## Contenido 

* [Enunciado práctica 3](#enunciado-pr%C3%A1ctica-3)
* [Manejando Cookies](#manejando-cookies)  
  * [Borrando las cookies de Localhost](#borrando-las-cookies-de-localhost)
  * [Ejemplo 1: Estableciendo una cokie. Leyendo su valor](#ejemplo-1-estableciendo-una-cokie-leyendo-su-valor)
* [Formularios](#formularios)
  * [Formulario Hola Mundo](#formulario-hola-mundo)  
  * [Ejemplo 2: Recibiendo datos en el servidor](#ejemplo-2-recibiendo-datos-en-el-servidor)
* TODO
* [Actividades NO guiadas](#actividades-no-guiadas)
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Enunciado Práctica 3

El objetivo de la práctica es familiarizarse con tres formas de **interacción** entre un cliente y un servidor: **Formularios**, **cookies** y **peticiones AJAX**. Con ellos implementaremos tres nuevas características a nuestro servidor web tienda de la práctica 1: **Formulario** de compra, **carrito** de la compra y búsqueda con **autocompletado**

* **Carrito de la compra**: Para tener carrito de la compra, el usuario deberá registrarse primero en la tienda. Para ello pinchará en el **enlace en ingresar** y el servidor creará una cookie con un identificador de usuario conocido (En una tienda real sería un valor generado aleatoriamente). En cada producto habrá un botón de añadir al carrito, que hará que el servidor añada el producto a otra cookie. Al apretar el botón de comprar, el servidor leerá los productos a comprar de la cookie, y los mostrará como respuesta

* **Formulario de compra**: Al pinchar en el enlace de comprar, además de lo anterior, el servidor enviará un formulario donde el usuario deberá rellenar los datos para formalizar la compra: **Nombre**, **Apellidos**, **Correo Electrónico** y **Método de pago** (paypal, tarjeta de crédito, transferencia bancaria). El servidor recibe esta información y debe crear una **página de respuesta**, mostrando los datos recibidos

* **Búsqueda con autocompletado**: La tienda tendrá una caja de búsqueda, para buscar información sobre un producto. Al escribir 3 ó más caracteres, aparecerá un menú desplegable con las opciones posibles. Al apretar el botón de buscar se enviará esta inforamción, y el servidor devolverá una página con información sobre el producto 

Se implementará en **Node.js**, partiendo del código de la **práctica 1**

## Manejando cookies

Las [Cookies](https://en.wikipedia.org/wiki/HTTP_cookie) son datos que envían los **servidores web** y que se almacenan en el **navegador**. De esta forma el **servidor** puede **recordar** a un usuario que se haya conectado previamente y **retomar su sesión**

Las cookies son **cadenas de texto** compuestas por caracteres **ASCII imprimibles**, de la forma: **nombre=valor**. Ni el nombre ni el valor pueden contener **espacios** ni los caracteres **coma** (,) ni **punto y coma** (;). El carácter ; se usa para separar pares. Así por ejemplo, podemos tener una cookie como la siguiente: "**nombre1=valor1; nombre2=valor2**"

Para **establecer** el valor de una Cookie hay que usar el **encabezado Set-Cookie** en el **mensaje de respuesta** del servidor. Desde **node.js** lo hacemos usando el **método setHeader** de la biblioteca **http**

### Borrando las cookies de Localhost

Vamos a asegurarnos primero que tenemos **borradas** todas **las cokies** provenientes de nuestro servidor de pruebas en **localhost**. Desde el navegador accedermos a **Localhost** y nos vamos a la opción **Webdeveloper/Storage Inspector**

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L07/Portada/cookies-01.png)

Como no hay ningún servidor en Localhost, aparece un mensaje de que la página no exite. No importa. En el panel de la derecha pinchamos en **Cookies** y seleccionamos **http://localhost**. En la parte inferior vemos que hay una **cookie definida**: **csrftoken**: Es el **token de seguridad** que nos envió Django cuando hicimos la prueba con el formulario

Nos situamos encima y pulsamos el **botón derecho** del ratón. Elegimos la opción **Delete All from localhost** para **borrar** todas las cookies que tengamos de prueba

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L07/cookie-02.png)

Una vez borradas, veremos el mensaje: **No data present for selected host**

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L07/cookies-03.png)

### Ejemplo 1: Estableciendo una cokie. Leyendo su valor

Este es un **ejemplo** completo para **comprobar** el **funcionamiento de las cookies**. Cópialo en el fichero **cookie-1.js**. Lo probaremos y lo analizaremos

```javascript
//-- Puerto donde recibir las peticiones
const PUERTO = 8080;

//-- Modulos a usar
const http = require('http');
const url = require('url');


//-- Funcion para atender a una Peticion
//-- req: Mensaje de solicitud
//-- res: Mensaje de respuesta
function peticion(req, res) {

  //-- Mostrar en la consola el recurso al que se accede
  const q = url.parse(req.url, true);
  console.log("Petición: " + q.pathname)

  //-- Leer las cookies
  const cookie = req.headers.cookie;
  console.log("Cookie: " + cookie)

  //-- Segun el recurso al que se accede
  switch (q.pathname) {

    //-- Pagina principal
    case "/":
      content = "Bienvenido a mi tienda "

      //-- No hay ninguna cookie
      if (!cookie) {
        content += "\nNo te conozco... Registrate!\n"
        content += "Accede a /login"

      //-- Hay definida una Cookie.
      } else {
        content += "Obijuan"
      }

      res.statusCode = 200;
      break;

    //-- Pagina de acceso
    case "/login":
      content = "Registrado! Cookie enviada al navegador!"

      //-- ESTABLECER LA COOKIE!!
      res.setHeader('Set-Cookie', 'user=obijuan')
      break

    //-- Se intenta acceder a un recurso que no existe
    default:
      content = "Error";
      res.statusCode = 404;
  }

  //-- Generar el mensaje de respuesta
  res.setHeader('Content-Type', 'text/plain')
  res.write(content);
  res.end();

}

//-- Inicializar el servidor
//-- Cada vez que recibe una petición
//-- invoca a la funcion peticion para atenderla
const server = http.createServer(peticion)

//-- Configurar el servidor para escuchar en el
//-- puerto establecido
server.listen(PUERTO);

console.log("Servidor LISTO!")
console.log("Escuchando en puerto: " + PUERTO)
```

Lazamos el **servidor** y accedemos a la **página principal** desde el **navegador**: **http://localhost:8000**

En la **consola Linux** donde hemos lanzado el servidor veremos:

```
$ node cookie-1.js 
Servidor LISTO!
Escuchando en puerto: 8080
Petición: /
Cookie: undefined
```

En el **navegador** vemos la respuesta del servidor: Nos da la bienvenida a la tienda y nos dice que **no sabe** quienes somos y que debemos **ingresar** (login)

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L07/cookies-05.png)

Activamos la opción **WebDeveloper/Network**. Ahí podemos ver todos **los mensajes del protocolo http** intercambiados con el servidor. Hay dos, el primero para acceder a la **página principal de la tienda**, y el segundo que lo solicita el navegador para obtener el icono de la página y colocarlo en la pestaña (favicon.ico). Esta segunda petición la ignoramos

Al seleccionar el primero nos aparece en la parte inferior todas las **cabeceras** de los mensajes de **solicitud** y **respuesta** del servidor

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L07/cookies-04.png)

El servidor ha recibido una **petición** del recurso "/", y **no** se ha recibido ninguna cookie, por lo que el servidor **no sabe** quién es el usuario que ha realizado la petición

Ya conocemos la mayor parte del funcionamiento del servidor. Cada vez que se **recibe una petición** se ejecuta la función definida en **createServer**. Como parámetros se le pasa el mensaje de solicitud **req**, y el mensaje de respuesta **res** (vacío)

Primero se obiene el **recurso** pedido, que se encuentra en **q.pathname**

```javascript
//-- Mostrar en la consola el recurso al que se accede
  const q = url.parse(req.url, true);
  console.log("Petición: " + q.pathname)
```

Luego se obtienen las **cookies enviadas por el navegador**, que están en el objeto **req.headers.cookie**

```js
//-- Leer las cookies
  const cookie = req.headers.cookie;
  console.log("Cookie: " + cookie)
```

Como el navegador **no tiene** ninguna cookie todavía, en la consola vemos **undefined**. A continuación **el servidor procesa** el recurso solicitado. En este caso se pide la **página principal**, por lo que la parte de **código** que se ejecutará es:

```javascript
//-- Pagina principal
    case "/":
      content = "Bienvenido a mi tienda "

      //-- No hay ninguna cookie
      if (!cookie) {
        content += "\nNo te conozco... Registrate!\n"
        content += "Accede a /login"

      //-- Hay definida una Cookie.
      } else {
        content += "Obijuan"
      }

      res.statusCode = 200;
      break;
```

Como **no** hay cookie definidas, el **mensaje de respuesta** generado es: "No te conozco... Regístrate. Accede a /login". Nos indica que accedamos al recurso **/login** para proceder al registro. Lo suyo sería haber enviado una paǵina html como un link, pero para que el ejemplo ocupe poco se han utilizamo **mensajes de texto** y hay que introducir los recursos a mano

Ahora accedemos a **http://localhost:8080/login** desde el **navegador**

En la consola veremos un nuevo mensaje indicando que **hemos accedido a /login**, y el navegador no ha enviado **ninguna cokie** todavía

```
$ node cookie-1.js 
Servidor LISTO!
Escuchando en puerto: 8080
Petición: /
Cookie: undefined
Petición: /login
Cookie: undefined
```

En el **navegador** nos aparecerá lo siguiente:

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L07/cookies-06.png)

Vemos que hay una **cabecera nueva** en el mensaje de respuesta del Servidor: **SetCookie**. El servidor nos está enviando la cookie "user=obijuan"

Al acceder a este recurso, el **servidor** ha ejecutado el siguiente **código**:

```javascript
    //-- Pagina de acceso
    case "/login":
      content = "Registrado! Cookie enviada al navegador!"

      //-- ESTABLECER LA COOKIE!!
      res.setHeader('Set-Cookie', 'user=obijuan')
      break   
```

Con este código se crea la cookie **user** con el valor **obijuan**, que se envía al navegador en el **mensaje de respuesta**

Si ahora accedemos de nuevo a la **página principal**, el navegador enviará en el **mensaje de solitud** la **cookie** recibida (a partir de ahora la enviará en **TODAS** las solicitudes). El servidor detecta la cookie y envía un mensaje diferente. En este caso envía **un mensaje personalizado**

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L07/cookies-07.png)

Y en la **consola** veremos este nuevo mensaje:

```
$ node cookie-1.js 
Servidor LISTO!
Escuchando en puerto: 8080
Petición: /
Cookie: undefined
Petición: /login
Cookie: undefined
Petición: /
Cookie: user=obijuan
Petición: /favicon.ico
Cookie: user=obijuan
``` 

Vemos cómo el **mensaje de solicitud** del navegador incorpora en cookie que le había dado previamente el servidor: **user=obijuan**

Si nos vamos a **web developer/Storage** veremos que en **localhost** está definida la nueva cookie:

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L07/cookies-08.png)

Para hacer más pruebas podemos **borrar** desde ese mismo panel las cookies, o incluso podemos **añadir manualmente** las que queramos

## Formularios

Los **formularios** contienen **elementos html** para que el usuario **introduzca** datos: campos de texto, campos numéricos, botones de selección, etc. Se puede encontrar mucha información en [este tutorial del w3school](https://www.w3schools.com/html/html_forms.asp)

Todos los elementos de entrada del formulario se sitúan entre las etiquetas **\<form\>** y **\</form\>**. Con el atributo atributo **action** definimos el recurso al que acceder en el servidor al apretarse el botón de envío. Con el atributo **method** definimos la manera de enviar esos datos al servidor: bien usando GET o bien con POST. Nosotros usaremos POST

Con el **método GET** se envía un **mensaje de solicitud estándar**, sin cuerpo, y los valores del formulario se pasan como parámetros en el recurso de acceso (Ej. /solicitud?Nombre=trollface). Con el **método POST** los datos se envían en el **cuerpo del mensaje**. Esto permite que con POST se puedan enviar muchísimos más datos que con GET (incluso ficheros)

### Formulario hola mundo

Para practicar usaremos un **formulario muy simple**, que sólo tiene un **campo de texto** y un **botón de envío**. El fichero HTML es el siguiente:

```html
<!DOCTYPE html>
<html lang="es">
  <head>
    <meta charset="utf-8">
    <title>FORM 1</title>
  </head>
  <body>
    <form action="/myform" method="post">
      Nombre:
      <input type="text" name="Nombre"/> <br />
      <input type="submit" value="Enviar"/>
    </form>
  </body>
</html>
```

Si vemos la página desde el **navegador** (o con el previsualizador del Atom), nos saldrá esto:

![](https://github.com/myTeachingURJC/2018-19-LTAW/raw/master/wiki/L07-Practica-3/form-01.png)

Las entradas se crean mediante la etiqueta **\<input\>**. Con el **atributo type** se define el tipo de entrada. En este caso estamos colocando dos entradas. Una es de tipo texto (text), y la otra es el botón de envía (submit). Con el **atributo nam**e establecemos el nombre de la entrada, y será lo que el formulario enviará. En este caso enviará la cadena "Nombre=lo introducido por el usuario"

En el caso del **botón de enviar**, el **atributo value** determina el **texto** que aparecerá sobre el botón

### Ejemplo 2: Recibiendo datos en el servidor

Usaremos el **formulario Hola mundo** para enviar una **cadena de texto** al **servidor**. El servidor leerá el texto recibido y generará un **mensaje de respuesta** con la cadena recibida (sin procesar). Simplemente para ver cómo los datos han viajado del cliente al servidor, y de vuelta al cliente

En vez de leer el formulario del fichero .html, lo incluimos directamente en una variable en node (por simplicidad del ejemplo). El ejemplo en node.js es este:

```js
//-- Puerto donde recibir las peticiones
const PUERTO = 8080;

//-- Modulos a usar
const http = require('http');
const url = require('url');


//-- Funcion para atender a una Peticion
//-- req: Mensaje de solicitud
//-- res: Mensaje de respuesta
function peticion(req, res) {

  //-- Mostrar en la consola el recurso al que se accede
  const q = url.parse(req.url, true);
  console.log("Petición: " + q.pathname)

  //-- Segun el recurso al que se accede
  switch (q.pathname) {

    //-- Pagina principal
    case "/":
      content = `
        <!DOCTYPE html>
        <html lang="es">
          <head>
            <meta charset="utf-8">
            <title>FORM 1</title>
          </head>
          <body>
            <form action="/myform" method="post">
              Nombre:
              <input type="text" name="Nombre"/> <br />
              <input type="submit" value="Enviar"/>
            </form>
          </body>
        </html>
      `
      res.statusCode = 200;
      break;

      //-- Pagina de acceso
      case "/myform":

        if (req.method === 'POST') {
          // Handle post info...

          var content = `
          <!DOCTYPE html>
          <html lang="es">
            <head>
              <meta charset="utf-8">
              <title>FORM 1</title>
            </head>
            <body>
              <p>Recibido: `

          req.on('data', chunk => {
              //-- Leer los datos (convertir el buffer a cadena)
              data = chunk.toString();

              //-- Añadir los datos a la respuesta
              content += data;

              //-- Fin del mensaje. Enlace al formulario
              content += `
                  </p>
                  <a href="/">[Formulario]</a>
                </body>
              </html>
              `
              //-- Mostrar los datos en la consola del servidor
              console.log("Datos recibidos: " + data)
              res.statusCode = 200;
           });

           req.on('end', ()=> {
             //-- Generar el mensaje de respuesta
             res.setHeader('Content-Type', 'text/html')
             res.write(content);
             res.end();
           })
           return
        }

        break

    //-- Se intenta acceder a un recurso que no existe
    default:
      content = "Error";
      res.statusCode = 404;
  }

  //-- Generar el mensaje de respuesta
  res.setHeader('Content-Type', 'text/html')
  res.write(content);
  res.end();

}

//-- Inicializar el servidor
//-- Cada vez que recibe una petición
//-- invoca a la funcion peticion para atenderla
const server = http.createServer(peticion)

//-- Configurar el servidor para escuchar en el
//-- puerto establecido
server.listen(PUERTO);

console.log("Servidor LISTO!")
console.log("Escuchando en puerto: " + PUERTO)
```

**Arrancamos** el servidor y lanzamos la **petición** de la página principal. En la **consola** nos aparecerá lo siguiente:

```
$ node form-1.js 
Servidor LISTO!
Escuchando en puerto: 8080
Petición: /
Petición: /favicon.ico
```

Y en el **navegador** veremos la página del formulario:

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L07/form-01.png)

Introducimos un valor (por ejemplo Testing...) y pinchamos en el **botón de Enviar**. El navegador cambiará a URL **http://localhost:8080/myform**. En la consola veremos este mensaje:

```
$ node form-1.js 
Servidor LISTO!
Escuchando en puerto: 8080
Petición: /
Petición: /favicon.ico
Petición: /myform
Datos recibidos: Nombre=Testing...
Petición: /favicon.ico
```

La cadena que se ha recibido del servidor es **Nombre=Testing**, donde **Nombre** es el texto que hemos puesto en el **atributo name** de la entrada de texto, y **Testing...** es el texto que hemos introducido

En el navegador vemos la **página HTML** con la respuesta, donde también aparece la **cadena recibida**: Nombre=Testing. Es responsabilidad del servidor **analizar la cadena** recibida (parsing) y **separarla** en sus campos. En este ejemplo NO se ha hecho

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L07/form-02.png)

En esta **animación** se muestra su funcionamiento

![](https://github.com/myTeachingURJC/2018-19-LTAW/raw/master/wiki/L07-Practica-3/form-04.gif)

**Analicemos** el código. Cuando se realiza la petició de la página principal (/) se genera una página html al vuelo, con el formulario "hola mundo"

Cuando el usuario ha rellenado la entrada de texto y pulsado en el botón de envío, se invoca el recurso **/myform**. En el código se comprueba primero que se ha recibido una **solicitud** de tipo **POST**:

```javascript
    case "/myform":

      if (req.method === 'POST') {
        // ...
```
En la **variable content** se sitúa la primera parte del HTML de respuesta a enviar. Para leer la información recibida en el **cuerpo**, se usa este código:

```javascript
    req.on('data', chunk => {
        //-- Leer los datos (convertir el buffer a cadena)
        data = chunk.toString();

        //-- Añadir los datos a la respuesta
        content += data;

        //-- Fin del mensaje. Enlace al formulario
        content += `
            </p>
              <a href="/">[Formulario]</a>
              </body>
          </html>
            `
        //-- Mostrar los datos en la consola del servidor
        console.log("Datos recibidos: " + data)
        res.statusCode = 200;
     });
```

Javascript es un lenguaje **orientado a eventos**. Con la instrucción **req.on()** se está estableciendo la **función de retrollamada** para el evento de llegada de datos en el cuerpo, y se le pasa como parámetro el buffer con los datos. Estos datos se convierten a **tipo cadena** y se insertan en la variable con el HTML

Mediante **req.on('end', ...)** generamos el mensaje de respuesta, una vez que se ha terminado de procesar el mensaje de solicitud

## Actividades NO guiadas

Con los **ejemplos** que hemos visto en **esta sesión** ya puedes hacer las dos primeras partes de la práctica: El **carrito de la compra** y el **formulario de compra**

* Comienza haciendo un **sistema de registro**: El usuario debe pinchar en un enlace para acceder. Esto se podría hacer también con formularios (enviando el login y password). Sin embargo lo haremos como en el ejemplo 1: Simplemente generando una cookie con nombre conocido, para simplificar

* Implementa el **carrito de la compra**. Cada vez que se pulse el botón de añadir un producto al carrito, se generará una cookie en la que se añade el producto

* Implementa el **formulario de compra**. Al acceder a la página, el servidor sabrá los productos que se quieren comprar porque tiene acceso al carrito. Al enviar los datos del formulario el servidor generará una página indicando todo lo que se ha comprado y confirando los datos recibidos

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
