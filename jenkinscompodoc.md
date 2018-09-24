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




