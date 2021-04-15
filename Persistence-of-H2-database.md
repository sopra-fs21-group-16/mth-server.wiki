Using a specific _spring.datasource.url_ and adding _ddl-auto=update_ enables the h2 database to be persistent by storing inserts in a file on the computer. When the server starts again, the file stored on the computer is used by the database to take the already inserted data.

Here is a dokumentation to that (https://eclipse.github.io/kura/builtin/h2-database.html), using persistent h2 database can cause performance problems is mentioned in the link: 
''_This provides good protection against data losses but causes a lot of writes to the storage device, reducing both performance and the lifetime of flash-based storage devices._''

Here is the example, how the code would look like in the _application.properties_ file on my computer (testdb is the name of the database):


    spring.datasource.url=jdbc:h2:file:C:/Users/aleks/OneDrive/Dokumente/GitHub/mth-server/src/main/resources/testdb;DB_CLOSE_ON_EXIT=FALSE;AUTO_RECONNECT=TRUE    
    spring.datasource.driver-class-name=org.h2.Driver
    spring.datasource.username=sa
    spring.datasource.password=
    spring.jpa.database-platform=org.hibernate.dialect.H2Dialect
    spring.jpa.hibernate.ddl-auto=update

    #spring.datasource.initialization-mode= always

NOTE: if the commented code (_spring.datasource.initialization-mode= always_)is activated, intellij also reads the data.sql file (in which we will store the presets). Important to know is, that after we executed the data.sql file, we have to put comment on _spring.datasource.initialization-mode= always_ , otherwise when we restart server, code will break since it does the same thing it has already done the first time when reading the data.sql file

Another links: 
https://www.baeldung.com/spring-boot-data-sql-and-schema-sql
https://docs.spring.io/spring-boot/docs/current/reference/html/howto.html#howto-database-initialization

Method to add multiple sql files instead of only using one data.sql file:
    

    spring.datasource.data=classpath:accounts.sql, classpath:books.sql, classpath:reviews.sql
