Para poder executar o proxecto é necesario ter un servidor de Tomcat. Recomendamos utilizar algún IDE que execute o código directamente no servidor como IntelliJ ou Netbeans.

Pode funcionar con calquera base de datos soportada polo JDBC sempre que se edite o [código que crea a conexión coa base de datos](https://github.com/xoko14/jsp-db-centroestudios/tree/master/src/main/java/com/centroestudios/factory) e se utilice a mesma estructura de táboas.

De todas formas, para facer funcionar o proxecto sen tocar nada do código hai que realizar os seguintes pasos:

Primeiro, instalarase MariaDB dende [a web oficial](https://mariadb.org/download/?t=mariadb&p=mariadb&r=10.6.7). Débese ter en conta que se durante a instalación se especifica un porto distinto ao 3306, deberase especificalo na dirección da base de datos en [`MariaDBDAOFactory.java`](https://github.com/xoko14/jsp-db-centroestudios/blob/master/src/main/java/com/centroestudios/factory/MariaDBDAOFactory.java).

Unha vez instalada, créase a base de datos:
```sql
CREATE DATABASE centro_estudios;
```

Tamén será necesario crear un usuario:
```sql
CREATE USER 'admin'@localhost IDENTIFIED BY '1234';
```
Estos creedenciais son os utilizados polo código. O usuario deberá ter os permisos necesarios na base de datos:
```sql
GRANT ALL PRIVILEGES ON 'centro_estudios'.* TO 'admin'@localhost;
```

Por último, débense inicializar as táboas e vistas necesarias con este [código](https://github.com/xoko14/jsp-db-centroestudios/blob/master/src/main/resources/sql/init_db.sql). Opcionalmente, tamén dispoñemos de outro [código](https://github.com/xoko14/jsp-db-centroestudios/blob/master/src/main/resources/sql/insert_values.sql) para insertar datos de proba na base de datos.

Unha vez realizados estos pasos xa se poderá poñer en marcha o servidor e traballar coa base de datos.

Ao executar hai que asegurarse de que non haxa outro servizo utilizando o porto das bases de datos MySQL como o propio MySQL. En caso afirmativo haberá que parar dito proceso e reiniciar o de MariaDB.