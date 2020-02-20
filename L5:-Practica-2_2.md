![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L04/Portada/Portada.png)

# Sesión Laboratorio 4: Práctica 2-2

* **Tiempo**: 2h
* **Fecha**: Lunes, 24 de Febrero de 2020
* **Objetivos de la sesión**: 
  * 

## Contenido 

* [Introducción](#introducci%C3%B3n)
* [Modelo de datos](#modelo-de-datos)
  * [Creando la base de datos](#creando-la-base-de-datos)
* TODO
* [Actividades NO guiadas](#actividades-no-guiadas)
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Introducción

TODO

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
python manage.py makemigrations
```

En la consola veremos esto:

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L05/db-01.png)

Y ahora el que lo vuelca todo a la **base de datos**:

```
python manage.py migrate
```

Nos aparecerá esto:

![](https://github.com/myTeachingURJC/2019-2020-LTAW/raw/master/L05/db-02.png)

No sólo se ha creado la base de datos de nuestra APP, sino de **todas** las que vienen por defecto en django. Todo queda almacenado en el fichero **db.sqlite3**, que ahora tiene un tamaño de unos 135KB

Cada vez que **hagamos un cambio** en el **modelo de datos**, añadiendo o eliminando campos, tendremos que ejecutar estos dos comandos

TODO

## Actividades NO guiadas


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
