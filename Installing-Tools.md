You will need to install the following tools on your iMac for this course.    
You can also install them on your provide laptop/PC if you want to work from outside the MacLab. Please note that the instruction might be slightly different for Windows environment.

### Tools 

* Java 8 
* Git
* Postman
* MySQL
* Sequel Pro
* IntelliJ
* Play Framework

### Java 8

run `java -version` in Terminal app to check the current version

http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html

### Git

Git is needed for source control

run `git --version` in Terminal app check the current version

https://git-scm.com/downloads

### Postman

Postman is used to make Rest request and test your backend.    
It exists both as a Chrome plugin or standalone app.

https://www.getpostman.com

Drag the app from your Downloads folder to your Applications folder

### MySQL

Free SQL implementation    
https://dev.mysql.com/downloads/mysql/ (download the DMG file)

Install the file and follow the instructions **NOTE! Write down the random root password shown**

### Sequel Pro

Free application for connecting and managing your SQL database

https://www.sequelpro.com

Drag the app from your Downloads folder to your Applications folder

### Intellij

Download and install the free community edition.
Update to the latest version if needed.    
https://www.jetbrains.com/idea/

Drag the app from your Downloads folder to your Applications folder

## Play Framework

Play Framework gets downloaded on-demand as a dependency when you build and run you Play backend application (it is not an application as such)

Page below described different ways of getting Play Framework on you computer 
https://www.playframework.com/download

The easiest way is probably:
1. Download the `Play Java Starter Example` (from the link above)
2. Copy the downloaded folder from the `Downloads` folder to your work directly
3. Open Terminal app
4. Change folder to you work directly `cd <my_home_folder>/play-java-seed`
5. You may need to make the `sbt` script executable, run the following commands
````
chmod a+x sbt
chmod a+x ./sbt-dist/bin/sbt
````
6. Compile and run the project 
````
./sbt compile
./sbt run
```` 
might take several minutes while downloading all dependencies

Another option is to import the downloaded project into IntelliJ and run SBT from inside the IDE (described in the XXXX)