# Explicación de grafos y métodos en java
* **SET.java:**
Esta clase provee métodos para crear un set con sus "keys" con las funciones añadir, borrar, contiene, encontrar máximo y mínimos. Implementa además su propio método equals y toString. Esta clase se usará más adelante en la clase graph para guardar los vértices vecinos de un vértice.
* **ST.java:**
Al igual que la clase SET tiene sus propios métodos pero en este caso representa una tabla de símbolos ordenados de parejas de "keys". Esta clase se usará para mantener una lista de los vértices y todos sus vértices vecinos para poder obtener así la relación entre estos. Los almacena alfabéticamente.
* **In.java:**
La clase In nos aporta lo necesario para poder leer strings o numeros desde entrada estándar, un fichero o una url. Para nuestra práctica podemos usar las de fichero o incluso la de url para obtener las puntuaciones según hemos hablado en un issue. Métodos interesantes:
    - readAll
    - readLine: lee una linea entera
    - readString: lee string a string
    - isEmpty: para detectar el final de un fichero por ejemplo.
* **StdIn.java:**
Conjunto de distintos métodos para leer distintos tipos de datos de entrada estándar únicamente.
* **StdOut.java:**
Conjunto de distintos métodos pero en este caso para imprimir en la salida estándar
* **Queue.java:**
Nos dota de una lista FIFO
* **PathFinder.java:**
* **Graph.java:**
En esta clase tenemos algunos métodos para la creación y representación de grafos. Consta de dos constructores:
    - Un constructor sin parámetros el cual creará un grafo vacío.
    - Un constructor que recibe un fichero de texto y un delimitador. Este puede resultar de utilidad para la tarea que tenemos asignada.
    En el caso de tener un fichero, a partir del delimitador se irán obteniendo los diferentes String (realizando splits por linea) que se convertirán en los vértices de nuestro grafo (Cada actor se convertirá en un vértice en nuestro caso). La clase graph nos aporta el método addEdge que se encarga de crear arcos entre los distintos vértices. Tiene en cuenta que ese arco ya exista y en caso contrario, lo crea (creando por dentro los vértices si no existían) y aumentando el valor de la variable E que lleva la cuenta del número de arcos que tenemos.
Una vez creados todos los vértices y arcos entre nuestros actores nos provee de la función toString que nos permite pintar el grafo, aunque también nos provee el código para hacerlo de forma manual usando dos iteradores (uno para los vértices y otro para los vértices adyacentes a este (los que están unidos a él por un arco)).
* **BaconHistogram.java:**