This wiki will give a basic introduction to Play Framework

## Prerequisites 

**Install tools**

Follow the instruction on [tools installation](https://github.com/gnits-map-projects/CourseWiki/wiki/Installing-Tools) wiki

Configure [IntelliJ](https://github.com/gnits-map-projects/CourseWiki/wiki/IntelliJ-Configuration)

**Create a Starter project**

Create an empty [starter project](https://github.com/gnits-map-projects/CourseWiki/wiki/Create-New-Play-App) to use as basis for the tutorial

**Remove example files**

Remove all example files in the "apps.controller" folder     
(you can also keep them, does not matter)

## Create HelloWorld Controller

Additional details and examples can be found in the [Play Framework documentation](https://www.playframework.com/documentation/2.6.x/JavaHome).

Lets start by creating a HelloWorld controller:
* Create `HelloWorldController.java` in controllers package
* Extend `Controller` class
* Create `helloWorld()` method

How do we reach this method from our web browser?:
* Add route to "config/routes" file      
````
GET /helloWorld                     controllers.HelloWorldController.helloWorld()
````
* Make sure your application is running
* Open `http://localhost:9000/helloWord` in Safari or Postman

*NOTE! Make sure you import the correct classes from the correct package. Do not import classes from the `.api.` package, these are Scala packages*

## Understanding HTTP results

[List of response codes](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes)

A REST API should always return the correct HTTP response code.
* 200 OK `ok()`
* 201 Created `created()`
* 204 No content `noContent()`
* 404 Not found `notFound()`
* 400 Bad request `badRequest()`
* 500 Internal server error `internalServerError()`

Change the code and return 500 (Internal server error). Try in browser. Try in Postman

## Passing parameters in the request

Client need to pass parameters to your method. There are three main ways of doing that:
* In path `http://someserver.com/path/param/`
* As query parameters `http://someserver.com/path?param=value`
* In Body `http://someserver.com/path`

#### Path Parameters 

Lets send the name of the caller as a path parameter - `hello/mattias`

* Add new method `helloMattias()`
* Add route    
````
GET /hello                          controllers.HelloWorldController.heloMattias()
````
Notice the spelling error? Try in browser
* Fix route    
````
GET /hello                          controllers.HelloWorldController.helloMattias()
````
* Try again
* Want to take a dynamic value? e.g. hello/{name}
* Add new method `hello(String: name)`
* Add route     
````
GET /hello/:name       controllers.HelloWorldController.hello(name: String)
````   

Priority matching:    
````
GET /hello/mattias
GET /hello/:name
````

What would happen is we changed order?

#### Query Parameters

Lets send the name of the caller as a path parameter - `/hellos/mattias?count=2`

* Add method `hellos(String name, count: Integer)`
* Use a string buffer to print the welcome message multiple times
* Add route     
````
GET /hellos/:name                   controllers.HelloWorldController.hellos(name: String, count: Integer)
````
* Test
* What happens if the client does not send a count?
* Making a parameter optional 
````
GET /hellos/:name                   controllers.HelloWorldController.hellos(name: String, count: Integer ?= null)
````
* What happened now?
* How can we handle it inside the code? Implement
* Providing default value    
````
GET /hellos/:name                   controllers.HelloWorldController.hellos(name: String, count: Integer ?= 2) `
````
* Test and fix the code

#### Pass body parameter 

Lets send the full name (first and last name) of the caller as a Json body - `/greetings`

* New method "helloWithFullName()" that accepts a Json body
* Add route    
````
POST /greetings                      controllers.HelloWorldController.helloWithFullName()
````
* Test. What happened?
* Add a Json body and try again
* There are better ways to parse and bind Json in the code

## Logging

You often want to log message to see what is happening. Both during development and production

* Log levels - debug, info, warn, error
* Log hierarchy - a child logger will inherit the parent loggers level unless explicitly set
* A root logger is always provided
* Loggers are configured in `logback.xml`
* Play provides a default logger (name=Application)
* Add a log statement to hello world     
````
Logger.debug("logging test")
````
* Test
* Change the log level to INFO in `logback.xml`
* Test
* Change the code `Logger.error("logging test")`

It is considered good practice to provide your custom logger for each class
* Declare static logger in `HelloWorldController.java`    
````
private final static Logger.ALogger LOGGER = Logger.of(HelloWorldController.class);
...
LOGGER.debug("My custom logger")
````
* Why is not the log showing?
* root logger level = warning, inherited by this logger
* Change to error log
* Test
* Set the log level for all controllers to DEBUG in logback.xml     
````
<logger name="controllers" level="DEBUG" />
````

## Library service example

Lets implement a bigger example that uses all the parts we used so far.

The example will be a library service:
* Books
* Authors
		
#### Model object

A model object model/contains the data of an application, provides access to that data, and implements logic to manipulate the data. Model objects play one of the three roles defined by the Model-View-Controller (MVC) design pattern.

We will need two models - `Book.java` and `Author.java`

````
class Book {
   Integer id;
   String title;
   List<Author> authors; (wait with this)
}
````

Implement the Book model as a standard [Java Bean](https://www.javatpoint.com/java-bean)    

Implement the Author model as an exercise.

#### Unit Tests 

It is a good practice to write unit tests for each of the methods of you class

* Why do we write unit tests?
* `createBook` test
* Run `./sbt test` in Terminal or inside IntelliJ
* Show what happen if a test fails

Implement unit tests for `createAuthor` as an exercise.

I strongly encourage you to implement unit tests in your projects.

Other types of test:
* Unit tests
* Integration test
* Application / UI tests

#### Controllers

A controller object acts as a coordinator or as an intermediary between view objects and model objects. A controller interprets user actions and intentions and interacts with the models and views to carry out the action.

We will need two controllers - `BookController.java` and `AuthorController.java`

Each controller will have multiple methods, one for each of the actions the client need

````
class BooksController: Controller {
   Result createBook();                 // Create
   Result getBookById(Long id);         // Read
   Result updateBookWithId(Long id);    // Update
   Result deleteBookWithId(Long id);    // Delete
   Result getAllBooks();
}
````

CRUD Controller = a controller that implements Create, Read, Update and Delete

Implement the `BookController.java`:
* Check parameters, return bad request if mandatory parameter are missing
* Return http 200 (`ok()`) for now if the request is successful.

Implement the Author controller as an exercise.

#### Views

A view object is an object that the application return and the user/client can see/use. Can be of different types depending on the application. 
* HTML / CSS
* XML
* Binary format (protobuf)
* etc

Please note that the view is not necessarily something that is shown on the screen, it can also be something that is consumed by a client.

We will return Json that will be consumed by the Java script client. Java script client will use the Json to render a view in HTML for the user.

What views do we need and what will they contain?:
* Create book - return the Id (or complete model) of the newly created book
* Get book by id - return the model as Json for the requested book
* Update book by id - return the Id (or complete model) of the updated book
* Delete book by id - return the Id (or complete model) of the deleted book
* Get all books - A list of models as Json

Update all actions in `BookController.java` to return the correct Json view:
* Convert model to Json

Update the Author controller as an exercise.

#### Body Parsers

Identifying and eliminating code duplication is a very important task for every developers. Why?

We have code duplication in methods `createBook()` and `updateBookWithId(Long id)`. How can we avoid that?
1. Refactor the duplicate code to a common method
2. Use Plays body parsers. Body parsers give you the change to parse the body into an object before your action is called

Update Book controller and move the duplicate code to a common method. Test

If time permits, update the code to use [Plays body parser](https://www.playframework.com/documentation/2.6.x/JavaBodyParsers). Implement `BookBodyParser.java` class, extends `BodyParser<Book>`

Update the Author controller as an exercise.
	
## Next step

* What is missing?
* What happens when we restarts?
* We need to add a database to persist our models