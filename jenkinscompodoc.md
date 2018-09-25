## Documentación del Front en Angular 6 (Jenkins + Compodoc + Github Pages)

La generación y la documentación del código hacen parte del proceso de integración continua.

Este tutorial busca explicar cómo generar desde Jenkins la documentación de una aplicación en Angular 6 por medio de un paquete llamado [Compodoc](https://www.npmjs.com/package/compodoc), y publicarlo en Github Pages.

Al final de este tutorial, podrán ver la documentación de su código disponible en línea de esta forma:

https://danieldluyzo.github.io/test-doc/

### Compodoc

Compodoc es una herramienta para la generación de documentación de aplicaciones Angular.

Este video presenta sus principales usos: https://youtu.be/xJSKZ1DE4Go

### Instalación y configuración

Para instalar Compodoc en su proyecto ejecute el siguiente comando:

`npm install -g @compodoc/compodoc --save`

En el archivo `package.json`, agregue los siguientes scripts:

`"compodoc": "./node_modules/.bin/compodoc -p src/tsconfig.app.json -w -s"`

`"compodoc-jenkins": "./node_modules/.bin/compodoc -p src/tsconfig.app.json"`

![compodoc-scripts](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/ci-gitfront.png)
|:---:|
|Figura 1: scripts para correr Compodoc |

### ¿Cómo documentar el código?

Compodoc reconoce la documentación del código que está ÚNICAMENTE en este formato:

/**
 * Supported comment
 */

**No puede estar en**:

// 

/*
*
*/

Para ver ejemplos de la documentación puede ver [este link](https://github.com/Uniandes-isis2603/frontstepbystep/tree/paso-3).

![doccompodoc](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/ci-gitfront.png)
|:---:|
|Figura 2: ejemplo de la documentación del código |

### ¿Cómo generar la documentación?

Para generar la documentación utilizando Compodoc, se utilizan los scripts que se agregaron al `package.json`:

`npm run compodoc` -> Compodoc creará/actualizará la carpeta /documentation con la documentación del código, y la correrá en local (es decir que si accede a `localhost:8080` (por defecto) podrá verla

![compodoclocal](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/ci-gitfront.png)
|:---:|
|Figura 3: documentación corriendo en local |

`npm run compodoc-jenkins` -> Compodoc creará/actualizará la carpeta /documentation con la documentación del código (Se utilizará en Jenkins ya que genera la documentación, mas no bloquea la consola)

### ¿Qué documenta?


