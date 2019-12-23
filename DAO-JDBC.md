# Documentación clases DAO y jdbc.

* **Entidades:** En esta carpeta se encuentran las clases que representan a nuestras entidades. Cada una de ellas tiene como atributos los campos que tienen en el diagrama E/R. De momento se han creado Películas, Personas (es igual para director, actor y guinista) y Relaciones (para las tablas que relacionen dos id).

* **Exceptions:** Aquí se encuentran aquellas clases que se necesiten para elevar un excepción. De momento se han creado InvalidParameter y DAOException.

* **DAO:** Dentro de la carpeta DAO hay dos carpetas:

    * Interfaces: En esta carpeta se encuentran las interfaces que implementarán las clases DAO. La clase GenericDAO contiene los métodos que deben implementar todas las clases que se creen (sin excepción). Todas las demás interfaces que se creen deben extender esta clase genérica (la de relaciones no es necesario ya que no necesita todos los métodos) y si es necesario declarar más métodos para esa clase _(Ejemplo: PeliculasDAO contiene un método (que no extiende del genérico) llamado selectAllWhereActor que recibe como parámetro un string nombre del actor y devuelve una lista con las peliculas en las que aparece ese nombre)._
    * Implementaciones: