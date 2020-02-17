![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L04/Portada/Portada.png)

# Sesión Laboratorio 4: Práctica 2-1

* **Tiempo**: 2h
* **Fecha**: Lunes, 17 de Febrero de 2020
* **Objetivos de la sesión**: 
  * Toma de contacto con django
  * Crear el primer proyecto "Hola mundo", desde cero, creando URLs y usando plantillas
  * Prueba de páginas estáticas y dinámicas

## Contenido 

* [Enunciado práctica 2](#enunciado-pr%C3%A1ctica-2)
* [Introducción](#introducci%C3%B3n)
* [Puesta en marcha](#puesta-en-marcha)
  * [Comprobando la Instalación de django](#comprobando-la-instalaci%C3%B3n-de-django)
  * [Proyecto "hola mundo"](#proyecto-hola-mundo)
  * [Creando una aplicación: mi_tienda](#creando-una-aplicaci%C3%B3n-mi_tienda)
  * [Creando la vista índice](#creando-la-vista-%C3%ADndice)
  * [Ligando las URLs a las vistas](#ligando-las-urls-a-las-vistas)  
  * [Añadiendo mi tienda en settings.py](#a%C3%B1adiendo-mi-tienda-en-settingspy)  
  * [Probando mi tienda por primera vez](#probando-mi-tienda-por-primera-vez)
* [Accediendo a recursos estáticos](#accediendo-a-recursos-est%C3%A1ticos)  
* [Páginas dinámicas](#p%C3%A1ginas-din%C3%A1micas)
  * [Generación de la página desde cero](#generaci%C3%B3n-de-la-p%C3%A1gina-desde-cero)  
  * [Generación con plantilla en el código](#generaci%C3%B3n-con-plantilla-en-el-c%C3%B3digo)  
  * [Generación con plantilla desde fichero](#generaci%C3%B3n-con-plantilla-desde-fichero)  
  * [Función Render: Simplificando todo](#funci%C3%B3n-render-simplificando-todo)
  * [Accediendo a los recursos estáticos desde la plantilla](#accediendo-a-los-recursos-est%C3%A1ticos-desde-la-plantilla)  
* [Actividades NO guiadas](#actividades-no-guiadas)
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Enunciado Práctica 2

Crear una **tienda** usando [django](https://www.djangoproject.com/). La versión que utilizaremos será la **2.2.10**, que es la última **estable** (LTS), y funciona sobre **python3**

La tienda al menos **debe incluir** los siguientes elementos:  

* Al menos **3 productos** diferentes (puede ser la misma tienda que la práctica 1)
* El sitio debe generar **varias vistas**: la general, sólo producto-1, sólo producto-2, sólo producto-3, los resultados de las búsquedas, etc...
* Se deben utilizar **plantillas** para generar los contenidos dinámicos concretos
* El cliente debe poder **rellenar un formulario** para relizar un pedido concreto, que se recibe en el servidor y se inserta en la base de datos
* Diseña los **modelos de datos** y la aplicación de la tienda
* Como base de datos usaremos **SQLite**

## Introducción

Para realizar **aplicaciones web profesionales** se utilizan *frameworks* de desarrollo que nos proporcionan una **API** que facilita mucho su programación. No nos programamos un servidor web desde cero, sino que usamos la API del framework. 

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L04/intro-01.png)

El framework que vamos a usar en esta práctica es [Django](https://www.djangoproject.com/), que es **software libre** y podemos instalar en cualquier servidor para hacer aplicaciones web profesionales. El lenguaje en el que programaremos será **python** (python3)

## Puesta en marcha

Comenzamos con la **puesta en marcha** django, comprobando que tenemos la versión correcta y creando nuestro primer **proyecto Hola mundo**

### Comprobando la instalación de Django

Una vez instalado django nos aseguramos de que está **correctamente instalado.** Abrimos un **terminal** y ejecutamos el siguiente **comando**:

```
$ django-admin --version
2.2.10
```

Es importante fijarse en la **versión**. Los dos primeros números deben ser **2.2**

También nos aseguramos que tenemos acceso a los **módulos de django** desde el intérprete de **python3**

```
$ python3
Python 3.6.9 (default, Nov  7 2019, 10:44:02) 
[GCC 8.3.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import django
>>> django.VERSION
(2, 2, 10, 'final', 0)
>>> 
```

¡Ya lo tenemos **todo listo** para crear nuestro primero proyecto!

### Proyecto Hola mundo 

Un **proyecto web** creado con Django en realidad es la **suma de muchas aplicaciones**. Podemos tener la tienda, un blog, una encuesta... de forma que sean modulares y las podamos integrar fácilmente en otros proyectos

Vamos a crear un **proyecto nuevo**, desde cero, que llamaremos **mi_proyectoweb**. Nos vamos a la carpeta **2019-2020-LTAW-Practicas/P2** y escribimos

```
django-admin startproject mi_proyectoweb
```

Se crea la carpeta **mi_proyectoweb**. Si nos metemos dentro vemos lo siguiente:

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L04/intro-02.png)

Hay otra carpeta que se llama igual: **mi_proyectoweb** y el fichero **manage.py**. 
La **estructura de directorios** que tenemos hasta ahora es la mostrada en esta imagen:

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L04/intro-03.png)

Abrimos un **terminal** en la carpeta donde está el fichero manage.py y ejecutamos este comando para lanzar el servidor:

```
python3 manage.py runserver
```

En la **consola** veremos que aparecen estos **mensajes**. De momento **NO** hacemos caso del mensaje que sale en rojo

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L04/intro-05.png)

Desde el **navegador** nos conectamos a **localhost:8000** y comprobamos que está funcionando correctamente. Django nos está mostrando la **página de depuración** para ver que todo está correcto

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L04/intro-04.png)

En la carpeta **mi_proyectoweb** superior, vemos que ha aparecido un fichero nuevo: **db.sqlite3**. Ahí es donde se almacenará la **base de datos** con los productos de nuestra tienda

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L04/intro-06.png)

### Creando una aplicación: mi_tienda

Dentro de nuestro proyecto podemos tener **varias aplicaciones web**. Una de ellas será **la tienda**. La llamaremos **mi_tienda**. Para crearla, entramos en el directorio **mi_proyectoweb**, donde se encuentra el fichero **manage.py** y **ejecutamos** el siguiente comando:

```
python3 manage.py startapp mi_tienda
```

Nos aparecerá una **nueva carpeta**: mi_tienda, al mismo nivel que **manage.py**

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L04/intro-07.png)

Y esta es la nueva **estructura de los directorios**:

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L04/intro-08.png)

La estructura inicial de nuestra tienda ya está creada. Lo siguiente es **editar los ficheros python** para crear las **vistas de** la tienda

### Creando la vista índice

Las **páginas** mostradas en Django se denominan **vistas**. Son **páginas dinámicas** generadas a partir de **plantillas**, la **base de datos** y **variables**

Las vistas las implementamos mediante **funciones python**, que se **llaman automáticamente** según el recurso recibido en la **URL**

Todas las **vistas** de **mi_tienda** las implementamos en el fichero **mi_tienda/views.py**

Empezamos con la creación de la **vista INDICE**, que simplemente nos mostrará un mensaje

```python3
# -- Fichero mi_tienda/views.py
from django.http import HttpResponse

# -- Vista principal de mi tienda
# -- El nombre de la vista puede ser cualquiera. Nosotros lo hemos
# -- llamado index, pero se podría haber llamado pepito
def index(request):
    return HttpResponse("Hola! esta es la página principal de Mi tienda!")
```

Cada vez que alguien coloque la **URL de mi página índice** en el navegador, django **pasará el control** a esta función index (es mi función de retrollada). Como parámetro recibe el **mensaje HTTP de solicitud**. Devolvemos un **mensaje HTTP de respuesta** en cuyo cuerpo colocamos el texto que queremos mostrar

Esto es similar a lo que ya habíamos hecho con node.js, pero ahora desde **python**

### Ligando las URLS a las Vistas

El siguiente paso es establecer la **relación** entre la **URLS** y las **vistas**. Esto lo hacemos en el fichero **mi_tienda/urls.py**. La página índique queremos que sea la propia URL de la mi_tienda, por lo que indicamos que su URL a nivel de mi_tienda sea la cadena vacía "":

```python3
from django.urls import path

# -- Importar todas las vistas de mi_tienda
from . import views

# -- Aquí se definen las URLs de nuestra tienda
# -- Metemos de momento sólo la principal (índice)

urlpatterns = [
    # -- Vista pricipal (índice)
    path('', views.index, name='index'),
]
``` 
El código indicado aquí significa que cada vez que se reciba el **recurso ""** en mi tienda, se llamará a la **función index()** definida en **views.py**. Además se le asigna la etiqueta "index" (name) para que podamos **referenciar**  esta vista desde **nuestras plantillas** (lo veremos más adelante)

Y por último tenemos que ligar la URLs de **mi_tienda** con la **URL global** de **mi_proyectoweb**. Editamos el fichero **mi_proyectoweb/urls.py**

```python3
from django.contrib import admin
from django.urls import include, path

# -- Recursos de mi proyecto web

urlpatterns = [
    # -- Esta es la URL de mi tienda
    path('mi_tienda/', include('mi_tienda.urls')),

    # -- URL de administracion (por defecto en django)
    path('admin/', admin.site.urls),
]
```

Aquí estamos estableciendo cual es el nombre de la URL de acceso a mi tienda: es el terminado en **"mi_tienda/"**. Ahí es donde se incluyen el resto de **URLs exclusivas de mi_tienda**. De momento sólo hemos creado la índicde

Además, django nos incluye por defecto una **applicación de administración**, que se encuentra en la URL termianda en **"admin/"**

### Añadiendo mi tienda en settings.py

Para terminar de configurar la aplicación **mi tienda**, tenemos que añadirla en el **fichero settings.py**. Buscamos la **variable INSTALLED_APPs** y la añadimos al final:

```python3
# Application definition

INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'mi_tienda',
]
```

### Probando mi tienda por primera vez

Ahora **lanzamos el servidor**, ejecutando el siguiente **comando** desde el directorio **P2/mi_proyectoweb**, que es donde se encuentra **manage.py**:

```
$ python3 manage.py runserver
```

Si no hay ningún error sintáctico en los ficheros python creados o editados, en la consola aparecerá el mensaje anterior:

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L04/intro-10.png)


Y si desde un **navegador** accedemos a la URL: [http://localhost:8000/mi_tienda/](http://localhost:8000/mi_tienda/) veremos la página índice de mi tienda

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L04/intro-09.png)

¡Enhorabuena! **¡Acabas de crear tu primera (cutre)web en django!**

## Accediendo a recursos estáticos

Con django podemos hacer dos tipos páginas: las **estáticas** y las **dinámicas**. Las estáticas son como las que hemos usado en la **práctica 1**: son fichero que están **almacenados en el servidor**, y que se sirven tan cual. Los clientes los piden y el servidor los entrega, tal cuales están en el disco, sin modificar. El **código javascript**, las **hojas de estilo css** y las **imágenes** son ejemplos de **recursos estáticos**

Los **recursos estáticos** los almacenamos el directorio **mi_tienda/static**. Creamos este directorio y colocamos en él la siguiente **página de ejemplo**, para nuestras pruebas: [web-estatica.zip](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L04/download/web-estatica.zip). **Descarga** el fichero y descomprímelo en **mi_tienda/static**, o crea los ficheros de forma individual. Su contenido es el siguiente:

* **mi_tienda/static/index.html**

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>Mi tienda</title>
    <link rel="stylesheet" href="css/micss.css">
    <script type="text/javascript" src="mi-js.js" defer>
    </script>
  </head>
  <body>
    <h1>¡Mi tienda estática!</h1>
    <img src="logo-urjc.png" alt="logo de la URJC" id="logo">
    <br>
    <button type="button" id="boton">Click me</button>
    <p>Ejemplo de prueba de una página estática html, con
    css y javascript</p>
    <a href="test1.html">Más información</a>
  </body>
</html>
```
* **mi_tienda/static/test1.html**

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>Artículo 1</title>
    <link rel="stylesheet" href="css/micss.css">
  </head>
  <body>
    <img src="logo-urjc.png" alt="logo de la urjc">
    <p>Esto es una prueba....</p>
    <p>Este contenido está en otra página html</p>
    <a href="index.html">Página principal</a>
  </body>
</html>
```

* **mi_tienda/static/css/micss.css**

```css
body {
  background-color: lightblue;
}

p {
  color: green;
}
```

* **mi_tienda/static/css/mi-js.js**

```js
let boton = document.getElementById('boton')
let img = document.getElementById('logo')

let img_on = true;

boton.onclick= () => {
  if (img_on) {
    img.style.display="None"
    img_on = false
  }
  else {
    img.style.display = "inline"
    img_on = true
  }
}
```

Ahora, **lanzamos el servidor** y nos conectamos con el navegador a la URL: **http://localhost:8000/static/index.html**: 

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L04/static-01.png)

Si pulsamos el **botón**, la imagen desaparecerá. Si lo apretamos de nuevo vuelve a aparecer. Es un ejemplo de que el código **javascrip**t está funcionando bien

En esta **animación** se muestra su funcionamiento

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L04/static-02.gif)

## Páginas dinámicas

En las **páginas dinámicas** el fichero HTML se genera al vuelo. Se puede generar desde 0 o bien leer una plantilla html  para insertar valores en determiandas posiciones

Como ejemplo, vamos a generar **páginas** que incluyan un **número aleatorio**: cada vez que se carga la página este número cambiará. Es simplemente para comprobar que efectivamente son dinámicas. Generaremos estas páginas usando **diferentes métodos**

###  Generación de la página desde cero

El primer método consiste en generar la **página desde cero**, a partir de **código HTML** que tenemos en una cadena. En los lugares que nos interese introducimos la información que queramos

En el fichero **mi_tienda/views.py** introducimos la **función test1**, para la **vista test1**:

```python3
from django.http import HttpResponse
from django.shortcuts import render
from random import randint

# -- Vista principal de mi tienda
# -- El nombre de la vista puede ser cualquiera. Nosotros lo hemos
# -- llamado index, pero se podría haber llamado pepito
def index(request):
    return HttpResponse("Hola! esta es la página principal de Mi tienda!")

# -- Ejemplo de generacion a partir de cadenas con código html
def test1(request):

    # -- Obtener el número aleatorio
    numero = randint(0, 100)

    # Párrafo a insertar
    P = "<p>Numero aleatorio: " + str(numero) + " </p>"

    PAGINA_INI = """
    <!DOCTYPE html>
    <html lang="es" dir="ltr">
      <head>
        <meta charset="utf-8">
        <title>Test1</title>
      </head>
      <body>
        <h1>TEST1</h1>
    """

    PAGINA_FIN = """
      </body>
    </html>
    """
    return HttpResponse(PAGINA_INI + P + PAGINA_FIN)
```

El **mensaje de respuesta** lo construimos nosotros a partir de **código HTML empotrado en cadenas**. Generamos una cadena con el párrafo con el **número aleatorio** y lo añadimos a la cadena original. Creamos otra cadena para completar el código HTML. Y enviamos el mensaje de respuesta con el **método HttpResponse**

En el fichero **mi_tienda/urls.py** añadimos la URL de la nueva vista:

```python3
urlpatterns = [
    # -- Vista pricipal (índice)
    path('', views.index, name='index'),
    path('test1/', views.test1, name='test1'),
]
```

Nos conectamos desde el navegador a la url: **localhost:8000/mi_tienda/test1**. Nos aparece la **página generada al vuelo**, y vemos el número **aleatorio**

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L04/dynamic-01.png)

###  Generación con plantilla en el código

Este mismo ejemplo se puede rehacer utilizando las **plantillas de django** (templates). La idea es la misma que antes, pero es más fácil. Primero se define una cadena con el código HTML, donde se definen nuestras **variables**. En este ejemplo tenemos una única variable: número. Añadimos este código al final de nuestro fichero **mi_tienda/views.py**

```python3
# -- Ejemplo de generacion mediante una plantilla en el código
def test2(request):

    # -- Obtener el número aleatorio
    numero = randint(0, 100)

    PLANTILLA = """
    <!DOCTYPE html>
    <html lang="es" dir="ltr">
      <head>
        <meta charset="utf-8">
        <title>Test2</title>
      </head>
      <body>
        <h1>TEST2</h1>
        <p> Numero aleatorio:  {{numero}} </p>
      </body>
    </html>
    """

    # --Procesar la plantilla
    t = Template(PLANTILLA)

    # -- Crear el contexto: Asignar el numero
    c = Context({'numero': str(numero)})

    # -- Obtener la pagina html final
    html = t.render(c)

    return HttpResponse(html)
```
La plantilla es **HTML**, que contiene un campo genérico **{{numero}}** donde se colocará el número aleatorio. Esta **asociación** entre el número aleatorio y la variable {{numero}} se realiza en el **contexto**. Luego se crea la **página HTML** final a partir de este contexto y se envía al cliente para su **visualización**

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L04/dynamic-02.png)

En el fichero **mi_tienda/urls.py** hemos añadido la **nueva URL test2**

```python3
urlpatterns = [
    # -- Vista pricipal (índice)
    path('', views.index, name='index'),
    path('test1/', views.test1, name='test1'),
    path('test2/', views.test2, name='test2'),
]
```

### Generación con plantilla desde fichero

Las **plantillas** se pueden situar en **ficheros externos**. Creamos el directorio **mi_tienda/templates** y ahí guardamos la plantilla **test.html**:

```html
<!DOCTYPE html>
  <html lang="es" dir="ltr">
    <head>
      <meta charset="utf-8">
      <title>Test3</title>
    </head>
    <body>
      <h1>TEST3</h1>
      <p> Numero aleatorio:  {{numero}} </p>
    </body>
  </html>
```

Creamos la **vista test3**. La nueva **función test3()** es esta:

```python3
# -- Ejemplo de generacion mediante una plantilla en FICHERO
def test3(request):

    # -- Obtener el número aleatorio
    numero = randint(0, 100)

    # -- Leer la plantilla del fichero
    t = get_template('test.html')

    # -- Crear el contexto: Asignar el numero
    c = {'numero': str(numero)}

    # -- Obtener la pagina html final
    html = t.render(c)

    return HttpResponse(html)
```

La plantilla se lee desde el fichero, mediante la función **get_template()**. Luego se aplica el contexto,  se renderiza la página y se envía la respuesta

### Función Render: simplificando todo

El proceso de la **lectura de la plantilla** y **sustitución** de las variables por su valores es una operación tan frecuente que se puede realizar sólo usando la **función render()**

```python3
# -- Ejemplo de uso de la función Render
def test4(request):
    # -- Obtener el número aleatorio
    numero = randint(0, 100)
    return render(request, 'test.html', {'numero':str(numero)})
```

Se le pasa como argumento el **fichero de la plantilla** y el direccionario con las **variables** y sus **valores** para sustituirse en la **plantilla**

### Accediendo a los recursos estáticos desde la plantilla

Como último ejemplo, vamos a hacer **una plantilla** que utilice **recursos estáticos**. Usaremos el mismo ejemplo que hemos usado para la página estática, pero ahora se cargará desde una plantilla. Además sacaremos el **número aleatorio**

Para acceder a cualquier nombre de **recurso estático**, hay que añadir el **prefijo static/**. Desde las plantillas lo hacemos usando esta estructura:  **{% static 'nombre_recursos' %}**

Añadimos la vista **test5:**

```python3
from django.http import HttpResponse
from django.template import Template, Context
from django.template.loader import get_template
from django.shortcuts import render
from random import randint

def test5(request):
    # -- Obtener el número aleatorio
    numero = randint(0, 100)
    return render(request, 'test5.html', {'numero':str(numero)})
```

* **mi_tienda/urls.py**:

```python3
urlpatterns = [
    # -- Vista pricipal (índice)
    path('', views.index, name='index'),
    path('test1/', views.test1, name='test1'),
    path('test2/', views.test2, name='test2'),
    path('test3/', views.test3, name='test3'),
    path('test4/', views.test4, name='test4'),
    path('test5/', views.test5, name='test5'),
]
```

La **plantilla** está en el fichero **templates/test5.html**:

```html
{% load staticfiles %}

<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>MI TIENDA</title>
    <link rel="stylesheet" href="{% static 'css/micss.css'%}">
    <script type="text/javascript" src="{% static 'mi-js.js'%}" defer>
    </script>
  </head>
  <body>
    <p>BIENVENIDO A MI TIENDA con estilo</p>
    <img src="{% static 'logo-urjc.png'%}" alt="NOPE" id="logo">
    <br>
    <button type="button" id="boton">Click me</button>
    <br>
    <p>Numero aleatorio: {{numero}}</p>
    <a href="{% static 'test1.html' %}">Más información</a>
  </body>
</html>
```

Al conectarse con el **navegador** vemos la **página dinámica**:

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L04/dynamic-03.png)

## Actividades NO guiadas

Para seguir **aprendiendo django**, puedes mirar los [tutoriales que tienen en la web oficial](https://docs.djangoproject.com/en/2.2/intro/tutorial01/)

Aquí te proponemos algunos ejercicios para que experimentes:

* Lanza tu tienda y comprueba qué ocurre al acceder a esta URL: [localhost:8000/admin](localhost:8000/admin)
* Añade las vistas para tus 3 productos. La información de momento la puedes cablear en la función de retrollamada. En la próxima sesión se leerán de una base de datos y se mostrarán
* Crea una página estática en la URL About, con la información sobre tu tienda
* Añade una vista que muestra todos los productos. De momento la información la puedes cables. Más adelante mostrará sacará la información de la base de datos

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
