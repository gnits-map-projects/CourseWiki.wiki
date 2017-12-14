This wiki will describe how to connect you Play app with a database and how to persist your model objects.

We need both a DB and a persistence framework to talk to the DB:
* We will start by using H2 as DB
* We will use JPA as persistence framework

More details and examples can be found in [Play Framework](https://www.playframework.com/documentation/2.6.x/JavaDatabase) documentation.

## Configure H2 DB

H2 DB is easy to setup (with few dependencies) and good for development and testing. It should not be used in production. H2 DB offers both in memory DB and disk

1. Update the following lines of code in `application.config` file
````
db.default.driver=org.h2.Driver
db.default.url="jdbc:h2:mem:play"	
db.default.jndiName=DefaultDS
````
2. Restart Play app
3. Make a request and look at the logs (we are missing the JPA framework)
4. Add JPA dependencies to `build.sbt` file (this will download the necessary JPA dependencies)    
````
libraryDependencies ++= Seq(javaJpa, "org.hibernate" % "hibernate-entitymanager" % "5.1.0.Final")
````
5. Add a `persistence.xml` in conf/META-INF folder to configure JPA persistence store
````
<persistence xmlns="http://xmlns.jcp.org/xml/ns/persistence"
             xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
             xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/persistence http://xmlns.jcp.org/xml/ns/persistence/persistence_2_1.xsd"
             version="2.1">

    <persistence-unit name="defaultPersistenceUnit" transaction-type="RESOURCE_LOCAL">
        <provider>org.hibernate.jpa.HibernatePersistenceProvider</provider>
        <non-jta-data-source>DefaultDS</non-jta-data-source>
        <properties>
            <property name="javax.persistence.schema-generation.database.action" value="drop-and-create"/>
            <property name="hibernate.dialect" value="org.hibernate.dialect.H2Dialect"/>
        </properties>
    </persistence-unit>

</persistence>
````
The `drop-and-create` instruction will tell JPA to delete all tables and create them each time the server is started. You can use "create" or remove the line of you want. It is however useful when creating the DB schema the first time.

6. add `jpa.default=defaultPersistenceUnit` to the `application.config` file

## Storing data on file

So far we have been storing the data on memory. Each time we start our backend all entities will be lost.

Change the H2 database to store on file:
* Update `application.config`
````
default.url = "jdbc:h2:~/h2_test"
````
* Update `persistence.xml`
````
<property name="javax.persistence.schema-generation.database.action" value="create"/>
````