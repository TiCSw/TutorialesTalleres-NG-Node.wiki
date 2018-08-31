# Paso 2

Los requerimientos de este nuevo paso son los siguientes:

1. Ver el detalle de un libro
2. Ver el detalle de un autor
3. Ver el detalle de una editorial

## Checkout del paso 2

Deberá realizar el checkout tanto del proyecto del front como del back. 

Ejecute en cada directorio los comandos:

`git fecth`

`git checkout paso-2`

`npm install`

Luego, ejecute el back con:

`npm start`

Y el front:

`ng serve`

Acceda a `localhost:4200` y verá los cambios.

## Los nuevos requerimientos

|![book2-detalleautor](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book2-detalleautor.png)|
|:---:|
|Figura 1: el detalle de un autor |

|![book2-detallelibro](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book2-detallelibro.png)|
|:---:|
|Figura 2: el detalle de un libro |

|![book2-detalleeditorial](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book2-detalleeditorial.png)|
|:---:|
|Figura 3: el detalle de una editorial |

## El componente compartido

Podrá darse cuenta que el html del componente `BookListComponent` ha cambiado:

|![book2-booklistcomponent](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book2-booklistcomponent.png)|
|:---:|
|Figura 4: book-list.component.html |

Esto se debe a que un nuevo componente genérico para mostrar una lista de libros cualquiera fue creado (`book-sidebar`).

Este componente se encuentra en el nuevo módulo de componentes compartidos (`SharedModule`).

|![book2-sharedstructure](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book2-sharedstructure.png)|
|:---:|
|Figura 5: el módulo `SharedModule` |




