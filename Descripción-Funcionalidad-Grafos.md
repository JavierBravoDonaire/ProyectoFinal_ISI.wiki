En este documento se describirá una funcionalidad de la aplicación resuelta mediante el uso de grafos. La funcionalidad consiste en recomendar actores al usuario en base a un actor en concreto. Durante todo el documento nos referiremos a este último actor como el _actor principal_.

Uno de los problemas que surgen al intentar realizar la tarea es que la recomendación de actores en base a un actor se puede realizar de diversas formas. Y no sólo eso, sino que debemos elegir qué factores y qué variables van a influir en nuestro modelo de decisión. Es en este punto dónde decidimos utilizar los grafos para que nos provean de información que no podríamos obtener con una simple base de datos, o al menos sería muy costoso: **las distancias**. En un grafo podemos calcular distancias entre vértices y caminos cortos moviéndonos por sus arcos. Esto, como se puede intuir, es difícil de obtener teniendo únicamente una base de datos.

Una vez definida la herramienta nos queda definir el modelo de decisión. Utilizaremos dos tipos de información para filtrar los actores y posteriormente recomendárselos al usuario:
* Distancia entre todos los actores y el _actor principal_.
* Popularidad (peso) que recibe cada actor en el grafo.

Dividiremos el proceso de obtención de actores recomendados en 6 pasos:
1. **Creación del grafo**: En este paso obtendremos la información necesaria de la base de datos (todas las películas con sus actores) y construiremos una _string_ con la que crearemos nuestro objeto grafo.
2. **Cálculo de popularidades**: Calcularemos la popularidad que tiene cada actor en el grafo. Esta popularidad depende de dos factores fundamentales:
    - Número de películas en las que ha participado el actor.
    - Popularidad de los actores con los que ha colaborado.

    La popularidad será un número decimal que vendrá definido por la siguiente fórmula:
    ![equation](https://latex.codecogs.com/gif.latex?p%3D%5Cfrac%7Bn&plus;m%7D%7B2%7D)
    donde
    * _p_ representa la popularidad de un actor en concreto.
    * _n_ representa el número de películas en las que ha participado ese actor.
    * _m_ representa la media de las películas en las que han participado los actores con los que ha colaborado.
3. **Cálculo de distancias**: Recorremos todos los actores del grafo y calcularemos la distancia más corta hasta el _actor principal_.
4. **Conversión de distancias a porcentajes**: Convertimos la distancia resultante del paso anterior para cada actor en un porcentaje que reflejará el porcentaje de afinidad con el _actor principal_ (este porcentaje se calcula suponiendo una distancia de disimilitud máxima).
5. **Filtrando actores**: Hasta este punto tendremos un número de actores para cada porcentaje de similitud. Por lo tanto, para cada porcentaje elegiremos como actores recomendados aquellos que sean los más populares.
6. **Envío de resultados**: Una vez obtenidos los actores que debemos recomendar, enviaremos cada actor con su porcentaje de similitud asociado al cliente.

Como se menciona al principio del documento, este es un método de resolución, pero hay infinidad de ellos.
Este método está basado en la forma que tiene el buscador _Google_ en mostrarte páginas web relevantes. Las páginas mostradas al usuario final son páginas que han obtenido gran relevancia gracias a las referencias que se hacen de ellas en otras páginas web con gran relevancia. Una forma de entenderlo es imaginar el grafo de forma que, los vértices que representan a los actores tienen distinto tamaño. Tamaños grandes implicarán gran relevancia o popularidad y tamaños pequeños al contrario.

