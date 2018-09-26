# Paso 4

Los requerimientos de este nuevo paso son los siguientes:

1. Crear/editar/eliminar un autor
2. Crear/editar/eliminar una editorial
3. Crear/editar/eliminar un libro
4. Crear una crítica de un libro

Para cumplir con estos requerimientos se abordarán varios temas que se listan a continuación:

* ¿Cómo utilizar los formularios de Angular6 (binding, validación y reinicio)?
* ¿Cómo agregar a la barra de navegación un item dropdown?
* ¿Cómo crear componentes compartidos más complejos (que no solo reciben datos, pero pueden informar e iniciar acciones en los componentes padres)?
* ¿Cómo hacer pruebas unitarias a los servicios y al API?

## Checkout del paso 4

Deberá realizar el checkout tanto del proyecto del front como del back. 

Ejecute **en cada proyecto** los comandos:

`git fetch`

`git checkout paso-4`

`npm install`

Luego, inicie el back con

`npm start`

Y el front: 

`ng serve`

## 1. Crear, editar y eliminar un autor

|![book4-lista-autores-1](https://github.com/TiCSw/TutorialesTalleres-NG-Node/blob/master/resources/img/book3-dropschema.png)|
|:---:|
|Figura 1: la lista de autores |

### Front

Del lado del front, para comenzar es necesario crear los componentes necesarios para este requerimiento.

Estos componentes son:

* AuthorCreateComponent
* AuthorEditComponent

La eliminación de un autor se hace directamente desde la lista de autores (es decir el componente AuthorListComponent.

#### AuthorCreateComponent