En el siguiente apartado se describirá brevemente la razón por la cual se eligieron las estructuras utilizadas en el programa y como funcionan.

# Occurrence

Cada instancia de esta clase guarda la información de donde se encuentran las palabras del indexado. 

### Poseé los siguientes atributos:

**document:** este atributo es de tipo File, y almacena el archivo en el que se encuentra el documento.

**documentName:** este atributo es de tipo String y guarda el nombre del archivo.

**positions:** este atributo es una lista de enteros que hacen referencia a las posiciones donde se encuentran las ocurrencias dentro del documento.

### Poseé los siguientes métodos:

_Setters y getters para cada atributo: se omite la explicación_

# OccurrenceLinkedList

Es una lista simple que almacena las ocurrencias de cada palabra.

### Poseé los siguientes atributos:

**first:** este atributo es de tipo NodeList, y este tipo de dato almacena el primer nodo de la lista y este almacena una ocurrencia y un nodo siguiente.

**last:** este atributo es de tipo NodeList, y almacena el ultimo nodo de la lista.

### Poseé los siguientes métodos:

**isEmpty:** este método devuelve true si la lista está vacia y false de lo contrario.

**add:** este método agrega una ocurrencia al principio de la lista.

**get:** este método devuelve la ocurrencia que se encuentra en el indice pasado por parametro.

**getByName:** busca un occurrence en la lista que coincida con el nombre pasado por parametro y lo devuelve.

**find:** devuelve true si la lista contiene el ocurrence pasado por parametro.

**remove:** busca el occurrence pasado por parametro y si lo contiene lo borra.

**size:** devuelve el tamaño de la lista.

**toString:** devuelve un string con la informacion de todos los nodos de la lista.

# BinarySearchTree

Esta estructura es un arbol de busqueda binario y es utilizado indexar las palabras de los documentos.

### Poseé los siguientes atributos:

**root:** este atributo es de tipo Node y almacena la raiz del arbol.

**result:** este atributo se utiliza para devolver resultados en el algoritmo de busqueda.

### Poseé los siguientes métodos:

**insert:** este método inserta un nodo al arbol por medio de otro método recursivo llamado insertRec.

**insertRec:** método recursivo para agregar un nodo al arbol.

**inorderPrint:** este método imprime la información de todos los métodos llamando al método recursivo inorderPrintRec.

**inorderPrintRec:** este método recursivo imprime la información de todos los métodos.

**searchWord:** busca el nodo que contiene la palabra pasada por parametro y lo devuelve por medio del método recursivo searchWordRec.

**searchWordRec:** busca el nodo (inorder) con la palabra pasada por parametro y lo asigna al atributo result para devolverlo desde el método searchWord.