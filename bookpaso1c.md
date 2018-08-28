# Book - paso 1c

Esta tercera iteracion del `paso-1` del BookStore presenta varios cambios:

* La introducción de la base de datos
* El manejo de `logs`
* El envío de errores desde el API REST
* El manejo de errores en el front

## Checkout del paso 1c

Comience por realizar el checkout del `paso-1c` tanto del front.

Para ello, abra el directorio del proyecto del [front](https://github.com/Uniandes-isis2603/frontstepbystep) en Visual Studio Code, y desde el terminal integrado ejecute el siguiente comando:

`git checkout -f paso-1c`

Actualice la instalación de paquetes con:

`npm install`

Si ejecuta el comando `ng serve` e ingresa a `localhost:4200` con el `back` apagado, verá que la aplicación muestra un mensaje de error:

|![Paso1bBSVacio](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/BookStoreVacio.png)|
|:---:|
|Figura 1: ejecución del front con el back apagado |

Luego realice el checkout del back. 

Para ello, abra el directorio del proyecto del [back](https://github.com/Uniandes-isis2603/node_backstepbystep) en Visual Studio Code, y desde el terminal integrado ejecute el siguiente comando:

`git checkout -f paso-1c`

Actualice la instalación de paquetes con:

`npm install`

No corra aún el back. Primero es necesario configurar la base de datos `mysql` del proyecto.

** Explicación mysql

Ahora sí, si corre el back con el comando `npm start` verá que el BookStore muestra los libros, autores y editoriales que contiene la base de datos que acaba de crear.

## La conexión a la base de datos desde el back

Para conectar el back a la base de datos se comenzó por crear el archivo `config/config.json` 

|![Paso1bBSVacio](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/BookStoreVacio.png)|
|:---:|
|Figura 2: archivo config.json |

En él se registran los datos necesarios para comunicarse y acceder a la base de datos. Si al crear la base de datos usted la configuró con un nombre distinto, o con nombre de usuario/contraseña diferentes, debe actualizar este archivo para que el back pueda acceder a ella.

Nota: este archivo en general nunca se publica en GitHub, pero puesto que este es un ejemplo educativo se incluyó en el repositorio.

Al mismo nivel que el `app.js`, se encuentran dos nuevos archivos (`config.js` y `db.js`)

### config.js

Este archivo hace uso de uno de los nuevos paquetes de esta iteración [nconf](https://www.npmjs.com/package/nconf). Este paquete se utiliza para reunir todos los aspectos de la configuración del back. En este caso, todos están en el archivo `config.json`.

|![Paso1bBSVacio](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/BookStoreVacio.png)|
|:---:|
|Figura 3: archivo config.js |

### db.js

El archivo 








