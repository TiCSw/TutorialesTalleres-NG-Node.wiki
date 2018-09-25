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

![compodoc-permitida](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/ci-gitfront.png)
|:---:|
|Figura 2: documentación permitida por Compodoc |

Para ver ejemplos de la documentación puede ver [este link](https://github.com/Uniandes-isis2603/frontstepbystep/tree/paso-3).

![doccompodoc](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/ci-gitfront.png)
|:---:|
|Figura 3: ejemplo de la documentación del código |

### ¿Cómo generar la documentación?

Para generar la documentación utilizando Compodoc, se utilizan los scripts que se agregaron al `package.json`:

`npm run compodoc` -> Compodoc creará/actualizará la carpeta /documentation con la documentación del código, y la correrá en local (es decir que si accede a `localhost:8080` (por defecto) podrá verla

![compodoclocal](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/ci-gitfront.png)
|:---:|
|Figura 4: documentación corriendo en local |

`npm run compodoc-jenkins` -> Compodoc creará/actualizará la carpeta /documentation con la documentación del código (Se utilizará en Jenkins ya que genera la documentación, mas no bloquea la consola)

## GitHub Pages

GitHub Pages es una herramienta de GitHub para crear fácilmente páginas web, por eso es ideal para montar la documentación de la aplicación en línea dentro del proceso de integración continua.

### ¿Cómo funciona?

Para poder crear una página de GitHub Pages para la documentación de su proyecto se cuenta con varias opciones. Las dos más relevantes son:

1. La primera es crear una rama "solitaria" dentro del mismo repositorio del código, la cual **obligatoriamente**
debe llamarse **gh-pages**. Es esta rama contendría únicamente los archivos generados por Compodoc (es decir los que se encuentran en la carpeta /documentation al mismo nivel del `package.json`).
2. La segunda, y la que se detallará a profundidad en este tutorial, es crear un repositorio aparte para la documentación. Allí, tiene la opción de ubicar los archivos bien sea en la rama `master` o crear una rama `gh-pages`. 

Para más detalles sobre la configuración de GitHub Pages, haga click [aquí](https://help.github.com/articles/configuring-a-publishing-source-for-github-pages/).

En este caso, se creó un repositorio aparte (opción 2) y dentro de él se creó una rama 'gh-pages'.

Para habilitar la creación del sitio Web, diríjase a la pestaña `Settings` de su repositorio

![ghpages1](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/ci-gitfront.png)
|:---:|
|Figura 5: configuración de GitHub Pages - parte 1 |

Y descienda hasta encontrar la sección 'GitHub Pages'. 

![ghpages2](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/ci-gitfront.png)
|:---:|
|Figura 6: configuración de GitHub Pages - parte 2 |

Haga click en Source y elija la rama donde va a publicar la documentación (master o gh-pages) 

**Atención**: ya debe haber creado manualmente la rama `gh-pages` pues no es creada automáticamente por GitHub.

![ghpages3](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/ci-gitfront.png)
|:---:|
|Figura 7: configuración de GitHub Pages - parte 3 |

Guarde los cambios. El repositorio ya está listo.

## Generación y publicación de la documentación desde Jenkins

**Nota**: Antes de proceder con la configuración, asegúrese de haber seguido los pasos [aquí](https://github.com/TiCSw/TutorialesTalleres-NG-Node/wiki/Integraci%C3%B3n-Continua---Instalaci%C3%B3n) para configurar Jenkins. En particular instalar el plugin de NodeJs y definir los paquetes globales a instalar (entre ellos `@compodoc/compodoc`)

En el [tutorial de pruebas y cubrimiento del Front](https://github.com/TiCSw/TutorialesTalleres-NG-Node/wiki/jenkinsfront) se explicó cómo probar la aplicación en Angular. Lo que se va a explicar a continuación lo puede agregar a esa tarea, o crear una aparte.

### npm run compodoc-jenkins

Dentro de la tarea que configuró para las pruebas o la que creó aparte, agregue este comando:

`npm run compodoc-jenkins`

![ghpages-gen-doc](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/ci-gitfront.png)
|:---:|
|Figura 8: comando generación de la documentación |

Si ejecuta esta tarea debería ver lo siguiente:

![ghpages-builddoc](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/ci-gitfront.png)
|:---:|
|Figura 9: generación de la documentación en Jenkins |
 