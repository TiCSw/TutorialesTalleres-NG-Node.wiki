# Book - paso 1b

Puede comenzar por hacer un checkout del release del `paso-1b` del repositorio del front. 

Para ello, abra Visual Studio Code y desde el terminal integrado ejecute el siguiente comando:

`git checkout -f paso-1b`

Vuelva a ejecutar el comando para instalar los paquetes necesarios:

`npm install`

Puede intentar lanzar la aplicación en este momento con el comando:

`ng serve`

Si accede a `localhost:4200` verá que el BookStore está vacío, es decir que aparentemente no hay ni libros, autores ni editoriales:

|![Paso1bBSVacio](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/BookStoreVacio.png)|
|:---:|
|Figura 1: BookStore vacío |

Esto se debe a que la aplicación ya está compuesta únicamente por el proyecto del front en Angular, sino que ahora cuenta con un `back` desarrollado en `Node.js`. Este se encuentra en otro repositorio que deberá clonar en un directorio diferente.

## Clonar el back y ejecutarlo

| URL: |https://github.com/Uniandes-isis2603/node_backstepbystep|
|----|----|
|**Release**:| git checkout -f paso-1|

En un directorio diferente, clone el repositorio que contiene el back.

`git clone https://github.com/Uniandes-isis2603/node_backstepbystep`

Haga checkout del release del `paso-1`:

`git checkout -f paso-1`

Instale los paquetes necesarios:

`npm install`

Y lance el back con el comando:

`npm start`

|![Paso1bBackStart](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/backterminal.png)|
|:---:|
|Figura 2: ejecución del back |

Si refresca el navegador en `localhost:4200` verá que el BookStore vuelve a mostrar los libros, los autores y las editoriales

|![Paso1bBS](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/bscompleto.png)|
|:---:|
|Figura 3: el BookStore muestra los datos traídos del back |


