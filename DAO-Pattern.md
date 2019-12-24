# Documentación clases DAO

La estructura con la que vamos a trabajar se llama DAO Pattern, que nos permite aislar la parte que trabaja en detalle con la base de datos, del resto.

Para ello dividiremos la base de datos en 3 clases diferentes:

* **Entidades:** que representan a nuestras entidades y relaciones del diagrama. Cada una de ellas tiene como atributos los campos que tienen en el diagrama E/R, con sus métodos constructores, getter y setter. 
* **InterfacesDAO:** que definen los métodos que van a operar sobre la base de datos.
* **ImplementacionesDAO:** que instáncian las interfaces.

De momento están creadas en la siguiente estructura:

* **Entidades:** De momento se han creado **Películas**, **Personas** (una clase genérica que comprende director, actor y guinista) y **Relaciones** (para las tablas que relacionen dos id).
* **Exceptions:** Aquí se encuentran aquellas clases que se necesiten para elevar un excepción tanto en las entidades como en las interfaces. De momento se han creado **InvalidParameter** y **DAOException**.
* **DAO:** Dentro de la carpeta DAO hay dos carpetas:
    * **Interfaces:** En esta carpeta se encuentran las interfaces DAO. 
        * La clase **GenericDAO** contiene los métodos que deben implementar todas las clases. Todas las demás interfaces que se creen deben extender esta clase genérica excepto la **RelacionesDAO** que tiene métodos diferentes. 
        * Si es necesario declarar más métodos para esa clase se generará una interfaz propia. _(Ejemplo: **PeliculasDAO** contiene un método (que no extiende del genérico) llamado selectAllWhereActor que recibe como parámetro un string nombre del actor y devuelve una lista con las peliculas en las que aparece ese nombre)._
    * **Implementaciones:** Contiene las implementaciones de las interfaces. 
        * **GenericDAOImpl** implementa los métodos que van a ser iguales para todos como son: connect, close y tableExists, son pocos pero son los que podemos aislar. Podríamos incluir más si incluyeramos querys como parametros de entrada de algunos métodos **PERO** ésto contradice el patrón DAO ya que obligaríamos al usuario a trabajar con la base de datos. El constructor por defecto en el que ya se entabla la conexión a la base de datos es heredado por todas las clases que la extiendan, no se necesita que cada cual tenga el suyo propio. 
        * Las demás clases deberán implementar los métodos que hereden por extender de GenericDAOImpl (ya que ésta implementa GenericDAO) como: createTable, dropTable, insert, selectAll, deleteById... Si implementan sus propios métodos para nuevas funcionalidades tendremos que hacer que extienda de su interfaz propia.

A la hora de organizar donde colocar las querys que necesitamos para cada funcionalidad proponemos que nos fijemos en lo principal que devuelve implementandose en una clase u otra. Ejemplo: si queremos ver las peliculas en la que ha actuado un actor dado el nombre, esto debe estar implementado en **PeliculasDAOImpl**. Otra forma de verlo es, colocarlo en las clases que representan a la tabla donde pones el "from" (Select * from peliculas ...)

A pesar de que parezca que el uso de las interfaces no aporta más que una capa adicional de complejidad, nos ayuda mucho a la hora de organizar el proyecto, generalizar las clases y comprender de un vistazo todos los métodos a los que tiene acceso una clase. A parte de cumplir el patrón DAO (https://www.tutorialspoint.com/design_pattern/data_access_object_pattern.htm)
