# Documentación clases DAO y jdbc.

* **Entidades:** En esta carpeta se encuentran las clases que representan a nuestras entidades. Cada una de ellas tiene como atributos los campos que tienen en el diagrama E/R. De momento se han creado Películas, Personas (es igual para director, actor y guinista) y Relaciones (para las tablas que relacionen dos id).

* **Exceptions:** Aquí se encuentran aquellas clases que se necesiten para elevar un excepción. De momento se han creado InvalidParameter y DAOException.

* **DAO:** Dentro de la carpeta DAO hay dos carpetas:

    * Interfaces: En esta carpeta se encuentran las interfaces que implementarán las clases DAO. La clase GenericDAO contiene los métodos que deben implementar todas las clases que se creen (sin excepción). Todas las demás interfaces que se creen deben extender esta clase genérica (la de relaciones no es necesario ya que no necesita todos los métodos) y si es necesario declarar más métodos para esa clase _(Ejemplo: PeliculasDAO contiene un método (que no extiende del genérico) llamado selectAllWhereActor que recibe como parámetro un string nombre del actor y devuelve una lista con las peliculas en las que aparece ese nombre)._
    * Implementaciones: Como se ha dicho antes, aquí se implementarán los métodos, estas clases deberán entonces implementar las DAO. En este caso, GenericDAOImpl implementa los métodos que van a ser iguales para todos como son: connect, close y tableExists. Además, contiene un constructor por defecto en el que ya se entabla la conexión a la base de datos. Las demás clases deberán implementar los metodos que hereden como: createTable, dropTable, insert, selectAll, deleteById... Estas son algunas, cuando queramos crear nuevas funcionalidades seguramente tendremos que añadir nuevos métodos para obtener datos de la base de datos. **Dependiendo de lo que devuelva la query que queremos realizar deberá implementarse en una clase u otra. Ejemplo: si queremos ver las peliculas en la que ha actuado un actor dado el nombre, esto debe estar implementado en PeliculasDAOImpl.**

* **Service:**

* **Controladores:**

* **ProyectoFinal:** Aquí se encuentra el Main del proyecto. Primero se establece la conexión con heroku (getHerokuAssignedPort) y después se ofrecen los endpoints (API REST) que da servicio nuestra aplicación. Para cada endpoint se usa un controlador distinto. Los endpoints que no reconozca nuestra aplicación serán redirigidos a /welcome (de momento).