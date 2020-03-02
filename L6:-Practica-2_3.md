![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L04/Portada/Portada.png)

# Sesión Laboratorio 6: Práctica 2-3

* **Tiempo**: 2h
* **Fecha**: Lunes, 2 de Marzo de 2020
* **Objetivos de la sesión**: 
  * Aprender a usar formularios básicos en Django

## Contenido 

* [Introducción](#introducci%C3%B3n)
* [Formulario "hola mundo"](#formulario-hola-mundo)  
  * [Vista del pedido](#vista-del-pedido)   
  * [Formulario plantilla](#formulario-plantilla)
  * [Vista de recepción de datos](#vista-de-recepci%C3%B3n-de-datos)  
  * [Seguridad](#seguridad)
* [Actividades NO guiadas](#actividades-no-guiadas)  
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Introducción

Hasta ahora, toda la información siempre ha fluido del **servidor** al **cliente**. El cliente solicita el acceso a una **vista**, y el servidor nos devuelve una página web, **dinámica** o **estática**.

Aprenderemos a hacer lo contrario: enviar datos **desde el cliente al servidor**, utilizando **formularios**

## Formulario "hola mundo"

Para comprender el mecanismo, y verificar en la práctica que funciona, comenzaremos por un **ejemplo muy sencillo**. Enviaremos una **cadena de texto** desde el cliente al servidor. Supondremos que esa información es el nombre de la persona que hace un **pedido** a la tienda

### Vista del pedido

Comenzamos creando una **nueva vista** que llamaremos **formulario1**. Es la vista que nos permite hacer un **encargo** en nuestra tienda. Esta vista la crearemos a través de la plantilla **formulario1.hmtl**

En el fichero **mi_tienda/views.py** añadimos la función de la vista:


```python3
def formulario1(request):
    return render(request, 'formulario1.html', {})
```

Como es un ejemplo muy sencillo, en la plantilla no vamos a incluir **ninguna variable**, por eso el último parámetro es {} (un dicccionario vacío)

En el fichero **mi_tienda/urls.py** añadimos esta nueva vista, para que llame a la función **formulario1()**

```python3
from django.urls import path

# -- Importar todas las vistas de mi_tienda
from . import views

urlpatterns = [
    # -- Vista pricipal (índice)
    path('', views.index, name='index'),
    path('test1/', views.test1, name='test1'),
    path('test2/', views.test2, name='test2'),
    path('test3/', views.test3, name='test3'),
    path('test4/', views.test4, name='test4'),
    path('test5/', views.test5, name='test5'),
    path('list/', views.list, name='list'),
    path('list2/', views.list2, name='list2'),
    path('toggle/', views.toggle, name='toggle'),
    path('formulario1/', views.formulario1, name='formulario1'),
]
```
### Formulario plantilla

En el fichero **mi_tienda/templates/formulario1.html** colocamos la plantilla del  
formulario html:

```html
<!DOCTYPE html>
<html lang="es" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>Formulario 1</title>
  </head>
  <body>
    <h1>Formulario de Pedido</h1>
    <form  action="/mi_tienda/recepcion1/" method="post">
      {% csrf_token %}
      <label>Nombre de la persona que hace el pedido: <label>
      <input type="text" name="nombre" value="Anonimo" />
      <input type="submit" value="OK" />
    </form>
  </body>
</html>
```
Es un formulario que sólo tiene un **campo de texto** de entada, con el **nombre** de  
la persona a realizar el pedido. A este campo le hemos asignado el nombre "nombre".
Además damos el **valor** por defecto **Anómimo**. Si el usuario  no introduce
introduce ningún valor, este se tomará por defecto

Es importante que el método del **atributo method** tenga el valor **post**, para
que se haga una petición HTTP de tipo POST (la información envaida por el usaurio
  se sitúa en el cuerpo del mensaje de solicitud)

El **atributo action** contiene la URL de la **vista** que se encargará de **recibir los datos**. En  
nuestro ejemplo la llamaremos **recepcion1**

**Lanzamos el servidor** y probamos. Al ir a la url **localhost:8000/mi_tienda/formulario1/**
nos aparece el formulario:

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L06/form-01.png)

Si apretamos en el **botón de OK** para **enviar los datos**, se intenta **conectar** a la vista **/mi_tienda/recepcion1**, que todavía **NO** la hemos creado, por lo que nos saldrá un **mensaje de error**

### Vista de recepción de datos

Necesitamos crear una **vista** que **reciba los datos** del formulario. La llamaremos **recepcion1**. En el fichero **mi_tienda/views.py** colocamos la nueva **función recepcion1()**

```python3
def recepcion1(request):
    # -- Obtener el nombre de la persona
    persona = request.POST['nombre']
    # -- Imprimirlo en la consola del servidor
    print(f" PEDIDO RECIBIDO!!! ----> {persona}")
    return HttpResponse("Datos recibidos!!. Comprador: " + request.POST['nombre'])
```

Lo primero que hace esta función es **leer los datos** que han llegado del **formulario**. Lo hacemos a través del **método POST**, indicando el **nombre del campo** a leer. En nuestro ejemplo es **"nombre"**  

Este nombre lo **imprimimos en la consola**, para verlo en el servidor, y **comprobar** que efectivamente se ha recibido correctametne. Además, creamos un **mensaje de respuesta** con una **mini-página web** que nos **confirma** que ha recibido los datos. Y además nos pone el **nombre** que ha recibido

Añadimos la vista en **mi_tienda/urls.py**:

```python3
from django.urls import path

# -- Importar todas las vistas de mi_tienda
from . import views

urlpatterns = [
    # -- Vista pricipal (índice)
    path('', views.index, name='index'),
    path('test1/', views.test1, name='test1'),
    path('test2/', views.test2, name='test2'),
    path('test3/', views.test3, name='test3'),
    path('test4/', views.test4, name='test4'),
    path('test5/', views.test5, name='test5'),
    path('list/', views.list, name='list'),
    path('list2/', views.list2, name='list2'),
    path('toggle/', views.toggle, name='toggle'),
    path('formulario1/', views.formulario1, name='formulario1'),
    path('recepcion1/', views.recepcion1, name='reception1'),
]
```

Nos **conectamos** al formulario y  **rellenamos** el campo:

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L06/form-02.png)

Al pulsaro **OK** nos aparece la vista que **procesa los datos** y nos envía la **confirmación** de que los ha recibido correctamente

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L06/form-03.png)

En la **consola del servidor** efectivamente vemos la **traza** impresa por la vista recepcion1, con el nombre de la persona que ha hecho el pedido

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L06/form-04.png)

En esta **animación** se muestra el proceso. Si volvemos hacia atrás y **cambiamos el nombre**, se hace un envío nuevo y la página de respuesta muestra el nuevo nombre recibido

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L06/form-05.gif)

### Seguridad

La **vista recepcion1** recibe los datos del usuario, por lo que **NO** es una vista normal. De hecho, si nos intentamos conectar directamente desde el navegador nos saldrá un **mensaje de error**

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L06/form-06.png)

A esta vista sólo podemos acceder atraváes del **atributo action** que hemos colocado en el formulario

Para evitar [ataques CRSF](https://es.wikipedia.org/wiki/Cross-site_request_forgery) y que no nos inyecten datos no deseado en el servidor, en la **plantilla del formulario** hay que incluir siempre esta **instrucción**:

```
{% csrf_token %}
```

Esto genera un **token** y sólo permite recibir datos de aquellos clients que tengan ese token

## Actividades NO guiadas

Ya tenemos todos los ingredientes para terminar la práctica 2. 

* Repasa la especificación de la práctica y continúa implementando lo que te falta
* Para implementar el **formulario de pedido tendraś que modificar el **modelo de datos** para añadir una nueva clase que sea **Pedido**, que contenga al menos dos campos: El nombre de la **persona** que hace el pedido y el nombre del **artículo solicitudo**. En una aplicación real habría más información: dirección de envío, forma de pago, etc... En esta práctica, basta con implementar al menos esos dos campos, y que se **inserten** en la **base de datos**

¡¡A por ello!!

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
