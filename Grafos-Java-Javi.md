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
Nos dota de una lista FIFO con su propio iterador que nos permite ver cuantos elementos hay en la cola, sacar el primero y añadir más.
* **Stack.java:**
Nos dota de una lista LIFO, el primero que entra será el último que sale. Tiene métodos para ver el número de items en la pila, ver el que está en la cima de la pila, añadir a la pila y sacar de la pila.
* **Graph.java:**
En esta clase tenemos algunos métodos para la creación y representación de grafos. Consta de dos constructores:
    - Un constructor sin parámetros el cual creará un grafo vacío.
    - Un constructor que recibe un fichero de texto y un delimitador. Este puede resultar de utilidad para la tarea que tenemos asignada.

    En el caso de tener un fichero, a partir del delimitador se irán obteniendo los diferentes String (realizando splits por linea) que se convertirán en los vértices de nuestro grafo (Cada actor se convertirá en un vértice en nuestro caso). La clase graph nos aporta el método addEdge que se encarga de crear arcos entre los distintos vértices. Tiene en cuenta que ese arco ya exista y en caso contrario, lo crea (creando por dentro los vértices si no existían) y aumentando el valor de la variable E que lleva la cuenta del número de arcos que tenemos.
Una vez creados todos los vértices y arcos entre nuestros actores nos provee de la función toString que nos permite pintar el grafo, aunque también nos provee el código para hacerlo de forma manual usando dos iteradores (uno para los vértices y otro para los vértices adyacentes a este (los que están unidos a él por un arco)).

* **PathFinder.java:**
Usando la clase ST creamos dos relaciones, una para la distancia entre vértices y otra para la ruta más corta entre dos vértices. Solo tiene un constructor el cual necesita el grafo y el string que será el vértice del que queremos obtener la ruta. Este constructor crea una queue en la que añade el vértice e inicializa la relación de distancia con el vértice y la distancia a cero. Además, itera sobre el vértice consiguiendo sus adyacentes (gracias al método de la clase graph) añadiendo en la queue los vertices adyacentes e insertandolos en la relación de distancia  y previo aumentando la distancia. También, proporciona métodos para la búsqueda de rutas entre vértices y la distancia entre estos. Esta clase será de utilidad para ver distancias entre actor@s.

Entrada:
    ![](https://raw.githubusercontent.com/JavierBravoDonaire/ProyectoFinal_ISI/develg5/IMG_2228.jpg)

Salida:

    LAX
       JFK
       ORD
       PHX
       LAX
    distance 3
    MCO
       JFK
       MCO
    distance 1
    DFW
       JFK
       ORD
       DFW
    distance 2

* **SmallWorld.java:**
Nos dota de distintos métodos:
    - averageDegree: a partir del grafo nos dice el promedio de los grados de vértice (los grados son el numero de arcos que tiene un vértice).
    - averagePathLength: promedio de las distancias entre los vértices del grafo.
    - maxDegree: devuelve el número máximo de grados que tiene un vértice.
    - clusteringCoefficient

Recibe 2 parámetos a la entrada:
Documento de texto plano en el que queda descrito un grafo de la siguiente manera:

    A B
    A C
    C G
    A G
    H A
    B C
    B H

Es decir, por cada línea del fichero tenemos varios arcos (en este ejemplo sólo uno), que relacionan el nodo
al que se está haciendo referencia con los nodos que estén a su derecha (Mirar más arriba la documentación
graph.java). El grafo de este ejemplo sería el siguiente:
![](https://raw.githubusercontent.com/JavierBravoDonaire/ProyectoFinal_ISI/develg5/IMG_2227.jpg)

Delimitador que separa los nodos del fichero anterior.
* **Performer.java:**
Programa de ayuda que pone en uso todo lo visto anteriormente en graph y smallWorld. Lo combina creando un grafo leyendo de un fichero y imprime valores en la salida estandar usando StdOut y los métodos de smallWorld.

Recibe los mismo parámetro que SmallWord.java, con la misma estructura.
* **IndexGraph.java:**
Ejemplo en código que crea grafo a partir de fichero y pinta en la salida estándar cada vértice y sus adyacentes.

Recibe los mismo parámetro que SmallWord.java, con la misma estructura.
* **BaconHistogram.java:**
Crea un histograma donde los valores son las todas las distancias existentes hasta el actor Kevin Bacon en el fichero cast.txt (grafo que relaciona películas con sus actores).

Recibe como entrada el grafo (en formato texto). NOTA: El delimitador se considera '/'

Salida:
 *    0        1
 *    1     2083
 *    2   187072
 *    3   515582
 *    4   113741
 *    5     8269
 *    6      772
 *    7       93
 *    8        7
 *  Inf    28942

Dónde la primera columna denota la distancia y la segunda denota el número de veces que se ha dado esa distancia. El programa tal como está considera las distancias mayores de 100 saltos como 'Inf'.