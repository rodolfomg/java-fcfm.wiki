## Conexión con una base de datos de MySQL
Para la conexión con la base de datos se utilizarán las siguientes clases:
* java.sql.Connection;
* java.sql.DriverManager;
* java.sql.SQLException;
* java.sql.Statement;
* java.sql.ResultSet;

### Estableciendo la conexión
Para establecer la conexión con la base de datos utilizamos el método DriverManager.getConnection(), donde el resultado de la función es un objeto de la clase Connection. La sintaxis de este método es la siguiente:  
  
    conexion = DriverManager.getConnection("jdbc:mysql://[host]:[port]/[database]?user=[user]&password=[password]");
  
Solo debemos cambiar las variables [var] por nuestros datos, por ejemplo:  
  
    conexion = DriverManager.getConnection("jdbc:mysql://localhost:8888/test?" + "user=root&password=admin");  
  
El código completo se vería de la siguiente manera:  

    import java.sql.Connection;
    import java.sql.DriverManager;
    import java.sql.SQLException;
    
    Connection conn = null;
    ...
    try {
        conn = DriverManager.getConnection("jdbc:mysql://localhost:8888/test?user=root&password=admin");
    
        // Do something with the Connection
    
    } catch (SQLException ex) {
        // handle any errors
        System.out.println("SQLException: " + ex.getMessage());
        System.out.println("SQLState: " + ex.getSQLState());
        System.out.println("VendorError: " + ex.getErrorCode());
    }

### Consultas a la Base de Datos
Con la conexión a la BD establecida, podemos proceder a la consulta de los datos a través de los métodos createStatement() y executeQuery(String).  
Para la interacción con la BD utilizaremos los siguientes objetos:
* Statement stmt = null; - Instrucciones a ejecutar en la BD.
* ResultSet rs = null; - Resultado o respuesta de la BD.  

<b></b>

    Statement stmt = null;
    ResultSet rs = null;
    
    // Conexion a la BD
    
    stmt = conn.createStatement();
    rs = stmt.executeQuery("[Query]");`

Utilizamos la función *createStatement()* de *Connection* para crear un objeto de tipo *Statement* con el cual podrémos reaizar las consultas a la BD. La respuesta de la base de datos a través del método *executeQuery("[Query]")*, es un objeto del tipo *ResultSet*.  
Ahora veremos los tipos de querys que podemos hacer a nuestra BD.

#### Creción de una Base de Datos
Para crear una base de datos desde Java utilizamos el siguiente query:
    
    String dbName = "test";
    Statement stmt = conn.createStatement();
    int Result = stmt.executeUpdate("CREATE DATABASE IF NOT EXISTS "+dbName);

El query "CREATE DATABASE IF NOT EXISTS [dbName]" verifica que no exista ninguna base de datos igual a la que deseamos crear, en caso de que no sea así, crea la nueva base de datos.

#### Creación de una Tabla
Una vez creada nuestra BD podemos comenzar a crear nuestras Tablas, para ello utilizamos el siguiente query:

    CREATE TABLE [DB_Name] ( 
        [NameColumn] [Type] [ATTRIBUTES],
        [NameColumn] [Type] [ATTRIBUTES],
        [NameColumn] [Type] [ATTRIBUTES],
        . . .
        PRIMARY KEY ([NameColumn]));

En la primer linea colocamos el nombre de nuestra tabla, en las lineas posteriores definimos las columnas de la tabla, colocando su nombre, el tipo de dato, y algunos modificadores, por ultimo podemos dar más indicaciones a la tabla, como la columna que será utilizada como llave para nuestros datos, la cual no puede tener valores repetidos.  
**Tipos de Datos comunes en MySQL:**
* int: números entreros.
* float: números con decimales.
* varchar([longitud]): cadena de texto con una determinada longitud.
* date: formato de fecha AAAA-MM-DD.
* datetime: formato de fecha y hora AAAA-MM-DD HH:MM:SS[.fraction]  

<b></b>

Más información sobre los tipos de datos en [https://dev.mysql.com/doc](https://dev.mysql.com/doc/refman/5.7/en/data-types.html).

**Atributos más comunes:**
* NULL: la columna admite valores nulos.
* NOT NULL: la columna no admite valores nulos.
* AUTO_INCREMENT: al insertar una nueva fila, esta columna se llena con un valor n, que comienza en 1, y se va incrementando cada vez que se inserte una nueva fila. (La columna debe ser PRIMARY_KEY)

<b></b>

**Ejemplo de la creación de una base de datos:**

    String sql = "CREATE TABLE users (" + 
                 "id INT(64) NOT NULL AUTO_INCREMENT, " + 
                 "username VARCHAR(20), " +
                 "password VARCHAR(64), " + 
                 "lastConnection DATE,  " +
                 "PRIMARY KEY (`id`));";
    
    stmt.executeUpdate(sql);

### Insersión de datos
La sintaxis para insertar datos en una BD es la siguiente:

    String sql = "INSERT INTO [DB_Name] VALUES ([value_1], [value_2], [value_3], ...)";
    stmt.executeUpdate(sql);

Los valores de la nueva fila se ingresan de acuerdo al orden de las columnas de la base de datos. Siguiendo con el ejemplo de la tabla *users*, una insersión a esa tabla sería de la siguiente manera:

    String sql = "INSERT INTO users VALUES (NULL, "user24", 123456, 2016-10-07)";
    stmt.executeUpdate(sql);

Al enviar NULL al campo *id*, la base de datos utiliza el siguiente valor de AUTO_INCREMENT para asignarle un valor unico.

### Obtención de datos de la BD
Para la obtención de datos utilizamos el siguiente query:

    "SELECT [campo_1], [campo_2], [campo_3], ... FROM DB_Name"

Continuando con el ejemplo, tendríamos lo siguiente:

    String sql = "SELECT id, username, password, date FROM users";
    ResultSet rs = stmt.executeQuery(sql);

Esta sintaxis nos ayuda a traer campos o columnas específicas de una tabla, sin embargo, si deseamos traer todos los campos de una tabla tambien podemos hacerlo de la siguiente manera:

    String sql = "SELECT * FROM Registration";
    ResultSet rs = stmt.executeQuery(sql);

Una vez hecha la consulta con *executeQuery(sql)* obtenemos un objeto de tipo *ResulSet*, el cual contiene todas las filas de nuestra tabla, con los campos que le especificamos. Si quisieramos imprimir la lista de usuarios, podríamos hacerlo de la siguiente manera:

     String sql = "SELECT * FROM Registration";
     ResultSet rs = stmt.executeQuery(sql);
     while(rs.next()){  // Mientras aun queden filas
         //Extraemos los datos del objeto
         int id  = rs.getInt("id");
         int username = rs.getInt("username");
         String password = rs.getString("password");
         Date lastConn = rs.getDate("lastConnection")

         //Imprimimos los valores
         System.out.print("ID: " + id);
         System.out.print(", Usuario: " + username);
         System.out.print(", Contraseña: " + password);
         System.out.println(", Ultima Conexión: " + lastConn.toString());
      }
      rs.close();

### Documentación
Puedes encontrar la documentación completa en [https://dev.mysql.com/doc](https://dev.mysql.com/doc/connector-j/5.1/en/connector-j-overview.html), o puedes visitar este tutorial de [JDBC](https://www.tutorialspoint.com/jdbc/index.htm).