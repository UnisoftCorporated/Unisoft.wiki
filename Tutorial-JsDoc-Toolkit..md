#Tutorial para usar JsDoc-Toolkit:
-----------------
####Instalación de JsDoc-Toolkit (Ubuntu): 

1. Ejecutar la terminal del comandos o digitar Ctrl+Alt+t.
1. Escribir  http://us.archive.ubuntu.com/ubuntu vivid main universe.
1. Escribir  sudo apt-get update
1. sudo apt-get install jsdoc-toolkit

   Después, de seguir estos pasos ya esta JsDoc-Toolkit instalado.

   Generar la documentación.

1. Crear un archivo tipo javascript por ejemplo: archivo.js
1. Escribir en la terminal o consola de comandos:

   jsdoc /home/user/Desktop/archivo.js --directory=/home/user/Desktop/out 

   /home/user/Desktop/prueba.js (Ruta del archivo prueba.js).

   /home/user/Desktop/out (Ruta destino del html generado).

   Paginas  de referencia:

   * http://installion.co.uk/ubuntu/vivid/universe/j/jsdoc-toolkit/install/index.html.
   * http://devel-open.blogspot.com.co/2013/05/documentando-codigo-javascript-con.html.(opción 2)
   * http://ovaraksin.blogspot.com.co/2011/09/quick-practical-introduction-to-jsdoc.html.


####Instalación JsDoc: (Windows):

1. Descargar e instalar Node.js (https://nodejs.org/en/)
1. Ejecutar símbolo del sistema.
1. Instalar jsdoc escribiendo el siguiente comando
   npm install -g jsdoc

   Para generar la documentación se usa el siguiente comando:

   jsdoc \Users\Andrea\Documents\js\prueba.js -d \Users\Andrea\Documents

   "\Users\Andrea\Documents\js\prueba.js" (Ruta del archivo prueba.js)
   "\Users\Andrea\Documents" (Ruta destino del html generado)

En el siguiente link se encuentra el archivo prueba.js para el ejemplo, ademas de el paso a paso para su uso.         https://github.com/UnisoftCorporated/Unisoft/tree/master/Documentacion/Documentacion%20JsDoc-Toolkit