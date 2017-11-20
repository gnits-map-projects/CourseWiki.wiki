This wiki will describe how to connect you Play app with a database and how to permit your model objects.

We will start by using the H2 DB. Easy to setup (with few dependencies) and good for development and testing. It should not be used in production

### Databases

* What is missing?
* What happens when we restarts?
* We need a DB and a persistence framework to talk to the DB.
* Add H2 (H2 offers both in memory DB and disk). Good for development and testing, should not be used in production.
* Update the following lines of code in "application.config" file
````
db.default.driver=org.h2.Driver
db.default.url="jdbc:h2:mem:play"	
db.default.jndiName=DefaultDS
````
* Restart Play app
* Make a request and look at the logs
* Add JPA dependencies to `build.sbt` file (this will download the necessary JPA dependencies)    
`libraryDependencies ++= Seq(   		javaJpa, 		 "org.hibernate" % "hibernate-entitymanager" % "5.1.0.Final")`
* Configure JPA persistence store
* Add a `persistence.xml` in conf/META-INF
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
* The "drop-and-create" instruction will tell JPA to delete all tables and create them each time the server is started. You can use only "create" or skip completely. It is however useful when creating the DB schema the first time.
* add `jpa.default=defaultPersistenceUnit` to config file

### JPA
* One of the most common DB frameworks in Java
* JPA uses Entities and EntityManager

#### Entities
* Maps your models into DB tables and columns
* Add `@Entity` to Book class (class can not be final?)
* Annotate properties that should be persisted
    * `@Id`
    * `@GeneratedValue(strategy = GenerationType.AUTO)`
    * `@Basic`

#### EntityManager
* Inject `EntityManager` in `BookController.java` and store as instance variable.
````
...
private JPAApi jpaApi;

@Inject
public BookController(JPAApi jpaApi) {
   this.jpaApi = jpaApi;
}
...
````
* What is Dependency injection?
* Query for all books in getAllBooks()
````
TypedQuery<Book> query = jpaApi.em().createQuery("SELECT b FROM Book b");
List<Book> books = query.getResultList();
```` 
* Must annotate with `@Transactional`
* Need to generate DB schema (table, columns etc)
* Auto create schema from annotations (we can also create the schema manually using SQL)     
`<property name="javax.persistence.schema-generation.database.action" value="drop-and-create"/>`
* Update createBook() method to use the DB - `jspApi.persist(book);`
* Must annotate with `@Transactional`
* Test	
* Migrate remaining methods
    * `getBookById(Integer id)`
    * `updateBookById(Integer id)`
    * `deleteBookById(Integer id)`

#### Unit tests with Entities
TBD

### Data Abstraction Layer

The code above has problems
* Fat controllers
* Persistence framework exposed to controllers - hard to change to other framework in the future
* Eventually it will become spaghetti code
* We need some kind of abstraction/layer

Common frameworks
* Repository
* Data Access Objects (Dao)
* ActiveRecord

Our first Dao
* Create `dao` package 
* Implement `BookDao.java`
    * `persist(Book book)`
    * `deleteBook(Long id)`
    * `findById(Long id)`
    * `update(Book book)`
    * `findAll()`

Implement `Dao` Interface
* Since we do not know the type we need to use generics
* Let `BookDao` class implement the `Dao` interface

Provide default interface implementation of the `Dao` interface
* Remove the code from `BookDao` class
* Implement `AuthorDao` class with just a few lines of code

Change the H2 database to store on file
* `default.url = "jdbc:h2:~/h2_test"`	
* `<property name="javax.persistence.schema-generation.database.action" value="create"/>`

How how we connect to a MySQL server
1) Install MySQL on computer
2) Start
3) Create data and schema (user and password)
4) Change or DB config in our Play app
5) Add db driver dependency
6) Connect from application