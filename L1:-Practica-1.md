![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L01/Portada/Portada.png)

# Sesión Laboratorio 1: Práctica 1-1

* **Tiempo**: 2h
* **Fecha**: Lunes, 27 de Enero de 2020
* **Objetivos de la sesión**: 
  * Puesta en marcha del repositorio de Github
  * Toma de contacto con node
  * Poner en marcha un servidor web muy básico

## Contenido 

* [Enunciado Práctica 1-1](https://github.com/myTeachingURJC/2019-2020-LTAW/wiki/L1:-Practica-1#enunciado-pr%C3%A1ctica-1)   
  * [Componentes obligatorios](#componentes-obligatorios)  
* [Herramientas](https://github.com/myTeachingURJC/2019-2020-LTAW/wiki/L1:-Practica-1#herramientas)  
* [Preparando el entorno de Github](#preparando-el-entorno-de-github)  
  * [Clonando el repositorio](#clonando-el-repositorio)  
  * [Haciendo una modificación](#haciendo-una-modificaci%C3%B3n)  
* [Toma de contacto con node.js](#toma-de-contacto-con-nodejs)  
  * [Arrancando node.js: Modo intérprete](#arrancando-nodejs-modo-int%C3%A9rprete)  
  * [Probando el "Hola mundo"](#probando-el-hola-mundo)  
  * [Mi primer proyecto nodejs](#mi-primer-proyecto-nodejs)  
  * [npm start: Añadiendo script de arranque](#npm-start-a%C3%B1adiedo-script-de-arranque)  
* [Mi primer servidor web](#mi-primer-servidor-web)  
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Enunciado Práctica 1

Construir un **servidor web** usando **Node.js**, que sirva las páginas de la **web de una tienda**. Las páginas serán **estáticas** (en HTML), y consistirán en textos e imágenes, compartiendo una **hoja de estilo**. La tienda debe tener al menos **3 productos**

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L01/intro-02.png)

El servidor es un **programa**, escrito en node.js (javascript). **Recibe peticiones** de los clientes, que tiene que atender. Debe detectar qué es lo que pide el cliente, acceder al **sistema de ficheros** local, **localizar** el recurso pedido y **devolverlo**. Si se accede a un recursos no existente deberá generar una **respuesta de error**

### Componentes obligatorios

* Usar el **módulo http** de Node.js
* Documentos HTML, horas de estilo (.css) e imágenes

## Herramientas

Las **herramientas** que usaremos serán el [editor Atom](https://atom.io/), el [navegador Firefox](https://www.mozilla.org/es-ES/firefox/), [Github](https://github.com) y [Node.js](https://nodejs.org/es/) (V13.6)

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L01/intro-01.png)

## Preparando el entorno de Github

* Deberás tener una cuenta en [Github](https://github.com/). Envía tu **nombre real** y tu **usuario de github** en la respuesta al post del Foro en Aula Virtual titulado: "Tu cuenta de github"

* **Prepara el respositorio de trabajo**. Este es el repositorio **plantilla**: [2019-2020-LTAW-Practicas](https://github.com/myTeachingURJC/2019-2020-LTAW-Practicas). Entra en su web y pincha en el botón verde que dice **Use this template**

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L01/github-01.png)

Como nombre del repositorio usa el **mismo** de la plantilla: **2019-2020-LTAW-Practicas**. Añade opcionalmente una descripción y pincha en el botón verde: **Create Repository from Template**

En unos segundos se te creará un repositorio en **tu cuenta de github** con la estructura del repositorio plantilla

* Entra en **tu página principal de github** y localiza el repositorio recién creado: **2019-2020-LTAW-Practicas**

### Clonando el repositorio

Github lo podéis manejar como queráis. En esta **primera sesión** os haré en vivo un **mini-tutorial** de cómo manejar **Github desde el Atom**. Esto ya lo hicimos el año pasado en la asignatura de CSAAI, pero lo recordaremos. Podéis encontrar más información en este enlace: [CSAAI: Atom y Github](https://github.com/myTeachingURJC/2019-2020-CSAAI/wiki/L1:Practica-1#atom-y-github)  

### Haciendo una modificación

Una vez **clonado** nuestro directorio de trabajo, el **Atom** abrirá el proyecto y se nos mostrará su estructura en la izquierda:

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L01/github-02.png)

Desplegamos la **carpeta P1** y pinchamos en el fichero **README.md** para editarlo. Escribirmos una línea de texto y grabamos el fichero

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L01/github-03.png)

En el Atom nos aparecerá en **color Naranja**, indicando que está modificado con respecto al que tenemos en la última versión de nuestro repo

Pinchamos en el **botón** de la esquina inferior derecha, que dice **Git**, para desplegar el panel de acceso a Github

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L01/github-04.png)

Hacemos **doble click** en el fichero **README.md** (en el panel de la derecha) para indicar que aceptamos las modificaciones del fichero. Escribimos un comentario en la caja que pone **Commit message**

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L01/github-05.png)

Pinchamos en **Commit to master** para introducir la modificación en el **respositorio local**. Ahora el fichero README.md dejará de estar en Naranja, porque es la última versión

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L01/github-06.png)

Por último **subimos** los cambios al **repositorio remoto**, pinchando en **Push**. Si es la primera vez, nos pedirá el usuario y clave de github. El resto de veces lo recordará. En la **web de github** de nuestro repositorio de trabajo veremos los cambios introducidos

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L01/github-07.png)

¡Ya tenemos el entorno listo para empezar! 🙂

## Toma de contacto con node.js

Nuestro **servidor web** lo programaremos en **javascript**, usando [node.js](https://nodejs.org). Lo primero que haremos será familiarizarnos con esta herramienta

### Arrancando Node.js: Modo intérprete

* **Comprobación de la versión**. Vamos a comprobar que tenemos correctamente instalado node, y saber qué versión es   

**Abrir** un terminal y **ejecutar** el comando:

```
$ node -v
v13.6.0
```
  También comprobaremos si la **herramienta npm** (gestor de paquetes) está instalada, y qué versión es:

```
$ npm -v
6.13.4
```

Node.js es un **intérprete** (igual que python). Podemos pasarle el fichero **javascript** que queremos que ejecute, o bien podemos hacer pruebas en **modo interactivo**

* **Lanzamos node**. Nos aparecerá un prompt ">" donde podemos escribir directamente código en **javascript**

```
$ node
> 
```

* **Nuestra primera instrucción**.  Probamos a **imprimir un mensaje** en la consola. Una forma de hacerlo es con el método **console.log()**

```js
> console.log("hola")
hola
undefined
>
```

La función **console.log()** añade siempre al final un **retorno de línea**. También podemos imprimir información en la consola usando el método **process.stdout.write()**

```js
> process.stdout.write("hola\n")
hola
true
>
```

Para **salir del modo interactivo** escribirmos el **comando .exit** o bien le damos a **control-C** dos veces (En las máquinas Linux también salimos apretando **control-D**)

```
> .exit
obijuan@Dagobah:~/develop/2019-2020-LTAW-Practicas/P1$
```

### Probando el "Hola mundo"

Escribimos el siguiente programa **hola mundo** en el fichero **hello.js**

```javascript
//-- Programa hola mundo en node.js
console.log("¡Hola mundo!");

//-- Otra forma de imprimir
process.stdout.write(".......\n")
```

Y lo **ejecutamos** así:

```js
$ node hello.js 
¡Hola mundo!
.......
$
```

También lo podemos arrancar en **modo interactivo** con la orden **.load hello.js**

```js
$ node
> .load hello.js
//-- Programa hola mundo en node.js
console.log("¡Hola mundo!");
//-- Otra forma de imprimir
process.stdout.write(".......\n")
 
¡Hola mundo!
.......
true
>
```

### Mi primer proyecto nodejs

Todos los **proyectos en node** incluyen un fichero denominado **package.json** que contiene **información** sobre el proyecto. La información contenido en ese fichero la usa el gestor de paquetes **npm**

En nuestro **proyecto Hola mundo** debemos tener **dos ficheros** al menos:

* **hello.js**
* **package.json**

Un ejemplo de **package.json** es este (está en [formato JSON](https://es.wikipedia.org/wiki/JSON))

```json
{
  "name": "hello",
  "description": "Proyecto hola mundo",
  "keywords": [
    "ltaw",
    "test"
  ],
  "version": "0.0.1",
  "author": "Juan Gonzalez-Gómez (Obijuan)",
  "main": "hello.js",
  "devDependencies": {},
  "license": "GPL-3.0",
  "repository": {
    "type": "git",
    "url": "https://github.com/Obijuan/2019-2020-LTAW-Practicas.git"
  }
}
```

La herramienta **npm** nos **instala las dependencias** necesarias, y nos **comprueba** si el proyecto es correcto. Ejecutamos este comando:

```
$ npm install
npm notice created a lockfile as package-lock.json. You should commit this file.
up to date in 1.256s
found 0 vulnerabilities
$
```

En nuestro caso, **NO** nos instala nada porque no tenemos dependencias. Cualquier error de sintaxis en el fichero package.json se mostrará en la consola, bien como warning o bien como error

También es posible crear un proyecto desde cero llamando al comando **npm init**. Nos hace preguntas y nos **genera automáticamente** el fichero **packages.json**

### npm start: Añadiedo script de arranque

Los proyectos de **node.js** típicamente se usan mediante estos **dos comandos**:

* **npm install** --> Comprueba el proyecto e **instala** todas las **dependencias** necesarias
* **npm start** --> **Ejecuta** el proyecto

En el fichero **package.json**, podemos añadir la **entrada scripts** donde definir cómo arranca nuestro programa, o cómo se realizan **tests**. Añadiremos el objetivo *start* para ejecutar nuestro programa hola mundo, y el objetivo *test* que simplemente llama a node con la opción -v:

```json
{
  "name": "hello",
  "description": "Proyecto hola mundo",
  "keywords": [
    "ltaw",
    "test"
  ],
  "version": "0.0.1",
  "author": "Juan Gonzalez-Gómez (Obijuan)",
  "main": "hello.js",
  "devDependencies": {},
  "license": "GPL-3.0",
  "repository": {
    "type": "git",
    "url": "https://github.com/Obijuan/2019-2020-LTAW-Practicas.git"
  },
  "scripts": {
    "start": "node hello.js",
    "test": "node -v"
  }
}
```

Ahora ejecutamos el hola mundo scribiendo el comando "npm start":

```
$ npm start

> hello@0.0.1 start /home/obijuan/develop/2019-2020-LTAW-Practicas/P1
> node hello.js

¡Hola mundo!
.......
$
```

y probamos también el **objetivo test**:

```
$ npm test

> hello@0.0.1 test /home/obijuan/develop/2019-2020-LTAW-Practicas/P1
> node -v

v13.6.0
$
```

¡Ya tenemos nuestro primero proyecto "Hola mundo" funcionando en node! 🙂

**Movemos** los ficheros **package.json** y **hello.js** al **directorio hola_mundo**, y lo **subimos** al repositorio

## Mi primer servidor web

Dentro de la **carpeta P1** creamos los siguientes ficheros:

* **package.json**

```json
{
  "name": "web-server",
  "description": "Servidor web hola mundo",
  "keywords": [
    "ltaw",
    "test"
  ],
  "version": "0.0.1",
  "author": "Juan Gonzalez-Gómez (Obijuan)",
  "main": "server.js",
  "devDependencies": {},
  "license": "GPL-3.0",
  "repository": {
    "type": "git",
    "url": "https://github.com/Obijuan/2019-2020-LTAW-Practicas.git"
  },
  "scripts": {
    "start": "node server.js",
    "test": "node -v"
  }
}
```

* **server.js**

```js
//-- Puerto donde recibir las peticiones
const PUERTO = 8080;

//-- Modulo http
const http = require('http');

console.log("Arrancando servidor...")

//-- Funcion para atender a una Peticion
//-- req: Mensaje de solicitud
//-- res: Mensaje de respuesta
function peticion(req, res) {

  //-- Peticion recibida
  console.log("Peticion recibida!")

  //-- Crear mensaje de respuesta
  res.writeHead(200, {'Content-Type': 'text/html'});
  res.end('Hello World!');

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

Este es un servidor web "Hola mundo", que lo único que hace es generar una **respuesta en HTML** cada vez que recibe una **petición** en el **puerto 8080**

Lo arrancamos con **npm start**:

```
$ npm start

> web-server@0.0.1 start /home/obijuan/develop/2019-2020-LTAW-Practicas/P1
> node server.js

Arrancando servidor...
Servidor LISTO!
Escuchando en puerto: 8080
```

Esto lanza el **servidor web**. Ahora desde el **navegador local** nos conectamos a la URL: [http://localhost:8080/](http://localhost:8080/). En el navegador veremos el texto "Hello world!"

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L01/server-01.png)

En la terminal veremos el mensaje **"Petición recibida"** cada vez que un **cliente** se conecta:

```
$ npm start

> web-server@0.0.1 start /home/obijuan/develop/2019-2020-LTAW-Practicas/P1
> node server.js

Arrancando servidor...
Servidor LISTO!
Escuchando en puerto: 8080
Peticion recibida!
Peticion recibida!
Peticion recibida!
Peticion recibida!
Peticion recibida!
Peticion recibida!
Peticion recibida!

```

Para **detener** el servidor, pulsamos **control-C** desde el terminal donde lo hemos lanzado

Este ni servidor web básico **responde siempre lo mismo** a cualquier petición. No distigue entre los objetos solicitados, ni genera mensajes de error. Es un servidor happy 🙂

En esta **animación** se resume el proceso completo

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L01/server-02.gif)

**Sube** los ficheros a tu **repositorio de trabajo**

## Actividades no guiadas

Esta práctica ha sido de **toma de contacto**. El servidor que hemos puesto a funcionar recibe peticiones, pero **no procesa nada** todavía. **Estudia el código** de este mini-servidor. Alguna de las cosas que tendrá que hacer es:

* Obtener la petición exacta (¿Qué recurso me está pidiendo el cliente?)
* Acceder al sistema de ficheros para obtener el recurso pedido
* Generar un mensaje de respuesta devolviendo el recurso pedido
* Generar un mensaje de respuesta de error si no se ha encontrado el recurso solicitado

Todavía no sabemos hacerlo, pero piénsalo. Intenta encontrar en qué parte del código habría que hacer cada cosa 

La **documentación** sobre el [modulo http de nodejs la puedes encontrar aquí](https://nodejs.org/api/http.html)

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
