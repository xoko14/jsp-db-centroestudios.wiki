Para poder executar o proxecto é necesario ter un servidor de Tomcat. Recomendamos utilizar algún IDE que execute o código directamente no servidor como IntelliJ ou Netbeans.

Utilizamos unha base de datos MariaDB. Para instalala visita [a web oficial](https://mariadb.org/download/?t=mariadb&p=mariadb&r=10.6.7).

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