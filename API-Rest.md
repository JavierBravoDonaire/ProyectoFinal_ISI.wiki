## API REST Provisional:
* **Simples:**
    * Bienvenida:

    | Método     | URL                 | Función    |
    | ---------- | ----------          | ---------- |
    | GET        | /welcome            | Devuelve la página principal de nuestro proyecto (actualmente solo saluda)  |
    | GET        | /*                  | Actualmente se ha implementado para que redirija todo a /welcome |

* **Clases jdbc:**
    * Actores:

    | Método     | URL                 | Función    |
    | ---------- | ----------          | ---------- |
    | GET        | /:table/:actor_id   | Realiza una consulta a la base de datos con el id del actor (donde :actor_id debe ser el id y :table el nombre de la tabla) y devuelve toda la información guardada de este.  |
    | GET        | /upload_actors      | Devuelve un formulario con capacidad de introducir un fichero de texto (.txt) en el que se encontrarán los datos de los distintos actores.  |
    | POST       | /upload_actors      | Post generado gracias al formulario anterior, lee el fichero (.txt) y a partir de este genera los inserts. _En caso de que ya existiese la tabla hace Drop de esta, si se introducen nuevos ficheros solo persistirán los actores del último. Comprueba que el id de la pelicula sea distinto que 501 ya que de momento tenemos un máximo de 500 películas, pero... ¿Qué pasa si el actor número diez ha participado en la peli 501?._  |

    * Películas:

    | Método     | URL                | Función    |
    | ---------- | ----------         | ---------- |
    | GET        | /:table/:film_id   | Realiza una consulta a la base de datos con el id de la película (donde :film_id debe ser el id y :table el nombre de la tabla) y devuelve toda la información guardada de esta.  |
    | GET        | /upload_films      | Devuelve un formulario con capacidad de introducir un fichero de texto (.txt) en el que se encontrarán los datos de las películas.  |
    | POST       | /upload_films      | Post generado gracias al formulario anterior, lee el fichero (.txt) y a partir de este genera los inserts. _En caso de que ya existiese la tabla hace Drop de esta, si se introducen nuevos ficheros solo persistirán las películas del último. Tiene un máximo de 500 películas establecido de momento._ |

    * Trabajan:

    | Método     | URL                | Función    |
    | ---------- | ----------         | ---------- |
    | GET        | /:table/:film_id   | Realiza una consulta a la base de datos con el id de la película (donde :film_id debe ser el id y :table el nombre de la tabla (la tabla trabajan en este caso)) y devuelve los actores que trabajan en esa peli.|

    Para el caso de añadir un fichero de texto y hacer un post no tengo claro lo que hace el código. ¿Que fichero de texto se le pasa al formulario? He estado mirando y no he encontrado ningun fichero que relacione id de pelicula e id de actor que es lo que usa el codigo para hacer la tabla. Habría que realizar querys con join para encontrar actores y las películas en las que trabajan y así conseguir hacer la tabla.