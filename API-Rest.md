Clases:
* Películas:

| Método     | URL             | Función    |
| ---------- | ----------      | ---------- |
| GET        | /:table/:film   | Realiza una consulta a la base de datos con el id de la película (donde :film debe ser el id y :table el nombre de la tabla) y devuelve toda la información guardada de esta.  |
| GET        | /upload_films   | Devuelve un formulario con capacidad de introducir un fichero de texto (.txt) en el que se encontrarán los datos de las películas.  |
| POST       | /upload         | Post generado gracias al formulario anterior, lee el fichero (.txt) y a partir de este genera los inserts. _En caso de que ya existiese la tabla hace Drop de esta, si se introducen nuevos ficheros solo persistirán las películas del último._   |