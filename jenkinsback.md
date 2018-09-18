# Configuración de integración continua con Jenkins (Pruebas del Banckend)

## Configuraciones previas

Después de haber instalado Jenkins (si no ha configurado Sonar, o no ha especificado en la instalación de NodeJs **para Jenkins** que Mocha, Chai e Istanbul sean también instalados, dírijase a [Instalación y configuración de Jenkis](https://github.com/TiCSw/TutorialesTalleres-NG-Node/wiki/Integraci%C3%B3n-Continua---Instalaci%C3%B3n).

## ¿Qué pruebas se van a ejecutar en esta tarea?

Este tutorial le explicará cómo crear una tarea en Jenkins para ejecutar las pruebas unitarias de un Backend desarrollado en NodeJs. Para ello se utilizarán [Mocha](https://www.npmjs.com/package/mocha) y [Chai](https://www.npmjs.com/package/chai) porque son los _packages_ utilizados para escribir las pruebas, e [Istanbul](https://www.npmjs.com/package/istanbul) que se encarga de calcular el cubrimiento de las pruebas.

Istanbul genera un resumen de cubrimiento llamado `lcov.info`, el cual es leído por [SonarQube](https://www.sonarqube.org/). En SonarQube podrá ver visualizar y detallar a fondo los resultados del cubrimiento de las pruebas.

## La nueva tarea de Jenkins

Después de haber realizado las configuraciones previas, diríjase a la página principal de Jenkins y haga click en 'Nueva tarea'. Asígnele un nombre y elija la opción `Freestyle project`

![Jenkins-back-2](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/backjenkins-2.png)
|:---:|
|Figura 1: creación de una nueva tarea |

Configure los datos del repositorio que quiere probar. 

Luego, seleccione la instalación de Jenkins que contiene Chai, Mocha e Istanbul y escriba los siguientes códigos a ejecutar en Shell o ventana de comandos de Windows:

`npm install`

`npm run coverage` 

**Importante**: `coverage` es un script que se definió en el `package.json` del proyecto para obligar a Istanbul a generar el archivo `lcov.info` que requiere Sonar. 

Defínalo en su `package.json`, o de lo contrario ejecute:

`npm install`

`nyc --reporter=lcov --reporter=text-lcov npm test`

![Jenkins-back-2](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/jenkinsback-shell.png)
|:---:|
|Figura 2: comandos para ejecutar las pruebas |

![Jenkins-back-2](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/jenkinsback-coveragescript.png)
|:---:|
|Figura 3: especificación del script `coverage` |
