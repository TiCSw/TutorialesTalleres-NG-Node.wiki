# Paso 3

Los requerimientos de este nuevo paso son los siguientes:

1. Ver las críticas de un libro
2. Paginar la galería de libros
3. Paginar la lista de críticas

Además de eso, se explicarán ciertos cambios en la interfaz.

## Checkout del paso 3

Deberá realizar el checkout tanto del proyecto del front como del back. 

Ejecute en cada directorio los comandos:

`git fetch`

`git checkout paso-3`

`npm install`

### Cambios en la base de datos

Para este paso, la base de datos ha cambiado. Para modificarla, deberá entrar a `MySQL Workbench`, conectarse, hacer click derecho en la base `BookStore` y seleccionar `Drop Schema`.

Luego, deberá volver a realizar el procedimiento descrito en el `paso 2` para crear la base de datos a partir del archivo actualizado `bookstore.sql`, ubicado en la carpeta `assets` del proyecto del `back.`

|![book3-dropschema](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book3-dropschema.png)|
|:---:|
|Figura 1: eliminación de la base de datos anterior |

Ahora, deberá crear e importar la base de datos que está en el dump en la carpeta `assets` del back. Para ello, en la barra lateral, haga click en `Data Import/Restore`.

**Seleccione la opción para importar desde un archivo, ubique el dump en la carpeta `assets` del back y haga click en `new` junto a la base de datos. Llámela `bookstore`.**

|![book1c-import1](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book1c-import.png)|
|:---:|
|Figura 2: creación e import de la base de datos |

Haga click en `start import` y espere a que la importación finalice

|![book1c-import2](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book1c-import2.png)|
|:---:|
|Figura 3: importación finalizada |

Cierre esa pestaña y haga click en el botón de refrescar en la sección `Schemas` en la barra lateral. Verá que la base de datos ha sido creada e importada satisfactoriamente.

Luego, ejecute el back con:

`npm start`

Y el front:

`ng serve`

En su navegador, diríjase a `localhost:4200` y verá los cambios de este paso:

|![book3-booklist](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book3-booklist.png)|
|:---:|
|Figura 4: la lista de libros en el paso 3 |

## Las críticas de un libro

Si hace click en cualquiera de los libros, verá que un nueva directiva se ha agregado a la vista. Ésta corresponde a las críticas del libro.

|![book3-bookreviewlist](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book3-reviewlist.png)|
|:---:|
|Figura 5: las críticas del libro |

## El nuevo componente

A través del CLI de Angular, se creó el componente `BookReviewList`.

Este componente se diferencia de los anteriores en dos aspectos principales:

1. Implementa OnChanges
2. Hace uso de un paquete para la paginación

### OnChanges

Cada vez que el usuario hace click en uno de los libros de la lista "Otros libros que le podrían interesar", la URL cambia únicamente en el id del libro, pero es el mismo componente `BookDetailComponent` quien procesa los cambios.

Puesto que la directiva de este nuevo componente de críticas es utilizada (`BookReviewListComponent`) como parte del HTML del componente `BookDetailComponent`, es necesario que éste sepa que cuando se produjo un cambio de libro, debe recargar las lista de críticas para ese nuevo libro.

Para ello, se utiliza la funcionalidad OnChanges de `@angular/core`. 

Para utilizarla correctamente, se debe definir que el componente implementa `OnChanges` y agregar la función `ngOnChanges`.

|![book3-onchanges](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book3-onchanges.png)|
|:---:|
|Figura 6: OnChanges |


