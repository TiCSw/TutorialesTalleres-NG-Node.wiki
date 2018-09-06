# Configuración de integración continua con Jenkins para el proyecto del Back

Después de haber instalado Jenkins, dírijase a la página de inicio:

|![backjenkins-1](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/backjenkins-1.png)|
|:---:|
|Figura 1: página de inicio de Jenkins |

Cree una nueva tarea. Asígnele un nombre, y elija la opción "Free style project"

|![backjenkins-2](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/backjenkins-2.png)|
|:---:|
|Figura 2: creación de la nueva tarea en Jenkins |

En la sección "Source Code Management", ingrese los datos del repositorio. En el caso del `paso-3` del ejemplo del `BookStore`, la dirección a ingresar es:

`https://github.com/Uniandes-isis2603/node_backstepbystep.git`

|![backjenkins-3](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/backjenkins-3.png)|
|:---:|
|Figura 3: sección "Source Code Management" |

En los pasos del "Build", agregue un paso de tipo "Execute shell"

|![backjenkins-4](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/backjenkins-4.png)|
|:---:|
|Figura 4: agregar un nuevo paso |

Allí copie y pegue estos comandos:

* `export PATH=/usr/local/bin`
* `npm install -f`
* `npm install -f forever`
* `node_modules/.bin/forever start app.js`
* `node_modules/.bin/newman run assets/paso-3.postman_collection.json`

## Explicación comandos:

* `export PATH=/usr/local/bin`: para que el shell reconozca los comandos npm
* `npm install -f`: para instalar las dependencias
* `npm install -f forever`: se utiliza [forever](https://www.npmjs.com/package/forever) para correr el servidor sin bloquear el shell de Jenkins. **Nota**: si ejecuta `npm start` desde este `shell`, la tarea se bloquea y no se ejecutarían ninguno de los comandos posteriores.
* `node_modules/.bin/forever start app.js`: con este comando se corre el servidor sin bloquear la consola. El comando normal a ejecutar desde una ventana de comandos es `forever start app.js`
* `node_modules/.bin/newman run assets/paso-3.postman_collection.json`: se utiliza [newman](https://www.npmjs.com/package/newman) para correr la colección de pruebas de Postman desde la consola. El comando normal a ejecutar desde una ventana de comandos es `newman run /ruta/a/la/colección/de/postman`. 

**Nota**: es necesario desde el **shell de Jenkins** correr los comandos de las dependencias (forever, newman, compodoc, etc.) antecedidos de `node_modules/.bin/` para que el shell los reconozca. De lo contrario, Jenkins mostrará un error diciendo que no conoce `newman`, `forever`, `compodoc`, etc.

Guarde los cambios. Esto lo llevará a la página de la tarea. Allí, haga click en "Build now".

|![backjenkins-5](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/backjenkins-5.png)|
|:---:|
|Figura 5: Build Now |

Haga click sobre la ejecución, en la barra del "Build History", luego haga click en "Console output" y podrá ver la ejecución en consola de la tarea.

Deberá ver el proceso de clonación del repositorio de Git, la instalación de las dependecias, y finalmente las pruebas corriendo:

|![backjenkins-6](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/backjenkins-6.png)|
|:---:|
|Figura 6: ejecución de las pruebas 1 |

|![backjenkins-7](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/backjenkins-7.png)|
|:---:|
|Figura 7: ejecución de las pruebas 2 |

Finalmente, si vuelve al menú principal verá que el indicador "W" de la tarea corresponde a un sol pues el proyecto pasó las pruebas:

|![backjenkins-8](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/backjenkins-8.png)|
|:---:|
|Figura 8: resumen de las tareas |
