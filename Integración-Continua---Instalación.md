# Integración Continua

Es una práctica de desarrollo de software la cual tiene como objetivo mejorar la calidad del los productos de software mediante la integración temprana y frecuente de las contribuciones de los miembros del equipo de desarrollo. 


# Instalación del Circuito de Integración Continua.

## Instalar Jenkins Windows
Jenkins es servidor de automatización de código abierto que permite ejecutar tareas de construcción, pruebas y despliegue de software. A continuación vamos a realizar la instalación y configuración de Jenkins para los tipo de proyectos del curso.

* Ir al siguiente enlace [download-jenkins](https://jenkins.io/download/) y descargar el instalador windows. Siga las instrucciones del wizard de la instalación (Ubicación de la instalación).

* Al finalizar el instalador Jenkins abrirá un browser en donde se realizará la configuración de la herramienta paso a paso. Como primer paso usted debe colocar el **password inicial**, este password lo encontrarán en `../Jenkins/secrets/initialAdminPassword`

* Luego, usted debe instalar los plugins por defecto más los Plugins **Git Plugin**, **NodeJs Plugin** y **SonarQube Plugin**. Puede instalar estos plugines después de terminar con la configuración en `Admistrar Jenkins -> Administrar Plugines`.

* Para completar la instalación usted debe permitir que los anteriores plugines sean disponibles para Jenkins. Para esto, ingrese a `Administrar Jenkins -> Global Tool Configuration` y realice la siguiente configuración:

* GIT

![Git Configuration](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/ci-git.png)
|:---:|
|Figura 1: Git Configuration |

* SonarQube Runner 

![SonarRunner Configuration](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/ci-sonaruner.png)
|:---:|
|Figura 2: Sonar Runner Configuration |

* NodeJs


![NodeJs Configuration](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/ci-nodejs.png)
|:---:|
|Figura 3: NodeJs Configuration |

* Finalmente, diríjase a `Administrar Jenkins -> Configurar Sistema` y realice la configuración de SonarQuebe. 

![SonarQube Configuration](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/ci-nodejs.png)
|:---:|
|Figura 4: SonarQube Configuration |


...En contrucción :)





  

