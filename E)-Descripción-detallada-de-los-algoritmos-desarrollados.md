# Agregar y borrar documentos de la biblioteca

Esta caracteristica se implementó de manera sencilla utilizando los metodos de los objetos tipo File, se cuenta con un panel que contiene una lista de checkbox. Estos checkbox son los documentos que se encuentran en la biblioteca.

Para agregar archivos se utiliza el boton "add files" y este lanza un file chooser para seleccionar el archivo a agregar, este file chooser tiene como filtro solo documentos tipo "txt, docx, pdf".

Para agregar carpetas se utiliza el boton "add folder" y este lanza un directory file chooser para seleccionar la carpeta, este método agrega solo los archivos de esa carpeta que sean de tipo "txt, docx, pdf".

Para eliminar archivos basta con seleccionar los checkbox de los archivos que deseamos eliminar y dar click en el boton "delete files".

Y finalmente el boton refresh funciona para refrescar los archivos de la biblioteca.

# Indexado de documentos

Para el indexado se cuenta con un arbol binario de busqueda, que cuenta con llaves que contienen en su estructura una lista de ocurrencia y la dirección y nombre del archivo en el que se encuentran las palabras.

Para este algoritmo, se utiliza el boton "index" que al ser presionado recorre todos los archivos de la lista de documentos de la biblioteca indexando las palabras al arbol binario de busqueda. Si la palabra ya se encuentra en la lista de palabras entonces la agrega a la lista de ocurrencias de esa palabra en el arbol junto con su posicion en ese archivo.

# Busqueda de palabras y frases

Para este algoritmo se utiliza un metodo del arbol para buscar palabras en sus nodos, este realiza una busqueda normal por palabra y cuando la encuentra muestra los resultados en el panel central de resultados, esta busqueda resulta sencilla debido a que cada nodo de palabra que se encuentra en el arbol tiene su posición en el archivo.

# Ordenamiento de resultados

Para los ordenamientos simplemente se implementan los diferentes tipos de ordenamientos vistos en clase.