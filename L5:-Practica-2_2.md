![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L04/Portada/Portada.png)

# Sesión Laboratorio 5: Práctica 2-2

* **Tiempo**: 2h
* **Fecha**: Lunes, 24 de Febrero de 2020
* **Objetivos de la sesión**: 
  * Aprender sobre el modelo de datos
  * Trabajar con nuestra base de datos
  * Acceder a la web de administració de la base de datos
  * Hacer vistas que accedan a la base de datos

## Contenido 

* [Introducción](#introducci%C3%B3n)
* [Modelo de datos](#modelo-de-datos)
  * [Creando la base de datos](#creando-la-base-de-datos)
  * [Introduciendo productos en la base de datos](#introduciendo-productos-en-la-base-de-datos)  
  * [Leyendo los productos de la base de datos](#leyendo-los-producto-de-la-base-de-datos)  
* [Usando la APP de administración de la base de datos](#usando-la-app-de-administraci%C3%B3n-de-la-base-de-datos)  
  * [Creando el usuario administrador](#creando-el-usuario-administrador)  
  * [Viendo y modificando los productos](#viendo-y-modificando-los-productos)  
* [Vista para mostrar los productos](#vista-para-mostrar-los-productos)
  * [Listado de productos a partir de una plantilla](#listado-de-productos-a-partir-de-una-plantilla)
* [Actividades NO guiadas](#actividades-no-guiadas)
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Introducción

En Django todo gira en torno al **modelo de datos**. A partir de este modelo se configura la **base de datos** y se generan scripts para trabajar con ellos. Las **vistas** dependen de ese modelo de datos

### Modelo de datos

En nuestra tienda tendremos **productos**, con sus **nombres**, **descripciones**, **precios**, **descuentos**, etc... es decir, que tenemos que **modelar los datos** que vamos a usar, y que se guardan en una **base de datos** a la que accederán nuestros programas en python

#### Creando la base de datos

Los **datos** los definimos en el fichero **mi_tienda/models.py**. Vamos a hacer un ejemplo en el que trabajaremos con productos con los siguientes datos: **Nombre**, **precio** y el **stock** disponible

Creamos la **clase Producto** y dentro de ella definimos estos tres campos, de la siguiente manera:

```python3
from django.db import models

class Producto(models.Model):
    """Modelo de datos de mis productos"""

    nombre = models.CharField(max_length=50)
    stock = models.IntegerField(default=0)
    precio = models.FloatField()

    # -- Usamos el nombre para identificar
    # -- el producto
    def __str__(self):
        return self.nombre
```

En la clase producto hemos **implementado** el método \_\_str\_\_(self), que un **método reservado** que usa python para obtener una **cadena** que represente a ese objeto. Nosotros elegimos como cadena el **nombre del producto**

Para **aplicar** los cambios, y que se **configure** la base de datos con **nuestro modelos**, hay que ejecutar **dos comandos**. Primero este:

```
python3 manage.py makemigrations
```

En la consola veremos esto:

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L05/db-01.png)

Y ahora el que lo vuelca todo a la **base de datos**:

```
python3 manage.py migrate
```

Nos aparecerá esto:

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L05/db-02.png)

No sólo se ha creado la base de datos de nuestra APP, sino de **todas** las que vienen por defecto en django. Todo queda almacenado en el fichero **db.sqlite3**, que ahora tiene un tamaño de unos 135KB

Cada vez que **hagamos un cambio** en el **modelo de datos**, añadiendo o eliminando campos, tendremos que ejecutar estos dos comandos

#### Introduciendo productos en la base de datos

Para que funcione nuestra tienda tenemos que introducir algunos **artículos de prueba** en la **base de datos**. Primero lo haremos directamente desde una **consola Python**, para comprender cómo funciona. Luego lo haremos desde la **aplicación de administración** de Django. Ejecutamos el siguiente **comando**:

```
python3 manage.py shell
```

Esto nos abre una **consola de python** con todas las **bibliotecas** de django ya **accesibles**

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L05/db-03.png)

Lo primero que hacemos es **importar** nuestra **clase Producto**:

```python3
from mi_tienda.models import Producto
```

Ahora introducimos nuestro **primer artículo** invocando al **constructor** de la **clase Producto**. En este ejemplo estoy haciendo una tienda de "chips". Uno de ellos es una FPGA, de las que hay 3 en stock y su precio es de 6.3€

```python3
In [2]: p1 = Producto(nombre="FPGA", stock=3, precio=6.3)
```

Esto nos ha creado el **objeto p1**, que es nuestro **artículo**. Podemos acceder a su información escribiendo su nombre seguido de un punto y el nombre de los campos creados:

```python3
In [5]: p1.nombre
Out[5]: 'FPGA'

In [6]: p1.stock
Out[6]: 3

In [7]: p1.precio
Out[7]: 6.3
```

Para **grabar** el artículo en la base de datos ejecutamos el **metodo save()**:

```python3
In [8]: p1.save()
```

Introducimos dos artículos más, y los **grabamos**:

```
p2 = Producto(nombre="risc-v", stock=10, precio=5.8)
p3 = Producto(nombre="7400", stock=5, precio=0.30)
p2.save()
p3.save()
```

Salimos de la consola con el comando **exit()**. En nuestra base de datos ya tenemos guardados tres productos, con los que jugaremos

#### Leyendo los producto de la base de datos

La **lectura de la base de datos** la podemos hacer desde la propia consola, para comprobar que está todo OK. Luego integraremos el código en nuestra propia vista de Django. **Arrancamos** una consola

```
python3 manage.py shell
```

* **Cargamos** nuestro modelo de datos:

```python3
from mi_tienda.models import Producto
```

* Para leer todos los productos que tenemos guardados, usamos el siguiente comando:

```python3
productos = Producto.objects.all()
```

Esto nos devuelve una **lista de objetos**. Si tecleamos directamente la **variable productos** y le damos al Enter, veremos los tres productos que tenemos introducidos hasta el momento:

```python3
In [3]: productos
Out[3]: <QuerySet [<Producto: FPGA>, <Producto: risc-v>, <Producto: 7400>]>
```
Vamos a ver más información sobre el primer producto:

```python3
In [4]: productos[0].nombre
Out[4]: 'FPGA'

In [5]: productos[0].precio
Out[5]: 6.3
```

La **cantidad total** de productos diferentes que tenemos en la base de datos lo podemos conocer llamando al **método count()** de productos:

```
In [6]: productos.count()
Out[6]: 3
```
## Usando la APP de administración de la base de datos

Para **administrar** la **base de datos**, es mucho más sencillo a través de una **interfaz gráfica** que desde la consola de python. Django incluye una **APP de administración**, que está instalada por defecto. 

Lanzamos el servidor:

```
python3 manage.py runserver
```

Ahora vemos que el mensaje rojo que aparecía antes ya ha desaparecido:

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L05/admin-01.png)

Entramos en la **URL de administración** de nuestro proyecto: **localhost:8000/admin**

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L05/admin-02.png)

Nos pide un login y un password. Tenemos que crear primero a un **usuario administrador**

### Creando el usuario administrador

El **usuario administrador** de la base de datos lo creamos con este comando:

```
python3 manage.py createsuperuser
```

Nos pide el **nombre de usuario**, el **correo** y la **clave**. Como es una prueba, usaremos **admin**, **admin@example.com** y como **clave admin**.  Puesto que se trata de una **clave muy débil**, nos aparece un mensaje de advertencia. Como estamos haciendo pruebas, lo ignoramos

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L05/admin-04.png)

Para que desde esta **App de administración** podamos **gestionar** los datos de nuestra **tienda**, los tenemos que **registrar** en el fichero **mi_tienda/admin.py**. En nuestro ejemplo será la **clase Producto**

```python3
# -- Fichero mi_tienda/admin.py
from django.contrib import admin
from mi_tienda.models import Producto

admin.site.register(Producto)
```

Ahora ya nos podemos conectar a la **APP de administración**. Introducimos el **usuario** y el **password** (admin/admin) y **¡estamos dentro!**

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L05/admin-05.png)

Nos aparecen los **datos** de mi_tienda: **Productos**

### Viendo y modificando los productos

Pinchamos en la **opción Productos**, y se nos abre la **vista de administración** de los Productos de mi tienda. Y ahí podemos ver todos los que habíamos introducido

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L05/admin-06.png)

Vamos a añadir un **nuevo producto**. Simplemente pinchamos en el botón superior derecho que pone **ADD PRODUCT +**. Nos aparece un **vista nueva** donde introducimos la **información** de nuestro producto

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L05/admin-07.png)

Pulsamos en **SAVE**. Nos aparece la ventana anterior con todos los productos, incluido el nuevo

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L05/admin-08.png)

Repetimos el proceso **añadiendo** un producto nuevo: "Borrame" para hacer pruebas de borrado. Una vez añadido, lo vemos en la vista de productos. Para **borrarlo**, lo **seleccionamos** y desplegamos el menú que pone **actions**. Ahí elegimos la opción **Delete**

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L05/admin-09.png)

Luego pinchamos en el botón que pone **GO** y nos aparece la **vista de confirmación del borrado**

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L05/admin-10.png)

Pulsamos en el **botón Rojo**. Estamos seguros de que queremos **borrar** el elemento

Los aparecela otra vez la **vista de los productos** de mi tienda, con un mensaje de **confirmación** de que se ha borrado el elemento. Y efectivamente ya no lo vemos

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L05/admin-11.png)

**¡Ya sabemos añadir y borrar productos cómodamente de nuestra tienda!** 🙂

## Vista para mostrar los productos

Ya podemos crear nuestra primera **vista** para **leer los productos** de la **base de datos** y mostrarlos al usuario. Generaremos una **página dinámica muy básica** (por no llamarla cutre 😂😂), sin plantillas, para probar

En el fichero **mi_tienda/views.py** añadimos este código (junto a las vistas de pruebas que ya teníamos:

```python3
from mi_tienda.models import Producto

def list(request):
    productos = Producto.objects.all()
    html = "<h2>Listado de articulos</h2>"
    for prod in productos:
        print(prod.nombre)
        html += '<p>'+ prod.nombre + ' ' + str(prod.precio) + '<p>'
    return HttpResponse(html)
```

Para acceder a la base datos **importamos** el modelo de datos: **Producto**. Luego leemos todos los productos en la **varaible productos** y después **iteramos** por todos los productos, generando un **párrafo HTML** con el nombre del **producto** y su **precio**. Finalmente **enviamos le mensaje HTML** de respuesta

En el fichero **mi_tienda/urls.py** añadimos la URL de esta nueva vista, que llamaremos **list**, por ejemplo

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
```

**Lanzamos** el servidor y nos **conectamos** a nuestra vista **localhost:8000/mi_tienda/list**

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L05/vista-01.png)

¡Ahí tenemos nuestros productos! 🙂

#### Listado de productos a partir de una plantilla

Vamos a hacer los mismo pero desde una **plantilla**. Para probar, creamos la **vista list2** en el fichero **mi_tienda/views.py**

```python3
def list2(request):
    productos = Producto.objects.all()
    return render(request, 'listado.html', {'productos':productos})
```

Hemos obtenido la **variable productos**, con la lista de **todos** los productos en la **base de datos**. Esa variable se la pasamos a nuestra **plantilla** almacenada en **listado.html**

```html
<!DOCTYPE html>
  <html lang="es" dir="ltr">
    <head>
      <meta charset="utf-8">
      <title>Listado</title>
    </head>
    <body>
      <h1>Listado de productos</h1>
      <ul>
      {% for prod in productos %}
          <li>{{ prod.nombre }}: --> Precio: {{prod.precio}}</a></li>
      {% endfor %}
      </ul>
    </body>
  </html>
```

Fíjate que estamos usando **dos instrucciones especiales** en la plantilla, delimitadas por **{%** y **%}**. Con ellas definimos un **bucle** que recorra todos los productos. Para cada producto generamos la **etiqueta HTML li**, con el nombre del producto y su precio, obtenidas a partir de las variables **prod.nombre** y **prod.precio**

En el fichero **mi_tienda/urls.py** añadimos la **vista list2** y probamos desde el **navegador**, conectándonos a **localhost:8000/mi_tienda/list2**

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L05/vista-02.png)

Y nos aparecen todos los productos. Pero esta vez, todo generado a partir de la **plantilla listado.html**

Ya tenemos **casi TODOS los ingredientes** para desarrollar nuestra tienda. ¡A por ella!

## Actividades NO guiadas

Continúa trabajando en tu tienda. Crea el **modelo de datos** de tus productos y genera una **vista para cada uno** de ellos, lleyendo la información de la **base de datos**

También haz una vista que **liste todos tus productos**, añadiendo algunas imágenes y estilo (para que la vista no sea tan cutre)

En este **tutorial de Django** puedes contrar más información: https://docs.djangoproject.com/en/2.2/intro/tutorial02/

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
