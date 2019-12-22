## API REST Provisional:
* **Simples:**
    * Bienvenida:

    | Método     | URL                 | Función    |
    | ---------- | ----------          | ---------- |
    | GET        | /welcome            | Devuelve la página principal de nuestro proyecto (actualmente solo saluda)  |
    | GET        | /*                  | Actualmente se ha implementado para que redirija todo a /welcome |

* **Peliculas:**

    | Método     | URL                 | Función    |
    | ---------- | ----------          | ---------- |
    | GET        | /peliculas/uploadTable?key=1234          | Devuelve un formulario que pide un archivo .txt, necesita la key puesta para que solo los que la conozcan puedan crear tablas |
    | POST       | /peliculas/upload   | Crear la tabla pero borra si existía para no crear conflicto
    | GET        | /peliculas/selectAll                  | devuelve una lista de todas las películas |