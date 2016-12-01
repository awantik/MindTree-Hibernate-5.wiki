* The language using which Hibernate will talk to database
 `<property name="hibernate.dialect">org.hibernate.dialect.MySQLDialect</property>`

* The jdbc driver that can be used by Hibernate to talk to database 
 `<property name="hibernate.connection.driver_class">com.mysql.jdbc.Driver</property>`

* Where is db running & how to reach databse
 `<property name="hibernate.connection.url">jdbc:mysql://localhost/mydb</property>`

* Connecting to database
   `<property name="hibernate.connection.username">root</property>`
   `<property name="hibernate.connection.password">awi421</property>`

* Enable SQL logging
   `<property name="show_sql">true</property>`

* Type of table creation - update, create
   `<property name="hbm2ddl.auto">update</property>`

