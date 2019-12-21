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
    | GET        | /peliculas/crearTabla           | Crea la tabla de peliculas   |
    | GET        | /peliculas/selectAll                  | devuelve una lista de todas las películas |