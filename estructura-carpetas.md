# µFramework desde cero

## Estructura de carpetas

En esta sección vamos a comenzar nuestro proyecto creando una estructura de carpetas con la cual de ahora en adelante debemos respetar.

Tomando en cuenta que tenemos una carpeta principal de nuestro proyecto, que de ahora en adelante denominaremos **_raíz_**, partimos con la siguiente estructura de carpetas:

- ***app*** esta carpeta contendrá todas las clases **PHP** de nuestro proyecto, por consiguiente en ella encontraremos las carpetas _Models_, _Views_ y _Controllers_ respectivamente.
  - ***Models*** En esta carpeta se deberán colocar los modelos.
  - ***Views*** En esta carpeta se deberán colocar las vistas.
  - ***Controllers*** En esta carpeta se deberán colocar los controladores.

- ***public*** esta carpeta contiene el archivo _index.php_ que sirve como punto de entrada a nuestro framework. En el también podemos crear los archivos y carpetas que son servidos de manera estática como por ejemplo archivos _css_, _js_, _imágenes_, etc. pero tomando en cuenta que esta carpeta sera de __acceso publico__.

- ***core*** en esta carpeta están los archivos que forman parte del núcleo del framework.

- ***database*** para el almacenamiento de información en modo fichero. Internamente contiene la siguiente estructura de carpetas:

  - ***uploads*** para el almacenamiento de ficheros subidos al server
  - ***database*** para el almacenamiento de ficheros de base de datos SQLite. (por el momento, mas adelante trabajaremos con otros motores de base de datos)

La estructura final de carpetas queda conformada de la siguiente manera:

```bash
  <raiz>
    |
    |--> app
    |  |--> Models
    |  |--> Views
    |  |--> Controllers
    |
    |--> public
    |  |-->index.php
    |
    |--> core
    |
    |--> storage
    |  |--> uploads
    |  |--> database
    |
    |
    |
    |

```

| Acceso denegado |
|:-------------:|